# Equivoa account email setup

The account page uses Supabase Auth for passwordless sign-in. Supabase sends the one-time link through its configured SMTP provider; Brevo can provide that SMTP delivery. The browser never receives a Brevo SMTP or API key.

## 1. Configure Supabase Auth

In the Supabase project used by `equivoa-config.js`:

1. In **Authentication → Providers → Email**, enable email sign-in and email confirmations if you want new users to verify their address before a session is created.
2. In **Authentication → URL Configuration**, set the Site URL to `https://equivoa.co.uk`.
3. Add these Redirect URLs:
   - `https://equivoa.co.uk/account`
   - `https://equivoa.co.uk/account.html`
   - Add the matching `www` URLs only if the site serves both hostnames.
4. The account page passes its current path as the magic-link redirect. Keep that route on the allow list.

## 2. Configure Brevo SMTP in Supabase

In Brevo, authenticate the sending domain and create an SMTP key. In Supabase, open **Project Settings → Authentication → SMTP Settings** (the exact menu label can vary) and enable custom SMTP with:

- Host: `smtp-relay.brevo.com`
- Port: `587` (STARTTLS)
- Username: the SMTP login shown in Brevo
- Password: the Brevo SMTP key
- Sender email: an address on the authenticated domain
- Sender name: `Equivoa`

Use an SMTP key here, not the Brevo API key. Keep it in Supabase's settings; never put it in `equivoa-config.js`, a page, or GitHub. Verify the sender/domain in Brevo before testing delivery. Check Supabase Auth email rate limits and Brevo sending limits for the account tier.

## 3. Check the email template

In Supabase **Authentication → Email Templates**, make sure the magic-link template includes the Supabase confirmation URL (commonly `{{ .ConfirmationURL }}`) as the link target. Send a test to an address you control, request a link from `https://equivoa.co.uk/account`, and confirm it returns to the account page signed in.

## 4. Keep account email separate from marketing

A successful account sign-in uses Supabase Auth. It does not automatically add the person to a Brevo marketing list. Only connect account sign-ups to a marketing list after adding a clear, optional consent checkbox and recording that consent. Waitlist collection and marketing enrollment are separate flows; this change does not configure or add either integration.

## 5. Public site configuration

`equivoa-config.js` contains the Supabase project URL and publishable/anon key used by the browser. These are designed to be public; protect user data with Supabase Row Level Security. Never place a Supabase service-role key or a Brevo SMTP/API key in this file.
