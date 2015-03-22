## Toolbar ##

### uim-toolbar-gtk
### uim-toolbar-gtk3

![](http://wiki.uim.googlecode.com/git/images/uim-toolbar-gtk3.png)

Toolbar for indicating, switching the state of input methods and launching helper tools (You can also launch helper tools with right click) implemented in GTK+.

### uim-toolbar-gtk-systray

![](http://wiki.uim.googlecode.com/git/images/uim-toolbar-gtk3-systray.png)

A systray icon type of uim-toolbar.

### uim-toolbar-applet

![](http://wiki.uim.googlecode.com/git/images/uim-toolbar-applet.png)

A GNOME applet type of uim-toolbar.

### uim-toolbar-qt
### uim-toolbar-qt4

![](http://wiki.uim.googlecode.com/git/images/uim-toolbar-qt4.png)

Qt version of uim-toolbar.

To build tools for Qt, you need to build uim using "--with-qt4" or "--with-qt" configure option.

### uim_panelapplet

A KDE3 applet type of uim-toolbar.

### plasma_applet_uim

![](http://wiki.uim.googlecode.com/git/images/plasma_applet_uim.png)

A KDE4 applet type of uim-toolbar.

## Preference Tool

### uim-pref-gtk
### uim-pref-gtk3
### uim-pref-qt
### uim-pref-qt4

![](http://wiki.uim.googlecode.com/git/images/uim-pref-gtk3.png)

![](http://wiki.uim.googlecode.com/git/images/uim-pref-qt4.png)

The customization tool. This program can be launched from uim-toolbar.

## Input Method Switcher

### uim-im-switcher-gtk
### uim-im-switcher-gtk3
### uim-im-switcher-qt
### uim-im-switcher-qt4

![](http://wiki.uim.googlecode.com/git/images/uim-im-switcher-gtk3.png)

![](http://wiki.uim.googlecode.com/git/images/uim-im-switcher-qt4.png)

Full featured input method switcher for uim (but this tool is normally not needed as uim-toolbar can switch input methods).

## Input Pad

### uim-input-pad-ja

![](http://wiki.uim.googlecode.com/git/images/uim-input-pad-ja.png)

Input pad for some symbols used in Japanese.

### uim-chardict-qt
### uim-chardict-qt4

![](http://wiki.uim.googlecode.com/git/images/uim-chardict-qt4.png)

Tool for searching Kanji used in Japanese from bushu name.

### uim-tomoe-gtk

Handwriting input pad.  This is not included in uim package.
See http://tomoe.sourceforge.jp/

## uim-sh
Interactive Scheme Shell. The main purpose is to debug uim.

    $ uim-sh
    uim> (map im-name im-list)

You can use following command line options.

* -b --batch
* -B --strict-batch
* -h --help

To exit the shell, press Ctrl + c.