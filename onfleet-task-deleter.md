<a href="python-scripts">Back</a>
### Description
Used to delete tasks using Onfleet's API
### Script Filename
<code>onfleet_task_deleter_\<version number\>.py</code>
### Python Dependencies Needed
  * Requests
### CSV Files
  * Input filename: <code>remove_orders.csv</code>
    * shortid
### Flow
  1. IDs of tasks will be fetched using the short IDs
  2. Fetched IDs will be used to delete tasks