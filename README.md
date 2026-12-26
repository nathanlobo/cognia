# Cognia

**[Live Hosted Demo](https://cogniax.vercel.app)** · [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Cognia is an open-source web app for guided seated movement and personalized memory exercises. It gives people living with mild cognitive impairment (MCI) or dementia a predictable daily routine and gives caregivers tools to review participation and progress.

## How it works

- **On-device pose tracking.** MediaPipe Pose uses WebAssembly to track 33 body landmarks in the browser. All camera-frame processing stays on the device. The app sends zero camera frames or video to the server and stores session results such as accuracy and reaction times.
- **A deterministic six-step session.** The patient goes through greeting and orientation, a mood check-in, paced breathing, dual-task exergaming, an everyday-task check, and feedback. A fixed sequence and short instructions make the flow easier to follow.
- **Personalized level generation.** Inspired by Tom Kitwood’s Personhood framework, Cognia uses caregiver-provided preferences and familiar experiences to ground recall prompts. The Groq generator targets seven rounds, varies its seed and difficulty, and supplies recent questions to reduce repetition. The client requests fresh rounds without caching. A built-in round set covers provider failures.
- **Voice with fallbacks.** Browser Web Speech handles recognition when available. Groq Whisper can transcribe microphone audio sent through the server fallback. Deepgram supplies streamed speech output, with browser speech synthesis as a fallback. On-screen controls also support completing sessions without voice input.
- **Caregiver data and reports.** Supabase stores profiles, caregiver–patient relationships, and session history. Multi-tenant isolation depends on Supabase Row Level Security (RLS) policies for each deployment. The checked-in schema is a table export, so configure and verify policies for your authentication model before using real patient data. The dashboard generates downloadable caregiver reports with jsPDF from session data.

## Run locally

Install [Node.js](https://nodejs.org/) 24 LTS and npm, then run:

```bash
git clone https://github.com/nathanlobo/cognia.git
cd cognia
npm ci
cp .env.example .env.local
```

On PowerShell, use `Copy-Item .env.example .env.local`. Set the Supabase URL and public anon key for a development project with Cognia’s tables and access policies. Review [the environment template](.env.example) for optional voice, AI, and sign-in services.

```bash
npm run dev:next
```

Open [localhost:3000](http://localhost:3000). See the [contributing guide](CONTRIBUTING.md) for database setup, schema sync, and validation.

## Application routes

| Route | Purpose |
| --- | --- |
| `/` | Public landing page |
| `/app`, `/app/login` | Sign-in and role selection |
| `/app/reset-password`, `/auth/callback` | Password reset and Google sign-in completion |
| `/app/caregiver`, `/app/caregiver/profile` | Caregiver dashboard, reports, and account settings |
| `/app/patient`, `/app/patient/session` | Patient home and guided daily session |
| `/app/patient/{activities,checkin,memories,profile,routine}` | Patient activities, check-ins, memories, profile, and routine |
| `/app/invite/[code]` | Patient onboarding via caregiver invite |
| `/privacy`, `/terms` | Privacy policy and terms |

Older links for `/login`, `/caregiver`, `/patient`, and `/invite/[code]` still resolve. The [API routes](app/api) cover authentication, invites, patient creation, prompt and insight generation, and speech.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to set up a development environment and submit a pull request. Report bugs or propose improvements through the [issue chooser](https://github.com/nathanlobo/cognia/issues/new/choose).

## License

Cognia is available under the [MIT License](LICENSE). Copyright © 2026 [Nathan Lobo](https://github.com/nathanlobo), [Joshua Fernandes](https://github.com/JoshuaFernandes-code), and [Chinmayee Kelkar](https://github.com/Cyee22).
