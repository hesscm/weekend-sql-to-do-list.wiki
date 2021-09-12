# My To-Do List

The following checklist contains the broad strokes of what I plan to complete. These are still manageable items while not very specific tasks such as "create a get route on the server."

## High-Level Checklist

### Base Mode

- [x] create a database with some sample data(all data will be stored here)
- [x] add database.sql file to the project
- [x] Create a boiler plate
- [x] ensure flow of data from front-end to database
- [x] Have the data appear to the DOM in an unordered list(or table)
- [x] Have input fields and a submit button where the user can submit a task and have it stored on the server
- [x] create a 'Complete' button that changes the CSS of that task but does not remove it
- [x] 'Complete' tasks should have some type of check mark appear
- [x] 'Complete' tasks should look different
- [x] create a 'Delete' button that removes the task from the DOM and database
- [will get to bootstrap] If we don't get to bootstrap, throw in some  more CSS

### Stretch Goals

- [ ] EVERY STRETCH GOAL HAS ITS OWN BRANCH
- [ ] EVERY BRANCH MERGES BACK INTO MASTER WITH --no-ff
- [ ] dive deep into the bootstrap rabbit hole
- [x] send an alert to the user to [confirm](https://sweetalert.js.org/guides/) if they want to delete a task 
- [x] give a sort option to the user(REVERSE first)
- [x] add timestamp to when each task is completed

### Personal Stretch Goals

- [ ] User can create different categories of tasks. groceries, work, etc.
- [ ] these lists are saved in separate tables in the database
- [ ] these tasks should be able to be hidden in some way. minimized possibly
- [x] create a priority system
- [ ] create constraints for categories somewhere in the stack

## Database Ideas

* Name: "weekend-to-do-app"
* Table Name: "to-do-list"
* Columns: "list_note", "category", "priority", "is_complete", "time_completed"