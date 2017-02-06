The custom-dashboard module was added to create different types of charts based on the data provided by the taiga API. This were the main changes:

## The Custom Dashboard App
The custom dashboard app in the path: *app/modules/custom-dashboard* contains the info for every chart. The module *custom-dashboard.module.coffee* registers the module taigaCustomDashboard. The file *custom-dashboard.controller.coffee* contains the controller assigned to that module. In this file we make used of the services used in all the other controllers in the taiga application. Through this services we can get access into the data provided by the API. In this file we register the directives used in order to display the charts:
* **BurndownGraphDirective**

Registers the main graph through the project stats module of the API, who contains the optimal and actual points.
* **ProjectPercentDirective**

Who contains the percentage of points completed through the projects.
* **ProjectDeviationDirective**

This directive shows a chart with the estimated deviation of the project, the formula gets the deviation independently if the advance is beneficial for the project or if it represents a delay. The directive uses the formula: 
100 * |(avgClosedPoints - avgTotalPoints) / avgTotalPoints|
* **ProjectCompletedIssuesDirective**

Who shows all the successfully completed issues.
* **AssignedPointsByRoleDirective**
* **PredictiveBurndownDirective**

Shows the points completed, pendent and the points added by the client. If there are almost three sprints, based on the speed of the project (number of points completed by sprint) we use the pending points between the speed we get the number of sprints, from the last one completed, in order to get the total number of sprints approximately required to complete the pending points. 
* **SprintsPredictionDirective**

The directive shows the text placed below the predictive burndown chart, it shows the result of the calculated sprints.
* **CustomVelocityHighchartGraphDirective**

This directive shows the closed points proposed at the beginning of the sprint.
* **ProjectIsVelocityGauge**

This directive shows a gauge chart that shows the actual velocity with the planned velocity as the maximum velocity and the actual closed points as the actual velocity.
* **SprintPercentDirective**

This directive shows a gauge with the actual number of closed points in the selected sprint.
* **SprintStatsDirective**

Shows all the days in that sprint, the actual points and the optimal points, all according with the data provided by the API.
* **ConfidenceBandHighcharts**

Shows the planned points for all the userstories in the selected sprint it also shows the real total points when these are specified. It also contains a slider bar in order to show the above and below percent of the real total points.
* **VelocityByMemberDirective**

Shows the assigned and completed points of a team member.
* **IssuesSeverityDirective**

This directive shows the issues by severity type. 
* **SprintUserstoriesPercentDirective**
The total of userstories currently finished.

 
