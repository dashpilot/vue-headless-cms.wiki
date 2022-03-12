## Settings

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

