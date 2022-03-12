## Settings

You can easily create site-wide settings, that users will be able to change via the interface. To create a new setting, just add a key/value pair under `settings` in `data.json`, for example:

`"website_tagline": "Not Just Another Wordpress site"`

Note that currently all settings will appear as a single-line input field in the interface.

Some settings come pre-configured with the CMS:

* **site_title** - (optional) The website's title
* **preview_url** - (optional) Link to the live site. Shown when the user clicks the "view site"-button. Leave empty if you don't want the "view site" button to show.
* **image_width** - (required for image upload) Width that images should be resized to. The aspect ratio of the original image is preserved
* **gallery_image_width** - (required for image upload) Width that gallery images should be resized to. The aspect ratio of the original image is preserved

## UI settings

Unlike the site-wide settings above, the UI settings can not be edited by the user. You can edit them directly in `data.json` > `ui_settings`.

* **add_category** - Defines if the user is allowed to add new categories (Boolean)
* **delete_category** - Defines if the user is allowed to delete categories (Boolean)
* **image_title**: - Defines if gallery images can have a title (Boolean)
* **saving_duration** - Defines for how long the saving-spinner should be shown after pressing "save". This can be useful if publishing your site involves Git integration and/or a build step. Set it to the average time a each build step takes. Default 2000 (ms)

