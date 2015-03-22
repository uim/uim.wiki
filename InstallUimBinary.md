# How to Install uim by Binary Package

Installation procedures depend on your OS or distribution.

## Debian and Ubuntu

Included in official apt repository. On Debian, uim is distributed in several packages, so you can install only those module(s) that you'll use (of course you can install all modules if you want). To search for uim packages, please run this command.

```sh
$ apt-cache search uim
```

Then, install the packages.  This example installs gtk2.0, xim, and fep modules.

```sh
$ apt-get install uim uim-utils uim-gtk2.0 uim-xim uim-fep
```

## Fedora

uim is included in Fedora (https://admin.fedoraproject.org/pkgdb/acls/name/uim). Please run

```sh
$ yum install 'uim*'
```

## FreeBSD

uim is included in official [ports](http://www.freebsd.org/cgi/cvsweb.cgi/ports/textproc/uim/). You need to introduce portsupgrade and run this command.

```sh
$ portinstall textproc/uim
```

If you use uim-skk, please install skk-jisyo also.

```sh
$ portinstall japanese/skk-jisyo
```

## Gentoo

[ebuild](http://www.gentoo-portage.com/app-i18n/uim) is provided by Portage.

```sh
$ emerge uim
```

When you use uim-anthy, please install anthy first.

```sh
$ emerge anthy
```

## Mandriva

Official RPM is available.

## NetBSD

uim is included in pkgsrc. Please run these commands.

```sh
$ cd pkgsrc/inputmethod/uim
$ make install clean
```

You can change install options by setting the PKG_OPTIONS.uim variable. edit this in /etc/mk.conf or run

```sh
$ env PKG_OPTIONS.uim='anthy eb qt' make install clean
```

Default value is "anthy canna" (see options.mk).

## Slackware

Starting from Slackware 10.2, [Slackware Add-on package Project](http://sourceforge.jp/projects/sap/)  distributes a uim package.

## Vine Linux

uim is included in Vine Plus.

```sh
$ apt-get install anthy uim
```

And you need to run setime command.

```sh
$ setime anthy
```

Then, re-login to your system.