# Ideon

This fork contains a team project built for Hackatudo 2026 with help from
Lovable. Teachers turn text or PDFs into quizzes, review AI-generated questions
and publish activities. Students get feedback and earn XP.

## Web app

The main app uses React, TypeScript, TanStack Start and Vite. Supabase handles
authentication and PostgreSQL storage. Gemini generates questions.

Use Bun and Node.js 22.12+ from the repository root.

```sh
bun install --frozen-lockfile
bun test
bun run typecheck
```

To run the app, copy [.env.example](.env.example) to `.env`. Use a Supabase
project with the team's base schema and enable local auth redirects. The
[Drizzle](drizzle/migrations/) and [Supabase](supabase/migrations/) migrations
are incremental and require that schema.

Set the same Supabase URL and publishable key for the server and the matching
`VITE_` variables. Keep `GEMINI_API_KEY` server-side and `.env` private.
Only question generation requires Gemini.

```sh
bun run dev
```

## Standalone Python MVP

Emanuel Vitor contributed the [Flask MVP][mvp], including question validation
and tests for permissions and XP. It runs independently with SQLite.
Use Python 3.11+ in a virtual environment from the repository root.

```sh
python -m pip install -r requirements.txt
python -m unittest discover -s tests
python -m flask --app app init-db
python -m flask --app app run
```

The sample questions work offline. Generating new ones in Flask requires
`OPENAI_API_KEY`.

[Project review](AUDITORIA_MVP.md) · [Material deletion](EXCLUSAO_MATERIAIS.md)

[mvp]: https://github.com/evfernandes-dev/IDEON/commit/f427b69d1c1ef151e5203017b92b8ba7915b274f
