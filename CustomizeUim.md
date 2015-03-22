# How to customize uim

You can customize the behavior of uim in 2 ways.

* GUI tool (uim-pref-gtk, uim-pref-qt or uim-pref-qt4)
* editing ~/.uim

uim-pref-* write the configuration into ~/.uim.d/customs/.  ~/.uim overrides it. If you use uim-pref-*, make sure the contents of ~/.uim doesn't conflict with ~/.uim.d/customs/.

# Warning

* enable-lazy-loading?
* enabled-im-list
* installed-im-module-list 

Don't overwrite these variables in ~/.uim. Please change their values with uim-pref-* or by editing modules.scm directly.