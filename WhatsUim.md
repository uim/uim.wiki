# What's uim?

Uim is a multilingual input method library, whose goal is to be a flexible development platform and useful user environment for input methods of all languages. 

## Features of uim

There are some input method frameworks in the world.  What is the feature of uim and how it is different from other input method frameworks?

### Portable

uim works in many environments, including of course general desktop systems such as GNOME or KDE. It also supports Linux Zaurus, Mac OS X.

| uim on Linux Zaurus | uim on MacOS X |
|---------------------|----------------|
| ![](http://zaurus-ja.sourceforge.jp/images/imkit/imkit-0.4.0-pre6-candidates.png) | ![](http://ekato.files.wordpress.com/2009/05/prime-en.png) |

### Just a library

Many input method frameworks such as XIM are implemented as client/server systems. But uim is a library, not a server.

Most users don't need an input method system at all or only need simple, table-based converters.  Such users don't require or are unwilling to install a complex input method system, so we want to keep uim simple.

## What applications can I use with uim?

* All X applications. (You can use them with [[uim-xim|UimXim]].)
* Gtk+ applications such as gedit. There are two way to use uim. Through uim gtk-immodule directly, or through uim-xim. We recommend using uim through gtk-immodule directly.
* All Qt applications. There are two ways to use uim, through XIM or Qt-immodule. If you want to uim with Qt-immodule with old Qt3, you need to use [a patch](http://freedesktop.org/wiki/Software/immodule-qt).
* All console applications. (You can use them with [[uim-fep|UimFep]].)
* Emacs (You can use it with [[uim.el|UimEl]]).
* All Mac OS X applications. (You can use them with [MacUIM](http://macuim.googlecode.com/).)

| application type/module | [[uim-xim\|UimXim]] | uim-gtk2 | uim-gtk3 | uim-qt3 | uim-qt4 | [[uim-fep\|UimFep]] | [[uim.el\|UimEl]] | [MacUIM](http://macuim.googlecode.com/) |
|--------------------------|-----------------|-----|-----|-----------------|-----|-----|-----|-----|
|  *GTK+ 2 applications*   | Yes<sup>1</sup> | Yes | -   | -               | -   | -   | -   | -   |
|  *GTK+ 3 applications*   | Yes<sup>1</sup> | -   | Yes | -               | -   | -   | -   | -   |
|  *Qt 3 applications*     | Yes<sup>1</sup> | -   | -   | Yes<sup>2</sup> | -   | -   | -   | -   |
|  *Qt 4 applications*     | Yes<sup>1</sup> | -   | -   | -               | Yes | -   | -   | -   |
|  *Other X applications*  | Yes             | -   | -   | -               | -   | -   | -   | -   |
|  *console applications*  | -               | -   | -   | -               | -   | Yes | -   | -   |
|  *Emacs*                 | -               | -   | -   | -               | -   | -   | Yes | -   |
|  *Mac OS X applications* | -               | -   | -   | -               | -   | -   | -   | Yes |

1. not recommended due to its feature limitation
2. need to use [a patch](http://freedesktop.org/wiki/Software/immodule-qt)

## What Languages and Input modules can I use with uim?

* Chinese
  * New Pinyin (Simplified)
  * Pinyin (Unicode)
  * Pinyin (Traditional)
  * WuBi 86
  * ZhengMa
  * Chewing (Traditional)(https://github.com/uim/uim-chewing)
* Japanese
  * [Ajax IME](http://ajaxime.chasen.org/)
  * [Anthy](http://sourceforge.jp/projects/anthy/)
  * [Canna](http://canna.sourceforge.jp/)
  * [FreeWnn](http://freewnn.sourceforge.jp/)
  * [Mana](http://sourceforge.jp/projects/shinji)
  * [Mozc](http://mozc.googlecode.com/) (http://macuim.googlecode.com/svn/trunk/Mozc/)
  * [PRIME](http://taiyaki.org/prime/)
  * SKK
  * [Social IME](http://www.social-ime.com/)
  * T-Code
  * Try-Code
  * TUT-Code
  * [Yahoo! Japan API](http://developer.yahoo.co.jp/webapi/jlp/jim/v1/conversion.html)
* Korean
  * Byeoru
  * Hangul (2-beol)
  * Hangul (3-beol)
  * Hangul (Romaja)
* Emacs-style Latin characters input
  * ELatin

And you can input many languages by using uim-m17nlib, see (http://www.m17n.org/m17n-lib-en/)

## Why is uim written in C?

We can ensure a stable ABI, which is crucial to uim since it's a basal library.
Particularly, maintaining an ABI in C++ is sometimes difficult.

## Why does uim have an embedded scheme interpreter?

Because C is too primitive to work with directly. Scheme lets us be more productive.