Here are some notes on the steps I had to take to get the production environment on https://marriagebooklet.bibleget.io up and running.

1) I had to run `rails assets:precompile` so that the `application.css` from `app/assets/stylesheets` would get compiled to `public/assets/` (at least I think that's how that works? without this step I was still getting an error that **application.css** was missing from the asset pipeline)
2) Now that webpack has been included, I also need to create the `public/packs` folder and give it the correct permissions, so that `rails assets:precompile` would be able to successfully compile assets into the `public/packs` folder
3) Make sure the `tmp/cache` folder and the `public/assets` folder both have the correct permissions
4) `secret_key_base` needs to be set for production, run `rake secret` then copy the last line of output and paste it into an environment variable `SECRET_KEY_BASE` in the Plesk interface (see for example https://stackoverflow.com/questions/29241053/incomplete-response-received-from-application-from-nginx-passenger)

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[4 How tos]]  |  [[Home]]       |
