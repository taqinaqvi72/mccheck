# McCheck
## Security settings (environment variables)

Set these on the host (e.g. Render) - never commit them:

- `SECRET_KEY`  - long random string (required in production)
- `DATABASE_URL` - Supabase Postgres connection string
- `PROXIES` - one proxy per line: `host:port:user:password[:scheme]`
- `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `OTP_NOTIFY_EMAIL`
- `SESSION_COOKIE_SECURE=0` - only for local http development
- `SEED_DEFAULT_USERS=1` - only for local development (creates demo accounts)
