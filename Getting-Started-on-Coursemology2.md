## Introduction

Coursemology2 is a gamified learning platform with multi-tenancy capabilities.

## Setting up the dev environment on Mac

This guide for Mac users extends the existing README found in the [Coursemology repository](https://github.com/Coursemology/coursemology2).

### Contents

1. [Cloning the Repository](#cloning-the-repository)
2. [Systems Requirement](#systems-requirement)
3. [Possible Issues and Fixes](#possible-issues-and-fixes)

If you face some unexpected issue at any point, check out the last section on possible issues. We might have a fix for you!

### Cloning the Repository

Firstly, let us clone the repository:

```bash
git clone https://github.com/Coursemology/coursemology2.git
cd coursemology2
git submodule update --init --recursive
```

### Systems Requirement

Now, we will cover the installations to fulfill the various system requirements.

#### Ruby (>= 3.0.3)

Before we install Ruby, let us install first install Xcode. Surprisingly, Xcode will install a lot of programs needed for Ruby to work.

Install the latest Xcode from the app store. This process can take up to 15 to 20 minutes. Then, run the following command in your terminal:

```bash
xcode-select --install
```

You may need to click "Install" when prompted.

The easiest way to set up Ruby is using `rbenv` (or `rvm` will work as well, but this guide will focus on the former). We will install `rbenv` using [Homebrew](https://brew.sh).

To install Homebrew, run the following command inside your Terminal:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Thereafter, install `rbenv`:

```bash
brew install rbenv
```

Then run this command:

```bash
rbenv init
```

You should see either of the two messages below:

```bash
# Load rbenv automatically by appending
# the following to ~/.bash_profile:

eval "$(rbenv init -)"
```

OR

```bash
# Load rbenv automatically by appending
# the following to ~/.zshrc:

eval "$(rbenv init -)"
```

If the message asks you to append to your `~/.bash_profile`, then run:

```bash
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
```

Otherwise, run:

```bash
echo 'eval "$(rbenv init -)"' >> ~/.zshrc
```

You’ll notice nothing happened in the terminal, but the appending has been done. Either restart your Terminal at this point or run:

```bash
source ~/.bash_profile
```

if you previously appended to your `~/.bash_profile`. Otherwise, if you previously appended to your `~/.zshrc`, run:

```bash
source ~/.zshrc
```

Now, we can finally install Ruby! Do the following:

```bash
rbenv install 3.0.3 --verbose
```

This command will take 10-15 minutes to complete. The --verbose flag will show you what’s going on so you can be sure it hasn’t gotten stuck.

Once installed, you can tell `rbenv` which version to use. You can either set this globally via:

```bash
rbenv global 3.0.3
```

Or run this command at the project root, if you have other Ruby projects on your machine that are on different versions:

```bash
rbenv local 3.0.3
```

Check that everything has worked by typing `ruby -v`:

```bash
ruby 3.0.3pxxx (20xx-xx-xx revision xxxxx) [x86_64-darwin20]
```

Now, let us install our dependencies:

```bash
gem install bundler:2.2.22
bundle config set --local without 'ci:production'
bundle install
```

#### Node.js (v14 LTS)

Similar to Ruby, the easiest way to set up and manage multiple versions of Node is using `nodenv` (or `nvm` will work as well, but this guide will focus on the former).

We can install it using Homebrew:

```bash
brew install nodenv
```

And once again, we will need to append the following line to your `~/.bash_profile` or `~/.zshrc`:

```bash
echo 'eval "$(nodenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
```

OR

```bash
echo 'eval "$(nodenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

If you're not sure which one to run, you can find out by running:

```bash
nodenv init
```

and follow the instructions shown, or simply restart your Terminal.

We will then configure the Node version at the project root. You can refer to the latest version at [this website here](https://nodejs.org/download/release/latest-v14.x/). As of the time of writing, the latest version is v14.18.2

```bash
nodenv install 14.18.2 --verbose
nodenv local 14.18.2
```

#### Yarn

Simply run

```bash
npm install --global yarn
```

after you have set up Node.

Then, install the dependencies for the client application:

```bash
cd client && yarn; cd -
```

#### PostgreSQL (>= 9.5)

To get started with PostgreSQL, the easiest way is to download [Postgres.app](https://postgresapp.com/downloads.html), which will help you set up everything you need.

Otherwise, feel free to install using the [interactive installer](https://www.postgresql.org/download/macosx/).

Once installed, you can set-up the database:

```bash
bundle exec rake db:setup
```

#### ImageMagick or GraphicsMagick

Finally, we just need to set up ImageMagick or GraphicsMagick. It's generally easier to set up ImageMagick, so we will go ahead with that:

```bash
brew install imagemagick
```

As ImageMagick depends on Ghostscript fonts, we will also install that:

```bash
brew install ghostscript
```

### Launch the App

We will run the app using `foreman`

```bash
gem install foreman
foreman start
```

Then visit `http://localhost:5000` for the local app!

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

#### Conflict in port 5000 usage for Monterey users

Control Center on macOS Monterey is, by default, listening to port 5000 for the new AirPlay functionality. We recommend either switching it off by following the instructions in [this thread](https://developer.apple.com/forums/thread/682332), or changing the default foreman port with something like:

```bash
PORT=3000 foreman start
```
