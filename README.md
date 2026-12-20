# mubbie.github.io

Ideas, thoughts, musings, and products of my precious lonely hours, moment of unbridled euphoria, and others.

## Building locally

GitHub Pages builds the site from `main` with the `github-pages` gem (Jekyll 3.10), and the
Gemfile uses the same gem, so a local build matches the live site. That gem doesn't run on
Ruby 4, so `.ruby-version` pins Ruby 3.4.

```sh
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

Posts in `_posts/` need no front matter; the title comes from the first heading. Add
`math: true` front matter to a post that uses LaTeX, so MathJax loads only there.
