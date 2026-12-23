# Shared patterns: review and plan

Status: **plan only** (review 2026-12-23). Nothing built.

This plan checks Splitify against every `jp-*` shared pattern in `cursor-sites-shared`, using the specs in `ui/`, `installable-app/`, `account/`, `supabase/`, `jp-logo/` and `feedback/`. Splitify is the reference app for the working indicator.

**One finding comes first (item 1). It is not a shared pattern, but it blocks feedback reports.** `admin.html` has no sign-in, and the Edge Function's admin actions have no check. Anyone can call `deleteBillById` with a bill's id and delete the bill, its items, its claims and its image, and every shared link (`bill.html?billId=…`) carries that id. `setActiveBillModel` is open too, and `listBills` lists every bill to anyone.

Remember the asset cache-bust when building: any change to `assets/**` or the local asset tags needs a new `SPLITIFY_ASSET_V` and every `?v=` updated in the same commit (`CLAUDE.md`). Claim behaviour must stay in step with theConfessional; nothing here changes it.

## Where the app stands

| Pattern | State | Notes |
|---|---|---|
| Brief message | Done | Synced; used on the bill page and in the share dialog |
| Confirm dialog | **Missing** | Not synced; one `confirm()` in `admin.js:228` (delete bill) |
| Working indicator | Done | Reference app |
| Contextual help | Different pattern, **by design** | Splitify's **?** opens a "How it works" dialog. `CONTEXTUAL_HELP.md` lists it as a different help UI. No change proposed |
| Installable app | **Partly** | `site.webmanifest` and the icon tags are on `index.html` only; no service worker; icons are in `assets/images/`, with no `icon.svg` and no maskable icon (item 4) |
| User account | Not used | Guests claim by name. See item 1 for the admin page |
| Shared Supabase | Mostly | `CLAUDE.md` is right. `supabase/.temp/` is committed (item 6) |
| JP logo | **Missing** | No footer on any page (item 5) |
| Feedback reports | **Missing** | Blocked by item 1: the server can't tell who may report |

## Decisions for you

1. **How should the admin sign in?** Either of these works:
   - (a) an **Admin Mode** secret, as ierne-snooker and CrossGuns have. A PIN or password is checked by the Edge Function against a secret such as `SPLITIFY_ADMIN_SECRET`, which returns a signed token kept in `sessionStorage`. This is small, and right for one admin.
   - (b) a **Connect-style account** (`jp-user-account`), which is more work and only worth it if more people need their own sign-in.

   The proposal is (a).
2. **Should the bill list stay public?** With (a), `listBills` can be admin-only. The bill page only needs `getBillById` and the claim actions, which stay open to anyone with the link.
3. **Installable:** should Splitify be a full Edison-style installable app with a service worker? The spec requires `sw.js`; a network-first worker works alongside the `?v=` cache-bust. And which pages belong to it? The proposal is `index.html` and `bill.html`, not `admin.html`.
4. **JP logo:** where should the credit go, with no footer? For example, a small "Created by" line at the bottom of the uploader (`index.html`) and of the bill summary.
5. **Feedback reports:** add them once item 1 is in? They would be for the admin only.

## Plan

### 1. Protect the admin actions (medium, do first)

With decision 1(a):

- **Server, `splitify-api/index.ts`:** add `adminLogin` (checks the secret, returns an HMAC token with an expiry, as ierne-snooker's `adminLogin` does). Make `deleteBillById` and `setActiveBillModel` require that token, and `listBills` too if decision 2 is yes. Set the secret with `supabase secrets set SPLITIFY_ADMIN_SECRET=… --project-ref yzyipxvlsoxfphwobfkb`, then deploy.
- **Client, `admin.js`:** an unlock dialog before the list (copy the shape of ierne-snooker's `admin-mode.js`, retargeted). Keep the token in `sessionStorage`; send it with the admin calls; on a 401 or 403, lock again.
- Document the change in `CLAUDE.md` (Architecture → API).
- This is not the Connect pattern. Keep it separate, as `USER_ACCOUNT.md` ("Not this pattern: Admin Mode") says.

### 2. Confirm dialog (small)

1. Add `Splitify` to `$confirmTargets` in `cursor-sites-shared/scripts/sync-ui.ps1`, run it and commit in `cursor-sites-shared`.
2. Add `@import url('confirm-dialog.css?v=…');` at the top of `style.css` with the other imports, and the script tag on `admin.html`.
3. Replace `admin.js:228` with `await ConfirmDialog.show({ title: 'Delete this bill?', message: 'Its line items, claims and the stored image go too. This cannot be undone.', confirmLabel: 'Delete', danger: true })`.
4. Theme `.confirm-dialog` in Splitify's colours, and bump the asset version.

### 3. Feedback reports (large, after item 1, only if decision 5 is yes)

Follow the `jp-feedback-report` skill, with Alex as the reference:

- the table `splitify.feedback_reports` and bucket `splitify-feedback`, from the template, applied the `jp-shared-supabase` way
- `feedback.ts` in `splitify-api`, with `mayReport()` meaning a valid admin token
- the synced client files (add Splitify to `$feedbackTargets`)
- `assets/js/config/feedback-config.js`, with `canReport()` true while unlocked and a `cachePrefix` that matches item 4's cache name
- a Reports page or dialog reachable from `admin.html`
- a **Feedback reports** section in `CLAUDE.md`, and `.feedback/` in `.gitignore`

Bump the asset version.

### 4. Installable app (medium, as decided in 3)

Follow `INSTALLABLE_APP.md`:

- **Icons:** `assets/icons/icon.svg` (full-bleed in `#f5f0e8`, with the Splitify mark centred and padded), plus `icon-192.png` and `icon-512.png` exported from it.
- **Manifest:** a root `manifest.json` replacing `site.webmanifest`, with `start_url` set to `./index.html`, `scope` `./`, the same colours, 192 `any` and 512 `any maskable`.
- **Service worker:** a root `sw.js`, network-first for same-origin GETs, shell `splitify-shell-v1`. Its shell list must use the same `?v=` URLs as the pages, so include it in the asset-version bump routine in `CLAUDE.md`.
- **Pages:** the head tags on every page chosen in decision 3, and registration from a script on those pages (not on `file:`).

### 5. JP logo (small, after decision 4)

1. Add `Splitify` to `$jpLogoTargets` in `sync-ui.ps1` and run it.
2. Add `@import url('jp-logo.css?v=…');` at the top of `style.css`, and load `assets/js/components/jp-logo.js` on those pages.
3. Add `Created by <button type="button" class="jp-logo jp-logo--dark" …>` where decision 4 says. The pages are light, so use `jp-logo--dark` or set `--jp-logo-color`.
4. Bump the asset version, and add the files to `sw.js` if item 4 is built.

### 6. Temp files (small)

`supabase/.temp/` is committed (9 files). Add it to `.gitignore` and run `git rm -r --cached supabase/.temp`.

### 7. Housekeeping (small)

`git status` shows `assets/js/utils/working-indicator.js` as modified. Only its line endings differ from the shared copy. Commit it with the next sync, or restore it.

## Order

Item 1, then 2. Then decide 3 to 5.

## Test

- After item 1: calling `deleteBillById` without the token fails; `admin.html` asks to unlock first; a shared bill link still works for a guest.
- Delete a bill from admin: the shared confirm appears.
- After item 4: in Chrome DevTools → Application, the manifest has no errors and `sw.js` is activated; install it on Android.
