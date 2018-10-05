# Trainer Dashboard Component

## Upon logging in, this is the landing page.

It allows for the current user to, at a glance, view the current tasks that make up their current day and the current week.
Additionally, they are able to view their current batch information and the status of their class. 

# Important methods of the Dashboard

1. `getCurriculumByWeek({weekNum})`
     - This method will provide an observable CurriculumWeek that is then utilized to provide the current curriculumWeek, curriculumDay (which is then sorted by corresponding days).
2. `showDay(dayNumber: number)`
     - Clears the dataSource on the table, then injects the relevant data for the new day.


# Resources
N/A



### Information Provided:

* Batch Information (via Batch Service)
* Curricula Information (via Curriculum Service)
* Calendar Events (via Calendar Service)

### Key Notes:
.HTML file
* [dataSource] is what provides the table component with its information
* ng-containers within the table component are the columns associated in the .ts file

.ts file
* The headerColumns array provides the structure of the table.

General Angular Notices:
* Scope of the various *ngIf/For structural directives are critical:
alteration will potentially defeat the functionality of the directives.