## Avoid hard coded strings
Any user-facing string should be wrapped in an `I18n.t` function:
```diff
- <div>Hello world!</div>
+ <div><%= t('hello-world') %></div>
```

When new keys have been created in an `.html.erb` file or similar, 
you can either add them manually to the locale files one by one:
```
config/locales/en.yml
config/locales/it.yml
config/locales/es.yml
...
```

Or, to make life easier, you can use the *i18n-tasks* gem which has been added to the project.

If for example you run `bundle exec i18n-tasks missing`, you should get a list of the new keys you defined in the `.html.erb` file,
but that have not yet been added to the *config/locales/* files.

If you run `bundle exec i18n-tasks add-missing`, the new keys will be automatically appended to each one of the *config/locale/* files.

Then, once the *config/locale/* files have been committed, pushed, and merged into the project's main branch,
the actual translation process can be handled using the translation server https://translate.johnromanodorazio.com/projects/marriage-booklet/ .
This **Weblate** based translation server will automatically pick up any changes made to the `.yml` translation files in the project's `main` branch, and will push translations made on the translation server to a `weblate` branch. These can then be checked before merging back to the `main` branch.

**HINT**: if you would like to use `i18n-tasks` directly without `bundle exec i18n-tasks`, run `bundle binstubs i18n-tasks`. This will create a `/bin/i18n-tasks` executable which is a wrapper for `bundle exec i18n-tasks`.

--------

In order to be able to access the Rails I18n API from javascript, I added the `i18n-js` gem to the Gemfile and ran `bundle install`.

I also ran `yarn add i18n-js`.

However, since we use webpacker, in order to succeed in importing `i18n-js`, we have to route it through an `index.js.erb` file, which means that we have to enable `erb` files on webpacker. (Got the idea from [this gist](https://gist.github.com/bazzel/ecdff4718962e57c2d5569cf01d332fe) seeing it wasn't working when just following the instructions in the [README for the source code of the gem](https://github.com/fnando/i18n-js).)

So I also ran `bundle exec rails webpacker:install:erb`.

Then I created `app\javascript\i18n-js\index.js.erb` with these contents:

```ruby
import I18n from "i18n-js"
/* rails-erb-loader-dependencies ./../config/locales/*/
I18n.translations = <%= I18n::JS.filtered_translations.to_json %>;
export default I18n
```

Then in `app/javascript/packs/application.js` I added this line:

```javascript
import I18n from 'i18n-js/index.js.erb'
console.log(I18n.t('hello'));
```

And now I see in the console:
```console
[missing "en.hello" translation]  application.js 5
```

Which means it is working.

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[2 Contributing a patch]]  |  [[4 How tos]]       |
