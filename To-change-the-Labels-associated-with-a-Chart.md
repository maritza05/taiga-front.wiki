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