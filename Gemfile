# frozen_string_literal: true

source 'https://rubygems.org'

# Specify your gem's dependencies in kaminari.gemspec
gemspec

if ENV['RAILS_VERSION'] == 'edge'
  gem 'railties', git: 'https://github.com/rails/rails.git'
  gem 'activerecord', git: 'https://github.com/rails/rails.git', require: 'active_record'
  gem 'actionview', git: 'https://github.com/rails/rails.git', require: 'action_view'
elsif ENV['RAILS_VERSION'] == '5.2'
  gem 'railties', git: 'https://github.com/rails/rails.git', branch: '5-2-stable'
  gem 'activerecord', git: 'https://github.com/rails/rails.git', require: 'active_record', branch: '5-2-stable'
  gem 'actionview', git: 'https://github.com/rails/rails.git', require: 'action_view', branch: '5-2-stable'
elsif ENV['RAILS_VERSION']
  gem 'railties', "~> #{ENV['RAILS_VERSION']}.0"
  gem 'activerecord', "~> #{ENV['RAILS_VERSION']}.0", require: 'active_record'
  gem 'actionview', "~> #{ENV['RAILS_VERSION']}.0", require: 'action_view'
else
  gem 'rails'
end

gem 'rake', RUBY_VERSION < '2.2' ? '< 13' : '>= 0'
if RUBY_VERSION >= '3.1'
  gem 'power_assert'
elsif RUBY_VERSION >= '2.5'
  gem 'power_assert', '< 3'
end
gem 'concurrent-ruby', RUBY_VERSION < '2.2' ? '< 1.1.10' : RUBY_VERSION < '2.3' ? '< 1.2' : '>= 1.2'
gem 'mini_portile2', RUBY_VERSION < '2.3' ? '< 2.5.1' : '>= 0'
gem 'loofah', RUBY_VERSION < '2.5' ? '< 2.21.0' : '>= 0'
gem 'i18n', RUBY_VERSION < '2.3' ? '< 1.5.2' : '>= 0'
gem 'selenium-webdriver'

gem 'bigdecimal'
gem 'mutex_m'
gem 'benchmark' if RUBY_VERSION >= '3.5'
gem 'tsort' if RUBY_VERSION >= '4.1'

rails_version = ENV['RAILS_VERSION'] || '∞'

platforms :ruby do
  case ENV['DB']
  when 'postgresql'
    gem 'pg', rails_version >= '5.1' ? '>= 1.0.0' : '< 1.0.0', require: false
  when 'mysql'
    gem 'mysql2', rails_version >= '4.2' ? '>= 0.4' : '< 0.4', require: false
  when 'sqlite3', nil
    if rails_version <= '5.0'
      gem 'sqlite3', '< 1.4', require: false
    elsif RUBY_VERSION < '2.3'
      gem 'sqlite3', '< 1.5', require: false
    elsif RUBY_VERSION < '2.5'
      gem 'sqlite3', '1.5.1'
    elsif (rails_version <= '8') || (RUBY_VERSION < '3')
      gem 'sqlite3', '< 2', require: false
    else
      gem 'sqlite3', require: false
    end
  else
    raise "Unknown DB: #{ENV['DB']}"
  end
end

platforms :jruby do
  gem 'activerecord-jdbcsqlite3-adapter', require: false
  gem 'activerecord-jdbcpostgresql-adapter', require: false
  gem 'activerecord-jdbcmysql-adapter', require: false
end

if RUBY_ENGINE == 'rbx'
  platforms :rbx do
    gem 'rubysl', '~> 2.0'
    gem 'racc'
    gem 'rubinius-developer_tools'
  end
end
