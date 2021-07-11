## Avoid hard coded strings
Any user-facing string should be wrapped in an `I18n.t` function:
```diff
- <div>Hello world!</div>
+ <div><%= t('hello-world') %></div>
```

When new keys have been created in an `.html.erb` file or similar, 
you could go into each translation file and add them manually:
```
config/locales/en.yml
config/locales/it.yml
config/locales/es.yml
...
```

But we can do better. To make life easier, you can use the [i18n-tasks](https://rubygems.org/gems/i18n-tasks/) gem which has been added to the project.

If for example you run `bundle exec i18n-tasks missing`, you should get a list of the new keys you defined in the `.html.erb` file,
but that have not yet been added to the *config/locales/* files.

If you run `bundle exec i18n-tasks add-missing`, the new keys will be automatically appended to each one of the *config/locale/* files.

Then, once the *config/locale/* files have been committed, pushed, and merged into the project's main branch,
the actual translation process can be handled using the translation server https://translate.johnromanodorazio.com/projects/marriage-booklet/ .
This [Weblate](https://weblate.org/) based translation server will automatically pick up any changes made to the `.yml` translation files in the project's `main` branch, and will push translations made on the translation server to a `weblate` branch. These can then be checked before merging back to the `main` branch.

**HINT**: we have added a binstub for i18n-tasks using `bundle binstubs i18n-tasks` and checked it into the repo. So now you don't have to run `bundle exec i18n-tasks _task_` each time, you can simply run `i18n-tasks _task_`.

**IMPORTANT**  Every time translations are completed and pulled in from the weblate server, it's probably a good idea to update the `app/packs/src/translation.js` file used by `i18n-js` by issuing `bundle exec rails i18n:js:export`. Don't forget to _**add**_, _**commit**_, and _**push**_! (You might want to do this on a feature branch so you can turn it into a Pull Request!)

--------

In order to be able to access the Rails I18n API from javascript, I added the `i18n-js` gem to the Gemfile and ran `bundle install`.

I also ran `yarn add i18n-js`.

I generated the basic configuration file with `bundle exec rails generate i18n:js:config`. This creates `config/i18n-js.yml`, though it's pretty empty, it just has some comments to give you somewhat of an idea.

I added this to the `config/i18n-js.yml`:

```yml
translations:
  - file: "app/packs/src/translations.js"
export_i18n_js: false
```

This will prevent an `i18n.js` file from being unnecessarily created at `public/javascript/`. We don't need that, because webpack will take care of serving all of our javascript.

Then I enabled the middleware in `config/application.rb`:

```diff
config.i18n.default_locale = :en
+ config.middleware.use I18n::JS::Middleware
```

Then I ran `bundle exec rails i18n:js:export`, which activates the middleware and generates the `translation.js` file at `app/packs/src/` as we instructed it in the `config/i18n-js.yml` file.

Then in `app/javascript/packs/application.js` I added:

```diff
import "@fortawesome/fontawesome-free/css/all"
import 'jquery-ujs'
+ import I18n from 'i18n-js'
+ window.I18n = I18n
```

And in `app/views/layout/application.html.erb` I added:
```diff
    <%= yield %>
+   <script>
+     I18n.translations = <%== I18n::JS.filtered_translations.to_json %>;
+   </script>
```

Now the `I18n` object is available in a browser console, and `I18n.translations` is correctly loaded with the translation strings.


|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[2 Contributing a patch]]  |  [[4 How tos]]       |
