# Known Limitations — DBL Flow (`v0.2.0` Release Candidate)

1. **External Channels Untested Against Live Providers in CI**: Telegram Bot API and Meta WhatsApp Cloud API tests use local HTTP mock servers in CI. Live verification requires merchant/test credentials and phone numbers (`verify-telegram-live.mjs`, `verify-whatsapp-live.mjs` both exit `2` `BLOCKED` by default).
2. **Real AI API Live Calls Untested in CI**: Gemini & OpenAI integration relies on unit/integration HTTP mocks unless `GEMINI_API_KEY` / `OPENAI_API_KEY` are supplied.
3. **Yemen (`+967`) Operational & Payment Unknowns**: Meta Business Verification turnaround using Yemeni commercial documents, international card availability for Meta/Google/OpenAI USD billing, and Business App Coexistence `+967` approval are `UNVERIFIED`.
4. **Point-in-Time WAL Archiving Not Included**: `backup.sh` performs logical binary `pg_dump -Fc` snapshots; continuous PostgreSQL WAL archiving is deferred post-v1.0.0 (`Target RPO` = cron interval).
5. **Offsite Backup Transport Not Built-In**: Requires host-level `rclone`/`rsync` configuration and an independent offsite restore test per deployment.
6. **Estimated Server Resource Sizing**: `2 GB` starter and `4 GB` recommended VPS profiles are derived from Compose container memory bounds (`512m` + `512m` + `192m`) rather than direct load tests on hard-capped 2 GB VMs.
7. **Google Fonts CDN Reference**: Frontend `index.html` loads `Inter` and `IBM Plex Sans Arabic` from `fonts.googleapis.com`, falling back cleanly to OS system fonts when offline or blocked.
8. **Commercial Software License Pending**: Product EULA/DPA and commercial pricing await formal Founder/legal adoption before `v1.0.0`.
