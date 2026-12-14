# justinmatthews.net

Personal website of Justin Matthews, served by GitHub Pages at https://justinmatthews.net.

- `index.html` is the home page, with its styles and scripts inline. It is served exactly as written.
- `articles/` holds one Markdown file per article. GitHub Pages turns each into a page at `/articles/<file name>/`, using `_layouts/article.html`.
- `CNAME` points the custom domain at this repository.

## Adding an article's text

1. Open the article's file in `articles/` and click the pencil icon on GitHub to edit it.
2. Leave the block between the two `---` lines alone. It holds the title, date, tag and Web Archive link.
3. Paste the article text under the comment line. Markdown works: `## Heading`, `**bold**`, `- list item`, `[link](https://…)`, and code inside triple backticks. Plain HTML works too.
4. For images, upload them to `assets/articles/` and write `![description](/assets/articles/picture.png)`.
5. Commit. The page updates on justinmatthews.net about a minute later.

Until a file has text under the comment, its page shows a short note and a button to the Web Archive copy.

## Adding a new article

Copy one of the files in `articles/`, give it a new name, and change the title, date, tag, `archive_url` (or delete that line) and `permalink` to match. Then add it to the `posts` list near the bottom of `index.html` so a card shows in the Writing section.
