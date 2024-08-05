# Setting up dev environment

This is a guide for Windows and Mac users on how to set up coursemology on your local machine so that you can contribute as well.

## Table of Contents
1. [Windows](#Windows)
2. [Regressions](#Regressions)
3. [Local Testing](#local-testing)
4. [Useful Commands](#useful-commands)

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

Then we install Ruby version 3.1.4

```sh
rbenv install 3.1.4 --verbose
```

This commands will take 10-15 mins to complete. The `--verbose` flag will show what is going on so we can be sure it has not gotten stuck.

Once installed, we use the next command to tell `rbenv` which version to use. We can change the `global` flag to `local` instead if you have other Ruby projects on your machine that are on different versions.
```sh
rbenv global 3.1.4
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
bundle exec rake parallel:spec
```

Running rails test on specific file:

```bash
bundle exec rspec ./path/to/spec/file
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

For startup:

```bash
sudo service docker start
sudo pg_ctlcluster 16 main start
```

Keeping Ruby gems updated:

```bash
bundle install
```

For debugging (insert anywhere in Ruby code):

```ruby
byebug
```
