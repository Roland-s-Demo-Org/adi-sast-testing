# frozen_string_literal: true
source "https://rubygems.org"

#don't upgrade
gem "rails", "~> 8.0.5"

ruby "2.6.5"

gem "aruba"
gem "bcrypt", '>= 3.1.22'
gem "coffee-rails"
gem "execjs"
gem "foreman"
gem "jquery-fileupload-rails"
gem "jquery-rails", '>= 4.4.0'
gem "minitest"
gem "powder" # Pow related gem
gem "pry-rails" # not in dev group in case running via prod/staging @ a training
gem "puma", '>= 7.2.4'
gem "rails-perftest"
gem "rake"
gem "responders" #For Rails 4.2 # LOCKED DOWN
gem "ruby-prof"
gem "sassc-rails"
gem "simplecov", require: false, group: :test
gem "sqlite3"
gem "therubyracer"
gem "turbolinks"
gem "uglifier"
gem "unicorn"

# Add SMTP server support using MailCatcher
# NOTE: https://github.com/sj26/mailcatcher#bundler
# gem 'mailcatcher'

group :development, :mysql do
  gem "better_errors", '>= 2.8.0'
  gem "binding_of_caller"
  gem "bundler-audit"
  gem "guard-livereload"
  gem "guard-rspec"
  gem "guard-shell"
  gem "pry"
  gem "rack-livereload"
  gem "rb-fsevent"
  gem "rubocop-github"
  gem "travis-lint"
end

group :development, :test, :mysql do
  gem "capybara"
  gem "database_cleaner"
  gem "launchy"
  gem "poltergeist"
  gem "rspec-rails", '4.0.0.beta3' # 4/26/2019: LOCKED DOWN
  gem "test-unit"
end

group :mysql do
  gem "mysql2"
end

gem "activestorage", ">= 8.0.5.2"

gem "websocket-driver", ">= 0.9.2"

gem "nokogiri", ">= 1.18.9"

gem "crass", ">= 1.0.7"

gem "activerecord", ">= 6.0.6"

gem "rack", ">= 2.2.23"

gem "tilt", ">= 2.10.0"

gem "tzinfo", ">= 1.2.10"

gem "json", ">= 2.19.6"

gem "actionpack", ">= 8.0.5.2"

gem "activesupport", ">= 8.0.5.2"

gem "concurrent-ruby", ">= 1.3.7"

gem "globalid", ">= 1.0.1"

gem "loofah", ">= 2.19.1"

gem "websocket-extensions", ">= 0.2.0"

gem "jaro_winkler", ">= 1.7.1"

gem "actionview", ">= 6.0.3.1"
