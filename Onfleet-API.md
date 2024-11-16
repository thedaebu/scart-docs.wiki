<a href="python-scripts">Back</a>
### Description
Used to interact with Onfleet's API for creating tasks, verifying route names, reassigning routes, and updating tasks.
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
### General Flow
  * There will be prompt to input value for which option to execute
  * Option 1 will create tasks
  * Option 2 will verify the names of pending routes
  * Option 3 will reassign routes to appropriate drivers in order of delivery time
  * Option 4 will update tasks based on information provided from their route names and produce a csv file to be used for creating delivery labels
  * Option 5 will execute options 3 and 4
### Flow for Option 1 - Creating Tasks
  1. Pertinent order information is retrieved from <code>orders.csv</code>
  2. Tasks will be created for Onfleet in batches of 400
  3. Response will be received in regards to task creation for each batch
      * Orders with invalid phone numbers will be recreated using the phone number <code>800555\<date\></code>
      * Orders with invalid addresses will not be created and be added to the exceptions report
  4. Orders that were not created will be put in generated file <code>onfleet-exceptions-report_\<date\>.csv</code>
### Flow for Option 2 - Verify Route Names
  1. s