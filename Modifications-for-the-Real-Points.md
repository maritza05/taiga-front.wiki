## The Real Points Field
The directive *UsRealTotalPointsDirective* is created in the file app/coffee/modules/related-tasks.coffee 
It's attached as a html tag under the name *tgRealTotalPointsFromTask* that in the jade files will traduce to the tag *tg-real-total-points-from-task*. This name was used because the method used to access the real_total_points is based in the procedure used to get the task related to a specific userstory. It's not the best name and goes against clean code, but this way you will see the root procedure that allow this directive.

 The jade templates used to view and modify the field are in the followings paths: *app/front/partials/real-points/real-points-row.jade* and *app/front/partials/real-points/real-points-edit.jade*

The directive is used in the file: *app/partials/us/us-detail.jade*