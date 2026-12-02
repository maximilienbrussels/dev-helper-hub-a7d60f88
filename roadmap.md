# Repository import
- [x] Add separate NL/FR/EN EventTicket payloads and localized welcome messages using Google's translatedValues schema; preserve approved class review status.
- [x] Add administrator-only event-class localization, staff-only event issuance and bounded object-specific broadcasts with per-pass results; nine Wallet tests pass and both routes reject unauthenticated requests.
- [ ] Verify signed-in EventTicket issuance and live message delivery — blocked by Google OAuth invalid_grant and unavailable custom administrator session; volunteer/location targeting requires a trusted pass-to-member mapping, not guessed recipients.
- [x] Link the requested Neon database connection.
- [x] Correct member generation to Loyalty resources and requested class; premium illustrated artwork and original padded logo prepared; four tests pass, assets return 200, unsigned issuance returns 401.
- [ ] Verify/update the live Google Wallet class — saved service-account signing rejected by Google OAuth (invalid_grant); replace with an active matching service-account credential before retrying. Real authenticated issuance remains unverified.
- [ ] Enable and physically verify NFC Smart Tap — requires Google approval, collector configuration and a supported terminal.
- [ ] Advanced uploaded Wallet briefs: multi-class synchronization, dynamic graphics and native/offline NFC — blocked by valid Wallet credentials, approved collector/terminal setup and native-platform delivery; unsupported protocol/biometric claims were not implemented.
- [x] Replace outdated source with complete `maximilienbrussels/developer-helper-hub` main snapshot: 1,221 files and 102 rehomed asset pointers.
- [x] Compare every eligible imported file against the new snapshot: zero source-content mismatches after documented path adaptations; desktop/phone languages and five new routes checked; 102 tests passed.
- [x] Download and inspect authorized repository source.
- [x] Import application source and original local media, preserving project-managed files.
- [x] Verify desktop/phone first screen, menus, scrolling, and Academy navigation; build succeeds and 46 tests pass.
- [x] Record four pre-existing source test failures (three supplemental-language readiness checks and one pickup-date parser check); preserve exact source behavior as requested.
- [x] Reconnect live Neon database — app credential check and schema discovery succeeded using My Neon.
- [ ] Reconnect accounts, payments, email, and remote storage — blocked by unavailable source-service connections; existing custom account system preserved.- [x] Old-site audit: imported hand-drawn seasonal camp, birthday, rental-key, donation and animal illustrations (white backgrounds removed), 12 photos and 5 network logos; placed on camps, birthday, rental, support and about pages. Official old farm map was already in use.
- [x] Fase 0: all 80 old-site pages re-crawled; all 21 documents (2025 reports, NL/EN animal sheets, map) confirmed already self-hosted.
- [x] Fase 1: seasonal homepage section (auto season, old drawings, NL/FR/EN); 5 season tests pass.
- [x] Fase 3 step: birthday booking shows the guest entrance for the chosen date; 4 tests pass. Old rental/birthday deposit + cancellation rules confirmed already present.
- [x] Fase 2 step: NL/FR/EN audio guide (ElevenLabs, 30 pre-recorded clips) with play button on every animal in the farm map; 3 tests pass, playback verified.
- [ ] Confirm holiday-camp hours (9–16, childcare 8–17:30) — not found on old site, needs owner confirmation.
- [ ] Fases 2-6 of the approved plan (audio guide, rental quote calculator, numbered sponsorship certificate, events/education) — not started this turn.
- [ ] Verify paid checkout for monthly donations and printed invitations end-to-end — needs live payment test.

- [ ] Verify all animal images, QR/passport pages, invitation downloads and Wallet error handling in the running app; repair confirmed issues and add regression tests. Actual Vercel deployment remains unverified.
- [ ] Diagnose the reported Add to Google Wallet failure using the uploaded screenshot and live provider signals; fix recoverable issues and verify issuance when the existing account session permits it.

## Next (old-site improvements)
- [x] Printable educational fact sheet per animal (A4, print/PDF, QR to passport)
- [x] Visitor guide: route planning links, farm code, visit checklist
- [x] Live sponsorship ribbon / certificate preview (shared certificate wording with PDF)
- [x] Rental studio: per-space gallery, half/full-day prices and quote request already present (checked)
- [ ] Preview check: /qr/3 shows 'Dier niet gevonden' and a sign-in library start-up error in this sandbox preview — animal list came back empty; needs recheck after preview restart, likely sandbox database access
- [ ] Google Wallet live: blocked on fresh service-account key + Developer role in Wallet Console
