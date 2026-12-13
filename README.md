# Rather Effective Intelligence

An AI-assisted conversational workspace built with Next.js. The application combines a chat-first interface, authenticated sessions, saved conversations, shareable chat views, and a set of interactive assistant experiences.

> **Status:** This repository is an evolving application. Configure the required providers and infrastructure before deploying a production instance.

## Application capabilities

- Streaming conversational interface powered by the Vercel AI SDK.
- Authentication flows for sign-in and account creation.
- Conversation navigation, history, and shareable chat pages.
- Rich message rendering, including Markdown and code blocks.
- Theme support and responsive chat layouts.
- Interactive assistant components for supported data-oriented prompts.
- Optional analytics instrumentation through Segment.
- Database and key-value integrations represented in the application dependencies.

Availability of individual integrations depends on the configured environment and provider credentials.

## Technology

- **Framework:** Next.js App Router and React
- **Language:** TypeScript
- **AI:** Vercel AI SDK and OpenAI integration
- **UI:** Tailwind CSS, Radix UI and reusable component primitives
- **Authentication:** Auth.js / NextAuth configuration
- **Data infrastructure:** PostgreSQL and Vercel KV-compatible integrations
- **Analytics:** Segment and Vercel Analytics

## Getting started

### Requirements

- Node.js version supported by the installed Next.js release
- pnpm (the repository declares pnpm as its package manager)
- Credentials for the providers and infrastructure enabled in your environment

### Install

```bash
pnpm install
```

Create a local `.env.local` file using the variable names documented in `example-env-vars`. Never commit real credentials.

### Run the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

### Seed data

If your local setup requires the included seed workflow:

```bash
pnpm seed
```

Review `scripts/seed.mjs` and confirm the target database before running it.

## Quality checks

```bash
pnpm type-check
pnpm format:check
pnpm build
```

Run linting with the command supported by the installed Next.js and ESLint versions. Do not run database migrations against production as part of a local build.

## Environment and deployment notes

- Configure authentication secrets and callback URLs for each environment.
- Set AI provider keys on the server; never expose private keys through public environment variables.
- Configure database and KV credentials using the provider's current connection format.
- Configure Segment only when analytics collection is enabled and ensure the application’s privacy disclosures match actual behavior.
- Apply database migrations as a controlled deployment step with backups and rollback planning.
- Set `NEXT_PUBLIC_SITE_URL` to the canonical public origin for correct metadata and social previews.

## Security

- Keep `.env.local`, tokens, private keys, and database credentials out of version control.
- Validate and authorize all server actions and API requests.
- Apply rate limits to authentication and AI endpoints.
- Treat user prompts and model output as untrusted input.
- Review data retention, sharing, and analytics behavior before production release.

## Contributing

Use focused branches and pull requests. Preserve existing behavior, include tests for new logic, and document changes to environment variables, data models, and deployment requirements.

## License

See [LICENSE](./LICENSE) for the terms that apply to this repository.
