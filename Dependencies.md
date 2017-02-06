## Added Dependencies
* Highcharts:

main page: http://www.highcharts.com/

npm: npm install highcharts

A library that provides an API in order to create javascript charts. It's used in almost all the charts in the custom dashboard. The version used is the same provided in the repository of the Highcharts library, downloaded as a zip and included in the node_modules directory. 

* perfect-scrollbar

source: [Perfect Scrollbar](https://github.com/itsdrewmiller/angular-perfect-scrollbar)
A library that provides the scrollbar for the sprints panel and the members panel. The library is used through an angular directive associated with the custom-dashboard module.

* Gauge
source: [Gauge](http://bernii.github.io/gauge.js/)

* Angular Slider
source: [Angular Slider](https://github.com/angular-slider/angularjs-slider)
A slider used to adjust the error band in the planned points.

* Easy Pie Chart
source: [Easy Pie Chart)(https://rendro.github.io/easy-pie-chart/)
Used to create some of the gauge charts.

## The SCSS Used
The app uses a css rapidly adapted to the scss compiler used by gulp. The root tag: **app** allows the creation of different responsive panels: app/styles/components/custom-dashboard.scss