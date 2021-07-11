1. [Initialize the rails app](#initialize-the-rails-app)
2. [Create the Home page](#create-the-home-page)
3. [Import the Tailwind css framework](#import-the-tailwind-css-framework)
4. [Import jQuery and Fontawesome](#import-jquery-and-fontawesome)
5. [Enable I18n](#enable-i18n)
6. [Create the Projects scaffolding](#create-the-projects-scaffolding)

### Initialize the rails app

This will take for granted that you have an active ruby environment, for example with 'rbenv global 3.0.1'.

You also need to have at least the 'rails' gem installed ('gem install rails').

```bash
$ rails new marriage-booklet --webpacker=erb --skip-sprockets
```

This creates a rails project, enabling webpack and disabling the traditional rails asset pipeline.

When the project is generated like this, it is not necessary to run `bin/rails g webpacker:install` afterwards.

This will also initialize a .git repository, create a .ruby-version file and generate a Gemfile.

So basically bundler is already installed and ready to use.

```bash
$ cd marriage-booklet
$ nano Gemfile
```

```diff
/* Gemfile */
# Use Active Model has_secure_password
-# gem 'bcrypt', '~> 3.1.7'
+ gem 'bcrypt', '~> 3.1.7'
```
`Ctrl-O` to save and `Ctrl-X` to exit, if using nano.

```bash
$ bundle
```

This will install the bcrypt gem, which will be useful for user accounts and logins.

Let's add some more useful gems:

```bash
$ bundle add 'inline_svg' --version '~> 1.7'
$ bundle add 'i18n-js' --version '~> 3.8'
$ bundle add 'i18n-tasks' --version '~> 0.9' --group 'development, test'
```

No need to run `bundle` or `bundle install` after using `bundle add`.

Now if you spin up with `rails server` (or `rails s` for short) and access `localhost:3000`,
you should see the welcome to the rails app page.

Let's also track our node version:

```bash
$ echo "12.22.3" > .node-version
$ echo "12.22.3" > .nvmrc
```

Let's commit our initial app state to the local git repo:
```bash
$ git add .
$ git commit -m "create app"
```

### Create the Home page
First of all we need to create the home page:

```diff
#config/routes.rb
Rails.application.routes.draw do
  # For details on the DSL available within this file, see https://guides.rubyonrails.org/routing.html
+ root to: 'pages#home'
end
```

```bash
$ touch app/controllers/pages_controller.rb
$ nano app/controllers/pages_controller.rb
```

```diff
#app/controllers/pages_controller.rb
+ class PagesController < ApplicationController
+   def home
+   end
+ end
```

```diff
#app/views/pages/home.html.erb
+ <h1>Hello World!</h1>
```

For simplicity sake, you could just do this:
```bash
$ curl https://patch-diff.githubusercontent.com/raw/opensourcecatholic/marriage-booklet/pull/7.patch | git apply
$ git add .
$ git commit -m "add home page"
```

Now if you spin up the app with `rails server` and access `localhost:3000`,
you should see 'Hello World!'.

Let's commit to the local git repo:
```bash
$ git add .
$ git commit -m "create homepage"
```

### Import the Tailwind css framework
Other than a PostCSS 7 compatible version of Tailwind, we'll add all of our `yarn` packages in one go
```bash
$ yarn add tailwindcss@npm:@tailwindcss/postcss7-compat postcss@^7 autoprefixer@^9 @tailwindcss/typography @tailwindcss/forms @tailwindcss/line-clamp @tailwindcss/aspect-ratio
$ nano postcss.config.js
```

```diff
#postcss.config.js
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
```bash
$ npx tailwindcss init --full
```

Add the official tailwind plugins:

```bash
$ nano tailwind.config.js
```

```diff
/* tailwind.config.js */
  plugins: [
+   require('@tailwindcss/forms'),
+   require('@tailwindcss/typography'),
+   require('@tailwindcss/aspect-ratio'),
+   require('@tailwindcss/line-clamp')
  ],
```

Import the tailwind framework into the CSS workflow:
```bash
$ mkdir app/javascript/stylesheets
$ nano app/javascript/stylesheets/application.scss
```

```diff
/* app/javascript/stylesheets/application.scss */
+ @import "tailwindcss/base";
+ @import "tailwindcss/components";
+ @import "tailwindcss/utilities";
```

```diff
/* app/javascript/packs/application.js */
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

```diff
/* app/views/layouts/application.html.erb */
<!DOCTYPE html>
<html>
  <head>
    <title>WeddingBooklet</title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

-   <%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
+   <%= stylesheet_packs_with_chunks_tag 'application', 'data-turbolinks-track': 'reload' %>
    <%= javascript_packs_with_chunks_tag 'application', 'data-turbolinks-track': 'reload' %>
  </head>

- <body>
+ <body class="bg-black text-white text-center text-2xl font-sans">
    <%= yield %>
  </body>
</html>
```

Now you can start up `bin/webpack-dev-server` in one terminal window, it should compile successfully,
and then start up `rails s` in another terminal window. Now when accessing `localhost:3000`
you should see "Hello World!" with a black background and white text.

Let's commit to the local git repo:
```bash
$ git add .
$ git commit -m "import tailwind"
```

### Import jQuery and Fontawesome
```bash
$ yarn add jquery @fortawesome/fontawesome-free
$ nano app/javascript/packs/application.js
```

```diff
/* app/javascript/packs/application.js */
  import "channels"
+ import "@fortawesome/fontawesome-free/css/all"
  import "stylesheets/application"
```

```bash
$ nano config/webpack/environment.js
```

```diff
/* config/webpack.environment.js */
const { environment } = require('@rails/webpacker')
const erb = require('./loaders/erb')

+const webpack = require('webpack')
+environment.plugins.prepend('Provide',
+    new webpack.ProvidePlugin({
+        $: 'jquery/src/jquery',
+        jQuery: 'jquery/src/jquery',
+    })
+)

environment.loaders.prepend('erb', erb)
module.exports = environment
```

Let's test that everything is working:
```bash
$ nano app/views/pages/home.html.erb
```

**home.html.erb**
```diff
<h1>Hello World!</h1>
+<div class="text-center">
+        <button id="#click-me" class="p-5 m-4 text-xl text-green-800 bg-green-200 hover:text-green-900 hover:bg-green-100 font-bold uppercase rounded-md inline-block">
+            <i class="fas fa-hand-point-right  mr-3"></i>Click me!
+        </button>
+</div>
+<%= javascript_packs_with_chunks_tag 'hello_erb' %>
```

```bash
$ nano app/javascript/packs/hello_erb.js.erb
```

**app/javascript/packs/hello_erb.js.erb**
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
```bash
$ git add .
$ git commit -m "import jquery + fontawesome"
```

### Enable I18n
We have already added the `i18n-js` gem. Now we need to add the yarn package:
```bash
$ yarn add i18n-js
```

### Create the Projects scaffolding

Each wedding booklet is referred to as a **project**.
Each **project** has:
* a **data model** associated with it
* **views** which contain all the UI (forms, displays, basically the user facing booklet creation process and display of the results)
* **controllers** which contain the application logic for managing the **views** in relation to the **model** (? did I get that right?)
* **routes** which make the views accessible to browser navigation

```bash
$ bundle exec rails generate scaffold Project liturgy:integer weddingdate:datetime church:string city:string celebrantNamePrefix:string celebrantFirstName:string celebrantLastName:string brideFirstName:string brideLastName:string groomFirstName:string groomLastName:string
$ bundle exec rails db:migrate RAILS_ENV=development
```


|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[4 How tos]]  |  [[6 Webpack setup]]       |
