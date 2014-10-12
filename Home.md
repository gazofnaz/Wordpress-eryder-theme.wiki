# Welcome to the Wordpress-eryder-theme wiki!

For now, it's a place to store admin/db operation steps, to allow for easy replication across environments.

1. Update **wp-config.php** with the correct DB credentials
1. Go to **Appearance -> Themes -> eryder -> Activate**
1. Go to **Appearance -> Menus-> New Menu "Main" -> Add Some Pages -> Save**
1. Download **http://wordpress.org/plugins/types/**. Extract & Copy to **/wp-content/plugins/**
1. Go to **Plugins -> Installed Plugins -> Types -> Activate**
1. Create custom field
    1. Go to **Types**
    1. Group Name: **Image**
    1. **New Custom Field**
    1. Type **Image**
    1. Name: **Post Image**
    1. Slug: **post-image**
    1. Check "Allow multiple instances of this field"
