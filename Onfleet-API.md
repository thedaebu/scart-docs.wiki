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
  * Invalid address cache filename: <code>invalid_address_cache.csv</code>
  * Invalid addresses report filename: <code>notfixed_invalid_address_report-\<date\>.csv</code>
### Flow
  1. Address/user information is checked if it is contained in <code>address_cache.csv</code>
  2. Address/user information is checked if it is contained in <code>invalid_address_cache.csv</code>
  3. Address is checked through Google's Address Validator API
  4. Valid address/user information is added to <code>address_cache.csv</code>
  5. Invalid address/user information is added to <code>invalid_address_cache.csv</code>
  6. Both caches are cleaned up in the case of duplicate user information
  7. Address/user information that were verified to be invalid from input file are put in generated file <code>notfixed_invalid_address_report-\<date\>.csv</code>