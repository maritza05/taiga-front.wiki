For the taiga frontend requirements check the section 4: _Frontend Installation_ in the website [taiga](https://taigaio.github.io/taiga-doc/dist/setup-development.html#_install_dependencies).

_In this particular case some problems existed with the most recent nodejs version, checking forums related with the taiga project, the recommended version was v5.11.0, the same was used to compile the custom-dashboard module._ 

### Modifications related with the charts will be in the files: 
* app/modules/custom-dashboard/custom-dashboard.controller.coffee (Controller)
* app/modules/custom-dashboard/includes/dashboard-content.jade (View)
* app/modules/custom-dashboard/custom-dashboard.jade (View, includes the dashboard-content.jade)

### Modifications to the labels in the charts
The file: _app/locales/taiga/locale-es.json_ contains some of the variables used in the _dashboard-content.jade_ in the form:  
`{{'CUSTOM_DASHBOARD.COMPLETED_SPRINT' | translate }}`  
this code is a reference to the CUSTOM_DASHBOARD dictionary in the locale-es.json and his label _COMPLETED_SPRINT_. So for changes in the label more than often the modifications will be in the file _locale-es.json_

### Steps to compile the project
Inside the taiga-front directory:  
1. **Run gulp**  
 `gulp`

2. In the directory **dist** inside taiga-front will appear files similar to:
* conf.example.json
* conf.json
* humans.txt
* index.html
* v-(some large number)

The file v-(some large number) will be the compiled version of the taiga-front project, and the number will be different for every compilation, for example the actual number is v-1494534443125.

3. To upload the changes to the server will be necessary to replace the index.html and the v-(some large number) with the new ones recently compiled.
