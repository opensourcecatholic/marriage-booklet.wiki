# Table of Contents

* [How to add javascript for a single view](#how-to-add-javascript-for-a-single-view)
* [How to add a stylesheet for a specific resource](#how-to-add-a-stylesheet-for-a-specific-resource)

### How to add javascript for a single view

With Rails 7 and ImportMap, javascript is organized using Stimulus controllers. Instead of creating separate pack files per view (as was done with webpack), you create Stimulus controllers that are automatically loaded.

To add javascript behavior to a specific view:

1. Create a Stimulus controller at `app/javascript/controllers/myview_controller.js`:

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() {
    // This runs when an element with data-controller="myview" is connected to the DOM
    console.log("Hello from myview controller!")
  }
}
```

2. Attach the controller to the relevant element in your view (`app/views/pages/myview.html.erb`):

```erb
<div data-controller="myview">
  <!-- your content here -->
</div>
```

Stimulus controllers in `app/javascript/controllers/` are automatically registered via the `controllers/index.js` manifest file.

For more information, see the [Stimulus documentation](https://stimulus.hotwired.dev/).

### How to add a stylesheet for a specific resource

With the current setup using the `tailwindcss-rails` gem, Tailwind CSS utility classes are used directly in HTML templates instead of writing custom CSS per resource.

If you need custom styles beyond Tailwind utilities, you can add them to `app/assets/stylesheets/application.tailwind.css` using Tailwind's `@layer` directives:

```css
@layer components {
  .project-card {
    @apply rounded-lg shadow-md p-4 bg-white;
  }
}
```

These styles will be compiled by the Tailwind CSS standalone binary and served via the asset pipeline.

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[3 Handling i18n]]  |  [[5 How to recreate the rails app]]       |
