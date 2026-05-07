# 🚀 WordPress Migration using Search-Replace-DB / There may be inaccuracies

When migrating from **Site A** to **Site B**, this tool is essential because it handles "serialized data" that standard SQL exports might break.

## 1. Initial Setup
Before using the tool, ensure you have completed these steps on the new server (Site B):
*   **Transfer Files:** Upload all WordPress files via FTP/SFTP.
*   **Import Database:** Import your `.sql` file into a new database via phpMyAdmin.
*   **Configure wp-config:** Update `DB_NAME`, `DB_USER`, and `DB_PASSWORD` in your `wp-config.php` file to match the new server.

## 2. Install Search-Replace-DB from GitHub
1.  **Download:** Get the latest version from the [Official GitHub Repo](https://github.com/interconnectit/Search-Replace-DB).
2.  **Upload:** Upload the folder to your WordPress root directory (e.g., `/public_html/`).
3.  **Rename for Security:** Rename the folder to something unique and secret, like `/db-repair-777/`.

## 3. Execution via Browser
Navigate to: `http://your-new-site.com`

### Step-by-Step Instructions:
*   **Search for:** Enter the old URL (e.g., `http://site-a.com`).
*   **Replace with:** Enter the new URL (e.g., `https://site-b.com`).
*   **Database Details:** These are usually auto-filled from your `wp-config.php`.
*   **Dry Run:** Click this first to see a report of how many items will be changed.
*   **Live Run:** Click this to execute the actual changes.

## 4. Critical Cleanup
> **WARNING:** Leaving this tool on your server is a major security risk.
*   Once finished, click the **"delete me"** button in the script interface.
*   Verify via FTP that the folder has been completely removed.

## 5. Finalizing WordPress
1.  Log into your **WP Admin** on the new site.
2.  Go to **Settings > Permalinks**.
3.  Click **Save Changes** twice to refresh the `.htaccess` file.
