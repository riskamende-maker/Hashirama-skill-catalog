# Web App Launch Checklist

- [ ] Roles and ownership rules enforced server-side/database-side
- [ ] Auth redirects, session expiry, and password recovery tested
- [ ] Private files require authorization and use fresh signed URLs
- [ ] Duplicate submit and retry paths are idempotent where money/quota/inventory changes
- [ ] Migrations tested on staging; backup and rollback named
- [ ] Environment variables and secrets verified without printing values
- [ ] Mobile layout, accessibility basics, and error states checked
- [ ] Live page, API, auth, storage, and version label verified after deploy
- [ ] Costs and idle billing explained to the user
