# Contributing to Cognia

## Local development

1. Fork the repository and clone your fork. Create a branch from `master`.
2. Install Node.js 24 LTS and npm. Run `npm ci` from the repository root.
3. Copy [`.env.example`](.env.example) to `.env.local` using `cp .env.example .env.local` on macOS or Linux, or `Copy-Item .env.example .env.local` on PowerShell.
4. Configure a development Supabase project with Cognia’s tables, relationships, and access policies. Use [the schema reference](supabase/SCHEMA.md) and [table export](supabase/schema.sql) to inspect the expected structure. For a fresh project, use the SQL as a reference. Create `profiles` before dependent tables and `game_sessions` before `session_results`. Define the relationship table with a single composite primary key on `(patient_id, caregiver_id)`. The export omits RLS policies. Use synthetic data for development.
5. Fill in the Supabase URL and anon key. Add Groq for AI generation and Whisper transcription, Deepgram for streamed voice output, Google client ID for Google sign-in, and SMTP settings for email verification or password reset as needed.
6. Run `npm run dev:next` and open [localhost:3000](http://localhost:3000). To attempt a schema sync before starting the dev server, use `npm run dev`.

## Sync the Supabase schema

With the development project URL and `SUPABASE_SERVICE_ROLE_KEY` set in your local environment, run:

```bash
npm run db:sync
```

The script reads the project’s REST OpenAPI schema and regenerates `src/types/database.types.ts`, `supabase/schema.sql`, and `supabase/SCHEMA.md` when it detects a change. It pulls schema metadata from Supabase and only writes local files. Inspect the output and diffs before committing schema changes. Keep the service-role key in `.env.local` and out of commits.

## Pull requests

1. Search [existing issues](https://github.com/nathanlobo/cognia/issues) before opening a bug report or feature request. For larger changes, describe the problem and proposed scope in an issue first.
2. Keep the PR focused. Update relevant docs and the environment template if your change affects setup or configuration.
3. Run the checks below and manually exercise the relevant patient or caregiver flow with synthetic data.

   ```bash
   npm run lint
   npm run build
   ```

4. Push your branch to your fork and open a PR against `nathanlobo/cognia:master`. Explain what changed, link related issues, and include your validation results. For UI changes, include accessible screenshots or recordings with synthetic data.
