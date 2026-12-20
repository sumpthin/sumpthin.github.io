# Blog publishing

## In-site editor

Open [`/admin/`](../admin/) to write and publish posts on the portfolio itself.
The editor uses Decap CMS and saves posts as Markdown in `content/blog/`.
Images uploaded through the editor are stored in `blog/images/`.
In the post body, use the image button in the Markdown toolbar to upload and insert an image.

### One-time Netlify GitHub OAuth setup

This setup is free for a small personal site:

1. Create a free Netlify account.
2. Open **Add new project → Import an existing project**.
3. Connect GitHub and select `sumpthin/sumpthin.github.io`.
4. You can leave the build command empty and set the publish directory to `/` for this OAuth-only site.
5. In GitHub, open **Settings → Developer settings → OAuth Apps**.
6. Select **New OAuth App**.
7. Set the callback URL to `https://api.netlify.com/auth/done`.
8. Copy the GitHub OAuth app's **Client ID** and generate a **Client Secret**.
9. In Netlify, open **Project configuration → Security → OAuth**.
10. Select **Install Provider**, choose **GitHub**, and enter the Client ID and Client Secret.
11. Open `https://sumpthin.github.io/admin/` and sign in with GitHub.

The GitHub account must have write access to `sumpthin/sumpthin.github.io`.
The Netlify project ID is configured as `backend.site_domain` in
[`admin/config.yml`](../admin/config.yml).

Edit Markdown posts directly in [`content/blog/`](https://github.com/sumpthin/sumpthin.github.io/tree/main/content/blog),
or [create a new Markdown post](https://github.com/sumpthin/sumpthin.github.io/new/main/content/blog).
Commit changes to `main`; GitHub Actions automatically builds and publishes the
blog. Open an existing `.md` file and choose the pencil icon to edit it. To add
a post, create a new `.md` file with a lowercase, hyphen-separated filename,
such as `my-first-post.md`.

Each Markdown file starts with this front matter, followed by the post text:

```markdown
---
title: "My first post"
date: "2026-11-11"
description: "A short summary shown on the blog page."
---

Write the post here using Markdown.
```

Save and commit the Markdown file to `main`. The generated post will appear on
the public blog after the automatic build completes.

## Add images

Upload images to [`blog/images/`](https://github.com/sumpthin/sumpthin.github.io/upload/main/blog/images).
In the Markdown file, insert the image between paragraphs using a path relative
to the generated post page:

```markdown
![A description of the image](../images/my-photo.jpg)
```

For example, for `blog/images/lab-notes.jpg`, add
`![Lab notes](../images/lab-notes.jpg)` to your post. Commit the image and
Markdown file to `main`; the automatic workflow publishes both.

If you prefer a form instead of editing Markdown, use the
[guided publisher](https://github.com/sumpthin/sumpthin.github.io/actions/workflows/publish-blog.yml)
and select **Run workflow**.

## One-time GitHub Pages setup

In the repository settings, open **Pages** and set **Build and deployment →
Source** to **Deploy from a branch**, select `main` and `/(root)`. The included
GitHub Actions workflow builds each post and commits the generated public
listing and post pages to `blog/`. GitHub Pages serves those files from the
branch.

No separate password, personal access token, or third-party identity service is
needed. GitHub checks whether the signed-in account has repository write
access. Do not put credentials in the repository.

## Local build

Run `npm ci`, then `npm run build`. The generated site is written to `dist/`;
generated files are not meant to be edited directly.
