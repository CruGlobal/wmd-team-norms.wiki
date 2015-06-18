#Cru Rails Local Enviornment Setup Steps

###Summary

Currently we are transferring and converting all of our webapps into docker containers hosted on Amazon's EC2 service. This is done in order to make the components and versions of our apps universal so that developers can be easily onboarded, and configs / versions do not clash. We use **Jenkins** to build and test our applications. Most of our Web Apps are hosted on Amazon Web Services. 

We use **RubyMine** as our editor of choice because not everyone knows Vim key bindings. It's a pretty good IDE that has many features such as a very useful search and replace feature, just to name a few.

For all of our Rails apps, we use:
- Rails 4
- Ruby 2.2
- Redis
- Rspec
- Mysql / Postgresql
- AngularJS
- Mac OS 10.9 / 10.10(Recommended!)/ Linux (if you're so inclined)
- rbenv (We do not like rvm. Rvm uses black voodoo magic)

###Onboarding

####Setting up your development environment

We recommend using [Thoughtbot Laptop](https://github.com/thoughtbot/laptop) but if you don't want to read about it, here's a list of commands that basically install everything you need.

    curl --remote-name https://raw.githubusercontent.com/thoughtbot/laptop/master/mac
    less mac
    sh mac 2>&1 | tee ~/laptop.log

We also recommend [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh). It makes terminal $W@Galicious, and it's just darn pretty. You can install it by...

    sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

#####Set Up MySql

Install MySql on Mac by using this [site] (https://dev.mysql.com/doc/refman/5.6/en/osx-installation-pkg.html) instruction or...

    brew install mysql

#####Set Up Ruby

    rbenv install 2.2.2
    rbenv rehash
    which ruby 

"which ruby" should output /Users/<User>/.rbenv/shims/ruby not /usr/local/bin/ruby or anything else. If you have the wrong output, start a new terminal or resource your shell like so...

    ./zshrc //or
    ./bashrc          

#####Clone your environment

    git clone http://github.com/<repo>

#####Install gems:

    cd /path/to/your/repo
    bundle install
    //bundle install --path ~/.gem (if you are having problems with root permissions)

If you get an error from rmagick:

    brew install rmagick

Or from sidekiq, then ask the lead developer for permissions. Sidekiq requires permissions in order to install it.

#####Configure your .env file

We use [dotenv-rails](https://github.com/bkeepers/dotenv). It makes configuration easier and keeps our configurations isolated and clean.

Here are some basic configs for the .env:

    DB_ENV_POSTGRESQL_USER=#root or postgres
    DB_ENV_POSTGRESQL_DB=#app name
    DB_ENV_POSTGRESQL_PASS=#whatever your password is, most likely blank
    DB_PORT_3306_TCP_ADDR=localhost
    DB_PORT_3306_TCP_PORT=3306
    REDIS_PORT_6379_TCP_ADDR=localhost
    REDIS_PORT_6379_TCP_PORT=6379


Start your Postgres / MySql server:

Postgresql:

    Start db: pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
    Stop db: pg_ctl -D /usr/local/var/postgres stop -s -m fast
    View database log: cat /usr/local/var/postgres/server.log

MySql:

    Start: mysql.server start
    Stop: mysql.server stop

Redis:

    Start: redis-server

You can also install [Sequel Pro](http://www.sequelpro.com/) or the [Postgres app](http://postgresapp.com/). These apps make starting servers easier.

Then setup your db tables:

    bundle exec rake db:setup
    bundle exec rake db:migrate

#####Run your web server

    bundle exec puma
    point your browser to localhost:9292

#####Running Tests

There are four different test sets (sometimes some are ommitted) that we are running:
```bash
Regular RSpec: rspec spec/
Poltergeist specs: rspec spec/ --tag js
Karma: rake karma:run
Rubocop: rubocop -R
```

#####Git Commit Conventions

Commit in imperative tense, so that user applying patch gets a good indication of what code will do. For example:

    git commit -m "add landing page A/B test"