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

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[3 Handling i18n]]  |  [[Setting up the production instance]]       |
