The file: **app/modules/custom-dashboard/custom-dashboard.controller.coffee** contains the main code that allows the display of the charts. For change in the series labels one can check in the code the structure to create a chart:

    `options =
            chart:
                type: 'area'
            title:
                text: ''
            xAxis:
                categories: dayName
                title:
                    text: 'Días'
            yAxis:
                min: 0
                title:
                    text: 'Puntos (Historias de Usuario)'
            credits:
                enabled: false
            tooltip:
                crosshairs: true
                shared: true
                valueSuffix: ' puntos'
            plotOptions:
                area:
                    pointStart: 0
            series: [
                {
                    name: 'Actual'
                    data: actualPoints
                    marker:
                        fillColor: 'white'
                        lineWidth: 2
                        lineColor: Highcharts.getOptions().colors[0]
                }
                {
                    name: 'Planeado'
                    data: optimalPoints
                    marker:
                        fillColor: 'white'
                        lineWidth: 2
                        lineColor: '#E3ECC8'
                    color: '#E3ECC8'
                }
            ]`

Usually is just necessary to modify the option **series**, every element in the series array contains the **name** where you can change the label name. For more info for the charts library you can check the page: [highcharts](https://www.highcharts.com/) the javascript library used to draw the charts.


### To localize the options for the appropiate chart
Is needed to search in the file: **app/modules/custom-dashboard/includes/dashboard-content.jade ** the directive that creates the chart that looks like the following code in jade:  
`div(tg-confidence-band-directive id="error-band-chart")` and checking the **id**, the **id** is used in the line usually after the options with a code similar to 
`Highcharts.chart('error-band-chart', options)` or using the developer tools in chrome or firefox. The **div** that contains the chart usually has the name in the directive similar to` <div tg-burndown-directive id="main-burndown-chart" style="height: 340px;" data-highcharts-chart="172">` the id can be searched on the custom-dashboard.controller.coffee file to get the options.
