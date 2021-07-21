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

**HINT**: we have added the `i18n-js` gem and relative yarn package so that `I18n.t` is available on the javascript side also! Be careful not to hard-code strings into javascript either, go ahead and i18n strings in javascript. Running `i18n-tasks missing` or `add-missing` will pick up the translation keys in javascript also!

**IMPORTANT**  Every time translations are completed and pulled in from the weblate server, it's probably a good idea to update the `app/javascript/src/translation.js` file used by `i18n-js` by issuing `bundle exec rails i18n:js:export`. Don't forget to _**add**_, _**commit**_, and _**push**_! (You might want to do this on a feature branch so you can turn it into a Pull Request!). This might however not even be necessary, as it seems that the `app/javascript/src/translation.js` file is updated automatically when `locale` files are updated.


|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[2 Contributing a patch]]  |  [[4 How tos]]       |
