This is a [Rails](https://rubyonrails.org/) app.

**New to Rails?** Checkout the introductory video on <https://rubyonrails.org/> to help you get started.

[Rails Guides](https://guides.rubyonrails.org/) has a getting started guide
as well as detailed guides about other Rails components,
like Active Record and routing.

In order to set up the development environment, the following steps will be taken:

1. [Clone a fork of the project repository](#clone-a-fork-of-the-project-repository)
2. [Docker Compose](#docker-compose)
3. [Set up the Database](#set-up-the-database)
4. [Install Ruby](#install-ruby)
5. [Install Bundler](#install-bundler)
6. [Install ruby gem dependencies](#install-ruby-gem-dependencies)
7. [Check your environment](#check-your-environment)
8. [Load the database schema](#load-the-database-schema)
9. [Compile assets](#compile-assets)
10. [Run the App](#run-the-app)

### Clone a fork of the project repository

As an example, we will clone the **marriage-booklet** project to our **home** directory under a **development** subdirectory.
Please adjust any of the following instructions based on the folder you choose to develop under.
We will actually clone a fork of the project, seeing that any patches we would like to contribute
will be developed as branches on a fork and then submitted as PR's against the main repo.

So as a first step, from the Github repo https://github.com/opensourcecatholic/marriage-booklet,
click on "fork" at the top right hand side of the screen. Then clone the fork:

```bash
cd ~
mkdir development
cd development
git clone git@github.com:YourGithubUsername/marriage-booklet.git
cd marriage-booklet
```

(Substitute _YourGithubUsername_ with your Github username or with whatever url your fork refers to, such as an organization perhaps).
The project will now be cloned in a **marriage-booklet** subfolder of the **development** folder.

### Docker Compose

We provide a `docker-compose.yml` file that will start PostgreSQL, Redis, and Adminer services in Docker. The database will be created with default credentials that match the development defaults in our app configuration so you don't need to configure anything. To use this, you need [Docker](https://www.docker.com/) installed. Follow the installation instructions on their website. Once Docker's installed, just run

    docker compose up

to start the database and other services in Docker.

The default credentials are:
- **Database user:** `marriage_booklet` (override with `MARRIAGE_BOOKLET_DATABASE_USER` env var)
- **Database password:** `password` (override with `MARRIAGE_BOOKLET_DATABASE_PASSWORD` env var)

An instance of [Adminer](https://www.adminer.org/) has been included in the **docker compose** file, so as to offer a tool that can help inspect the database and the tables. The adminer instance defaults to port **8080** (override with `ADMINER_PORT` env var). You can visit the **Adminer** interface at `http://localhost:8080`.

You can log into the adminer interface with:

|          |          |
|:---------|:---------|
|System    |PostgreSQL|
|Server    |db        |
|Username  |marriage_booklet    |
|Password  |password|
|Database  |marriage_booklet_development        |

If you prefer not to use Docker, you can also set up your database manually (see next section).

### Set up the Database
(Skip this if you're using Docker Compose.)

Since the application uses a PostgreSQL database, you will need to have **PostgreSQL** installed (`sudo apt install postgresql libpq-dev`) and running (`sudo service postgresql start`).

> _If you are installing **PostgreSQL** for the first time, a default user `postgres` will be created, and will be locked._
> _You will need to set a password for this user: first run `sudo -u postgres psql template1`, then at the Postgres CLI type `\password`._
> _You will be prompted for the new password twice, after which you can exit with `CTRL-D`._
> _Edit the `pg_hba.conf` file (path depends on your Postgres version, e.g. `/etc/postgresql/18/main/pg_hba.conf`) and change "peer" to "md5" for both the `postgres` user and `all` users:_
> ```diff
> # Database administrative login by Unix domain socket
> -local      all     postgres     peer
> +local      all     postgres     md5
>
> # TYPE  DATABASE        USER            ADDRESS                 METHOD
>
> # "local" is for Unix domain socket connections only
> -local   all             all                                     peer
> +local   all             all                                     md5
> ```
>
> _Restart the **PostgreSQL** service `sudo service postgresql restart` and test that the password is working: `psql -U postgres`._
> _You should be prompted for the password, and it should be accepted as you set it in the previous steps._

Let's create a database user `marriage_booklet` for our application:
```bash
sudo createuser -U postgres -d -e -E -l -P -r -s marriage_booklet
```

You'll be prompted twice for a password for the new user, then you will be prompted for the `postgres` user password.

Let's create environment variables with the database credentials: edit your `~/.bash_profile` or `~/.bashrc` and add these lines at the end:
```bash
export MARRIAGE_BOOKLET_DATABASE_USER="marriage_booklet"
export MARRIAGE_BOOKLET_DATABASE_PASSWORD="[password-here]"
```

Close your terminal and open a new terminal for the environment variable to be picked up.

### Install Ruby

The first thing you'll need is the correct version of Ruby. We track this in the
`.ruby-version` file, and tools like [rbenv](https://github.com/rbenv/rbenv) can
use that file to switch to the correct version.

We recommend installing [rbenv](https://github.com/rbenv/rbenv) and using it to
install the correct version. Installation instructions can be found in the rbenv
README. An example is included here also. If you already have `rbenv` installed
you can skip ahead to [Test for the correct version of ruby](#test-for-the-correct-version-of-ruby).

***

_An example installation for Ubuntu in a WSL2 instance on Windows, using **rbenv-installer**:_
```bash
~$ curl -fsSL https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer | bash
~$ nano ~/.bashrc
```
_Paste this at the end of the .bashrc file:_
```bash
eval "$($HOME/.rbenv/bin/rbenv init - bash)"
```
_(`CTRL-O` to save and `CTRL-X` to exit, if using **nano**.)_

_Close the terminal window and open a new instance, so that the **PATH** variable is reinstantiated._
_Verify the state of the installation:_
```bash
~$ curl -fsSL https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-doctor | bash
```

_You should now be able to install the ruby version specified in `.ruby-version`:_
```bash
~$ rbenv install
```
_(If this results in an error "No acceptable C compiler found in PATH", you must install **build-essential** and other necessary dependencies:_
```bash
~$ sudo apt update
~$ sudo apt install build-essential libssl-dev zlib1g-dev libsqlite3-dev
```
_Then try `rbenv install` again.)_

***

##### Test for the correct version of ruby

Now, running `ruby --version` from within the application directory should show a version matching what's in `.ruby-version`.
You probably won't be able to run the `rails` command yet, until you have installed the rails gem. However we use **bundler** to manage our ruby gems, so you will have to continue through the next two steps before being able to check your `rails --version`.

### Install Bundler

We use [Bundler](https://bundler.io/) to manage our ruby gems. You'll probably
need to install this gem. If you used rbenv to install Ruby, you should be able
to run `gem install bundler` without sudo and bundler should be installed to the
correct location.

### Install ruby gem dependencies

After Bundler is installed, you can use it to install our dependencies with
`bundle install`. Our dependencies are tracked in `Gemfile` and `Gemfile.lock`.

(Make sure you are in the project directory, wherever you cloned your fork to,
for example `~/development/marriage-booklet/`.)

Note that any time the `Gemfile` is updated with new dependencies,
`bundle install` will need to be run again to install the new dependencies.

### Check your environment

You should now be able to see the version of rails when running `bundle exec rails --version`.

Since the **rails** gem is made available through **bundler**, it needs to be invoked with `bundle exec`. However you should also be able to invoke `rails --version` directly, seeing that a rails binstub has been included in the `bin` folder.

You can check your rails environment with `bundle exec rails about`.

### Load the database schema
Run `bundle exec rails db:setup`. This will create the `development` and `test` databases and load the current `schema`.

### Check NodeJS environment

With Rails 7, Node.js isn't strictly required for running the application. It may be needed for the `i18n-js` CLI commands such as `i18n export` or `i18n lint:translations`. For this reason we have kept the `.nvmrc` and `.node-version` files in the repository, so that if you need to use these commands you can install and automatically use a recent version of Node.js (we suggest using `nvm` to install and automatically switch to the version indicated in these files).

### Compile assets
Assets for the application (CSS and images) may need to be precompiled in order for the test environment to work correctly:
```bash
bundle exec rails assets:precompile
```

### Run the App

After all dependencies are installed with Bundler,
you can run the app in development mode with `bin/dev`.
This uses [Foreman](https://github.com/ddollar/foreman) to start both the Rails server and the Tailwind CSS watcher concurrently (as defined in `Procfile.dev`).

Alternatively, you can run just the Rails server with `bundle exec rails server`, but CSS changes won't be automatically recompiled.

In order for live reloading to work, you will need to have Redis running (either via Docker Compose or `redis-server`).

Once the server is running, you can open it in a browser at <http://127.0.0.1:3000> (or <http://localhost:3000>).

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[Home]]  |  [[2 Contributing a patch]]       |
