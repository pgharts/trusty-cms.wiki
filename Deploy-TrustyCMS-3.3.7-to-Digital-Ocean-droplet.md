Create a Digital Ocean Droplet from your username page.

Choose an image, click on One-click apps, select Ruby-onRails on 16.04, choose a size (1GB is fine), choose a datacenter region and click "Create".

You will recieve an email with the IP and other instructions.

Use the IP to login from Terminal using SSH:

`ssh root@142.93.31.109`

Follow the instructions to set up your new root password.

`apt-get update`

`apt-get install libmysqlclient-dev`

`apt-get install mysql-server` # asks you to enter mysql root password

`sudo -i -u rails` # get to rails user

`cd rails_project`

`vi Gemfile` #change to gem 'rails', '5.2.0'. Use "i" key to edit, Press <esc> to exit editing mode, then type ':wq' <enter> to write the file and exit vim.

`gem install bundler`

`bundle update`

`bundle install`

`rails app:update`  # enter "Y" to everything

`echo "gem 'trusty-cms', '3.3.7'" >> Gemfile`

`echo "gem 'rails-observers'" >> Gemfile`

`echo "gem 'bootsnap'" >> Gemfile`

`bundle update`

`bundle install`

`cd config/initializers/`

`ls` #list directories

 # These directories should be present:

 # new_framework_defaults_5_2.rb

 # new_framework_defaults.rb

`rm new_framework_defaults.rb` #remove directory

`cd ../../` #back to rails_project

`rails g trusty_cms rails_project` # Y to everything

`vi config/application.rb` # Not necessary, no changes made.

`su - root` #back to root user

`mysqladmin -p[mysqlpassword] variables | grep socket` #This displays location of socket, replace [mysqlpassword] with actual mysql password

`sudo -i -u rails`

`cd rails_project`

`vi config/database.yml` #Add your mysql username ("root") and password to production, change to /var/run/mysqld/mysqld.sock

`sudo -i -u rails`

`cd rails_project`

`vi config/database.yml` #make sure the correct location of socket is entered under "production" and enter username "root" and mysql password in development, test and production

`su - root` #back to root user

`sudo reboot` #reboot server

`ssh root@123.45.67.89` #use your IP address

`sudo service mysql restart` #not necessary

`sudo -i -u rails`

`cd rails_project`

# add new lines to three files:

vi config/environments/development.rb # config.eager_load = false

vi config/environments/test.rb # config.eager_load = false

vi config/environments/production.rb # config.eager_load = true

#While in config/environments/production.rb comment out:

# config.action_controller.consider_all_requests_local = false

# and check that this is commented out:

# config.logger= SyslogLogger.new

`vi config/application.rb`

press 'i' to edit,

Go to line 57, 

config.extensions = [ ]

add the extensions as per above so it looks like

config.extensions = [ :snippets, :clipped, :layouts, :reorder, :multi_site, :rad_social]

Press <esc> to exit editing mode, then type ':wq' to write the file and exit vim.


`cd db/migrate`

`ls` # check that the following file name is correct

`vi 20170417173812_create_homes.rb` #That migration is actually added by the Digital Ocean one-click rails installer.. it used to have

  t.Home 'title' which should have been t.string 'title' and then

  t.Home 'description' which should have been t.text 'description

`cd ../../`



`bundle exec rake db:setup RAILS_ENV=production SECRET_KEY_BASE='loremipsumdolorsitametconsecteturadipiscingelit'`

`bundle exec rails db:migrate RAILS_ENV=production SECRET_KEY_BASE='loremipsumdolorsitametconsecteturadipiscingelit'`

`vi db/migrate/20170417173812_create_homes.rb ` #That migration is actually added by the Digital Ocean one-click rails installer.. it used to have

  t.Home 'title' which should have been t.string 'title' and then

  t.Home 'description' which should have been t.text 'description


`bundle exec rake db:create`

`bundle exec rails db:migrate`

`bundle exec rake db:setup RAILS_ENV=production SECRET_KEY_BASE='loremipsumdolorsitametconsecteturadipiscingelit'` 

`bundle exec rake trusty_cms_engine:install:migrations`

`bundle exec rake db:bootstrap`

`rails s -e production`

Your site will then be running at http://localhost:3000

You can access the administrative interface at http://localhost:3000/admin

But currently it is not working. Please see https://github.com/pgharts/trusty-cms/issues/289