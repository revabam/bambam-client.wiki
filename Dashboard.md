# Trainer Dashboard

Upon login, the **Dashboard** is the page that users will land on.

## Dashboard Component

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