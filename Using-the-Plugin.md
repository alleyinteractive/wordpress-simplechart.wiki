# Using the Plugin

* [Setup](#Setup)
* [Publishing a new chart](#publishing-a-new-chart)
* [Updating a saved chart](#updating-a-saved-chart)
* [Embedding a chart](#embedding-a-chart)

## Setup

1. Follow the [installation steps](https://github.com/alleyinteractive/wordpress-simplechart#installation)
1. If your dev site requires HTTP authentication, there's [a filter for that](https://github.com/alleyinteractive/wordpress-simplechart/wiki/Theme-Setup#when-your-dev-site-requires-http-authentication).

_Last edited for plugin version 0.4.2_

## Publishing a new chart

### Data Input

The current version of Simplechart requires data in CSV format, which you can export easily from Excel, Google Sheets, etc. We've provided some sample data sets to get you started, and to show examples of properly formatted data.

Select one and click **Load**. You'll see the data appear with a small validation message and the **Next** button will be enabled.

![The Data Input screen](assets/images/data-input.png)

### Chart Type

Once the application has received valid data input, it makes available whatever chart types are compatible with received data. If you submit the sample "Single Series Data", for example, you'll see that Pie Chart and Bar Chart are enabled. Select one and click **Next**.

![The Chart Type screen](assets/images/chart-type.png)

### Settings

The next screen constains modules for global and chart-specific settings. For example, all chart types allow you adjust the color palette; the **Pie Chart** type does not have options for the X Axis or Y Axis but does allow you to toggle between pie and donut visualizations.

Here's an example of using the settings options to rotate labels on the X Axis, and add a title to the chart.

![The Settings screen](assets/images/settings.png)

#### Metadata

Use the **Metadata** module to set a title, caption, and credit that will be displayed when the chart is embedded in a WordPress post. You also have the option of choosing a different title for the chart as an internal identifier. (seee below)

### Data Format

This screen lets you change the formatting of data as it's displayed in the **Y Axis and tooltips**. Here's an example using preset options to format currency display:

![The Data Format screen - standard options](assets/images/standard-data-format.png)

And here's a more customized version to show distance in kilometers with no decimal points.

![The Data Format screen - customized options](assets/images/custom-data-format.png)

### Layout

By default, the libraries used by Simplechart allow us to render charts that are responsive to horizontal area the page, but don't resize proportionately. In other words, the width of the chart can change but the height remains fixed.

The **breakpoints** feature in Simplechart lets you specify a different height for different container widths. Here's how it works...

You start off with a single height that is applied at all widths, like this:

![The Breakpoints screen - step 1](assets/images/breakpoints-1.png)

400px looks nice at this width, but on an iPhone 5s it would take up 70% of the screen. So we can set a breakpoint at 400px max width that reduces the height to 250px:

![The Breakpoints screen - step 2](assets/images/breakpoints-2.png)

You can set as multiple breakpoints as needed. Be aware that Simplechart measures by "CSS pixes", so 400px will likely appear larger on your monitor than on a smartphone with a higher DPI (i.e. more pixels per inch).

### Publishing

Click **Publish** to create the chart. _If you have entered a title in Settings -> Metadata_, the chart will be saved immediately. If not, you will be prompted to enter an internal WordPress identifier before proceeding.

## Updating a saved chart

Coming back to a previously saved chart, you'll first see a preview as it would be embedded in a post or page.

To make changes, click **Launch Simplechart App**. You'll see the same interface as before. Make any changes you want, then click **Update** in the chart editor. Your changes will be reflected in the preview. Click **Update** in the WordPress edit screen to resave the chart.

## Embedding a chart

Now you're ready to embed your chart in a post. From the WordPress post editor, click **Add Media**. Then use the Insert Chart tab to select one or more charts to embed in the body of your post.

After you click "Insert into post", you'll see a shortcode like

```
[simplechart id="1177"]
```

Once you save the post, the shortocde will trigger the chart embed. Here's a live [example on AlleyInteractive.com](https://www.alleyinteractive.com/news/simplechart-makes-interactive-charts-dead-simple/).
