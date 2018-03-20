Install on repository-ingest server:

In your home directory, create a file called `Gemfile` and paste in:

```
source 'https://rubygems.org'

gem 'ddr-ingesttools', '~> 0.3'
```

Then install the tool and its dependencies:

    bundle install --path vendor/bundle

Then run:

    bundle exec <tool_name>
