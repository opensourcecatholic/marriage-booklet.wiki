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

On most platforms, you'll need to use the ruby-build plugin for rbenv to build the version of ruby you need, as documented in the [rbenv README](https://github.com/rbenv/rbenv#installing-ruby-versions).

Here are the steps to do so once rbenv is installed:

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
3) Run the following commands to build and install the correct version of Ruby:
```bash
$ rbenv install 3.0.1
```

Now, running `ruby --version` from within the application directory should give you something like `ruby 3.0.1p64 (2021-04-05 revision 0fb782ee38) [x86_64-linux]`, and running `rails --version` from the same directory should give you `Rails 6.1.3.2`.

### Bundler

We use [Bundler](https://bundler.io/) to manage our ruby gems. You'll probably
need to install this gem. If you used rbenv to install Ruby, you should be able
to run `gem install bundler` without sudo and bundler should be installed to the
correct location.

### Dependencies

After Bundler is installed, you can use it to install our dependencies with
`bundle install`. Our dependencies are tracked in `Gemfile` and `Gemfile.lock`.

Note that any time the `Gemfile` is updated with new dependencies,
`bundle install` will need to be run again to install the new dependencies.
If you haven't run `bundle install` after new dependencies are defined,
you will probably get an error message when trying to run `bundle exec rails server` (see below),
similar to:

```ruby
Could not find rack-proxy-0.7.0 in any of the sources
Run `bundle install` to install missing gems.
```

> _Does `bundle exec rails webpacker:install` need to be run, in order to make sure webpacker is installed correctly?_
> _Or is it already "installed" when checking out that `main` branch?_ -_John D'Orazio_

You will also have to install node dependencies with `yarn install` before proceeding,
in order for webpacker to function correctly.

Optional: To fix "unmet peer dependency" warnings,

```bash
$ yarn upgrade
```
When package.json and/or yarn.lock changes, such as when pulling down changes to your local environment in a team setting, be sure to keep your NPM packages up-to-date:

```bash
$ yarn install
```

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

Even if you created a feature branch on your fork remotely (i.e. through the Github interface),
you should still test it locally before making a Pull Request out of it. In your local environment,
issue a `git pull` to make sure everything is up to date, then checkout your feature branch
(for example, if you called the feature branch 'patch-1', you would issue `git checkout patch-1`).

Now you can run the app again to test your feature: `bundle exec rails server`, and once the server
is running, open your browser at <http://127.0.0.1:3000>.

## Creating unit tests


