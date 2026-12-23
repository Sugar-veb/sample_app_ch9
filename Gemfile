source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby "3.1.2"

gem "bigdecimal", "= 3.1.1"
gem "concurrent-ruby", "= 1.3.4"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "= 7.0.4"

gem "json", "< 3.0"

gem "bootstrap-sass", "3.4.1"

gem "sassc-rails", "2.1.2"
gem "sprockets-rails", "3.4.2"

# The original asset pipeline for Rails [https://github.com/rails/sprockets-rails]

gem "rails-controller-testing"
# Use sqlite3 as the database for Active Record
gem "sqlite3", "= 1.7.3"

# Use the Puma web server [https://github.com/puma/puma]
gem "puma", "= 5.6.4"

# Use JavaScript with ESM import maps [https://github.com/rails/importmap-rails]
gem "importmap-rails"

# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"

# Hotwire's modest JavaScript framework [https://stimulus.hotwired.dev]
gem "stimulus-rails"

# Build JSON APIs with ease
gem "jbuilder"

# Use Redis adapter to run Action Cable in production
# gem "redis", "~> 4.0"

# Use Kredis to get higher-level data types in Redis
# gem "kredis"

# Use Active Model has_secure_password
gem "bcrypt", "= 3.1.18"

# Windows does not include zoneinfo files, so add the tzinfo-data gem
gem "tzinfo-data"

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Use Sass to process CSS
# gem "sassc-rails"

# Use Active Storage variants
# gem "image_processing", "~> 1.2"

group :development, :test do
  gem "debug", platforms: %i[ mri mingw x64_mingw ]
  gem "guard"
  gem "guard-minitest"
end

group :development do
  gem "web-console"
end

group :test do
  gem "capybara"
  gem "selenium-webdriver"
  gem "webdrivers"
end

group :test do
  gem "minitest-reporters", ">= 1.1.0"
end
