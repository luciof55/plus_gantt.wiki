# This is a plugin for Redmine wich render a project gantt, adding a control date in order to visualize the expected progress. Also calculate automatically issue due date.

When a issue is created or updated, the plugin calculate and update the issue due date, based on start date, estimated hours and hours per day configuration. Hollidays are included in the calculation, if they are presents. Also bulk updates and create relationship betweem issues will trigger due date calculation.

You can create a custom field, named "asignacion" at issue level, user level or project level. The plugin will take the value in that order, if none are present the hours per day configuration is used (default is 8hs per day).

**Installation notes**

**Attention** This plugin extends core function

1. Download zip and go to Redmine plugins folder and unzip the plugin
1. Or go to Redmine plugins folder and run "git clone https://github.com/luciof55/plus_gantt.git"
1. Then enable the plugin “Administration->Plugins” for projects
