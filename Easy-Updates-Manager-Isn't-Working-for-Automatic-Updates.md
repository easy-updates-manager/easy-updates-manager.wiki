##  Where are you hosted?

When leaving a support ticket, please let us know where you're hosted. A common culprit is GoDaddy.

##  Check your wp-config.php file

Using an FTP program or C-Panel file editor, locate your `wp-config.php` file. The file is usually at the very front of your WordPress installation.

If you find the line `define('AUTOMATIC_UPDATER_DISABLED', true);`, remove it and try the `Force Updates` button in the Advanced section of the Easy Updates Manager settings.

If Force Updates works, then the plugin/WordPress will check for automatic updates every twelve hours from then on out.

##  Cron Issues

WordPress has three main cron processes that need to run for automatic updates.

IF automatic updates aren't working and you've tried everything, it may simply be a cron issue.

Check your `wp-config.php` file for this constant: `define( 'DISABLE_WP_CRON', true );`

If that is in there, WordPress will no longer update by itself unless you have set up a crontab to ping `wp-cron.php` directly.

##  Still can't update?

Please leave a support ticket and be as detailed as possible. Do NOT post the contents of your `wp-config.php` file in the support forums as this will leave you open to hacking.

https://wordpress.org/support/plugin/stops-core-theme-and-plugin-updates