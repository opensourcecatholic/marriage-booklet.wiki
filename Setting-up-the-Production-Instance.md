Here are some notes on the steps I had to take to get the production environment on https://marriagebooklet.bibleget.io up and running.

1) Clone the github repo to the website directory and initialize the rails app:
   ```bash
   cd /var/www/vhosts/bibleget.io/marriagebooklet.bibleget.io
   git clone git@github.com:opensourcecatholic/marriage-booklet.git .
   bundle
   ```

2) Run `rails assets:precompile` to compile the Tailwind CSS stylesheet and other assets into `public/assets/`. Since I'm not running as root, I had to make sure the system user was in the same group as the application (i.e. `psaserv`), and recursively give group write permissions to the `public` folder: `sudo chmod -R g+w public`. After that, assets were compiled successfully.

3) Make sure the `tmp/cache` folder and the `public/assets` folder both have the correct permissions.

4) `secret_key_base` needs to be set for production, run `rake secret` then copy the last line of output and paste it into an environment variable `SECRET_KEY_BASE` in the Plesk interface (see for example [incomplete response from application from nginx passenger](https://stackoverflow.com/questions/29241053/incomplete-response-received-from-application-from-nginx-passenger))

5) If the database schema has been changed, run `bin/rails db:migrate RAILS_ENV=production`. (This requires correct permissions on the database, and the `MARRIAGE_BOOKLET_DATABASE_USER` and `MARRIAGE_BOOKLET_DATABASE_PASSWORD` environment variables to be set for the PostgreSQL connection.)

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[4 How tos]]  |  [[Home]]       |
