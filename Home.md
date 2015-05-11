# Setup guide for eryder Site

For now, it's a place to store admin/db operation steps, to allow for easy replication across environments.

## Install WP
1. Follow this guide: http://code.tutsplus.com/articles/download-and-install-wordpress-via-the-shell-over-ssh~~wp-24403
1. `cd <site>/wp-content/`
1. `git clone git@github.com:gazofnaz/Wordpress-eryder-theme.git themes/eryder`
1. create database called eryder

## Static File Changes
1. Update **wp-config.php** with the correct DB credentials
1. ~~Download **http://wordpress.org/plugins/types/**. Extract & Copy to **/wp-content/plugins/**~~
1. ~~Download **https://github.com/twittem/wp-bootstrap-navwalker/blob/master/wp_bootstrap_navwalker.php**. Copy to theme directory~~

## wp-admin Setting Changes
1. Go to **Appearance -> Themes -> eryder -> Activate**
1. Go to **Appearance -> Menus-> New Menu "Primary" -> Add Some Pages -> Save**
1. Go to **Manage Locations -> Primary -> Primary**
1. ~~Go to **Plugins -> Installed Plugins -> Types -> Activate**~~
1. Go to **Settings -> Reading. ** Set static front page - **Home**


## Create Posts/Pages
1. Go to **Pages -> Add New**
1. Title: `Home`
1. Body text: `<h2 style="text-align: center;"><a href="mailto:info@elspethryder.com">info@elspethryder.com</a></h2>`
1. Add large image to body text. Give class `img-responsive`

~~## Custom Field Settings~~
~~1. Create custom field~~
    1. ~~Go to **Types**~~
    1. ~~Group Name: **Image**v
    1. ~~**New Custom Field**~~
    1. ~~Type **Image**~~
    1. ~~Name: **Post Image**v
    1. ~~Slug: **post-image**~~
    1. ~~Check "Allow multiple instances of this field"~~

## Create Categories
1. Create Categories
    1. Go to **Posts -> Categories**
    1. Add New Category
        1. `Work, work, All work`
        1. `Artwork, artwork, Parent: Work, Art work`
        1. `Production Design, production, Parent: Work, Film, TV & Theatre Work`
        1. `Fine Art, fineart, Parent: Work, Fine Art Work`
        1. `Design, design, Parent: Work, Design & Illustration`

## Permalinks
1. Go to Settings -> Permalinks
1. Select "Post Name"
1. Save Changes