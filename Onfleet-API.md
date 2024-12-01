<a href="python-scripts">Back</a>
### Description
Used to interact with Onfleet's API for creating tasks, verifying route names, reassigning routes, and updating tasks.
### Script Filename
<code>onfleet_api_\<version number\>.py</code>
### Python Dependencies Needed
  * Requests
### CSV Files
  * Input filename for option 1: <code>orders.csv</code>
    * address
    * address 2
    * city
    * complete after
    * complete before
    * instructions
    * master config
    * order id
    * phone
    * pick tickets
    * po id
    * state
    * user id
    * user name
    * zip
  * Output exceptions filename for option 1: <code>onfleet-exceptions-report_\<date\>.csv</code>
  * Output filename for option 4 and option 5: <code>labels-onfleet-export_\<date\>.csv</code>
### Driver Initials
  * At the top of the Python script file, there is an <code>INITIALS</code> variable that contains a dictionary that consists of the names and initials of the drivers
  * The contents of the dictionary can be adjusted according to the current list of drivers
### General Flow
  * There will be prompt to input value for which option to execute
  * Option 1 will create tasks
  * Option 2 will verify the names of pending routes
  * Option 3 will reassign routes to appropriate drivers in order of delivery time
  * Option 4 will update tasks based on information provided from their route names and produce a csv file to be used for creating delivery labels
  * Option 5 will execute options 3 and 4
### Flow for Option 1 - Creating Tasks
  1. Pertinent order information is retrieved from <code>orders.csv</code>
  2. Tasks will be created for Onfleet in batches of 200
  3. Response will be received in regards to task creation for each batch
      * Orders with invalid phone numbers will be recreated using the phone number <code>800555\<date\></code>
      * Orders with invalid addresses will not be created and be added to the exceptions report
  4. Orders that were not created will be put in generated file <code>onfleet-exceptions-report_\<date\>.csv</code>
### Flow for Option 2 - Verify Route Names
  1. Console will ask for input for the month, day, and year for the date range to be checked
  2. Routes that are pending and already assigned will be fetched according to the date range
  3. Route names will be verified and routes with errors in names will be logged to the console
      * Not enough parts in the name separated by <code>_</code>
      * Driver name that is not present in the <code>INITIALS</code> dictionary
### Flow for Option 3 - Reassign Routes
  1. Console will ask for input for the month, day, and year for the date range to be checked
  2. Routes that are pending and already assigned will be fetched according to the date range
  3. All routes will be unassigned
  4. All routes will be reassigned to the drivers in order from earliest start time to latest start time
      * Routes that have invalid names will not be reassigned and will be logged to the console
### Flow for Option 4 - Update Tasks
  1. Console will ask for input for the month, day, and year for the date range to be checked
  2. Routes that are pending and already assigned will be fetched according to the date range
  3. All the tasks associated with each route will have their start time and end time updated according to the route name
  4. A CSV file used for creating labels will be produced from the tasks data named <code>labels-onfleet-export_\<date\>.csv</code>
### Flow for Option 5 - Options 3 and 4
  1. Console will ask for input for the month, day, and year for the date range to be checked
  2. Routes that are pending and already assigned will be fetched according to the date range
  3. All routes will be unassigned
  4. All routes will be reassigned to the drivers in order from earliest start time to latest start time
      * Routes that have invalid names will not be reassigned and will be logged to the console
  5. All the tasks associated with each route will have their start time and end time updated according to the route name
  6. A CSV file used for creating labels will be produced from the tasks data named <code>labels-onfleet-export_\<date\>.csv</code>