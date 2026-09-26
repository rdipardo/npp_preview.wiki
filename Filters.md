
All versions of *Preview HTML* since [1.3] can generate HTML from other file types using *custom filters*.

Defining a custom filter
-------------------------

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

For example, this filter will be activated by opening any file with the extension `.md`, `.mkd` or `.markdown`:

```ini
[markdown]
Extension=.md,.mkd,.markdown
Command=pandoc -t html -f gfm "%1"
```

> [!Note]
> The above example assumes that `pandoc` is already visible to the system's `%PATH%`.
> For programs not in the `%PATH%`, you must provide the program's complete file name in your `Command` key, for example:
>
> ```ini
> ; ...
> Command="C:\Notepad++\tools\comrak\comrak.exe" "%1"
> ```

### Usage notes for *Preview HTML* [v1.4.7] and later

With the [`Extensions.Markdown`][ext-md] option &#x2014; enabled by default &#x2014; you can preview Markdown files without a filter.
Any Markdown filter you create yourself will *override* the default option. To prevent this, your filter's file extension list *should not* include any of the following:

  - `*.md`
  - `*.mkd`
  - `*.mkdn`
  - `*.mdwn`
  - `*.mdown`
  - `*.mdoc`
  - `*.mdtext`
  - `*.mdtxt`
  - `*.markdown`

[ext-md]: https://github.com/rdipardo/npp_preview/wiki/Settings#extensions
[v1.4.7]: https://github.com/rdipardo/npp_preview/blob/v1.4.7.0/ReleaseNotes.txt

Editing `Filters.ini`
---------------------

Save your filter definitions in the plugin's configuration folder with the file name `Filters.ini`.

The path to the configuration folder depends on how Notepad++ was installed:

**Fully installed Notepad++ editions**

`%AppData%\Notepad++\plugins\Config\PreviewHTML\Filters.ini`

**Portable Notepad++ editions**

`$(PORTABLE_NPP_DIR)\plugins\Config\PreviewHTML\Filters.ini`

To make sure you are editing the correct file, do the following:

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

