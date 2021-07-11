# Table of Contents

* [How to add javascript for a single view](#how-to-add-javascript-for-a-single-view)
* [How to add a stylesheet for a specific resource](#how-to-add-a-stylesheet-for-a-specific-resource)
* [How the basic project was created](#how-the-basic-project-was-created)
* [How the Home page was created](#how-the-home-page-was-created)
* [How the Tailwind css framework was added](#how-the-tailwind-css-framework-was-added)
* [How the Project scaffolding was created](#how-the-project-scaffolding-views-controllers-routes-models-was-created)

### How to add javascript for a single view
Javascript that is served for the whole application can be found in `app/javascript/packs/application.js`.
However you might not want all javascript to be served for the whole application,
sometimes you will want some javascript for a single view.
It's as simple as adding the javascript file to `app/javascript/packs/` (let's say `app/javascript/packs/myview.js`),
then add a tag for it in the view using `javascript_pack_tag` (recommended at the bottom of the view file),
for example in `app/views/pages/myview.html.erb` you would put this at the bottom:

```ruby
<%= javascript_packs_with_chunks_tag 'myview' %>
```

### How to add a stylesheet for a specific resource

With the traditional rails **asset pipeline**, scaffolding a new resource with a scaffolding generator
will automatically create a `.css` (or `.scss`) file that applies to that specific resource,
under `app/assets/stylesheets`. For example, when scaffolding the `projects` resource,
`app/assets/stylesheets/projects.scss` was created.

However, seeing we are using **`webpack`** for our assets, _how do we create a stylesheet for a specific resource now?_

### How the basic project was created

Since we use bundler, we don't use the `--webpack` option when creating the project.
Instead we add the `webpacker` gem to the gemfile.

```bash
#taking for granted you have an active ruby environment, for example with 'rbenv global 3.0.1'
#you also need to have at least the 'rails' gem installed ('gem install rails')
$ rails new marriage-booklet
#this will also initialize a .git repository, create a .ruby-version file and generate a Gemfile
#so bundler is already installed and ready to use
$ cd marriage-booklet
$ nano Gemfile
#uncomment bcrypt, will be useful for creating user logins
```

<!--
```bash
$ rails new marriage-booklet --webpacker=erb --skip-sprockets
```
This creates a rails project, enabling webpack and disabling the traditional rails asset pipeline.
When the project is generated like this, it is not necessary to run `bin/rails g webpacker:install` afterwards.
-->

```diff
#Gemfile
---
+# Transpile app-like JavaScript. Read more: https://github.com/rails/webpacker
+gem 'webpacker', github: 'rails/webpacker', ref: 'b6c2180'
---
```
`Ctrl-O` to save and `Ctrl-X` to exit, if using nano.

Then:
```bash
$ bundle
$ bundle exec rails webpacker:install:erb
```
Adding `:erb` onto the end will not only enable `webpack`, but will enable you to sprinkle erb templating into javascript files
and still let them be picked up by `webpacker`.

We also add some more useful gems:
```bash
$ bundle add 'inline_svg' --version '~> 1.7'
$ bundle add 'i18n-js' --version '~> 3.8'
$ bundle add 'i18n-tasks' --version '~> 0.9' --group 'development, test'
```

Now if you spin up with `rails server` or `rails s` and access `localhost:3000`,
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

### How the Home page was created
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

### How the Tailwind css framework was added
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
+ <body class="bg-black text-white font-sans">
    <%= yield %>
  </body>
</html>
```

Now you can start up `bin/webpack-dev-server` in one terminal window, it should compile successfully,
and then start up `rails s` in another terminal window. Now when accessing `localhost:3000`
you should see "Hello World!" with a black background and white text.

Import jQuery and Fontawesome:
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


### How the Project scaffolding (views, controllers, routes, models) was created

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
|      [[3 Handling i18n]]  |  [[Setting up the production instance]]       |
