#Plugins Support
##How do they work?
Plugins are able to add functionality to any page of Cyber Works as well as change the look and design and add more features. They work by having files which are injected into other files and overwriting existing pages, this makes it easier for developers as they only need to add in the files that they need.
##Structure
Below is the standard structure for plugins using all of the available features, you can find the plugin at `link soon`. All of the below files and folders are optional except `plugin.json`.

    .
    ├── assets
    │   ├── scripts.js
    │   └── style.css
    ├── init.php
    ├── lang
    │   ├── lang.en.php
    │   └── module.php
    ├── nav.php
    ├── pageRules.php
    ├── plugin.json
    ├── settings.php
    └── views
        ├── editPlayer.php
        └── messages.php
##Plugin json
This plugin file MUST be included in every plugin for the system to recognise it. Below is an example with all required tags (As Cyber Works is in Alpha these might change join our dev list http://eepurl.com/broEiv to keep upto date)

    {
      "name": "SQL Smart Phone", //Plugin name pretty simple
      "version": 0.1, //What version your plugin is currently, required for auto updating.
      "description": "A simple default plugin to add support for the popular Altis Life script", //A nice small description (Might be removed)
      "author": "Sam Collins", // Who made it, I hope it was you
      "defaultSettings": { //The settings that are created and deleted
        "messageOverview": true //All options here will make a variable $settings['name'] they will also be removed when the plugin is deactivated.
      }
    }
###Page Rules
To make your own page rules you need to follow the below example to use our custom page routeing. Be aware it gives priority to later entries to a plugin starting with Z might override an entry with the name starting with A)

    if ($currentPage == 'messages') {
        if ($_SESSION['permissions']['view']['messages']) { //Makes sure the user has permission
            if ($query) { //If there are 2 levels of url (Example: panel.com/players/234)  
                $search = $url['path'][SUB_LEVEL + 1]; // Get the query
            }
            logAction($_SESSION['user_name'], $lang['visited'] . " '" . $currentPage . "'", 1); //Logs
            $page = "plugins/SQLPhone/views/messages.php"; //Sets page to location in your plugin files
        }
    }
###Init File
If `init.php` exists then this code will run near the top of every page when it is navigated to.
###Navigation Bar
The file `nav.php` is added to every navigation bar and most should check first if `$_SESSION['dbid']` is set.
The example element html is below:

    <li>
        <a href="<?php echo BASE_URL ?>messages">
            <i class="fa fa-fw fa-mobile"></i>
            <span><?php echo $lang['messages']; ?></span>
        </a>
    </li>
###Assets
Here you can add your own assets `script.js` files and `style.css` will both be allowed here and automatically added to all pages. It is also recommended you include any images in this file.

##That's all!
I hope you use our plugin system well and it is easy to use remember, if you need help just use the CyberByte contact form on our website.