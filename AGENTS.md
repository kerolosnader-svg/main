<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Application architecture
- Use feature components in `src/components/workspace` and typed server-function wrappers in `src/lib/*.functions.ts`; this keeps UI separate from validated operations.
- Keep private screens beneath the client-only `_authenticated` layout and enforce every data operation independently with authentication and database policies; navigation guards are not security boundaries.
- Store roles separately from profiles and apply explicit per-user overrides through transactional database functions; editable profile metadata must never grant privileges.
- Reserve initial manager access in server-only settings and grant it only to the matching verified email; never grant manager rights to the first signup or user-supplied metadata.
- Authenticate username credentials server-side before returning session tokens and keep username-to-email resolution private; email recovery remains available.
- Keep dashboard and report metrics grounded in authorized stored records; never fabricate operational statistics.
- Keep account bootstrap and guarded access functions callable by authenticated users, with internal trigger functions inaccessible through the Data API; company settings are intentionally service-only.

- Route all scheduling, quota deductions, payment recording, and payroll approval through transactional database functions; direct writes cannot bypass integrity checks.
- Store expanded access overrides in module_permissions; legacy user_permissions is deprecated.
- Encrypt manager-entered Evolution credentials with AES-GCM and a server-only key; limit outbound requests to the configured approved HTTPS host to prevent SSRF.
- Render calendars and document/export libraries only in the browser; server functions return authorized plain records.
- Desktop shells are network-only and never cache private records; the Tauri 2 Windows target loads the published app so hosted auth/server functions and secrets remain server-side, and installers require a Windows packaging/signing environment.
- Training cars: lesson-car double booking is blocked by a database trigger; package prices per car category live in package_category_prices and are snapshotted into subscriptions by trigger.
