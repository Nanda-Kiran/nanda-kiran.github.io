# NandaKiran Velaga’s blog

The [homepage](https://nanda-kiran.github.io/blogs/) contains the bio and links directly to each post.
The site root redirects to `/blogs/`. Open `blogs/index.html` to preview it locally.

## Write a post

1. Copy `blogs/template.html` to `blogs/my-post.html`.
2. Edit the title, heading, date and paragraphs in the new file. Update both the visible date and the `datetime` attribute.
3. Copy a list item to the top of the list in `blogs/index.html` and update its link, title and date.

The homepage and posts share `style.css`.

## Publish with GitHub Pages

Commit the new post and the updated `blogs/index.html`, then push to `main`.
GitHub Pages publishes the site from the root of that branch.
Check the [deployment status](https://github.com/Nanda-Kiran/nanda-kiran.github.io/actions) after each push.
The empty `.nojekyll` file lets GitHub Pages serve the HTML directly.
