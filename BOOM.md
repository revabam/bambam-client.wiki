# BOOM component
Gets all batch, event, and curriculum data to track the progress of all batches.
Progress is tracked using the statusId of all events and matching the suptopicId
in events with the subtopicId in the curricular subtopics. There is functionality
to get data from the H2 database but at the time BOOM uses hard coded data.
## Information Provided:
    * Overall progress
    * Batch weekly progress
    * Currently uses hard coded data but database connection is established

## Color coded status
    * Green (completed)
    * Yellow (missed)
    * Red (canceled)
    * Blue (planned, not shown in charts but maybe in a future iteration)

## Pie and Bar charts
In the Pie chart card, imputing a number between 0 and 100 will update the pie chart to show how
many batches have met that percentile and how many have not.

In the bar chart card, The drop-down menu is populated with the names of all batches. Selecting a
batch will display that batch's progress.

## Resources
**Documentation**: https://valor-software.com/ng2-charts/