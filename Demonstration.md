# Demonstration Guide #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration.

1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag (`0.2.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Run `OPTION /` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the available commands.
1. List all sports directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create one user and one route
1. Try to create another user with the same email 
1. Create two sports, cycling and 10km run
1. Show the details of the 10km run in `application/json`
1. List all sports, for each one of the following options: 
	* `text/plain` - output directly to the console.
	* `text/html` - output to a file.
	* `application/json` - output to a file.
1. Add one activity to 10km run without a route
1. Show the details of the new activity
1. Add three activities to cycling with the same route
1. List all cycling activities in `text/plain` order by duration time, `ascending` and `descending`
1. List all cycling activities using the `text/plain` format using a page of length 2, going through all the pages.
1. Delete two cycling activities
1. List all cycling activities using the `text/plain`
1. Exit the application.