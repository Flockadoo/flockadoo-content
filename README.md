# flockadoo-content

The homepage announcement and the blog on [flockadoo.ai](https://flockadoo.ai). The site reads this
repo's `main` branch. A change merged to `main` shows on the site within about 10 minutes, with no
build or deploy.

## The announcement banner

Edit `announcement.json`:

```json
{
  "id": "winglink",
  "text": "Introducing Winglink",
  "link": "/blog/2026-12-02-introducing-winglink"
}
```

- `id`: any short name. Visitors can close the banner; changing the `id` shows it again to everyone.
- `text`: at most 140 characters.
- `link` (optional): a page on the site (`/blog/...`) or an `https://` address. Anything else hides the banner.
- To remove the banner, set `"text": ""` or delete the file.

If the file is not valid, the site shows no banner rather than a broken one.

## Blog posts

Add a Markdown file to `blog/`, named `YYYY-MM-DD-short-name.md` (lower case, numbers and hyphens).

- The date in the name is the post's date. The name without `.md` is its address:
  `blog/2026-12-02-introducing-winglink.md` is at `flockadoo.ai/blog/2026-12-02-introducing-winglink`.
- The first `# ` line is the title.
- The first image above the first `## ` section is the cover: it shows large on the post and on the blog's list.
- The first paragraph is the lead: it shows in italic under the title and as the summary on the list.
- Each `## ` section is numbered on the page. A line starting with `>` becomes a pull quote.
- Images go in `images/` and are written as `![What it shows](../images/picture.png)`. Use PNG or JPG.
- Tables, lists, code and links work. HTML in a post is not shown.
- Files with any other name are ignored.

Drafts: work on a branch and open a pull request. Only `main` is published.

If GitHub is down, the site keeps showing the last version it read.
