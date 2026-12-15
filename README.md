# Road to Zero

Public ledger for one person's student loans. People can record a gift, a favor, or general support toward the balance. The outstanding balance changes only when a verified snapshot is saved.

The repository is `student-boned`. The product name is Road to Zero.

## Run it

Node.js 22.12 or newer is required. Next.js 16 and ESLint 10 do not run on older 22.x releases.

```bash
npm install
npm run dev
```

Open http://localhost:3000. In local development the borrower access code is `road-to-zero` unless `BORROWER_ACCESS_CODE` is set. Contributors do not sign in.

Without Supabase environment variables, the ledger is stored in `.data/store.json`. That file is for local development. Set the Supabase variables below before deploying.

```bash
npm test
npm run lint
npm run build
npm run test:e2e
```

End-to-end tests need a production build first. They start the app on port 3100.

## Architecture

- `src/domain` holds money, progress, and the contribution lifecycle. Amounts are integer cents.
- `src/application` is the service layer. React components and route handlers do not decide financial transitions.
- `src/data` is the repository boundary. The file store and the Supabase store implement the same interface.
- `src/integrations/loans` is the loan-data provider boundary: manual entry, a mock, and a Spinwheel scaffold.
- `src/integrations/payments` is a separate payment boundary. Collecting money, submitting a servicer payment, confirmation, and reconciliation are different events.

A recorded contribution does not reduce the public balance. Marking it received means the borrower attests the funds arrived. It is not a servicer posting.

## Providers

`LOAN_PROVIDER` is `manual` by default. Manual entry is the working path. `mock` simulates interest, payments, and failures for development. `spinwheel` stays disabled until `SPINWHEEL_ENABLED=true` and an API key are set.

The Spinwheel client only calls operations checked against the public docs:

- `GET /v1/users` for a student-loan profile
- documented use-of-funds and payment request shapes, which are not sent

Balance units, the student-loan refresh body, payoff amount fields, and webhook signatures were not verified, so those calls throw instead of guessing. The app does not store servicer logins or account numbers, and it does not scrape Aidvantage.

`PAYMENT_PROVIDER` defaults to `disabled`. Card checkout is not turned on. The payment specification stopped at the sentence about a future Stripe processor, so there is no live Stripe integration. `mock` exercises the event sequence in tests.

## Supabase

Apply `supabase/migrations/20261213000000_init.sql`. Set:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

The service role key stays on the server. For Supabase Auth, set `AUTH_MODE=supabase` and sign in with the borrower email and password. The first successful sign-in links that user to the single borrower row.

On HTTPS, the access-code cookie is marked secure when `x-forwarded-proto` is `https`. Set `NEXT_PUBLIC_APP_URL` so QR codes use the public origin.
# student-groans
