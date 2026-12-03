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

## Imported application
- Use `maximilienbrussels/developer-helper-hub` as the authoritative imported source; audit complete snapshots so older repository content is not retained accidentally.
- Preserve the imported multilingual public, admin, and field surfaces; the repository is imported as source, not as a GitHub-page screenshot.
- Keep TanStack route files and use `src/components/views` for shared imported page bodies to avoid conflicting routing systems.
- Preserve the source's custom session-token middleware; Cloud provisioning alone does not migrate the legacy database or account system.
- Keep the source TypeScript compatibility settings while retaining strict checking, so source import does not require unrelated rewrites.
- Issue member Wallet passes as Loyalty resources, keeping ticket Generic resources separate; enable Smart Tap only with configured redemption issuers and never emulate a certified terminal in browser code.
- Keep EventTicket issuance separate from legacy Generic issuance; use Wallet locale dictionaries and translatedValues, preserve approved class review status, and require full administrator access for bounded object-specific addMessage operations.
- Audio guide clips are pre-recorded once and stored as project assets (src/assets/audiogids), never generated per visitor — keeps cost fixed and works offline-fast.
- Keep resident profile and managed-album selection shared across public views; validate absolute image URLs before storage normalization to prevent broken administrator selections.
- Member Wallet issuance references the existing Loyalty class without resubmitting its review status; legacy Generic issuance includes its separate Generic class to avoid relying on a Loyalty resource.
- Sponsorship certificate wording lives in one shared module used by both the server PDF and the live preview, so the preview never drifts from the delivered certificate.
- Never set maxSize on the rolldown codeSplitting groups in vite.config.ts: size-based splitting produced circular chunks (lucide/better-auth) that blank the whole site at start-up.
- Browser Data API client uses @neondatabase/postgrest-js directly, not the full neon-js SDK, so no auth library is shipped to the browser.
- Welcome mails are claimed fail-closed in welcome-mail.server (one row per email); never gate one-time mails on the fail-open rate limiter, or outages/redeploys resend them.
