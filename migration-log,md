# Migration Log: Big Deborah's Bakery

## Project Overview
* **Project Name:** Big Deborah's Bakery WordPress Site
* **Source Environment:** LocalWP (Local Development)
* **Destination Environment:** Live Class Server (`http://btcsoftware.pro/mkuykendall/bigDeborahsBakery/`)
* **Core Components Migrated:**
  * Custom Child Theme (`bigDeborah` — parent: Twenty Twenty-Four)
  * Custom Core Plugin (`bigdeborah-core`)
  * Database, Media Uploads, and Custom Block Templates

---

## Step-by-Step Migration Log

| Step | Phase | Action / Task | Tool / Method Used | Status | Notes / Verification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pre-Migration | Verified local site functionality, custom fonts (`Gilda Display`, `Montserrat`), and custom templates (`menu_item`) | LocalWP | Complete | Tested all pages and custom post types locally |
| 2 | Export | Exported local WordPress database and packaged site files (`wp-content`, child theme, and plugin) | LocalWP / Updraft | Complete | Created full backup archive prior to transfer |
| 3 | Server Prep | Created target directory and database on live class server | FTP | Complete | Configured database user and permissions |
| 4 | Transfer | Uploaded theme (`bigDeborah`), plugin (`bigdeborah-core`), and site assets to live server | FTP / Migration Plugin | Complete | Confirmed directory structure in `wp-content/` |
| 5 | Database & URLs | Imported database and ran Search & Replace for local-to-live URLs | Better Search Replace | Complete | Updated URLs to `http://btcsoftware.pro/mkuykendall/bigDeborahsBakery/` |
| 6 | Configuration | Activated `bigDeborah` child theme and `bigdeborah-core` plugin; flushed permalinks | WordPress Admin (`Settings > Permalinks`) | Complete | Re-saved permalinks to ensure `menu_item` archives resolve |
| 7 | Post-Migration QA | Verified front-end styling, custom fonts, images, and navigation links on live URL | Browser DevTools / Live Site Check | Complete | Confirmed zero broken assets or console errors |

---

## Issues Encountered & Resolutions
* **Issue 1:** *Missing or broken pages and styling were present upon first attempt at migrating and restoring files*
  * **Resolution:** Earlier backup was restored and a new backup created to restore from.
* **Issue 2:** *Site returned 404 error upon second migration attempt*
  * **Resolution:** Error in the database table prefix was found - Updated to new prefix and error was fixed.
* **Issue 3:** *Changes in the child theme caused errors in the styling for the custom plugin*
  * **Resolution:** Plugin's style sheet was updated to override theme styling.
* **Issue 4:** *Incorrect link was present in a menu CTA button, an image still contained a localhost URL instead of the updated URL*
  * **Resolution:** URLs were manually fixed as they were not caught during the dry run.

---

## Launch Checklist

### As a Visitor (Functionality & UX)
- [x] **Every page, post, and custom item loads:** Verified standard pages, blog posts, `menu_item` archive, and single `menu_item` templates load without 404 errors.
- [x] **Images show; no links to `.local` or `localhost:10004`:** Checked Media Library assets and inspected page source/network tab to confirm zero outdated references remain.
- [x] **Menus, forms, and shortcodes work:** Tested header/footer navigation links, form submissions, and custom plugin shortcodes.
- [x] **The REST page from Week 7 loads:** Confirmed the Week 7 REST API page fetches and displays data properly on the live server.
- [x] **It works on a phone:** Tested layout, typography scaling, and navigation menus on mobile viewports.

### As an Attacker (Security & Hardening)
- [ ] **`https://` School provided servers do not run `https://`
- [x] **`WP_DEBUG` is `false`:** Confirmed `define( 'WP_DEBUG', false );` is set in `wp-config.php` so PHP notices/errors are hidden from visitors.
- [x] **File editing disabled; 2FA on:** Confirmed `define( 'DISALLOW_FILE_EDIT', true );` disables the Theme/Plugin File Editor in WP Admin and 2FA is active for login.
- [x] **No "admin" user; least-privilege roles:** Verified no account uses the username `admin` and all users have the minimum role required.
- [x] **A fresh backup exists off the server:** Confirmed a complete post-migration backup (database + files) is saved safely off the live server.

### Real-World HTTPS Launch Plan (Production Steps)
Because the class hosting environment runs over HTTP, HTTPS was skipped for this deployment. On a real production launch, I would implement HTTPS using the following steps:

1. **Provision an SSL/TLS Certificate:** Enable a free automated certificate via **Let's Encrypt** (through cPanel/AutoSSL or the hosting provider's SSL manager) or configure **Cloudflare** SSL/TLS for the domain.
2. **Update WordPress Site Addresses:** In WordPress Admin under **Settings > General** (or via `wp-config.php` / WP-CLI), change both **WordPress Address (URL)** and **Site Address (URL)** from `http://` to `https://`.
3. **Run Database Search & Replace for Mixed Content:** Use **Better Search Replace** to update any remaining hardcoded `http://` URLs for images, scripts, stylesheets, and internal links in the database to `https://`.
4. **Enforce HTTPS Redirects at the Server Level:** Add a 301 redirect rule in `.htaccess` so all incoming `http://` traffic automatically redirects to `https://`, and enable `FORCE_SSL_ADMIN` in `wp-config.php`.
5. **Verify Zero Mixed Content:** Inspect the live site in Chrome DevTools (**Security** and **Console** tabs) and run a crawl to confirm the padlock icon displays cleanly with zero insecure HTTP asset warnings.
