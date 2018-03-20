## Install on repository-ingest server

### Method 1: Bundler

*This method is the easiest, but uses only the system-installed Ruby version(s). It also may be harder to manage if you intend to use the server for other Ruby projects with different (especially conflicting) dependencies.*

In your home directory, create a file called `Gemfile` and paste in:

```
source 'https://rubygems.org'

gem 'ddr-ingesttools', '~> 0.3'
```

Then install the tool and its dependencies:

    bundle install --path vendor/bundle

Then run:

    bundle exec <tool_name>

### Method 2: RVM

