# frozen_string_literal: true

source 'https://rubygems.org'

git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

gem 'haml', '~> 5.2'
gem 'kramdown'
gem 'ostruct'

group :development, :test do
  gem 'rake'
  gem 'rspec', '~> 3.0'
  gem 'rspec_junit_formatter'
  gem 'rubocop'
end

group :test do
  gem 'simplecov', require: false
end
