Custom Filters
==============

All versions of *Preview HTML* since [1.3] can generate HTML from other file types using *custom filters*.

The format of a *filter definition* is illustrated [here][filters.sample.ini].

A sample configuration can also be found in the plugin's installation folder:

**Fully installed Notepad++ editions**

_(64-bit)_
`%ProgramFiles%\Notepad++\plugins\PreviewHTML\filters.sample.ini`

_(32-bit)_
`%ProgramFiles(x86)%\Notepad++\plugins\PreviewHTML\filters.sample.ini`

**Portable Notepad++ editions**

`$(PORTABLE_NPP_DIR)\plugins\PreviewHTML\filters.sample.ini`

> [!Important]
>
> The generator program must:
>
> 1. be usable from a command line such as the Command Prompt or PowerShell;
> 2. print an HTML string to *standard output* &#x2014; your filter definition
>    should *not* redirect output to a file on disk

Save your filter definitions in the plugin's configuration folder with the file name `Filters.ini`.

Locating `Filters.ini`
----------------------

* Install the plugin and (re)start Notepad++

* From the toolbar menu, select `Plugins > Preview HTML > Edit filter definitions`

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/rdipardo/npp_preview/img/menu.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/rdipardo/npp_preview/img/dark/menu.png">
  <img alt="Editing filter definitions" src="https://raw.githubusercontent.com/wiki/rdipardo/npp_preview/img/menu.png">
</picture><br><br>

> [!Note]
> Changes to `Filters.ini` are applied immediately &#x2014; there is no need to restart the application.

Example
-------

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/rdipardo/npp_preview/img/filters-demo.gif">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/rdipardo/npp_preview/img/dark/filters-demo.gif">
  <img alt="Using custom filters" src="https://raw.githubusercontent.com/wiki/rdipardo/npp_preview/img/filters-demo.gif">
</picture>

[1.3]: https://fossil.2of4.net/npp_preview/doc/release-64bits/ReleaseNotes.txt
[filters.sample.ini]: https://github.com/rdipardo/npp_preview/blob/master/src/config/filters.sample.ini

