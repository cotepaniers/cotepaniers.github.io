source "https://rubygems.org"

# Outils utilisés par GitHub Pages pour construire le site.
# Pour tester le site sur un ordinateur : bundle install, puis bundle exec jekyll serve
gem "github-pages", group: :jekyll_plugins

# Nécessaires avec les versions récentes de Ruby (3.x)
gem "webrick"
gem "csv"
gem "bigdecimal"
gem "base64"
gem "logger"

# Windows : fuseau horaire et surveillance des fichiers
install_if -> { RUBY_PLATFORM =~ %r!mingw|mswin|java! } do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
gem "wdm", "~> 0.1", :install_if => Gem.win_platform?
