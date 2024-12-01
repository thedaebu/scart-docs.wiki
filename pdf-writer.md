<a href="python-scripts">Back</a>
### Description
Used to create labels for Trident and reproduce labels for UPS and Axle
### Script Filename
<code>pdf_writer_\<version number\>.py</code>
### Python Dependencies Needed
  * pypdf2
  * reportlab
  * requests
### Files
  * Trident
    * Input orders filename: <code>orders.csv</code>
    * Output labels filename: <code>orders_output.pdf</code>
    * Output totals filename: <code>orders_totals_report.csv</code>
  * UPS
    * Input labels filename: <code>ups.pdf</code>
    * Input orders filename: <code>ups_orders.csv</code>
    * Output labels filename: <code>ups_output.pdf</code>
    * Output totals filename: <code>ups_totals_report.csv</code>
    * Output exception report filename: <code>ups_exception_report.csv</code>
  * Axle
    * Input labels filename: <code>axle.pdf</code>
    * Input orders filename: <code>axle_orders.csv</code>
    * Output labels filename: <code>axle_output.pdf</code>
    * Output totals filename: <code>axle_totals_report.csv</code>
    * Output exception report filename: <code>axle_exception_report.csv</code>
### General Flow
  * Create Trident labels
  * Reproduce UPS labels
  * Reproduce Axle labels 
### Create Trident labels
  1. Script will look check to see if <code>orders.csv</code> is present in the same directory and if the file is not present, then the script will move on to UPS labels
  2. Prompt will be given in console to input sorting option for labels
      * Option 1 will sort first by whether master config is M1, then by whether master config is M1a, then by default sorting
      * Option 2 will sort by default sorting, which is by master config, then by delivery company id, then by route id, then by route sequence
  3. Data will be retrieved from <code>orders.csv</code>
  4. Labels will be created in PDF form with pertinent information
  5. Labels will be sorted according to sorting option chosen
  6. PDF file of labels created will be produced named <code>orders_output.pdf</code>
  7. CSV file of totals according to master config will be produced named <code>orders_totals_report.csv</code>
  8. Script will move on to UPS labels
### Reproduce UPS labels
  1. Script will look check to see if <code>ups.pdf</code> is present in the same directory and if the file is not present, then the script will move on to Axle labels
  2. Data will be retrieved from <code>ups_orders.csv</code>
  3. Order ID will be searched for on each label and a new PDF label will be created with the PO ID, master config, pick list, instructions, and barcode of the order that corresponds to the order ID written on them
  4. Labels will be sorted according to the master config
  5. PDF file of new labels will be produced named <code>ups_output.pdf</code>
  6. CSV file of totals according to master config will be produced named <code>ups_totals_report.csv</code>
  7. CSV file of exceptions found for labels without corresponding order data will be produced named <code>ups_exception_report.csv</code>
  8. Script will move on to Axle labels
### Reproduce Axle labels
  1. 1. Script will look check to see if <code>axle.pdf</code> is present in the same directory and if the file is not present, then the script will end
  2. Prompt will be given in console to input sorting option for labels
      * Option 1 will sort first by whether master config is M1, then by whether master config is M1a, then by default sorting
      * Option 2 will sort by default sorting, which is by master config, then by delivery company id, then by route id, then by route 
  3. Data will be retrieved from <code>axle_orders.csv</code>
  4. Order ID will be searched for on each label and a new PDF label will be created with the master config and pick list for custom orders of the order that corresponds to the order ID written on them
  5. PDF file of new labels will be produced named <code>axle_output.pdf</code>
  6. CSV file of totals according to master config will be produced named <code>axle_totals_report.csv</code>
  7. CSV file of exceptions found for labels without corresponding order data will be produced named <code>axle_exception_report.csv</code>