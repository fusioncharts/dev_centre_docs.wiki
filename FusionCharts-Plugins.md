We have developed few plugins for various tasks like embedding FusionCharts charts snippets or adding of metadata. Please find the overview of these custom plugins below - 

* [Chart Embed](https://github.com/fusioncharts/dev_centre_docs/wiki/FusionCharts-Plugins#chart-embed)
* [JSON/XML Embed](https://github.com/fusioncharts/dev_centre_docs/wiki/FusionCharts-Plugins#chartjsonxmlhtml-embed)
* [Chart/JSON/XML/HTML Embed](https://github.com/fusioncharts/dev_centre_docs/wiki/FusionCharts-Plugins#chartjsonxmlhtml-embed)
* [Metadata](https://github.com/fusioncharts/dev_centre_docs/wiki/FusionCharts-Plugins#metadata)

## Chart Embed
Just by providing the Javascript snippet resource file, you will be able to render any kind of FusionCharts chart.
```
{% embed_chart <file-name-1.js> %}
```

## JSON/XML Embed
If you wish to add an embed with JSON and XML tabs then use the following syntax and provide JSON file path. Corresponding XML output will be generated automatically.
```
{% embed_data  <file-name-1.js> %}
```

## Chart/JSON/XML/HTML Embed
To render Chart, JSON, XML and HTML all in one element, mention the source of Javascript Snippet file as shown below. Corresponding XML, JSON, HTML will be generated automatically.
```
{% embed_all  <file-name-1.js> %}
```

## Metadata
Page metadata such as `title`, `h1`, `description` and breadcrumbs for the page will be provided in the following format - 

```
---
title: Installing FusionCharts Suite XT via npm and Bower | FusionCharts
description: FusionCharts Suite XT can now be downloaded via npm and Bower package managers. This section is an introduction to this feature.
heading: Installing FusionCharts Suite XT via npm and Bower
breadcrumb: [["Home", "/"], ["Installing FusionCharts Suite XT via npm and Bower"]]
feedbackWidget: `default true`
shareWidget: `default true`
---
```
