# Reusable Playwright setup for WordPress plugins

Use this guide to add browser tests to WordPress plugin. Run the commands from that plugin's root directory unless a step says otherwise.

## 1. Prerequisites

- Node.js 20 or newer
- A running WordPress site with the plugin installed and activated
- The site's home URL, for example `http://localhost/my-wordpress/`
- A local WordPress administrator test account for tests that visit `wp-admin`

Do not run login tests against a production site. The sample credentials below are only defaults for a disposable local test site; use a dedicated local test account.

## 2. Create the test package

From the plugin root:

```sh
mkdir -p playwright-tests
cd playwright-tests
npm init -y
npm install --save-dev @playwright/test
```

Replace the generated `package.json` with this minimal manifest. Keep the dependency version that `npm install` selected if it differs:

```json
{
  "name": "playwright-tests",
  "private": true,
  "scripts": {
    "test": "playwright test"
  },
  "devDependencies": {
    "@playwright/test": "^1.66.1"
  }
}
```

Commit `package-lock.json` with `package.json`. On a fresh checkout, install the locked dependencies with:

```sh
npm ci
```

## 3. Install the browser

Install Chromium once for the current machine:

```sh
npx playwright install chromium
```

On Linux CI machines that also need system libraries, use:

```sh
npx playwright install --with-deps chromium
```

## 4. Add `playwright.config.js`

Create `playwright-tests/playwright.config.js`:

```js
const { defineConfig, devices } = require("@playwright/test");

const baseURL = new URL(
  process.env.WP_BASE_URL || "http://localhost/my-wordpress/"
);

if (!baseURL.pathname.endsWith("/")) {
  baseURL.pathname += "/";
}

module.exports = defineConfig({
  retries: process.env.CI ? 1 : 0,
  reporter: "list",

  use: {
    baseURL: baseURL.toString(),
    trace: "retain-on-failure",
    screenshot: "only-on-failure",
    video: "off",
  },

  projects: [
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"] },
    },
  ],
});
```

Change the fallback URL to the local WordPress home URL. Or set `WP_BASE_URL` when running tests. The trailing slash is normalized so relative URLs such as `./wp-login.php` stay inside a WordPress subdirectory.

This starts with Chromium to keep local setup fast and avoid installing unused browsers. Add Firefox or WebKit projects only when cross-browser coverage is needed.

## 5. Add a homepage smoke test

Create `playwright-tests/wordpress-basic.spec.js`:

```js
const { test, expect } = require("@playwright/test");

test("WordPress homepage loads correctly", async ({ page }) => {
  await page.goto("./");
  await expect(page).toHaveTitle(/Your Site Name/i);
});
```

Replace `Your Site Name` with a stable part of the site's title. For plugin-specific public pages, navigate to the page and assert a meaningful heading, link, or feature instead of relying on a theme-specific CSS class.

## 6. Add an administrator login test

Create `playwright-tests/wordpress-login.spec.js`:

```js
const { test, expect } = require("@playwright/test");

const adminUser = process.env.WP_ADMIN_USER || "admin";
const adminPassword = process.env.WP_ADMIN_PASSWORD || "admin";

test.use({ trace: "off", screenshot: "off" });

test("WordPress admin login works", async ({ page }) => {
  await page.goto("./wp-login.php");
  await page.locator("#user_login").fill(adminUser);
  await page.locator("#user_pass").fill(adminPassword);
  await page.locator("#wp-submit").click();

  await expect(page).toHaveURL(/\/wp-admin(?:\/|$)/);
  await expect(page.locator("#wpadminbar")).toBeVisible();
});
```

The defaults `admin` / `admin` work only if that account exists on the local WordPress site. Override them for another local test account; the test intentionally fails if login does not succeed.

Set variables in the shell before running tests; no `.env` file or dotenv dependency is needed.

Linux/macOS:

```sh
export WP_BASE_URL="http://localhost/my-wordpress/"
export WP_ADMIN_USER="admin"
export WP_ADMIN_PASSWORD="admin"
npm test
```

PowerShell:

```powershell
$env:WP_BASE_URL = "http://localhost/my-wordpress/"
$env:WP_ADMIN_USER = "admin"
$env:WP_ADMIN_PASSWORD = "admin"
npm test
```

Use a dedicated local test account and never commit real passwords or use these sample credentials on a public site.

## 7. Test a plugin admin page

Create `playwright-tests/plugin-admin.spec.js` and replace the example page slug and heading with the values registered by the plugin. WordPress admin menu pages commonly use a URL like `wp-admin/admin.php?page=your-plugin-slug`.

```js
const { test, expect } = require("@playwright/test");

const adminUser = process.env.WP_ADMIN_USER || "admin";
const adminPassword = process.env.WP_ADMIN_PASSWORD || "admin";

test.use({ trace: "off", screenshot: "off" });

test("plugin admin page loads for an administrator", async ({ page }) => {
  await page.goto("./wp-login.php");
  await page.locator("#user_login").fill(adminUser);
  await page.locator("#user_pass").fill(adminPassword);
  await page.locator("#wp-submit").click();

  await expect(page).toHaveURL(/\/wp-admin(?:\/|$)/);

  await page.goto("./wp-admin/admin.php?page=your-plugin-slug");
  await expect(
    page.getByRole("heading", { name: "Your Plugin Settings" })
  ).toBeVisible();
});
```

For each plugin feature, add focused checks for the expected controls and behavior on that page. Prefer accessible locators such as `getByRole` and `getByLabel`.

## 8. Ignore generated files

Create `playwright-tests/.gitignore`:

```gitignore
node_modules/
playwright-report/
test-results/
```

## 9. Run the tests

From `playwright-tests/`:

```sh
npm test
```

Useful commands while developing:

```sh
npx playwright test --list
npx playwright test --headed
npx playwright test --ui
```

Traces and screenshots are saved on failures to help diagnose tests. Video recording is off by default; temporarily set `video: "retain-on-failure"` in the config when investigating a visual or timing issue. The login specs disable traces and screenshots so credentials are not recorded.
