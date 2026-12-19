# Tecnova Chat

Responsive Persian RTL customer-support chat built with Supabase Auth, Postgres and Realtime.

## Deploy
1. Open https://github.com/mehranqaemi9713-web/Tecnova_chat/settings/pages
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow in `.github/workflows/pages.yml` will publish the site after the next push or manual workflow run.

Expected site URL: https://mehranqaemi9713-web.github.io/Tecnova_chat/

## Supabase
Project URL and the browser-safe publishable key are configured in `index.html`. No service-role or secret key is included in the frontend.

Database tables:
- `chat_conversations`
- `chat_messages`

Both tables have Row Level Security enabled. Customers can access only their own conversations; staff access is based on the existing `profiles.role` values (owner, manager, agent). Realtime is enabled for both chat tables.

## First use
- Existing staff sign in with their Supabase Auth account that has a matching row in `public.profiles`.
- Customers register using the sign-up form.
- If email confirmation is enabled in Supabase Auth, customers must confirm their email before signing in.

## Important
The first owner/staff account is not created by this frontend. Staff roles must be assigned securely by a project administrator in the database.
