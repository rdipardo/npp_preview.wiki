
*Preview HTML* can read the following options from a `Settings.ini` file:

> [!Note]
> The default settings apply even when `Settings.ini` is empty or does not exist.

| Section            | Option    | Default | Description                                                                                        |
| :---               | :---      | :---    | :---                                                                                               |
| Autorefresh        | Interval  | 1000    | Number of milliseconds to wait before an automatic refresh; 0 disables automatic refreshes         |
| Scroll             | Sticky    | 1       | Whether or not the preview panel should maintain the current scroll position after a refresh       |

Example
-------

```ini
[Scroll]
Sticky=0        ; do not preserve scroll position

[Autorefresh]
Interval=2000   ; wait 2 sec. between each automatic refresh
```

The path to the configuration file depends on how Notepad++ was installed:

**Fully installed Notepad++ editions**

`%AppData%\Notepad++\plugins\Config\PreviewHTML\Settings.ini`

**Portable Notepad++ editions**

`$(PORTABLE_NPP_DIR)\plugins\Config\PreviewHTML\Settings.ini`

To make sure you are editing the correct file, do the following:

* Install the plugin and (re)start Notepad++

* From the toolbar menu, select `Plugins > Preview HTML > Edit settings`
