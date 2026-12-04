source "https://rubygems.org"

gem "jekyll", ">= 4.2"
gem "minima", "~> 2.5"
gem "webrick"

# No longer default gems in Ruby 3.4+, but required by Jekyll 4.2.x
gem "csv"
gem "base64"
gem "bigdecimal"

# liquid 4.0.3 uses String#tainted? which was removed in Ruby 3.2+
gem "liquid", ">= 4.0.4"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
  gem "jekyll-redirect-from"
  gem "jekyll-sitemap"
end

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
