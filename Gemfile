source "https://rubygems.org"

gem "github-pages", group: :jekyll_plugins
gem "faraday", ">= 2.14.2"
gem "nokogiri", ">= 1.19.5"
gem "activesupport", ">= 8.1.4.1"
gem "addressable", ">= 2.10.0"

group :jekyll_plugins do
  gem "jekyll-feed"
end

install_if -> { RUBY_PLATFORM =~ %r!mingw|mswin|java! } do
  gem "tzinfo-data"
end

gem "wdm", "~> 0.2.0", install_if: Gem.win_platform?