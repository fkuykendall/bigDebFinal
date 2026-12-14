# bigDebFinal
# [Big Deborah's Bakery] WordPress Site — Custom Child Theme & Plugin

**Live Site:** `http://btcsoftware.pro/mkuykendall/bigDeborahsBakery/`  
**Repository Contents:** `/bigDeborah`, `/bigdeborah-core`, `migration-log.md`, `dry run.png`

## Overview
This repository contains the custom WordPress development work created for **Big Deborah's Bakery**. Built locally using LocalWP and migrated to the live class server, the project includes a custom child theme for styling/layout control and a custom plugin for core functionality.

## What I Built

### 1. Child Theme (`bigDeborah`)
* **Parent Theme:** [Twenty Twenty-Four]
* **Customizations:** 
  * Global Settings & Brand Palette (theme.json): Configured a custom bakery color palette (Celadon #AFD5AA, White Smoke #F0F2EF, Stone Brown #5C5346, Silver #A69F98, and Smoky Rose #8C6057), custom fluid typography scales, and custom spacing presets.
  * Bundled Local Typography (assets/fonts/): Self-hosted and registered Gilda Display (for display headings) and Montserrat (variable and static weights for body text) directly in theme.json so fonts load reliably without third-party requests.
  * Custom Templates & Parts (templates/, parts/): Created dedicated block templates for the bakery's menu items (single-menu_item.html and archive-menu_item.html), along with custom headers, footers, and layout templates (home.html, page-no-title.html, 404.html).
  * Block Patterns (patterns/): Built menu-item-full.php to display structured bakery menu item layouts consistently across the site.

### 2. Custom Plugin (`bigdeborah-core`)
* **Purpose:** Separates Big Deborah's Bakery's core business logic and menu data from the child theme so menu items, categories, and pricing details remain intact even if the theme is updated or switched.
* **Key Features:**
  * **Custom Post Type & Taxonomy:** Registered the `menu_item` custom post type (`slug: /menu`) and hierarchical `menu_category` taxonomy (`slug: /menu-category`) with Block Editor (`show_in_rest`) and archive support.
  * **Custom Post Meta:** Registered sanitized, REST-enabled custom fields on `menu_item` for `item_price`, `allergen_info`, `is_featured` (boolean), and `description`.
  * **Custom Shortcodes:** Built `[latest_bakery_items]` (with optional `count` and `category` filters) and `[bigdeborah_featured_menu]` to dynamically render featured menu cards on the front page.
  * **Content Filter & Block Pattern:** Added a `the_content` filter that appends a "See the menu" call-to-action banner to single blog posts, and registered the two-column `bigdeborah/visit-us` block pattern.
  * **Asset Management:** Enqueued the plugin's custom stylesheet (`css/core.css`) via `wp_enqueue_scripts` to style the featured menu grid, item lists, and post CTA banner.

## Installation Instructions

### Child Theme
1. Download or clone this repository.
2. Compress the `bigDeborah` directory into a `.zip` file (or upload the folder directly via SFTP to `/wp-content/themes/`).
3. Ensure the parent theme **Twenty-Twenty-Four** is installed in WordPress.
4. In the WordPress Admin dashboard, go to **Appearance › Themes**, locate **bigDeborah**, and click **Activate**.

### Custom Plugin
1. Compress the `bigdeborah-core` directory into a `.zip` file (or upload the folder directly via SFTP to `/wp-content/plugins/`).
2. In the WordPress Admin dashboard, go to **Plugins › Add New › Upload Plugin** (or locate it in your installed plugins list).
3. Click **Activate** next to **bigdeborah-core**.
4. *(Optional)* Go to **Settings › Permalinks** and click **Save Changes** to flush rewrite rules for custom post types.
