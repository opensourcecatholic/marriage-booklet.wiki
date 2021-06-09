This is a [Rails](https://rubyonrails.org/) app.

**New to Rails?** Checkout the video "Rails 5: The Tour" on <https://rubyonrails.org/> as an introduction.

[Rails Guides](https://guides.rubyonrails.org/) has a getting started guide as well as detailed guides about other Rails components,
like Active Record and routing.

## Development Environment

As an example, we will clone the **marriage-booklet** project to our **home** directory under a **development** subdirectory.
Please adjust any of the following instructions based on the folder you choose to develop under.
We will actually clone a fork of the project, seeing that any patches we would like to contribute
will be developed as branches on a fork and then submitted as PR's against the main repo.

So as a first step, from the Github repo https://github.com/opensourcecatholic/marriage-booklet,
click on "fork" at the top right hand side of the screen. Then clone the fork:

```bash
$ cd ~
$ mkdir development
$ cd development
$ git clone git@github.com:YourGithubUsername/marriage-booklet.git
$ cd marriage-booklet
```

(Substitute _YourGithubUsername_ with your Github username or with whatever url your fork refers to, such as an organization perhaps).
The project will now be cloned in a **marriage-booklet** subfolder of the **development** folder.

### Ruby

The first thing you'll need is the correct version of Ruby. We track this in the
`.ruby-version` file, and tools like [rbenv](https://github.com/rbenv/rbenv) can
use that file to switch to the correct version.

We recommend installing [rbenv](https://github.com/rbenv/rbenv) and using it to
install the correct version. Installation instructions can be found in the rbenv
README.

However on platforms such as Ubuntu 20.04, installing **rbenv** using `sudo apt install rbenv`
will not be enough to then install the latest ruby 3.0.1 if you don't already have it installed,
because the latest available version of ruby through the package manager is 2.7 (https://packages.ubuntu.com/focal/ruby/ruby2.7).

So you will probably have to build the latest version of ruby. Here are the steps to do so once rbenv is installed:
1) Install _ruby-build_ tool:
```bash
$ mkdir -p "$(rbenv root)"/plugins
$ git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
```
2) Install additional packages:
    * On Debian/Ubuntu operating systems run:
      ```bash
      $ sudo apt install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g zlib1g-dev
      ```
    * On RedHat/CentOS/CloudLinux operating systems run:
      ```bash
      $ yum install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g zlib1g-dev
      ```
    * On Fedora:
      ```bash
      $ dnf install -y gcc make bzip2 openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel autoconf bison ruby -y
      ```
3) Run the following commands to build Ruby:
```bash
$ cd $(rbenv root)/plugins/ruby-build/bin/
$ ./ruby-build 3.0.1 $(rbenv root)/versions/3.0.1/
```

> _I actually wound up using rvm rather than rbenv half way through this process, so the correct folder to install the newly built ruby may need verification!_
> _I wound up doing this:_
  ```bash
  $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
  $ curl -sSL https://get.rvm.io | bash -s stable
  $ source ~/.rvm/scripts/rvm
  $ rvm install 3.0.1
  $ rvm use 3.0.1 --default
  $ ruby -v
  ```
> _--JohnRDOrazio_
_____
> Another approach, alternative to _ruby-build_, seems to be _ruby-install_:
   ```bash
   $ cd /tmp
   $ wget -O ruby-install-0.8.1.tar.gz https://github.com/postmodern/ruby-install/archive/v0.8.1.tar.gz
   $ tar -xzvf ruby-install-0.8.1.tar.gz
   $ cd ruby-install-0.8.1/
   $ sudo make install
   ```
> Then you can install the latest ruby to rbenv:
   ```bash
   $ ruby-install --install-dir ~/.rbenv/versions/3.0.1 ruby 3.0.1
   ```

### Bundler

We use [Bundler](https://bundler.io/) to manage our ruby gems. You'll probably
need to install this gem. If you used rbenv to install Ruby, you should be able
to run `gem install bundler` without sudo and bundler should be installed to the
correct location.

### Dependencies

After Bundler is installed, you can use it to install our dependencies with
`bundle install`. Our dependencies are tracked in `Gemfile` and `Gemfile.lock`.

### Run the App

After dependencies are installed with Bundler, you can run the app in
development mode with `bundle exec rails server`. The `bundle exec` part isn't
always required, but will ensure you use the correct version of dependencies in
case there are multiple versions installed.

Once the server is running, you can open it in a browser at <http://127.0.0.1:3000>.

## Testing a patch for a new feature

If you would like to contribute some code to the project, 
you can do so by creating a branch of your fork with the code you  would like to contribute.
If you try to make an edit directly in the project's Github repo,
you will see that when trying to save the edit, you will be given the option
of saving the edit to your fork's main branch, or of creating a feature branch.
If you are planning on making more than one contribution (and you never know,
even if you're not planning on it, you could wind up making more than one contribution),
it's best to save the edits to a separate branch on your fork, so that your main branch
reflects the main branch of the project's repo.

If you have already forked the project before, make sure your fork's main branch is up to date
with the project's main branch (in Github there is now a very useful "fetch upstream" option
at the top of your fork's codebase) before creating the feature branch (otherwise you will have to 
"fetch upstream" on the feature branch also).

If you create your fork's feature branch remotely (through the Github interface),
you should then test it locally before making a Pull Request out of it. In your local environment,
issue a `git pull` to make sure everything is up to date, then checkout your feature branch
(for example, if you called the feature branch 'patch-1', you would issue `git checkout patch-1`).

Now you can run the app again to test your feature: `bundle exec rails server`, and once the server
is running, open your browser at <http://127.0.0.1:3000>.

## Creating unit tests


