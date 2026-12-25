# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

# Specify your gem's dependencies in yabeda.gemspec
gemspec

prometheus_client_version = ENV.fetch("PROMETHEUS_CLIENT_VERSION", nil)
gem "prometheus-client", "~> #{prometheus_client_version}.0" if prometheus_client_version

group :development, :test do
  gem "yabeda", ">= 0.12", github: "yabeda-rb/yabeda", branch: "master"

  gem "pry"
  gem "pry-byebug", platform: :mri

  gem "rubocop"
  gem "rubocop-rspec"
end
