> **ARCHIVED**: Webpack has been completely removed from the project. The application now uses Rails 7 with ImportMap for JavaScript and the `tailwindcss-rails` gem for CSS. Node.js/npm/yarn are no longer required for development. This page is kept for historical reference only.

---

Seeing it's a kind of a tricky setup to handle, here are some notes on how webpack was setup and why, for historical reference.

This page is archived as the project has moved past the webpack / node ecosystem.

# Current state as of July 2021

* [Useful literature](#useful-literature)
* [Versions and configurations](#versions-and-configurations)
* [Actual setup](#actual-setup)
* [Current problems to solve](#current-problems-to-solve)
* [Attempts to solve problem 1](#attempts-to-solve-problem-1)

## Useful literature

### Sources
* https://github.com/rails/webpacker#readme -> current stable version of gem = [v5.4.0](https://rubygems.org/gems/webpacker)
* https://github.com/webpack/webpack#readme -> current stable version on NPM = [v5.44.0](https://npmjs.com/package/webpack)
* https://www.npmjs.com/package/webpack-dev-server -> current stable version on NPM v3.11.2
* https://www.npmjs.com/package/webpack-cli -> current stable version on NPM v4.7.2
* https://www.npmjs.com/package/webpack-plugin-serve -> current stable version on NPM v1.4.1
* https://www.npmjs.com/package/webpack-serve -> current stable version on NPM v4.0.0
* https://www.npmjs.com/package/webpack-nano -> current stable version on NPM v1.1.1

### Blog posts
* May 16 2018 : https://medium.com/rubyinside/hot-module-reloading-with-webpacker-b663643a60b1
* June 19 2018 : https://medium.com/@jeffrey.allen.lewis/development-servers-compared-webpack-dev-server-vs-webpack-serve-no-its-not-missing-an-r-745fc5f78c0a
* May 19 2020 : https://mariochavez.io/desarrollo/2020/05/19/from-the-asset-pipeline-to-webpack/
* July 9 2020: https://andre.arko.net/2020/07/09/rails-6-with-webpack-in-appassets-and-no-sprockets/
* June 17 2021 : https://dev.to/davidteren/getting-started-with-rails-6-1-tailwindcss-jit-webpacker-postcss-8-25g7


### Issues from the source repos and Stackoverflow
* webpacker support for webpack v4 : https://github.com/rails/webpacker/issues/1295#issuecomment-846858970
* Error "The command moved into a separate package: @webpack-cli/serve" : https://stackoverflow.com/a/64947711/394921
* Webpacker 6.x - Compatibility with Webpack 5 : https://github.com/rails/webpacker/issues/2757
* rails/webpacker merge is not a function : https://github.com/rails/webpacker/issues/2984

### Issues and PR's in the repo
* Add Tailwind CSS ([PR #16](https://github.com/opensourcecatholic/marriage-booklet/pull/16))
* enable hot module reloading ([Issue #21](https://github.com/opensourcecatholic/marriage-booklet/issues/21))
* enable hot module reloading ([PR #18](https://github.com/opensourcecatholic/marriage-booklet/pull/58))
* where and how to serve or include stylesheets with webpacker [PR #50](https://github.com/opensourcecatholic/marriage-booklet/pull/50)
* move app/assets/stylesheets to app/javascript/stylesheets ([PR #52](https://github.com/opensourcecatholic/marriage-booklet/pull/52)) (which however becomes `app/packs/entrypoints` and `app/packs/stylesheets` in Webpacker vs with Webpack v5)
* `assets pipeline` vs `webpack` ([Issue #57](https://github.com/opensourcecatholic/marriage-booklet/issues/57))

## Versions and configurations

Based on the information from the above literature, we could come to these conclusions for our setup:

1. `webpacker v5` is not compatible with `webpack v5`
   * Compatibility with `webpack v5` is being introduced in `webpacker v6` which is not yet stable.
   * Probably best to stick for now with the latest stable version of `webpacker v5.4.0` (and this is what [David Teren did too](https://dev.to/davidteren/getting-started-with-rails-6-1-tailwindcss-jit-webpacker-postcss-8-25g7))
   * In that case, latest possible version of webpack that we can use is `webpack 4.46.0` released [Jan 11 2021](https://github.com/webpack/webpack/releases?after=v5.20.2)
   * Latest possible version of `webpack-cli` is `4.7.2` (^4.2.0 in package.json results in 4.7.2 in yarn.lock)
   * Latest possible version of `webpack-dev-server` is `3.11.2`

2. Should `webpack-dev-server` be switched out with `webpack-serve`? See @jeffrey.allen.lewis's blogpost on medium.com from June 2018, and see [webpacker PR #2783](https://github.com/rails/webpacker/pull/2783) which will probably be released in a next version of webpacker (patch v5.4.0 it manually?)

## Actual setup

However, after still running into some problems, I decided to try going beyond David Teren's blog, and checking out Webpacker v6:

1. Add to the Gemfile `gem 'webpacker', github: 'rails/webpacker', ref: '863e07b'` (which is the [ref that corresponds to v6.0.0.beta.7](https://github.com/rails/webpacker/tree/v6.0.0.beta.7))
2. `bundle exec rails webpacker:install` . This will create the following directory tree, as per the latest [Webpacker README](https://github.com/rails/webpacker#usage):
   
   ```
   app/packs:
     ├── entrypoints:
     │   # Only Webpack entry files here
     │   └── application.js
     │   └── application.css
     └── src:
     │   └── my_component.js
     └── stylesheets:
     │   └── my_styles.css
     └── images:
         └── logo.svg
   ```

   The official [Webpacker README](https://github.com/rails/webpacker#readme) says you can import `merge` from `@rails/webpacker` in say `config/webpacker/base.js` so as to create custom configurations. (`base.js` is basically the equivalent of what was `environment.js` in previous setups, and the equivalent of `webpack.config.js`). The default configuration which is passed to `base.js` is generated by `config/webpacker.yml`.

   However importing `merge` from `@rails/webpacker` was giving me an error, but I found from [Webpacker Issue #2984](https://github.com/rails/webpacker/issues/2984#issuecomment-857010732) that there is a workaround by requiring `merge` separately:

   ```js
   const { webpackConfig } = require('@rails/webpacker')
   const { merge } = require('webpack-merge')
   
   const customConfig = {
     resolve: {
       extensions: ['.css']
     }
   }
   
   module.exports = merge(webpackConfig, customConfig)
   ```

   I found that this custom configuration, with `extensions: ['.css']` was necessary in order for `fontawesome` to be loaded and compiled correctly. If I tried adding the `extensions` directive to `webpacker.yml` instead (according to [this blog post](https://rossta.net/blog/how-to-use-webpacker-yml.html#extensions) it would seem possible to add this directive to `webpacker.yml`), they weren't being picked up (console logging the webpack configuration showed no extensions defined, and fontawesome was tripping up on assets compile; when instead defining extensions in `config/webpack/base.js` as per the code above, console loggind the webpack configuration showed the extensions, and fontawesome compiled just fine).
   
   Webpacker 6 is compatible with Webpack v5. Now I might not have followed a canonical order in the setup, there was a lot of trial and error. So I had done some `yarn remove`ing and `yarn add`ing before and after running `bundle exec rails webpacker:install`. So I'm not sure now what did what, to get to the point I'm at. In any case I enabled webpack v5 in `package.json` where I now have:
   
   **`package.json`**:
   ```json
      {
     "dependencies": {
       [...]
       "webpack": "^5.11.0",
       "webpack-cli": "^4.2.0"
     },
     "devDependencies": {
       "@webpack-cli/serve": "^1.5.1",
       "webpack-dev-server": "^3.11.2",
       "webpack-nano": "^1.1.1",
       "webpack-plugin-serve": "^1.4.1"
     },
   ```
   
   I had also removed `webpack-dev-server` so as to use the newer `webpack-serve`. Seeing that the README for `webpack-serve` on NPM suggested to use `webpack-plugin-serve` with `webpack-nano`, I wounded up doing `yarn add --dev webpack-plugin-server webpack-nano`.
   
   But I'm not sure why `webpack-dev-server` is still in there? Maybe it was added back in by `bundle exec rails webpacker:install`? What are we using in the end, `webpack-dev-server` or `webpack-serve`? Maybe we can get rid of it again?
   
   Webpacker does ship it's own `bin/webpack-dev-server` binstub, [as per the README](https://github.com/rails/webpacker#development).
   
   At one point I had manually patched webpacker so that it would be compatible with the newer `webpack-serve` instead of the older `webpack-dev-server`, you can find the patch here: https://github.com/rails/webpacker/pull/2783/files (is this still required for webpacker v6.0.0.beta.7, or has it already been merged? I would say, it's no longer necessary and it's already in the lastest versions, because the patch was merged to `main` on November 19 2020 whereas `v6.0.0.beta.7` was tagged and released on April 22 2021). I got the original idea to apply this patch after getting the error `The CLI moved into a separate package: webpack-cli. Please install 'webpack-cli' in addition to webpack itself to use the CLI`. Searching for an answer brought me to [Webpacker Issue #1295](https://github.com/rails/webpacker/issues/1295#issuecomment-756027589) which offered the patch as a solution.
   
3. In order to get assets to compile correctly, without errors, I had to disable sprockets completely. So I had to remove anything that might have invoked sprockets in any way. After trial and error and reading blog posts and repo issues and stackoverflow posts, I wound up:
   * removing `sass-rails` from the Gemfile
   * commenting out `require "sprockets/railtie"` in `config/application.rb`
   * commenting out any and all references to `config.assets` in `config/environments/development.rb` and `config/environments/production.rb`
   * completely removing `config/initializers/assets.rb`
   * after moving all `js` and `css` and `scss` to the new webpack packs directory tree, I completely remove `app/assets`

4. Since anything in the `app/packs/entrypoints` directory will be considered it's own entrypoint, I wound up removing the `import 'application.scss'` from `application.js`, since `application.scss` will be it's own entrypoint, and `css` will be compiled in it's own tree compared to the `js` entrypoints.

5. If there were any `javascript_packs_with_chunks_tag` helpers, these had to be changed back to `javascript_pack_tag`, and same for **stylesheet** helpers, because with Webpacker v6 + Webpack v5 the `with_chunks` was removed and is handled automatically for what I can gather.

## Current problems to solve

As is atm, running `bin/webpack-dev-server` successfully starts the **devServer** on port 3035

Running `bundle exec rails server` in another terminal window successfully loads the application at **localhost:3000**, and assets are viewed correctly. Every time a page is accessed, you can see the asset compilation successful in the **devServer** terminal window.

However there are a few problems:

#### 1. ERROR in Conflict: Multiple assets emit different content to the same filename js/.br
   Running `bundle exec rails webpacker:compile` results in multiple such errors like this. Seeing the `.br` extension in all these errors tells me that **brotli compression** is somehow involved in this. 
   * does it have to do with `application.scss` and `application.js` having the same name? Perhaps we need to implement a loader to account for this, see for example the webpack page about [advanced / multiple entrypoint setups](https://webpack.js.org/guides/entry-advanced/).
     
     :x: _see [Attempts to solve problem 1](#attempts-to-solve-problem-1) below_
   * [This issue](https://github.com/webpack-contrib/compression-webpack-plugin/issues/245) might not be the same problem but could give a little bit of insight into the situation, for example using the directive `deleteOriginalAssets`. Do we need to implement this directive for production / testing?
   * [This issue with pretty much the same error](https://github.com/webpack/webpack/issues/12463) also shows using a loader such as `mini-css-extract-plugin`, perhaps we need to implement this?
     
     :x: _I don't think this is the case actually, see [Attempts to solve problem 1](#attempts-to-solve-problem-1) below_

#### 2. Uncaught TypeError: __webpack_require__.r is not a function
   When accessing the home page, there are no console errors. However, when clicking on "Get Started" which takes us to `projects/new`, we get this console error:
   ```console
   Uncaught TypeError: __webpack_require__.r is not a function
       at Object../app/packs/entrypoints/application.js (application-58b85550e45f37423b6c.js:67)
       at __webpack_require__ (bootstrap:24)
       at __webpack_exec__ (application-58b85550e45f37423b6c.js:110)
       at application-58b85550e45f37423b6c.js:111
       at Function.__webpack_require__.O (chunk loaded:25)
       at application-58b85550e45f37423b6c.js:112
       at webpackJsonpCallback (jsonp chunk loading:522)
       at Array.forEach (<anonymous>)
       at jsonp chunk loading:535
       at jsonp chunk loading:536
   ./app/packs/entrypoints/application.js @ application-58b85550e45f37423b6c.js:67
   __webpack_require__ @ bootstrap:24
   __webpack_exec__ @ application-58b85550e45f37423b6c.js:110
   (anonymous) @ application-58b85550e45f37423b6c.js:111
   __webpack_require__.O @ chunk loaded:25
   (anonymous) @ application-58b85550e45f37423b6c.js:112
   webpackJsonpCallback @ jsonp chunk loading:522
   (anonymous) @ jsonp chunk loading:535
   (anonymous) @ jsonp chunk loading:536
   (anonymous) @ startup:1
   ```
#### 3. Cannot access image resources in rails views
   According to the [webpacker README](https://github.com/rails/webpacker#usage),
   > If you want to link a static asset for `<img />` tag, you can use the `asset_pack_path` helper:
   > ```ruby
   > <img src="<%= asset_pack_path 'images/logo.svg' %>" />
   > ```
   > Or use the dedicated helper:
   > ```ruby
   > <%= image_pack_tag 'application.png', size: '16x10', alt: 'Edit Entry' %>
   > <%= image_pack_tag 'picture.png', srcset: { 'picture-2x.png' => '2x' } %>
   > ```
   However, this does not seem to be working. The `inline-svg` gem should provide a similar `inline_svg_pack_tag(file_name, options={})`, which does not succeed in inlining `app/packs/images/cover.svg` with:
   ```ruby
   <%= inline_svg_pack_tag("cover.svg", class: "mx-auto", style: "max-height: 90vh; filter: drop-shadow( 4px 2px 3px rgba(0, 0, 0, 0.3));") %>
   ```
   In the page source I see:
   ```ruby
   <svg><!-- SVG file not found: 'cover.svg' --></svg>
   ```
   _(Or `SVG file not found: 'images/cover.svg'`, `SVG file not found: 'media/images/cover.svg'`, etc. when trying these different paths)_
   
   Trying to use `image_pack_tag` is no different:
   ```ruby
   <img src="<%= asset_pack_path 'images/cover.svg' %>" class="mx-auto" style="max-height: 90vh; filter: drop-shadow( 4px 2px 3px rgba(0, 0, 0, 0.3));" />
   ```
   Results in a fatal error being generated `Webpacker::Manifest::MissingEntryError in Pages#home`
   > `Webpacker can't find images/cover.svg in /home/johnrdorazio/development/marriage-booklet/public/packs/manifest.json.`
   
   Others seem to have had similar problems, which they seem to have found workarounds for: https://github.com/rails/webpacker/issues/2144

   However these workarounds don't seem to be working now? I've tried pretty much all of them with every combination I could conceive.
   
   Perhaps we could consider keeping the assets pipeline for **image** assets? Then we have to re-enable sprockets, and see if there are still some issues there.

## Attempts to solve problem 1

* Following the instructions on the webpack page about [advanced / multiple entrypoint setups](https://webpack.js.org/guides/entry-advanced/) does not fix the problem, it kind of adds to it. I wound up getting this error in **devServer**:
  ```
  ERROR in ./app/packs/entrypoints/application.scss
  Module build failed (from ./node_modules/mini-css-extract-plugin/dist/loader.js):
  ModuleBuildError: Module build failed (from ./node_modules/sass-loader/dist/cjs.js):
  SassError: expected "{".
  ```
  And from [this issue](https://github.com/webpack-contrib/sass-loader/issues/867#issuecomment-791556705) I find that webpacker should be already handling the `.css|.scss` loading, so by adding the configuration to `base.js` you're simply duplicating and creating problems.