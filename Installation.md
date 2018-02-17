* Extract the downloaded archive into Roundcube’s plugin directory `<roundcube>/plugins/` and rename it to `ffbookmarks`.
* copy config.inc.php.dist to `config.inc.php`
* change `$config['bookmarks_path']` to the folder where your exported Firefox bookmarks file is saved. You can use %u for the Roundcube username.
* change `$config['bookmarks_filename']` to the filename of the bookmarks file.
* Activate the plugin in /config/config.inc.php in the way that you add it to the active plugins array, like `$config['plugins'] = array('ffbookmarks');`