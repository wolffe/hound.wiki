Welcome to the Hound wiki!

Hound is a lite, flat-file, PHP-based content management system. It uses `.txt` files.

# Installation

Modify `.htaccess` and (optionally) add the folder name as below:

    RewriteRule ^([^?]*)$ /subfolder/index.php [NC,L,QSA]

Set the required parameters in `config.php` file located in the root folder:

    $password = 'adminpassword';
    $path = '/subfolder/';
    $urlwebsite = 'https://www.example.com';

Set permissions (chmod) to 755 for `site` and `files` folders (inherit/recursive)

# Features

* Super fast
* Full HTML5 support
* No database (MySQL) required
* Media library
* Optimized for search engines
* Integrated template editor

# Pages

The pages are stored in the `/site/pages/` folder and are called with prefix `page-SLUG.txt`.

Slug: unique name for page
Title: Title of page
Content: HTML content
Meta.title: SEO meta title
Meta.description: SEO meta description
Template: name of `file.php` in the `/template/` folder

# Menu

The menu items are stored in `/site/pages/` and are called with prefix `menu-ITEM.txt`. The fields are:

Order: Order in menu
Item: Menu item
Link: Absolute link

# Templates

The templates folders are stored in `/site/templates/`. The available placeholder tags are:

[@meta.title]
[@meta.description]
[@urlwebsite]
[@menu]
[@title]
[@content]
[@slogan]

# Template tags (PHP)

Page templates can call partial templates, such as header, footer or sidebar, using:

    <?php include get_theme_directory('header.php'); ?>

and by specifying the template filename.
