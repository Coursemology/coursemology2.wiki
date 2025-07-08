# Setting up dev environment

This is a guide for Windows and Mac users on how to set up coursemology on your local machine so that you can contribute as well.

## Table of Contents

- [Setting up dev environment](#setting-up-dev-environment)
  - [Table of Contents](#table-of-contents)
  - [Windows](#windows)
    - [1. Install Ubuntu](#1-install-ubuntu)
    - [2. Cloning the Repository](#2-cloning-the-repository)
    - [3. Setting up Ruby on Rails](#3-setting-up-ruby-on-rails)
    - [4. Install Node.js](#4-install-nodejs)
    - [5. Install Yarn](#5-install-yarn)
    - [6. For pg gem to work](#6-for-pg-gem-to-work)
    - [7. Install Ruby dependencies](#7-install-ruby-dependencies)
    - [8. Install PostgreSQL](#8-install-postgresql)
    - [9. Add role to PSQL](#9-add-role-to-psql)
    - [10. Create and seed the database](#10-create-and-seed-the-database)
    - [11. Access the Coursemology App](#11-access-the-coursemology-app)
    - [12. Sign in to Coursemology](#12-sign-in-to-coursemology)
    - [13. Installing and running Docker](#13-installing-and-running-docker)
    - [14. Installing Imagemagick](#14-installing-imagemagick)
  - [Mac](#mac)
    - [Clone and update the repository](#clone-and-update-the-repository)
    - [System Requirements](#system-requirements)
      - [Xcode](#xcode)
      - [Homebrew](#homebrew)
      - [Ruby (= 3.3.5)](#ruby--335)
      - [Gems](#gems)
      - [Node.js (v22 LTS)](#nodejs-v22-lts)
      - [Yarn](#yarn)
      - [ImageMagick or GraphicsMagick](#imagemagick-or-graphicsmagick)
      - [Docker](#docker)
      - [Redis](#redis)
    - [Database and Authentication](#database-and-authentication)
      - [PostgreSQL (\>= 16)](#postgresql--16)
      - [Keycloak](#keycloak)
      - [Seed the Database](#seed-the-database)
      - [Launch the App](#launch-the-app)
    - [Sign in to Coursemology](#sign-in-to-coursemology)
    - [Possible Issues and Fixes](#possible-issues-and-fixes)
      - [Failed to build gem native extension](#failed-to-build-gem-native-extension)
      - [Could not find MIME type database in the following locations](#could-not-find-mime-type-database-in-the-following-locations)
      - [Failure to create the database](#failure-to-create-the-database)
  - [Regressions](#regressions)
  - [Local Testing](#local-testing)
  - [Useful Commands](#useful-commands)


## Windows

This is a complete guide for windows setup that can be used independently from the original README in the [coursemology repository](https://github.com/Coursemology/coursemology2).

### 1. Install Ubuntu

Go to the Microsoft app store and search Ubuntu. Install the application **Ubuntu 20.04**. There are also other acceptable ways such as using a VM or dual booting, but it is recommended to use WSL2. WSL2 has support for headless Chrome which is needed for some tests, which WSL1 cannot support.

### 2. Cloning the Repository

Clone the coursemology2 repository. 
```sh
cd
git clone https://github.com/Coursemology/coursemology2.git
cd coursemology2
```

This git repo uses submodules as well, so use this command to update them:
```sh
git submodule update --init --recursive
```


### 3. Setting up Ruby on Rails 

This section is mostly taken from a [guide](https://gorails.com/setup/ubuntu/22.04) made by the people at GoRails. To make sure we have everything necessary for Webpacker support in Rails, we're first going to start by adding the Node.js and Yarn repositories.

```sh
sudo apt install curl
curl -sL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt-get update
sudo apt-get install git-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn
```

Next we install Ruby using a version managed called `rbenv`

```sh
cd
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
exec $SHELL
```

Then we install Ruby version 3.3.5

```sh
rbenv install 3.3.5 --verbose
```

This commands will take 10-15 mins to complete. The `--verbose` flag will show what is going on so we can be sure it has not gotten stuck.

Once installed, we use the next command to tell `rbenv` which version to use. We can change the `global` flag to `local` instead if you have other Ruby projects on your machine that are on different versions.
```sh
rbenv global 3.3.5
```

### 4. Install Node.js

Similar to Ruby, here we are installing `nodenv`, which is a version manager for Node.js
```sh
git clone https://github.com/nodenv/nodenv.git ~/.nodenv
cd ~/.nodenv && src/configure && make -C src
echo 'export PATH="$HOME/.nodenv/bin:$PATH"' >> ~/.bashrc
~/.nodenv/bin/nodenv init
```

Installing a node-build

```sh
mkdir -p "$(nodenv root)"/plugins
git clone https://github.com/nodenv/node-build.git "$(nodenv root)"/plugins/node-build
curl -fsSL https://github.com/nodenv/nodenv-installer/raw/master/bin/nodenv-doctor | bash
```

We can use this command to verify that everything has been properly set up.
```sh
curl -fsSL https://github.com/nodenv/nodenv-installer/raw/master/bin/nodenv-doctor | bash
```
Install Node.js, similar to Ruby

```sh
nodenv install 18.12.1 --verbose
nodenv local 18.12.1
```
Appending the follow to your `~/.bashrc`
```sh
echo 'eval "$(nodenv init -)"' >> ~/.bashrc
source ~/.bashrc
```

### 5. Install Yarn

```sh
npm install --global yarn
```
Installing more dependencies for client application
```sh
cd ~/coursemology2/client && yarn; cd -
```

### 6. For pg gem to work

```sh
sudo apt install libpq-dev
```

### 7. Install Ruby dependencies

```sh
cd ~/coursemology2
gem install bundler:2.5.9
bundle config set --local without 'ci:production'
bundle install
```

### 8. Install PostgreSQL

If you already have a version of PostgreSQL that is at least version 12, you can skip this section. This is because having two versions of PostgreSQL installed on your system can be problematic when it comes to which version is running on the default port 5432.

```sh
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql
```

Use this command to check the status of your PSQL clusters.

```sh
pg_lsclusters
```

Use this command to start the cluster with the corresponding version nummber and name.

```sh
sudo pg_ctlcluster 16 main start
```

### 9. Add role to PSQL

1. Log into psql as postgres.

```bash
sudo -u postgres psql
```

1. Create a PostgreSQL user. For example, if your user account is benleong:

```SQL
CREATE ROLE benleong WITH CREATEDB LOGIN;
```

3. Give the PostgreSQL user superuser status. 

```SQL
ALTER USER benleong WITH SUPERUSER;
```

4. Create a database with the same name as your user account. By default, psql tries to connect to a database with the same name as your user.

```SQL
CREATE DATABASE benleong WITH OWNER benleong;
```

5. Exit the database by entering exit , then try to log into psql using just psql . If you set everything up correctly, you should now be logged in as a PostgreSQL user with the same name as your user account.

### 10. Create and seed the database

```sh
cd ~/coursemology2
bundle exec rake db:setup
bundle exec rake coursemology:seed
RAILS_ENV=test bundle exec rake db:setup
```

### 11. Access the Coursemology App
To access the App after having done setting up everything above, you need to run the following command

```bash
host lvh.me
```

on your terminal to bind `127.0.0.1` to `lvh.me`. Afterwards, you need to run 2 separate processes using 2 different terminals, each to run the Frontend and Backend, respectively. On the terminal that's supposed for the Frontend one, run the following command

```bash
yarn build:development
```

and on the terminal that's supposed for the Backend one, run the following command

```bash
bundle exec rails s -p 5000
```

Then, you can access the App by visiting `http://lvh.me:8080`

### 12. Sign in to Coursemology

```
Email: test@example.org
Password: Coursemology!
```

### 13. Installing and running Docker

1. Update the apt package index and install packages to allow apt to use a repository over HTTPS

```sh
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

2. Add Docker’s official GPG key

```sh
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

3. Use the following command to set up the stable repository

```sh
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

4. Update the apt package index, and install the latest version of Docker Engine, containerd, and Docker Compose

```sh
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

5. Verify that Docker Engine is installed correctly by running the hello-world image.

```sh
sudo docker run hello-world
```

6. To start docker run

```sh
sudo service docker start
```

**Note:** If you are using WSL1, you may need to follow [this](https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly#configure-docker-for-windows) when setting up Docker

### 14. Installing Imagemagick

Set up ImageMagick, which is used for image processing.

```sh
sudo apt-get install imagemagick
```


## Mac

This is a guide for Mac users on how to set up coursemology on your local machine.
Last updated: 15/5/25

### Clone and update the repository

```bash
git clone https://github.com/Coursemology/coursemology2.git
```

```bash
cd coursemology2
```

Update the [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules):

```bash
git submodule update --init --recursive
```

### System Requirements

#### Xcode

Install the latest Xcode from the app store. This process can take up to 15 to 20 minutes. Then, run the following command in your terminal:

```bash
xcode-select --install
```

You may need to click "Install" when prompted.

#### Homebrew

Homebrew is a package manager for macOS. To install it, run the following command in your terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### Ruby (= 3.3.5)

The easiest way to set up Ruby is using `rbenv` (or `rvm` will work as well, but this guide will focus on the former).

```bash
brew install rbenv
```

Then run this command:

```bash
rbenv init
```

You should see this message:

```bash
writing ~/.profile: now configured for rbenv.
```

<!-- Info Box -->
<div style="border-left: 4px solid #1e90ff; padding: 10px; margin: 10px 0; background-color: #f0f8ff; border-radius: 5px; color: #333;">
💡 If the system has other instructions, follow that instead.
</div>

Now, we can finally install Ruby! Do the following:

```bash
rbenv install 3.3.5 --verbose
```

This command will take 10-15 minutes to complete. The `--verbose` flag will show you what’s going on so you can be sure it hasn’t gotten stuck.

Once installed, you can tell `rbenv` which version to use. You can either set this globally via:

```bash
rbenv global 3.3.5
```

Or locally (run this command at the project root):

```bash
rbenv local 3.3.5
rbenv rehash
```

Then update shims to recognize the new commands:

```bash
rbenv rehash
```

Check that everything has worked by typing `ruby -v`. The version should look something like this:

```bash
ruby 3.3.5 (2024-09-03 revision ef084cc8f4) [arm64-darwin24]
```

#### ImageMagick or GraphicsMagick

We need to set up ImageMagick or GraphicsMagick. It's generally easier to set up ImageMagick, so we will go ahead with that:

```bash
brew install imagemagick
```

As ImageMagick depends on Ghostscript fonts, we will also install that:

```bash
brew install ghostscript
```

#### Gems

Install the bundler gem and use it to install the other gems (specified in the `Gemfile`):

```bash
gem install bundler:2.5.9
bundle config set --local without 'ci:production'
bundle install
```

#### Node.js (v22 LTS)

Similar to Ruby, the easiest way to set up and manage multiple versions of Node is using `nodenv` (or `nvm` will work as well, but this guide will focus on the former).

We can install it using Homebrew:

```bash
brew install nodenv
```

<!-- Note Box -->
<div style="border-left: 4px solid #ffa502; padding: 10px; margin: 10px 0; background-color: #fffaf3; border-radius: 5px; color: #333;">
  <strong>ℹ️ Note:</strong> If you need to add it to path please do so as well.
</div>

We will then configure the Node version at the project root. You can refer to the latest version at [this website here](https://nodejs.org/download/release/latest-v22.x/). As of the time of writing, the latest version is v22.15.0

```bash
nodenv install 22.15.0 --verbose
nodenv local 22.15.0
nodenv init
nodenv rehash
```

#### Yarn

Yarn is a package manager for Node.js. You can install it using node package manager (npm):

```bash
npm install --global yarn
```

Then, install the dependencies for the client application:

```bash
cd client && yarn; cd -
```

#### Docker

Docker is a platform for developing, shipping, and running applications. You can install it from the [official website](https://docs.docker.com/docker-for-mac/install/).

#### Redis

You can install it from the [official website](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/homebrew/).

### Database and Authentication

This part is still quite janky, so please bear with us.

#### PostgreSQL (>= 16)

To get started with PostgreSQL, the easiest way is to download [Postgres.app](https://postgresapp.com/downloads.html), which will help you set up everything you need.

Once installed, start the database.

Then run this command to create the `coursemology` and `coursemology_test` databases:

```bash
bundle exec rake db:setup
```

Don't worry about the other errors you see for now regarding keycloak.

#### Keycloak

Keycloack is an open-source Identity and Access Management (IAM) solution.

Build a Docker image named coursemology_auth using the Dockerfile located in the `authentication` directory

```bash
cd authentication
docker build -t coursemology_auth .
```

Copy the env file:

```bash
cp env .env
```

Create an empty coursemology_keycloak database in postgresql:

```bash
psql -c "CREATE DATABASE coursemology_keycloak;" -d postgres
```

Spin up the Keycloak server:

```bash
docker compose up
```

The authentication pages can be accessed via http://localhost:8443/admin

1. Sign-in to authentication pages by inputting the following credentials:

> Username: `admin` (whatever defined in KEYCLOAK_ADMIN inside ./.env)
>
> Password: `password` (whatever defined in KEYCLOAK_ADMIN_PASSWORD inside ./.env)

2. Navigate to coursemology realm by choosing Coursemology in the top-left dropdown box, or simply access Coursemology [realm](http://localhost:8443/admin/master/console/#/coursemology)

3. Navigate to Client, then click on the Client ID in which name is `coursemology-backend`

4. Over there, navigate to Credentials and you will see the Client Secret. If whatever is defined there does not match with the Client Secret defined in your environment setup, simply copy-paste the client secret inside the page (you can possibly regenerate it if you want), then copy-paste it to `KEYCLOAK_BE_CLIENT_SECRET` inside `../.env`

#### Seed the Database

Make sure the env files in the `root` directory and the `client` directory are set up correctly (copy the env files and add a dot in front of it).

```bash
cp env .env
```

<!-- Note Box -->
<div style="border-left: 4px solid #ffa502; padding: 10px; margin: 10px 0; background-color: #fffaf3; border-radius: 5px; color: #333;">
  <strong>ℹ️ Note:</strong> You may need to add specific API keys (such as the <a href="https://developers.google.com/recaptcha/docs/faq#id-like-to-run-automated-tests-with-recaptcha-what-should-i-do" target="_blank" rel="noopener noreferrer">GOOGLE_RECAPTCHA_SITE_KEY</a>) to the .env files for testing specific features.
</div>

Run the setup again, and we should not get any errors this time:

```bash
bundle exec rake db:setup
bundle exec rake coursemology:seed
RAILS_ENV=test bundle exec rake db:setup
```

<!-- Note Box -->
<div style="border-left: 4px solid #ffa502; padding: 10px; margin: 10px 0; background-color: #fffaf3; border-radius: 5px; color: #333;">
  <strong>ℹ️ Note:</strong> If running <code>bundle exec rake coursemology:seed</code> results in a <code>Validation failed: Password can't be blank</code> error, temporarily add <code>config.x.default_user_password</code> to <code>application.rb</code> to set a default password during seeding.
</div>

#### Launch the App

To access the App after having done setting up everything above, you need to run the following command:

```bash
host lvh.me
```

on your terminal to bind `127.0.0.1` to `lvh.me`. Afterwards, you need to run 2 separate processes using 2 different terminals, each to run the Frontend and Backend, respectively. On the terminal that's supposed for the Frontend one, run the following command:

```bash
yarn build:development
```

and on the terminal that's supposed for the Backend one, run the following command

```bash
bundle exec rails s -p 3000
```

Then, you can access the App by visiting `http://lvh.me:8080`

### Sign in to Coursemology

```
Email: test@example.org
Password: Coursemology!
```

<!-- Note Box -->
<div style="border-left: 4px solid #ffa502; padding: 10px; margin: 10px 0; background-color: #fffaf3; border-radius: 5px; color: #333;">
  <strong>ℹ️ Note:</strong> If you encounter a redirect error, check the <code>Valid Redirect URIs</code> field in the Keycloak coursemology realm’s frontend client settings. 
  If it is set to <code>https://localhost:3000/*</code>, change it to <code>http://localhost:8080/*</code>. 
  Refer to the configuration file at <code>authentication/import/coursemology_realm.json</code> for the correct values.
</div>



### Possible Issues and Fixes

Along the way, you might encounter certain issues. Here are some that we are aware of:

#### Failed to build gem native extension

If you get the following error with `nokogiri/xcode-select` when running `bundle install --without ci:production`:

```bash
failed to build gem native extension...
```

What you can do is to run:

```bash
sudo gem uninstall nokogiri
xcode-select –install
sudo gem install nokogiri
```

Check out [this link](https://stackoverflow.com/questions/33996523/error-installing-nokogiri-failed-to-build-gem-native-extension-libiconv-is-mi) for more information.

#### Could not find MIME type database in the following locations

If you get the following error with `mimemagic` when running `bundle install --without ci:production`:

```bash
could not find MIME type database in the following locations: ...
```

What you can do is to run:

```bash
brew install shared-mime-info
sudo gem install mimemagic
```

Check out [this link](https://stackoverflow.com/questions/66823608/cant-install-rails-on-mac-os-catalina) for more information.

#### Failure to create the database
Sometimes while you tried to run either `bundle exec rake db:create` or `bundle exec rake db:setup`, the error occurs that basically mentions the database "postgres" does not exists. Referring to [this link](https://stackoverflow.com/questions/10860288/fatal-database-postgres-does-not-exist/10861022#10861022), basically there are 2 approaches that you might consider attempting. The first one is to create the postgres db manually (which is more recommended) by using the following command

```bash
createdb postgres
```

And the second one is to create the database `coursemology` and `coursemology_test` through `psql`, as follows

```bash
psql
```

Then, the interactive command will appear, and then you need to type the following

```bash
<username>=# CREATE DATABASE coursemology; CREATE DATABASE coursemology_test;
```

## Regressions

Here are some known issues during development, all of which causes are still unknown

1. The app needs to be **restarted** after updating any of the controllers under `app/controllers`
2. The app needs to be **restarted** after updating any of the view files under `app/views`
3. The CI test is a little bit flaky with the end to end tests during a PR, specifically `ci/circleci: test`. If any test related to "jobs" does not pass try running it again.

## Local Testing

Compile assests (done in `coursemology/client` directory):

```bash
yarn build:test
```

Testing rails (Parallel -- much faster):

```bash
RAILS_ENV=test bundle exec rake parallel:spec
```

Running rails test on specific file:

```bash
RAILS_ENV=test bundle exec rspec `path to file`
```

Testing frontend (done in `coursemology/client` directory):

```bash
yarn test
```

Linting (done in `coursemology/client` directory):

```bash
yarn lint
yarn lint-fix
```

## Useful Commands

Keeping Ruby gems updated:

```bash
bundle install
```

For debugging (insert anywhere in Ruby code):

```ruby
byebug
```
