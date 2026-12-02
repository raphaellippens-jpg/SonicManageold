# SonicManage — website-only package

Upload the contents of this ZIP directly to the root of the `SonicManage` GitHub repository.

## Configure
1. Open `config.js`.
2. Replace `SUPABASE_URL` with the Project URL from `StudySonicInf`.
3. Replace `SUPABASE_ANON_KEY` with the publishable key (or legacy anon key).
4. Publish using GitHub Pages.
5. Sign in with your administrator email and password.

## Features
- Administrator sign-in and server-side role check
- Account listing and search
- Create accounts through `create-user`
- Deactivate/reactivate accounts
- Change device limits and per-account version ceilings
- List/revoke registered devices
- Reset user passwords through `manage-user`
- Change global Plus version
- Permanently delete user accounts

## Backend dependencies
Database RPCs: `is_studysonic_admin`, `admin_list_users`, `manage_user_access`, `admin_delete_user`, `admin_list_devices`, `admin_revoke_device`, `set_global_version`.
Edge Functions: `create-user`, `manage-user`.

This ZIP contains frontend files only. It contains no SQL, Edge Function source, service-role key or backend setup files. Never put a service-role key in browser code. Test with non-production accounts before relying on it.

The account login identifier is an email address. The create-user function expects `username` and `email`; this UI uses the login email as the username.
