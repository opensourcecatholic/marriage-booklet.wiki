Seeing it's a kind of a tricky setup to handle, here are some notes on how webpack is setup and why, for current and future reference.

This page can be updated (or archived and a new page created) as things evolve in the webpack / node ecosystem.

# Current state as of July 2021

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
* move app/assets/stylesheets to app/javascript/stylesheets ([PR #52](https://github.com/opensourcecatholic/marriage-booklet/pull/52))
* `assets pipeline` vs `webpack` ([Issue #57](https://github.com/opensourcecatholic/marriage-booklet/issues/57))

## Versions and configurations

Based on the information from the above literature, we can come to these conclusions for our setup:

1. `webpacker v5` is not compatible with `webpack v5`
   * Compatibility with `webpack v5` is being introduced in `webpacker v6` which is not yet stable.
   * Probably best to stick for now with the latest stable version of `webpacker v5.4.0` (and this is what [David Teren did too](https://dev.to/davidteren/getting-started-with-rails-6-1-tailwindcss-jit-webpacker-postcss-8-25g7))
   * In that case, latest possible version of webpack that we can use is `webpack 4.46.0` released [Jan 11 2021](https://github.com/webpack/webpack/releases?after=v5.20.2)
   * Latest possible version of `webpack-cli` is `4.7.2` (^4.2.0 in package.json results in 4.7.2 in yarn.lock)
   * Latest possible version of `webpack-dev-server` is `3.11..2`

2. Should `webpack-dev-server` be switched out with `webpack-serve`? See @jeffrey.allen.lewis's blogpost on medium.com from June 2018, and see [webpacker PR #2783](https://github.com/rails/webpacker/pull/2783) which will probably be released in a next version of webpacker (patch v5.4.0 it manually?)

**`package.json`**:

```bash
webpack "^4.46.0"
webpack-cli "^4.7.2"
webpack-dev-server@^3.11.2:
```

**Patch webpacker**: https://github.com/rails/webpacker/issues/1295#issuecomment-756027589
