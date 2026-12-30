# papermane-site
Creation of a static website for Paper Mane business

# Publish papermane.in on GitHub Pages

## 1. Upload the site
1. Create a free account at github.com.
2. Create a new **public** repository named `papermane-site`.
3. Click "uploading an existing file" (or Add file > Upload files).
4. Upload `index.html` and `logo.png` (the files themselves, not a zip), then click Commit changes.

## 2. Turn on GitHub Pages
1. Open the repository's **Settings > Pages**.
2. Source: **Deploy from a branch**. Branch: `main`, folder: `/ (root)`. Click Save.
3. Under **Custom domain**, type `papermane.in` and click Save.
   GitHub adds a file called CNAME for you. Do not delete it.

## 3. Set DNS where you bought the domain
Delete any parking or forwarding records for `@` and `www`, then add:

| Type  | Name | Value                          |
|-------|------|--------------------------------|
| A     | @    | 185.199.108.153                |
| A     | @    | 185.199.109.153                |
| A     | @    | 185.199.110.153                |
| A     | @    | 185.199.111.153                |
| CNAME | www  | YOUR-GITHUB-USERNAME.github.io |

Replace YOUR-GITHUB-USERNAME with your own. Leave email (MX) records as they are.

## 4. Turn on HTTPS
DNS changes can take up to 24 hours. Then go back to Settings > Pages and tick **Enforce HTTPS**.

## 5. Test
Open https://papermane.in on a phone, press an Order button and send a test message.

## Editing later
Open `index.html` in the repository, click the pencil icon, make the change and commit.
To change the WhatsApp number, edit `PHONE` near the bottom and the footer number.
If you add a product, add both a card and an `<option>` in the order form.
