The Plugin and Theme tabs both work similarly.  

Assuming you have plugin or theme updates enabled, you may choose which plugin or theme to receive updates on.

## Individual Updates - Plugins
In general, you should leave plugin and theme updates on, but it is up to your discretion whether to turn them on/off selectively.

A common use-case is a custom plugin that is written for a client.  If this plugin happens to have the same slug as a WordPress.org plugin, you might see an update notice.  A solution here would be to disable updates on this plugin.

Another common use-case is the modification of a WordPress.org plugin.  Rather than bump the version number to prevent updates, you can choose to disable this item.

## Individual Updates - Themes

Just like with plugins, you can select which themes to allow/disallow updates on.  If you happen to modify a parent theme (hosted on WordPress.org or elsewhere), you definitely don't want your changes overridden on an update.  In this case, it makes sense to disable updates on this theme.

However, a best practice when modifying a theme is to create a child-theme.  Please strongly consider this approach when modifying a theme.

== Automatic Updates - Plugins and Themes

In the <a href="https://github.com/disableupdatespluginproject/Easy-Updates-Manager/wiki/2-General-Settings">General Tab</a> you can configure automatic updates for plugins and themes.

You can turn these globally on or off.  You can also select "Individual", which will enable a few options on the Plugins and Themes tabs.

When automatic updates for plugins and themes can be selected individually, you can now select which plugins and themes to automatically update.

For example, you can enable automatic theme updates for the Genesis framework (a common premium parent theme framework).  For plugins, you can enable automatic updates for plugins you may trust or that seem to deliver a lot of updates.

Automatic updates are a powerful feature, but you should only enable automatic updates on assets you trust.
