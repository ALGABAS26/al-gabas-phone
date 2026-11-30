# AG system — WhatsApp PDF and Windows integration gates

Last read-only verification: 2026-11-30. No production data, SQL, Auth, secrets, or Edge Functions were changed during this review.

## Repository state
- Default branch: `main`, latest observed commit `8d94624480bbc9f97a49ad6b81d29b7c250a4dd5`.
- PR #2 remains open and unmerged; its head is `work/ag-system-whatsapp-image-prototype`.
- PR #3 remains open as a draft and unmerged; its head is `work/ag-system-maintenance-invoice-ready-whatsapp`, and its base is PR #2's work branch, not `main`. Treat it as a stacked PR.
- PR descriptions contain older status text and should be reconciled before review/merge. Do not merge or retarget automatically.

## Production Supabase — verified read-only
Project `AL GABAS PHONE` (`oplkdaywkvunttnhimwz`) reports `ACTIVE_HEALTHY`.

The production migration history currently lists these seven applied migrations:
- `20261115211120_create_private_whatsapp_invoice_delivery_ledger`
- `20261115211331_add_server_only_whatsapp_delivery_rpcs`
- `20261117080739_maintenance_deposit_and_ready_notification`
- `20261117080806_maintenance_deposit_and_whatsapp_ready`
- `20261117080821_whatsapp_pdf_ledger_and_meta_webhook`
- `20261117093547_revoke_public_execute_rls_auto_enable`
- `20261117093621_tighten_shop_profile_and_function_search_paths`

Verified schema includes `erp_maintenance_orders.deposit`, the private invoice and maintenance notification ledgers, and the maintenance-deposit RPC. Do not re-run proposal SQL against production.

The following Edge Functions are ACTIVE in production:
- `send-sale-invoice-pdf` — JWT verification enabled.
- `notify-maintenance-ready` — JWT verification enabled.
- `whatsapp-meta-webhook` — JWT verification disabled because the handler validates the Meta verify token and HMAC-SHA256 signature itself.

Their deployed entrypoint source matches the current work-branch source (line-ending differences normalized). Production function version metadata is 1.

Private WhatsApp ledgers have RLS enabled and no policies; their table grants are limited to `postgres` and `service_role`, with no direct `anon` or `authenticated` grants. WhatsApp RPC execution is limited to `postgres` and `service_role`. This is intentional server-only access; do not add client policies.

The maintenance-deposit RPC is SECURITY INVOKER, uses `auth.uid()`, validates the deposit against the estimated cost, and records a cash movement in the same transaction when the deposit is positive.

## Test Supabase — currently blocked
Project `AL GABAS` (`thxykjapwovlzxctddcx`) reports `INACTIVE`. Its three Edge Functions are listed as ACTIVE (version metadata 10), and their entrypoints match production, but database migration inspection timed out while the project was inactive. Do not resume the project or incur a plan/compute cost automatically. Owner must reactivate it in the dashboard and review any displayed cost before test-database verification.

## WhatsApp behavior and remaining gates
- The client renders the completed sale invoice from invoice data and shop settings, then `accounting/pdf-builder.js` embeds JPEG page images into a multi-page A4 PDF to preserve Arabic shaping. The PDF is valid but its text is not selectable/searchable.
- `send-sale-invoice-pdf` validates JWT, invoice ownership, completed status, stored customer phone, and invoice items; it validates the PDF, uploads it as `application/pdf`, and sends it with a WhatsApp template Document header. The recipient is read from the stored invoice, not supplied as a client-selected destination.
- The server-side send gate requires `WA_SEND_ENABLED` to equal the literal string `true`. The current value of that server secret was not inspected in this review.
- In the work-branch `config.js`, both `WA_CLIENT_SEND_ENABLED` and `WA_AUTO_SEND_ENABLED` are `false`. Automatic sale-invoice delivery runs only when both client switches are explicitly true; it is currently disabled.
- Changing a maintenance order to `ready` invokes `notify-maintenance-ready`. The function checks JWT, ownership, readiness, and the stored Egyptian phone number, then uses the configured template with customer name, device name, and ticket number.
- The webhook validates the GET verify token and POST HMAC-SHA256 signature before updating delivery states. A provider acceptance is not proof of delivery.
- Meta secrets, template approval states, webhook subscription state, and the current `WA_SEND_ENABLED` value were not accessible for verification. Do not claim Meta setup is complete.
- No real WhatsApp message was sent during this review.

Required order:
1. Owner reactivates the test project and verifies its migration state; do not re-run SQL blindly.
2. Configure Meta test-number credentials and approved Arabic Utility templates in Supabase Edge Function Secrets. Never put tokens or App Secret in client code, GitHub, or chat. Supabase-provided service-role credentials must remain server-side.
3. Keep `WA_SEND_ENABLED=false` while checking webhook verification and non-delivery cases (JWT, ownership, status, phone, invalid PDF, duplicate claim).
4. Only after explicit owner approval, enable the test server gate for one test recipient and perform one end-to-end test. Verify accepted/delivered/read/failed and uncertain-timeout handling.
5. Keep production sending disabled until test acceptance and a separate explicit approval. Enable client switches and automatic sending only after that approval.

## Windows desktop — built, not yet acceptance-tested
- Tauri 2 is used (CLI pinned to 2.12.5); the desktop build copies the same `accounting` UI and `config.js` into `desktop-dist`. Android and Windows therefore use the same central Supabase project and Auth/RLS model; no second business database is introduced.
- CI run #97 on SHA `4980e5b7a76a47ec17f050792108c2f0c6212460` successfully checked app syntax, ran the PDF-builder test, built MSI and NSIS installers, verified both files, and uploaded the artifact.
- Artifact: [Windows installer workflow](https://github.com/ALGABAS26/al-gabas-phone/actions/runs/44057246445). It expires 2026-12-01 09:43 UTC (11:43 Cairo time).
- The build is not proof of installation or real-device behavior. Still required: install on a Windows machine, sign in, verify Supabase sync, Arabic invoice rendering, and actual printer / Save as PDF behavior. The current print path uses `window.open` and `window.print`; it has not been verified in the Tauri WebView.
- No Android APK/AAB build for the current head was confirmed in this review.

## Security advisories — no changes made
- Supabase still reports the generic authenticated SECURITY DEFINER advisory for `erp_my_shop_profile()` and `is_product_admin()`, and reports leaked-password protection disabled. These are existing findings; Auth and database permissions were not changed.
- The private-ledger “RLS enabled with no policy” notices are expected with the verified server-only grants above.
- Do not change Auth, RLS, production SQL, or shop data as part of the remaining Meta/Windows acceptance work without separate approval.
