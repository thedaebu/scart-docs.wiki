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
  1. Create Trident labels
  2. Reproduce UPS labels
  3. Reproduce Axle labels 
### Create Trident labels
  1. 
### Reproduce UPS labels
### Reproduce Axle labels