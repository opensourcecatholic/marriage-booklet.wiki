> **ARCHIVED**: This page documents the original Rails 6.1 + Webpacker setup and is kept for historical reference only. The application has since been migrated to Rails 7 with ImportMap and Tailwind CSS (via the `tailwindcss-rails` gem). For the current setup, see [[5b How to create the Rails 7 App]].

1. [Prepare the Database](#prepare-the-database)
2. [Initialize the rails app](#initialize-the-rails-app)
3. [Create the Home page](#create-the-home-page)
4. [Import the Tailwind css framework](#import-the-tailwind-css-framework)
5. [Import jQuery and Fontawesome](#import-jquery-and-fontawesome)
6. [Enable I18n](#enable-i18n)
7. [Enable i18n-js](#enable-i18n-js)
8. [Scaffold our resources](#scaffold-our-resources)
9. [Set up optional user login](#set-up-optional-user-login)
10. [Create custom i18n-tasks scanner](#create-custom-i18n-tasks-scanner)
11. [Fix the tests](#fix-the-tests)

### Prepare the Database

You will need to have **PostgreSQL** >= v9.3 installed (`sudo apt install postgresql libpq-dev`) and running (`sudo service postgresql start`). If you prefer to use a docker container, rather than install postgresql directly on your system, skip ahead to [Initialize the rails app](#initialize-the-rails-app) and make sure you follow the steps to setup the docker container from there.

> _If you are installing **PostgreSQL** for the first time, a default user `postgres` will be created, and will be locked._
> _You will need to set a password for this user: first run `sudo -u postgres psql template1`, then at the Postgres CLI type `\password`._
> _You will be prompted for the new password twice, after which you can exit with `CTRL-D`._
> _Edit the `pg_hba.conf` file (path `/etc/postgresql/12/main/pg_hba.conf`, according to your Postgres version) and change "peer" to "md5" for both the `postgres` user and `all` users:_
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
You should then see something like this:
```sql
SELECT pg_catalog.set_config('search_path', '', false);
CREATE ROLE marriage_booklet PASSWORD '[password-hash-here]' SUPERUSER CREATEDB CREATEROLE INHERIT LOGIN;
```

Test that you can log into the **PostgreSQL CLI** as the new user: `psql -U marriage_booklet template1`.

Let's create an environment variable with the database password: edit your `~/.bash_profile` or `~/.bashrc` and add these lines at the end:
```bash
export MARRIAGE_BOOKLET_DATABASE_USER="marriage_booklet"
export MARRIAGE_BOOKLET_DATABASE_PASSWORD="[password-here]"
```

Close your terminal and open a new terminal for the environment variable to be picked up.
Double check that the environment variables are available: 

```bash
echo $MARRIAGE_BOOKLET_DATABASE_USER
echo $MARRIAGE_BOOKLET_DATABASE_PASSWORD
```

### Initialize the rails app

This will take for granted that you have an active ruby environment, for example with `rbenv global 3.0.1`.

You also need to have at least the `rails` gem installed (`gem install rails`).

```console
rails new marriage-booklet --webpacker=erb --skip-sprockets --database=postgresql
```

This creates a rails project, enabling webpack and disabling the traditional rails asset pipeline.

When the project is generated like this, it is not necessary to run `bin/rails g webpacker:install` afterwards.

This will also initialize a `.git` repository, create a `.ruby-version` file and generate a Gemfile.

So basically bundler is already installed and ready to use.

```bash
cd marriage-booklet
```

For first thing let's complete the database setup. If you already have **PostgreSQL** installed and running you can go straight to [Configure the database](#configure-the-database).

***

If you haven't yet installed **PostgreSQL** because you would prefer to use a docker container, do this now:

##### PostgreSQL with Docker
Create this `docker-compose.yml` in your marriage-booklet application folder:

***docker-compose.yml***
```diff
version: '3.3'

services:

  db:
    image: postgres:12
    restart: always
    volumes:
      - /var/run/postgresql:/var/run/postgresql
    environment:
      POSTGRES_DB: marriage_booklet_development
      POSTGRES_USER: ${MARRIAGE_BOOKLET_DATABASE_USER}
      POSTGRES_PASSWORD: ${MARRIAGE_BOOKLET_DATABASE_PASSWORD}
```

Create an `.env` file with these two environment variables that will be used in the Rails `database.yml` in a bit, switching out `[password-here]` with any random password that you would like to use:
```diff
MARRIAGE_BOOKLET_DATABASE_USER="marriage_booklet"
MARRIAGE_BOOKLET_DATABASE_PASSWORD="[password-here]"
```

**CAUTION: do not check the `.env` file into the repository! Let's add it to `.gitignore` to avoid it getting added and pushed.**

Run `docker-compose up` in one terminal window to spin up the **PostgreSQL** instance, which should now be available on the unix socket.

***

##### Configure the database

```console
nano config/database.yml
```

You may find that a username of `marriage_booklet` has been inserted automatically, though it's probably commented out.
Go ahead and uncomment it, you can either leave it as `marriage_booklet` or, even better, use the environment variable we created.
Same goes for the password. You can leave the database names as is.

**/\* config/database.yml \*/**
```diff
development:
  <<: *default
  database: marriage_booklet_development

  # The specified database role being used to connect to postgres.
  # To create additional roles in postgres see `$ createuser --help`.
  # When left blank, postgres will use the default role. This is
  # the same name as the operating system user running Rails.
- #username: marriage_booklet
+ username: <%= ENV['MARRIAGE_BOOKLET_DATABASE_USER'] %>

  # The password associated with the postgres role (username).
- #password:
+ password: <%= ENV['MARRIAGE_BOOKLET_DATABASE_PASSWORD'] %>

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: marriage_booklet_test
+ username: <%= ENV['MARRIAGE_BOOKLET_DATABASE_USER'] %>
+ password: <%= ENV['MARRIAGE_BOOKLET_DATABASE_PASSWORD'] %>

production:
  <<: *default
  database: marriage_booklet_production
- #username: marriage_booklet
- #password:
+ username: <%= ENV['MARRIAGE_BOOKLET_DATABASE_USER'] %>
+ password: <%= ENV['MARRIAGE_BOOKLET_DATABASE_PASSWORD'] %>
```

Now run `bundle exec rails db:create`. This should create the `development` and `test` databases:
```console
Created database 'marriage_booklet_development'
Created database 'marriage_booklet_test'
```

Now let's put all of our needed gems into place.

```bash
nano Gemfile
```

**/\* Gemfile \*/**
```diff
# Use Active Model has_secure_password
-# gem 'bcrypt', '~> 3.1.7'
+ gem 'bcrypt', '~> 3.1'
```
`Ctrl-O` to save and `Ctrl-X` to exit, if using nano.

From now on, when there is diff syntax highlighting, we won't tell you to use `nano` beforehand,
you can just use the editor of your choice.

```console
bundle
```

This will install the bcrypt gem, which will be useful for user accounts and logins.

Let's add some more useful gems:

```console
bundle add 'inline_svg' --version '~> 1.7'
bundle add 'rails-i18n' --version '~> 6.0'
bundle add 'i18n-js' --version '~> 3.8'
bundle add 'i18n-tasks' --version '~> 0.9' --group 'development, test'
```

No need to run `bundle` or `bundle install` after using `bundle add`.

Since we are conservatively using the latest **stable** version of the `webpacker` gem, and not the latest **beta** version, let's patch `lib/webpacker/dev_server_runner.rb` so as to allow us to use the newer `webpack-serve` yarn package instead of the older `webpack-dev-server` yarn package when running the `bin/webpack-dev-server` binstub. This patch will already be applied in the **beta** version but it wasn't applied yet for the last **stable** version, so we can apply it manually:
 
```bash
cd $(rbenv prefix)/lib/ruby/gems/3.0.0/gems/webpacker-5.4.0
curl https://github.com/rails/webpacker/commit/31b7a6f31e38d0d45b0e2ab162f28db1afc5ffac.patch | patch -p1
```

> _This patch might fail on the second file that it patches, this happened to me once, since the `test/dev_server_runner_test.rb` file was slightly different._
> _I generated a new patch which should work for this second file:_
> ```diff
> --- a/test/dev_server_runner_test.rb    2021-07-17 11:55:35.930000000 +0200
> +++ b/test/dev_server_runner_test.rb    2021-07-17 12:00:16.190000000 +0200
> @@ -13,13 +13,13 @@
>    end
> 
>    def test_run_cmd_via_node_modules
> -    cmd = ["#{test_app_path}/node_modules/.bin/webpack-dev-server", "--config", "#{test_app_path}/config/webpack/development.js"]
> +    cmd = ["#{test_app_path}/node_modules/.bin/webpack", "serve", "--config", "#{test_app_path}/config/webpack/development.js"]
> 
>      verify_command(cmd, use_node_modules: true)
>    end
> 
>    def test_run_cmd_via_yarn
> -    cmd = ["yarn", "webpack-dev-server", "--config", "#{test_app_path}/config/webpack/development.js"]
> +    cmd = ["yarn", "webpack", "serve", "--config", "#{test_app_path}/config/webpack/development.js"]
> 
>      verify_command(cmd, use_node_modules: false)
>    end
> ```
> To apply, perhaps save to a file such as `dev-server-runner.patch` and then from the same directory as before run `patch -p1 < dev-server-runner.patch`, or for a such a simple fix just edit the file manually.

Before we start up `bin\webpack-dev-server` let's update `webpack-cli` which will otherwise cause problems if we have patched `lib/webpacker/dev_server_runner.rb` to use the newer `webpack serve`:

**/\* package.json \*/**
```diff
    "turbolinks": "^5.2.0",
    "webpack": "^4.46.0",
-   "webpack-cli": "^3.3.12"
+   "webpack-cli": "^4.2.0"
  },
```

Update the package: `yarn install`.

Now you can start up `bin/webpack-dev-server` in one terminal window and it should compile assets successfully.

Start up `rails server` (or `rails s` for short) in another terminal window and access `localhost:3000`,
you should see the welcome to the rails app page.

Let's also track our node version:

```console
echo "12.22.3" > .node-version
echo "12.22.3" > .nvmrc
```

Let's commit our initial app state to the local git repo:
```console
git add .
git commit -m "create app"
```

### Create the Home page
First of all we need to create the home page. 
For simplicity sake, you can use this ready made patch:
```console
curl https://patch-diff.githubusercontent.com/raw/opensourcecatholic/marriage-booklet/pull/7.patch | git apply
```

But here is what the patch is doing step by step:

**/\* config/routes.rb \*/**
```diff
Rails.application.routes.draw do
  # For details on the DSL available within this file, see https://guides.rubyonrails.org/routing.html
+ root to: 'pages#home'
end
```

Create `app/controllers/pages_controller.rb`:
```console
touch app/controllers/pages_controller.rb
```

**/\* app/controllers/pages_controller.rb \*/**
```diff
+ class PagesController < ApplicationController
+   def home
+   end
+ end
```

**/\* app/views/pages/home.html.erb \*/**
```diff
+ <h1>Hello World!</h1>
```

Now if you spin up the app with `rails server` and access `localhost:3000`,
you should see 'Hello World!'.

Let's commit to the local git repo:
```console
git add .
git commit -m "create homepage"
```

### Import the Tailwind css framework
Other than a PostCSS 7 compatible version of Tailwind, we'll add all of our tailwind related `yarn` packages in one go
```console
yarn add tailwindcss@npm:@tailwindcss/postcss7-compat postcss@^7 autoprefixer@^9 @tailwindcss/typography @tailwindcss/forms @tailwindcss/line-clamp @tailwindcss/aspect-ratio
```

**/\* postcss.config.js \*/**
```diff
module.exports = {
  plugins: [
+   require('tailwindcss'),
    require('postcss-import'),
    require('postcss-flexbugs-fixes'),
    require('postcss-preset-env')({
      autoprefixer: {
        flexbox: 'no-2009'
      },
      stage: 3
    })
  ]
}
```

Initialize the base tailwind configuration:
```console
npx tailwindcss init --full
```

Add the official tailwind plugins:

**/\* tailwind.config.js \*/**
```diff
  plugins: [
+   require('@tailwindcss/forms'),
+   require('@tailwindcss/typography'),
+   require('@tailwindcss/aspect-ratio'),
+   require('@tailwindcss/line-clamp')
  ],
```

Import the tailwind framework into the CSS workflow:
```console
mkdir app/javascript/stylesheets
touch app/javascript/stylesheets/application.scss
```

**/\* app/javascript/stylesheets/application.scss \*/**
```diff
+ @import "tailwindcss/base";
+ @import "tailwindcss/components";
+ @import "tailwindcss/utilities";
```

**/\* app/javascript/packs/application.js \*/**
```diff
// This file is automatically compiled by Webpack, along with any other files
// present in this directory. You're encouraged to place your actual application logic in
// a relevant structure within app/javascript and only use these pack files to reference
// that code so it'll be compiled.

import Rails from "@rails/ujs"
import Turbolinks from "turbolinks"
import * as ActiveStorage from "@rails/activestorage"
import "channels"
+ import "stylesheets/application"

Rails.start()
Turbolinks.start()
ActiveStorage.start()
```

**/\* app/views/layouts/application.html.erb \*/**
```diff
<!DOCTYPE html>
<html>
  <head>
    <title>WeddingBooklet</title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

-   <%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
-   <%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>
+   <%= javascript_packs_with_chunks_tag 'application', 'data-turbolinks-track': 'reload' %>
  </head>

- <body>
+ <body class="bg-black text-blue-400 text-center text-2xl font-sans">
    <%= yield %>
  </body>
</html>
```

And we'll optimize webpacker to split chunks:

**/\* config/webpack/environment.js \*/**
```diff
const { environment } = require('@rails/webpacker')
const erb = require('./loaders/erb')

+ environment.splitChunks()
```
Now you can start up `bin/webpack-dev-server` in one terminal window and it should compile assets successfully.

Start up `rails s` in another terminal window. Now when accessing `localhost:3000`
you should see "Hello World!" with a black background and blue text.

Let's commit to the local git repo:
```console
git add .
git commit -m "import tailwind"
```

### Import jQuery and Fontawesome
```console
yarn add jquery @fortawesome/fontawesome-free
```

**/\* app/javascript/packs/application.js \*/**
```diff
  import "channels"
+ import "@fortawesome/fontawesome-free/css/all"
  import "stylesheets/application"
```

**/\* config/webpack/environment.js \*/**
```diff
const { environment } = require('@rails/webpacker')
const erb = require('./loaders/erb')
+const webpack = require('webpack')

environment.splitChunks()

environment.loaders.prepend('erb', erb)

+environment.plugins.prepend('Provide',
+    new webpack.ProvidePlugin({
+        $: 'jquery/src/jquery',
+        jQuery: 'jquery/src/jquery',
+    })
+)

module.exports = environment
```

Let's test that everything is working:

**/\* app/views/pages/home.html.erb \*/**
```diff
<h1>Hello World!</h1>
+<div class="text-center">
+        <button id="click-me" class="p-5 m-4 text-xl text-green-800 bg-green-200 hover:text-green-900 hover:bg-green-100 font-bold uppercase rounded-md inline-block">
+            <i class="fas fa-hand-point-right  mr-3"></i>Click me!
+        </button>
+</div>
+<%= javascript_packs_with_chunks_tag 'hello_erb' %>
```

**/\* app/javascript/packs/hello_erb.js.erb \*/**
```diff
// Run this example by adding <%%= javascript_pack_tag 'hello_erb' %> to the head of your layout file,
// like app/views/layouts/application.html.erb. Don't forget to uncomment erb tag after adding it to your layout file.

<% name = 'Erb' %>
-console.log('Hello world from <%= name %>');
+jQuery(document).ready(() => {
+    $(document).on('click', '#click-me', () => {
+        console.log('Hello world from <%= name %>');
+        alert('Hello world from <%= name %>!');
+    });
+});
```

Now run `bin/webpack-dev-server` in one window, and `rails s` in another,
and fire up `localhost:3000`. You should now see a green button
with a pointing finger icon (this means **Fontawesome** is working),
and when clicking on the button you should get an alert "Hello World from Erb!",
this means that jQuery is working!

Let's commit to the local git repo:
```console
git add .
git commit -m "import jquery + fontawesome"
```

### Enable I18n
Rails 6 already includes the I18n API at it's core. We have also already added the `rails-i18n` gem and the `i18n-tasks` gem:
* `rails-i18n` provides the basic localization info (such as full and abbreviated names of the days of the week, full and abbreviated names of the months, the order in which ***day***, ***month*** and ***year*** should appear in rails views... basic error messages...) for those locales that have been enabled for the application; the actual translation strings are not in fact included by default in the core of the **Rails I18n API**, and without this gem we would have to manually recreate and translate these strings as found [here](https://github.com/svenfuchs/rails-i18n/tree/master/rails/locale). Without these translation strings, we would easily get errors when opening a view that has a date control in a form, for example.
* `i18n-tasks` provides some useful maintenance scripts, which allow you to, for example, automatically add new translation keys defined in rails views (`erb` files) to the `.yml` translation files in `config/locales`

Let's create an `i18n-tasks` binstub to make life easier:
```bash
bundle binstubs i18n-tasks
```

If after creating the binstub, you still can't issue a command like `i18n-tasks missing`, try issuing `rbenv rehash`. You should then be able to run `i18n-tasks [task]` directly.

Copy the default configuration file for `i18n-tasks`:

```console
cp $(i18n-tasks gem-path)/templates/config/i18n-tasks.yml config/
```

Copy rspec test to test for missing and unused translations as part of the suite (optional):
```console
mkdir spec
cp $(i18n-tasks gem-path)/templates/rspec/i18n_spec.rb spec/
```

Now let's create our base setup and manage our routing.

**/\* app/controllers/application_controller.rb \*/**
```diff
class ApplicationController < ActionController::Base
+  def default_url_options
+    { locale: I18n.locale }
+  end
+
+  around_action :switch_locale
+
+  def switch_locale(&action)
+    locale = params[:locale] || I18n.default_locale
+    I18n.with_locale(locale, &action)
+  end
+
end
```

**/\* config/application.rb \*/**
```diff
    # config.time_zone = "Central Time (US & Canada)"
    # config.eager_load_paths << Rails.root.join("extras")
+ 
+   # Permitted locales available for the application: start with English, Italian and Spanish
+   config.i18n.available_locales = [:en, :it, :es]
+   # Set a default locale as fallback in any case
+   config.i18n.default_locale = :en
  end
end
```

**/\* config/routes.rb \*/**
```diff
Rails.application.routes.draw do
  # For details on the DSL available within this file, see https://guides.rubyonrails.org/routing.html
+  get '/:locale' => 'pages#home'
-  root to: 'pages#home'
+  root to: redirect("/#{I18n.default_locale}"), as: :redirected_root
+
+  scope "/:locale" do
+    root to: 'pages#home'
+    resources :projects
+  end
end
```

**/\* app/views/pages/home.html.erb \*/**
```diff
-<h1>Hello World!</h1>
+<h1><%= t('pages.home.helloWorld') %>!</h1>
<div class="text-center">
        <button id="click-me" class="p-5 m-4 text-xl text-green-800 bg-green-200 hover:text-green-900 hover:bg-green-100 font-bold uppercase rounded-md inline-block">
-            <i class="fas fa-hand-point-right  mr-3"></i>Click me!
+            <i class="fas fa-hand-point-right  mr-3"></i><%= t('pages.home.clickMe') %>
        </button>
</div>
<%= javascript_packs_with_chunks_tag 'hello_erb' %>
```

Let's create translation files for Italian and Spanish:
```console
cp config/locales/en.yml config/locales/es.yml
cp config/locales/en.yml config/locales/it.yml
```

Let's check for the translation keys we added to `home.html.erb`:
```bash
i18n-tasks missing
```

We should get output something like this:
```bash
Missing translations (4) | i18n-tasks v0.9.34
+--------+-----------------------+----------------------------------+
| Locale | Key                   | Value in other locales or source |
+--------+-----------------------+----------------------------------+
|  all   | pages.home.clickMe    | app/views/pages/home.html.erb:4  |
|  all   | pages.home.helloWorld | app/views/pages/home.html.erb:1  |
|   es   | hello                 | en Hello world                   |
|   it   | hello                 | en Hello world                   |
+--------+-----------------------+----------------------------------+
```

Let's add the missing keys to our translation files:
```bash
i18n-tasks add-missing
```

We should see an output similar to the one above, saying instead `Added 8 keys`.

Let's go ahead and translate our strings:

**/\* en.yml \*/**
```diff
---
en:
  hello: Hello world
  pages:
    home:
-     clickMe: Clickme
-     helloWorld: Helloworld
+     clickMe: Click me
+     helloWorld: Hello World
```

**/\* it.yml \*/**
```diff
---
it:
  hello: Hello world
  pages:
    home:
-     clickMe: Click me
-     helloWorld: Hello World
+     clickMe: Cliccami
+     helloWorld: Ciao Mondo
```

**/\* es.yml \*/**
```diff
---
es:
  hello: Hello world
  pages:
    home:
-     clickMe: Click me
-     helloWorld: Hello World
+     clickMe: Haz click en mi
+     helloWorld: Hola Mundo
```

Let's test that everything is working. Run `bin/webpack-dev-server` and `rails s`.

* Opening `localhost:3000/en` in our browser, we should see `Hello World!` and the green button with `Click me!`
* Opening `localhost:3000/es` in our browser, we should see `Hola Mundo!` and the green button with `Haz click en mi!`
* Opening `localhost:3000/it` in our browser, we should see `Ciao Mondo!` and the green button with `Cliccami!`
* Opening `localhost:3000` in our browser should default to English


Let's commit to the local git repo:
```console
git add .
git commit -m "set up i18n"
```

### Enable i18n-js

Now let's deal with the Javascript side of things. We have already added the `i18n-js` gem. Now we need to add the yarn package:
```console
yarn add i18n-js
bundle exec rails generate i18n:js:config
```

This last generator creates a basic configuration file `config/i18n-js.yml`, which just has some comments to give you somewhat of an idea of the parameters that can be used.

**/\* config/i18n-js.yml \*/**
```diff
+translations:
+  - file: "app/javascript/src/translations.js"
+export_i18n_js: false
```

This will prevent an `i18n.js` file from being unnecessarily created at `public/javascript/`. We don't need that, because webpack will take care of serving all of our javascript.

Then we enable the middleware (only for development, not necessary for production):

**/\* config/environments/development.rb \*/**
```diff
  # Uncomment if you wish to allow Action Cable access from any origin.
  # config.action_cable.disable_request_forgery_protection = true
+  config.middleware.use I18n::JS::Middleware
end
```

Let's put the middleware to work and generate the `translations.js` file at `app/javascript/src/` as we instructed it in the `config/i18n-js.yml` file.
```bash
bundle exec rails i18n:js:export
```

**/\* app/javascript/packs/application.js \*/**
```diff
import "@fortawesome/fontawesome-free/css/all"
+import('i18n-js').then(({default: I18n}) => {
+    try {
+      if (typeof window.I18n.defaultLocale === "string") {
+        I18n.defaultLocale = window.I18n.defaultLocale
+      }
+    } catch (e) {
+      // Do nothing
+    }
+    try {
+      if (typeof window.I18n.locale === "string") {
+        I18n.locale = window.I18n.locale
+      }
+    } catch (e) {
+      // Do nothing
+    }
+    window.I18n = I18n
+})
+import('src/translations').then(() => {
+    window.I18n.translations = I18n.translations;
+    console.log(I18n.t('pages.home.helloWorldFrom', { name: 'Application JS' }));
+    console.log(window.I18n.t('pages.home.helloWorldFrom', { name: 'Application JS' }));
+})
```

_NOTE : The reason we have all this is because the locale is not automatically passed from the rails backend to javascript._
_I wasn't having much luck at accomplishing this until I found [i18n-js issue #603](https://github.com/fnando/i18n-js/issues/603) that mentions this same problem and sends to [i18n-js issue #581](https://github.com/fnando/i18n-js/issues/581#issuecomment-686863166) for a possible solution._
_After some trial and error, I found a situation that we can work with. But if this can be made better, by all means let me know._

**/\* app/views/layout/application.html.erb \*/**
```diff
    <%= stylesheet_packs_with_chunks_tag 'application', 'data-turbolinks-track': 'reload' %>
+   <script>
+     (function(I18n) {
+       I18n.defaultLocale = "<%= I18n.default_locale %>";
+       I18n.locale = "<%= I18n.locale.to_s %>";
+     }(this.I18n = {}))
+   </script>
    <%= javascript_packs_with_chunks_tag 'application', 'data-turbolinks-track': 'reload' %>
```

Now the `I18n` object is available in a browser console, and `I18n.translations` is correctly loaded with the translation strings.
The `console.log` in `application.js` under `import('src/translations')` correctly prints the message in Italian when accessing `localhost:3000/it` (after running `i18n-tasks` below).

Let's test with javascript interactions on our home page:

**/\* app/javascript/packs/hello_erb.js.erb \*/**
```diff
<% name = 'Erb' %>
+I18n = window.I18n;
jQuery(document).ready(() => {
    $(document).on('click', '#click-me', () => {
-       console.log('Hello world from <%= name %>');
-       alert('Hello world from <%= name %>!');
+       console.log(I18n.t('pages.home.helloWorldFrom', { name: '<%= name %>' }));
+       alert(I18n.t('pages.home.helloWorldFrom', { name: '<%= name %>' }));
    });
});
```

_Again, we have to deal here with the correct initialization of the I18n object._
_The only way I could get it to pick up the actual locale as set in the URL, was by setting `I18n` to `window.I18n`._
_This isn't even documented in any of the issues / solutions published, I found this by trial and error._
_Perhaps if someone finds a better way we can update this solution,_
_otherwise for now every time we create a new "top level" script (or entrypoint script)_
_we will probably have to set `I18n` to `window.I18n`._

Add the new `pages.home.helloWorldFrom` key to all translation files:
```bash
i18n-tasks add-missing
```

Let's edit our translations:
```diff
--- a/config/locales/en.yml       2021-07-17 22:56:37.448080900 +0200
+++ b/config/locales/en.yml       2021-07-17 22:56:37.448080900 +0200
@@ -5,4 +5,4 @@
     home:
       clickMe: Click me
       helloWorld: Hello World
-      helloWorldFrom: Helloworldfrom
+      helloWorldFrom: Hello World from %{name}!

--- a/config/locales/es.yml       2021-07-17 22:56:46.198080900 +0200
+++ b/config/locales/es.yml       2021-07-17 22:55:36.188080900 +0200
@@ -5,4 +5,4 @@
     home:
       clickMe: Haz click en mi
       helloWorld: Hola Mundo
-      helloWorldFrom: Helloworldfrom
+      helloWorldFrom: Hola Mundo desde %{name}!

--- config/locales/it.yml       2021-07-17 22:56:56.288080900 +0200
+++ config/locales/it.yml       2021-07-17 22:55:43.288080900 +0200
@@ -5,4 +5,4 @@
     home:
       clickMe: Cliccami
       helloWorld: Ciao Mondo
-      helloWorldFrom: Helloworldfrom
+      helloWorldFrom: Ciao Mondo da %{name}!
```

Now spin up `bin/webpack-dev-server` in one terminal, `rails s` in another, access `localhost:3000/es` in a browser and open the browser console.

We should not only see our translated button `Haz click en mi!` but we should also see in our browser console:

```console
hello_erb.js.erb:7 current locale: es, locale: es
application.js:33 Hola Mundo desde Application JS!
application.js:34 Hola Mundo desde Application JS!
```

And now if we click on our button, we should get an alert saying `Hola Mundo desde Erb!`, and we should see in our browser console:

```console
hello_erb.js.erb:9 current locale: es, locale: es
hello_erb.js.erb:10 current locale: es, locale: es
hello_erb.js.erb:11 Hola Mundo desde Erb!
```

Let's commit to the local git repo:
```console
git add .
git commit -m "set up i18n-js"
```

### Scaffold our resources

Each wedding booklet is referred to as a **project**.
Each **project** has:
* a **data model** associated with it
* **views** which contain all the UI (forms, displays, basically the user facing booklet creation process and display of the results)
* **controllers** which contain the application logic for managing the **views** in relation to the **model**
* **routes** which make the views accessible to browser navigation

But first, for added security, we want our resource IDs to be UUIDs (see here for more information: https://pawelurbanek.com/uuid-order-rails).

Let's create the following file:

```bash
touch config/initializers/generators.rb
```

**/\* config/initializers/generators.rb \*/**
```diff
+Rails.application.config.generators do |g|
+  g.orm :active_record, primary_key_type: :uuid
+end
```

Now when we run our scaffolding generators, `ID` fields will automatically be generated as `UUID` fields. And consequently, our resources will be accessed as `localhost:3000/en/projects/b436517a-e294-4211-8312-8576933f2db1` instead of `localhost:3000/en/projects/1`. This can prevent scanning techniques that try to gain access to user's resources / projects by checking one ID at a time starting from 1,2,3 etc.

We also need to enable the `pgcrypto` extension in our **PostgreSQL** instance, which will allow for automatic generation of **UUID**s:

```bash
rails g migration enable_uuid_extension
```

This will create the migration file in the `db/migrate` folder, let's edit it like this:

**/\* ##############_enable_uuid_extension.rb \*/**
```diff
class EnableUuidExtension < ActiveRecord::Migration[6.1]
  def change
+   enable_extension 'pgcrypto' unless extension_enabled?('pgcrypto')
  end
end
```

Now we can generate our Projects scaffolding, together with the User and WeddingPartyMember models:

```bash
bundle exec rails generate scaffold Project liturgy:integer weddingdate:datetime church:string city:string celebrantNamePrefix:string celebrantFirstName:string celebrantLastName:string brideFirstName:string brideLastName:string groomFirstName:string groomLastName:string isSecured:boolean
bundle exec rails generate scaffold WeddingPartyMember firstName:string lastName:string role:integer relationship:integer relationshipTo:string project:references
bundle exec rails generate scaffold User username:string email:string role:integer avatar:string password_digest:string
bundle exec rails generate migration CreateJoinTableProjectsUsers projects users
```

This will create a project resource level stylesheet at `app/assets/stylesheets/projects.css`, as well as a scaffold stylesheet at `app/assets/stylesheets/scaffold.css`. **Wait a minute though!** We're not using the **assets pipeline**, we're using **webpack**! So we need to move the stylesheets:

```bash
mv app/assets/stylesheets/scaffold.css app/javascript/stylesheets/scaffold.scss
mv app/assets/stylesheets/projects.css app/javascript/stylesheets/projects.scss
mv app/assets/stylesheets/users.css app/javascript/stylesheets/users.scss
```
<!-- mv app/assets/stylesheets/weddingpartymembers.css app/javascript/stylesheets/weddingpartymembers.scss -->

And if we decide to use them, we will have to `import` them in an appropriate place (for example, a project level javascript file).

We need to define the relationships in our models, and we'll also define our **ENUM**s while we're at it:

**/\* app/models/project.rb \*/**
```diff
class Project < ApplicationRecord
+  has_and_belongs_to_many :users
+  has_many :wedding_party_members, dependent: :delete_all
+  enum liturgy: { withMass: 0, withoutMass: 1, catholicNonCatholic: 2 }, _prefix: true
end
```

**/\* app/models/user.rb \*/**
```diff
class User < ApplicationRecord
+ has_and_belongs_to_many :projects
+ enum role: { bride: 0, groom: 1, celebrant: 2, guest: 3 }, _prefix: true
+ has_secure_password
end
```

**/\* app/models/wedding_party_member.rb \*/**
```diff
class WeddingPartyMember < ApplicationRecord
  belongs_to :project
+   enum role: { bridesmaid: 0, groomsman: 1, ringbearer: 2, flowergirl: 3, fatherbride: 4, motherbride: 5, fathergroom: 6, mothergroom: 7, bestman: 8, maidofhonor: 9, matronofhonor: 10 }, _prefix: true
+   enum relationship: { undefined: 0, father: 1, mother: 2, grandfather: 3, grandmother: 4, brother: 5, sister: 6, aunt: 7, uncle: 8, cousin: 9, nephew: 10, niece: 11, relative: 12, friend: 13, stepfather: 14, stepmother: 15, stepbrother: 16, stepsister: 17, greatgrandfather: 18, greatgrandmother: 19, greatuncle: 20, greataunt: 21 }, _prefix: true
end
```

**/\* db/migrate/##############_create_join_table_projects_users.rb \*/**
```diff
class CreateJoinTableProjectsUsers < ActiveRecord::Migration[6.1]
  def change
-    create_join_table :projects, :users do |t|
-      # t.index [:project_id, :user_id]
-      # t.index [:user_id, :project_id]
+    create_join_table(:projects, :users, column_options: {type: :uuid}) do |t|
+      t.index [:project_id, :user_id]
+      t.index [:user_id, :project_id]
    end
  end
end
```

**/\* db/migrate/##############_create_projects.rb \*/**
```diff
class CreateProjects < ActiveRecord::Migration[6.1]
  def change
    create_table :projects, id: :uuid do |t|
      t.integer :liturgy
      t.datetime :weddingdate
      t.string :church
      t.string :city
      t.string :celebrantNamePrefix
      t.string :celebrantFirstName
      t.string :celebrantLastName
      t.string :brideFirstName
      t.string :brideLastName
      t.string :groomFirstName
      t.string :groomLastName
-     t.boolean :isSecured
+     t.boolean :isSecured, :null => false, :default => 0
      t.timestamps
    end
  end
end
```

Let's run our migrations, to create the Projects, Users, and WeddingPartyMembers tables:

```bash
bundle exec rails db:migrate RAILS_ENV=development
```

_If the operation is aborted with error `PG::UndefinedFunction: ERROR:  function gen_random_uuid() does not exist`,_
_try renaming `db/migrate/##############_enable_uuid_extension.rb` to `db/migrate/0_enable_uuid_extension.rb`._
_This will ensure that the `enable_uuid_extension` migration is run first._

You should get an output similar to this:

```bash
== 0 EnableUuidExtension: migrating ===========================================
-- extension_enabled?("pgcrypto")
   -> 0.0967s
-- enable_extension("pgcrypto")
   -> 0.1910s
== 0 EnableUuidExtension: migrated (0.2879s) ==================================

== 20210714081351 CreateProjects: migrating ===================================
-- create_table(:projects, {:id=>:uuid})
   -> 0.0691s
== 20210714081351 CreateProjects: migrated (0.0692s) ==========================

== 20210714081408 CreateWeddingPartyMembers: migrating ========================
-- create_table(:wedding_party_members, {:id=>:uuid})
   -> 0.0878s
== 20210714081408 CreateWeddingPartyMembers: migrated (0.0879s) ===============

== 20210714081421 CreateUsers: migrating ======================================
-- create_table(:users, {:id=>:uuid})
   -> 0.0264s
== 20210714081421 CreateUsers: migrated (0.0265s) =============================

== 20210714081430 CreateJoinTableProjectsUsers: migrating =====================
-- create_join_table(:projects, :users)
   -> 0.0258s
== 20210714081430 CreateJoinTableProjectsUsers: migrated (0.0259s) ============
```

Let's change any fields which we defined as enums in our models from **number fields** to translatable **selects**:

***app/views/projects/_form.html.erb***
```diff
-    <%= form.number_field :liturgy %>
+    <%= form.select :liturgy, Project.liturgies.keys.map{ |key, value| [ t("activerecord.attributes.project.liturgy_#{key}"), key] } %>
```

***app/views/users/_form.html.erb***
```diff
-    <%= form.number_field :role %>
+    <%= form.select :role, User.roles.keys.map{ |key, value| [ t("activerecord.attributes.user.role_#{key}"), key ] } %>
```

***app/views/wedding_party_members/_form.html.erb***
```diff
-    <%= form.number_field :role %>
+    <%= form.select :role, WeddingPartyMember.roles.keys.map{ |key, value| [ t("activerecord.attributes.wedding_party_member.role_#{key}"), key ] } %>

-    <%= form.number_field :relationship %>
+    <%= form.select :relationship, WeddingPartyMember.relationships.keys.map{ |key, value| [ t("activerecord.attributes.wedding_party_member.relationship_#{key}"), key ] } %>
```

And commit to our git history:

```bash
git add .
git commit -m "scaffold resources"
```

### Set up optional user login
Let's define some helper functions for determining whether a user is logged in, and if so the current user's information ([refer here](https://dev.to/kjdowns/creating-a-user-login-system-ruby-on-rails-2kl2)):

**/\* app/helpers/application_helper.rb \*/**
```diff
module ApplicationHelper
+   def logged_in?
+       !!session[:user_id]
+   end
+
+   def current_user
+       @current_user ||= User.find_by_id(session[:user_id]) if !!session[:user_id]
+   end
end
```

Let's generate a controller for Sessions:
```bash
bundle exec rails generate controller Sessions
```

**/\* app/controllers/sessions_controller.rb \*/**
```diff
class SessionsController < ApplicationController
+   def create
+       @user = User.where(username: params[:username]).or(User.where(email: params[:username])).first
+       #authenticate user credentials
+       if !!@user && @user.authenticate(params[:password])
+           #set session and redirect on success
+           session[:user_id] = @user.id
+           respond_to do |format|
+               format.html { redirect_to projects_url, notice: "User was successfully logged in as #{@user.username}." }
+               format.json { head :no_content }
+           end
+       else
+           respond_to do |format|
+               #error message on fail
+               message = "Something went wrong! Make sure your username and password are correct."
+               format.html { redirect_to login_url, notice: message }
+               format.json { head :no_content }
+           end
+       end
+   end
+
+   def destroy
+       session.clear
+       respond_to do |format|
+           format.html { redirect_to projects_url, notice: "User was successfully logged out." }
+           format.json { head :no_content }
+       end
+   end
end
```

In order for the `bcrypt` gem / module to do it's magic in hashing passwords, we have to change the `password_digest` field to simply `password`; without this change, the passwords would simply be stored in plain text and login would not work correctly. We also need to introduce **session** logic into our User actions, so that a session will be created when the user is created, and destroyed when the user is destroyed.

**/\* app/controllers/users_controller.rb \*/**
```diff
  def create
    @user = User.new(user_params)

    respond_to do |format|
      if @user.save
-        format.html { redirect_to @user, notice: "User was successfully created." }
-        format.json { render :show, status: :created, location: @user }
+        session[:user_id] = @user.id
+        format.html { redirect_to projects_url, notice: "User was successfully created." }
+        format.json { render :show, status: :created, location: projects_url }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @user.errors, status: :unprocessable_entity }
      end
    end
  end
#[...]
  # PATCH/PUT /users/1 or /users/1.json
  def update
    respond_to do |format|
      if @user.update(user_params)
-        format.html { redirect_to @user, notice: "User was successfully updated." }
-        format.json { render :show, status: :ok, location: @user }
+        format.html { redirect_to projects_url, notice: "User was successfully updated." }
+        format.json { render :show, status: :ok, location: projects_url }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @user.errors, status: :unprocessable_entity }
      end
    end
  end
#[...]
  # DELETE /users/1 or /users/1.json
  def destroy
    @user.destroy
+    session.clear
#[...]
    # Only allow a list of trusted parameters through.
    def user_params
-      params.require(:user).permit(:username, :email, :role, :avatar, :password_digest)
+      params.require(:user).permit(:username, :email, :role, :avatar, :password)
    end
```

And update the **new user** / **update user** form:

**/\* app/views/users/_form.html.erb \*/**
```diff
  <div class="field">
-    <%= form.label :password_digest %>
-    <%= form.password_field :password_digest %>
+    <%= form.label :password %>
+    <%= form.password_field :password %>
  </div>

```

Again, the controller generators will automatically create stylesheets, let's move them for our webpack setup:

```bash
mv app/assets/stylesheets/users.css app/javascript/stylesheets/users.scss
mv app/assets/stylesheets/sessions.css app/javascript/stylesheets/sessions.scss
```

Create a login view:
```bash
touch app/views/sessions/login.html.erb
```

**/\* app/views/sessions/login.html.erb \*/**
```diff
+<p id="notice"><%= notice %></p>
+<div>
+    <h2>Log In</h2>
+    <%= form_with do |form| %>
+        <div class="field">
+            <%= form.label :username %>
+            <%= form.text_field :username %>
+        </div>
+        <div class="field">
+            <%= form.label :password %>
+            <%= form.password_field :password %>
+        </div>
+        <div class="actions">
+            <%= form.submit %>
+        </div>
+    <% end %>
+</div>
+<%= link_to 'Register', new_user_path %>
+<%= link_to 'Home', root_path %>
```

In our routes we have to place `resources :users` within the `/:locale` scope, and create our session login / logout routes:

**/\* config/routes.rb \*/**
```diff
Rails.application.routes.draw do
-  resources :users
-  resources :wedding_party_members
  # For details on the DSL available within this file, see https://guides.rubyonrails.org/routing.html
  get '/:locale' => 'pages#home'
  root to: redirect("/#{I18n.default_locale}"), as: :redirected_root

  scope "/:locale" do
    root to: 'pages#home'
    resources :projects
+    resources :users
+    resources :wedding_party_members
+    get '/login', to: 'sessions#login'
+    post '/login', to: 'sessions#create'
+    post '/logout', to: 'sessions#destroy'
+    get '/logout', to: 'sessions#destroy'
  end
end
```

And let's add some visual feedback which will let us know whether a user is currently logged in or not:

***app/views/layouts/application.html.erb***
```diff
  <body class="bg-black text-blue-400 text-center text-2xl font-sans">
+    <nav class="bg-green-100">
+      <% if logged_in? %>
+        <% case current_user.role.to_sym %>
+        <% when :bride %>
+        <%   icon = "fas fa-female text-red-400" %>
+        <% when :groom %>
+        <%   icon = "fas fa-user-tie text-blue-400" %>
+        <% when :celebrant %>
+        <%   icon = "fas fa-cross text-purple-400" %>
+        <% when :guest %>
+        <%   icon = "fas fa-user-circle text-green-400" %>
+        <% end %>
+        <div><i class="<%= icon %> mr-3"></i><span><%= t('application.welcome') %></span>, <%= current_user.username %></div>
+      <% else %>
+        <div><i class="fas fa-user-alt-slash text-gray-400 mr-3"></i><span><%= t('application.hello') %></span>, <%= t('application.guest') %></div>
+      <% end %>
+    </nav>
    <%= yield %>
  </body>
```

Let's track our progress:
```bash
git add .
git commit -m "create user login and session handling"
```

### Create custom i18n-tasks scanner

Seeing that form labels can be translated by simply adding `activerecord.attributes.[model].[attribute]` keys to our translation files (see [here](https://api.rubyonrails.org/classes/ActionView/Helpers/FormHelper.html#method-i-label)),
let's create a custom scanner for `i18n-tasks` which will detect form labels as created by the **scaffolding generator**,
and add the corresponding keys to our translation files:

```bash
touch lib/tasks/scan_resource_form_labels.rb
```

***lib/tasks/scan_resource_form_labels.rb***
```diff
+require 'i18n/tasks/scanners/file_scanner'
+class ScanResourceFormLabels < I18n::Tasks::Scanners::FileScanner
+  include I18n::Tasks::Scanners::OccurrenceFromPosition
+
+  # @return [Array<[absolute key, Results::Occurrence]>]
+  def scan_file(path)
+    text = read_file(path)
+    text.scan(/^\s*<%= f(?:orm){0,1}.label :(.*) %>$/).map do |attribute|
+      occurrence = occurrence_from_position(
+          path, text, Regexp.last_match.offset(0).first)
+      model = File.dirname(path).split('/').last
+      # p "================"
+      # p model
+      # p attribute
+      # p ["activerecord.attributes.%s.%s" % [model.singularize, attribute.first], occurrence]
+      # p "================"
+      ["activerecord.attributes.%s.%s" % [model.singularize, attribute.first], occurrence]
+    end
+  end
+end
+
+I18n::Tasks.add_scanner 'ScanResourceFormLabels'
```

And let's create another custom scanner for our enum definitions:

***lib/tasks/scan_model_enums.rb***
```diff
+require 'i18n/tasks/scanners/file_scanner'
+class ScanModelEnums < I18n::Tasks::Scanners::FileScanner
+  include I18n::Tasks::Scanners::OccurrenceFromPosition
+
+  # @return [Array<[absolute key, Results::Occurrence]>]
+  def scan_file(path)
+    result = []
+    text = read_file(path)
+  
+    text.scan(/enum\s([a-zA-Z]*?):\s\{(.*)}, _prefix: true$/).each do |prefix, body|
+      occurrence = occurrence_from_position(path, text, 
+                                              Regexp.last_match.offset(0).first)
+  
+      body.scan(/(\w+):/).flatten.each do |attr|
+        model = File.basename(path, ".rb")
+        name = "#{prefix}_#{attr}" 
+        result << ["activerecord.attributes.#{model}.#{name}", occurrence]
+      end
+    end
+    result
+  end
+end
+
+I18n::Tasks.add_scanner 'ScanModelEnums'
```

Then we just need to add the new scanners to the bottom of our `config/i18n-tasks.yml`:
```diff
+<% require './lib/tasks/scan_resource_form_labels.rb' %>
+<% require './lib/tasks/scan_model_enums.rb' %>
```

Now when we run `i18n-tasks missing`, we should get all the keys corresponding to the form labels.

Let's add the keys from our enums and form labels, and track our progress:

```bash
i18n-tasks add-missing
git add .
git commit -m "custom i18n-tasks scanners"
```

### Fix the tests
The scaffolding generators we used will have also created tests, 
to help us make sure that our app behaves the way we want it to.
At this point, these tests don't know about the `locale` parameter
in our URLs. Let's fix that:

***config/environments/test.rb***
```diff
+  routes.default_url_options[:locale]= I18n.default_locale
end
```

We also directed users towards the **Projects** index page after creating their account,
instead of towards a **Users** index page. We need to let the tests know about that too:

***test/controllers/users_controller_test.rb***
```diff
diff --git a/test/controllers/users_controller_test.rb b/test/controllers/users_controller_test.rb
index 02941b8..62dc470 100644
--- a/test/controllers/users_controller_test.rb
+++ b/test/controllers/users_controller_test.rb
@@ -20,7 +20,7 @@ class UsersControllerTest < ActionDispatch::IntegrationTest
       post users_url, params: { user: { avatar: @user.avatar, email: @user.email, password_digest: @user.password_digest, role: @user.role, username: @user.username } }
     end

-    assert_redirected_to user_url(User.last)
+    assert_redirected_to projects_url
   end

   test "should show user" do
@@ -35,7 +35,7 @@ class UsersControllerTest < ActionDispatch::IntegrationTest

   test "should update user" do
     patch user_url(@user), params: { user: { avatar: @user.avatar, email: @user.email, password_digest: @user.password_digest, role: @user.role, username: @user.username } }
-    assert_redirected_to user_url(@user)
+    assert_redirected_to projects_url
   end
```

It also seems that something somewhere is wanting a dependency on the `rexml` gem,
let's keep our tests from complaining by adding the `rexml` gem:

```diff
diff --git a/Gemfile b/Gemfile
index 9603fea..c8b0ad3 100644
--- a/Gemfile
+++ b/Gemfile
@@ -19,6 +19,7 @@ gem 'jbuilder', '~> 2.7'
 # gem 'redis', '~> 4.0'
 # Use Active Model has_secure_password
 gem 'bcrypt', '~> 3.1'
+gem 'rexml', '~> 3.2', '>= 3.2.4'
```

```bash
bundle install
```

### Extra steps

Implement `@fullhuman/postcss-purgecss` to reduce final file size... See:
https://web-crunch.com/posts/how-to-install-tailwind-css-using-ruby-on-rails


|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[4 How tos]]  |  [[6 Webpack setup]]       |
