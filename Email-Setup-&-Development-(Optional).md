Set up your local environment, secrets, and subdomains.


## Local Email Setup

For local email testing, we recommend using Mailtrap's free sandbox service.

### Setting Up Mailtrap

1. Create a free account at https://mailtrap.io/register/signup
2. Select "Email Testing / Sandbox" during onboarding
3. Navigate to the "Sandbox" page in the left menu
4. Copy the SMTP credentials and add them to your `.env` file:

```
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=your_username
SMTP_PASS=your_password
```

All emails sent from your local environment will be captured in the sandbox, regardless of recipient address.

### Using Custom Email Functions

Always use the custom `sendEmail` function from `./src/utilities/email/sendEmail.ts` when sending emails. This function automatically adds our default `replyTo` address, which is essential for email receiving functionality.
