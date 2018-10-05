# Angular Material Calendar
Takes in objects that implement the CalendarEvent interface. 
There is a CustomCalendarEvent class which implements it, it has some custom fields like status and trainerId, which are used to store information as event times are modified. 
CalendarEvent class is what actually gets persisted to the database.
**I know it's confusing but it's what we have!**

### There are 3 modals associated with it,
1. Displays details of the event and lets you push future events back or forth a day.
2. Pops up to confirm the day on which the user is dropping the curriculum.
3. Pops up if you already have a custom event of the same name, and asks you if you want to override it.

### Events are color-coded based on status:
1. Blue - planned (default)
2. Green - completed
3. Red - canceled 
4. Yellow - missed

Events go from planned to missed when midnight hits on the server.
Events in the past can't go back to planned state.
If an event is meant to start between noon and 1 pm, they will start an hour later :)

### Misc features
By default, the day view goes from 0800 to 1800 local time, if there is an event later or earlier in the day start of the day changes to that time.

Currently, the only action available on the calendar event is changing status, but delete could be added.

## Resources
**Documentation**: https://mattlewis92.github.io/angular-calendar/#/kitchen-sink