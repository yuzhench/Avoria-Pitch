# Avoria Full Pitch Revision Workspace

Independent, English-only collaboration board for revising the original full investor deck.
The public shell contains no plaintext deck content. The task plan and shared records are encrypted.

Production: https://yuzhench.github.io/Avoria-Pitch/

## Structure

- `dist/`: GitHub Pages assets and encrypted task plan.
- `backend/worker.mjs`: password-authenticated shared progress, activity, links and file service.
- `team-data` branch: encrypted shared records and attachments.
- `guide.html`: usage guide and live service readiness check.

The private task source stays outside this repository at `../.private/avoria-tasks.json`.
Build with `node scripts/build.mjs`, providing the password on stdin, never in an argument or committed file.
Run `npm test` to check encryption interoperability and collaboration behavior.

Uploads are limited to 10 MiB per file by this application. Larger files should use shared HTTPS links.
Names are self-reported; the shared password is not individual identity verification.
Task changes do not automatically modify the source presentation.
The original Demo Day site and data are separate.
