# RCX Warehouse Stock Control — GitHub Pages

## Publish for free
1. Sign in to GitHub and create a **new public repository** named `rcx-warehouse-stock-control`.
2. Upload `index.html` from this folder to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main**, folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site. GitHub will show the public website URL in Settings → Pages.

## Important setup
- The Supabase project and tables have already been created.
- This website uses the Supabase publishable key, which is designed for browser use. Never add a service-role or secret key.
- Public sign-up is intentionally not provided. The administrator must invite staff through Supabase Authentication.
- The first account created for `kaylashneeg@gmail.com` is assigned the admin role by the database trigger.
- Other invited accounts receive the staff role.
- Staff should be invited from Supabase Dashboard → Authentication → Users → Add user / Invite user.
- The invitee sets their own password through Supabase's secure invite flow.

## Supabase project
Dashboard: https://supabase.com/dashboard/project/dizfdiovqkrjwhefwnlu

## Notes
- This is a first connected release. Test with a small number of products before using it for live warehouse transactions.
- Excel/CSV import updates product details but does not overwrite on-hand quantities.
- Realtime updates require a signed-in active user and an internet connection.
