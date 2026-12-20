# TrafficMonitor Plugins

Plugins for [TrafficMonitor](https://github.com/ryuXmetsu/TrafficMonitor).

## Downloads

Browse the [English plugin catalog](download/plugin_download_en.md) or the [Chinese catalog](download/plugin_download.md).

## Installation

Choose a plugin build matching your TrafficMonitor architecture. Extract the DLL into the `plugins` directory next to `TrafficMonitor.exe`, creating the directory if needed, then restart TrafficMonitor.

![Plugin files in the plugins directory](images/image-20221013203124953.png)

Open **Options → General Settings → Plugin Management** to view loaded plugins.

![Plugin Management](images/image-20221013203353499.png)

To show plugin items in the taskbar window, right-click it and select **Display Settings**.

![Open Display Settings](images/image-20221013203527593.png)

Select the items to display and click **OK**.

![Select display items](images/image-20221013203621714.png)

## Development

See the [TrafficMonitor plugin interface](https://github.com/ryuXmetsu/TrafficMonitor/blob/master/include/PluginInterface.h) and the source projects in this repository.

## Submitting a plugin

Open a pull request updating both catalog pages and `plugins_version.xml`. Include the plugin name, description, download link and latest version. Update the version entry when a plugin is updated.

[简体中文](README_zh-cn.md)
