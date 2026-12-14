source "https://rubygems.org"

# GitHub Pages builds this site with its own pinned gems (Jekyll 3.10 and the plugins it
# allows), whatever this file says. Using the same gem here makes a local build match the
# live site, including plugins the posts rely on (optional front matter, titles from
# headings, default layouts).
gem "github-pages", group: :jekyll_plugins

# Standard libraries that newer Rubies (3.4+) no longer bundle
gem "webrick" # jekyll serve
gem "csv"
gem "base64"
gem "bigdecimal"
gem "logger"
gem "ostruct"
gem "faraday-retry" # quiets a GitHub metadata warning
