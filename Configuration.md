Vue Headless CMS is highly configurable, so you can easily tailor it to your particular needs. Most configuration options can be set by simply editing `public/data.json`.

## Content types

Each category in the CMS can have its own content type (and corresponding input form). To create a new content type, create a new object under `content_types` where each _key_ is the name of the field, and the _value_ is the field type, e.g.:

```
{
"title": "text",
"body": "richtext",
"main_image": "image"
}
```
If you use an `underscore` in the field name, it becomes a `space` in the CMS. So `main_image` in the example above becomes `main image` in the interface.

### Available field types

* **text** - normal input field
* **richtext** - rich text editor
* **image** - single image input. Images will be automatically resized to the size defined in `settings.image_width` in data.json.
* **gallery** - image gallery (with reorder and delete). Images will be automatically resized to the size defined in `settings.gallery_width` in data.json.
* **switch** - a true/false switch

### Special fields

Each post should at least have a `title`-field, and preferably a `body` as well, as these two fields are shown in the navbar. The CMS automatically generates a slug based on the title field.

If you define a `draft` field with a type of `switch` (`"draft": "switch"`), the post will be shown as a draft in the interface.

## User-editable settings

Some settings can be edited by the user through the CMS. These settings are defined under `settings` in `data.json`. Currently these settings are:

* **site_title** - The website's title
* **preview_url** - Link to the live site. Shown when the user clicks the "view site"-button. Leave empty if you don't want the "view site" button to show.
* **image_width** - Width that images should be resized to. The aspect ratio of the original image is preserved
* **gallery_image_width** - Width that gallery images should be resized to. The aspect ratio of the original image is preserved

You can also add your own user-editable settings, and they will automatically show up in the CMS. For example:

`"website_tagline": "Not Just Another Wordpress site"`

## UI settings

These settings can only be edited in `data.json`

* **add_category** - Defines if the user is allowed to add new categories (Boolean)
* **delete_category** - Defines if the user is allowed to delete categories (Boolean)
* **image_title**: - Defines if gallery images can have a title (Boolean)
* **saving_duration** - Defines for how long the saving-spinner should be shown after pressing "save". This can be useful if publishing your site involves Git integration and/or a build step. Set it to the average time a each build step takes. Default 2000 (ms)

