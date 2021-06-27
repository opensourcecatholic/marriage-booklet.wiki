### How to add javascript for a single view
Javascript that is served for the whole application can be found in `app/javascript/packs/application.js`.
However you might not want all javascript to be served for the whole application,
sometimes you will want some javascript for a single view.
It's as simple as adding the javascript file to `app/javascript/packs/` (let's say `app/javascript/packs/myview.js`),
then add a tag for it in the view using `javascript_pack_tag` (recommended at the bottom of the view file),
for example in `app/views/pages/myview.html.erb` you would put this at the bottom:

```ruby
<%= javascript_pack_tag 'myview' %>
```
