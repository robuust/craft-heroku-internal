# SMTP mailer

Set `MAILER_DSN` to an SMTP DSN for Mailpit, Mailtrap, or another SMTP service.
The module passes it to Craft's SMTP transport whenever it is set, in any
environment. It is required when Craft's environment is `dev`; otherwise, leaving
it unset preserves Craft's configured mailer.

For example, with Mailpit available at the hostname `mailpit`:

```dotenv
MAILER_DSN=smtp://mailpit:1025
```

## Migrating from MAILTRAP_DSN

`MAILTRAP_DSN` is the former name of this setting. When `MAILER_DSN` is not set,
the module still reads `MAILTRAP_DSN`, in every environment, so existing
configuration keeps working after an upgrade. `MAILER_DSN` wins when both are set.

Rename `MAILTRAP_DSN` to `MAILER_DSN` wherever the application configures it,
including local `.env` files, environment examples, Docker Compose configuration,
CI, and Heroku config vars. Keep the existing DSN value.
