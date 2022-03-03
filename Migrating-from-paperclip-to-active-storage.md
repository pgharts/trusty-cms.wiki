Migrating from paperclip to active storage on your app using trusty-cms
This should be done in two branches.

_branch #1_
## config/application.rb

require `active_storage/engine` or `rails/all`

run 
`rails active_storage:install` to generate the migration

run `bundle exec rails db:migrate` to add the new active storage tables to your database.

Add `storage/` to `.gitignore`

[Using this as a guide](https://github.com/thoughtbot/paperclip/blob/main/MIGRATING.md#copy-the-database-data-over), modify the migration file to fit the database, making sure the key matches the s3 url, this migration will copy the files over from paperclip to active storage

Run the migration `bundle exec rails db:migrate`


***


_branch #2_
## config/environment
`config.active_storage.service = :s3` || `:local`

## config/storage.yml
    s3:
      service: S3
      access_key_id: <%= ENV['aws key id'] %>
      secret_access_key: <%= ENV['aws access key'] %>
      region: <%= ENV['aws region'] %>
      bucket: <%= ENV['s3 bucket'] %>
      upload:
        cache_control: 'max-age=31536000, private'
      public: true

Add the [image_processing gem](https://rubygems.org/gems/image_processing) if you wish to use variants (.thumbnail method does use this, it's strongly recommended.)

Add the [activestorage-validator gem](https://rubygems.org/gems/activestorage-validator)

Process variants in the `thumbnail` method and `edit` view

Remove paperclip gem from gemfile and references to paperclip

`bundle update trusty-cms` 

`bundle install`