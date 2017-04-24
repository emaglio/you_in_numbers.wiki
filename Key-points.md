# RMR Test
* import and elaborate (VO2 and VCO2 variance) data
* summary table
* chart EEkc/time

# VO2max Test
* import settings:
  * [array] list params
  * [array] ergometer params
  * [array] training zones levels
  * [int] row number for the header (default=1)
  * [bool] search for customer details (search in the sheet Firstname bla bla)
  * ? [bool] search for exercise phase
* import and elaborate data
  * check if params are present first
  * check if the exercise phase exists otherwise ask user or use all data
* check on results:
  * VO2max > VO2 @ AT
  * RQ?

# Create Report
* dynamic charts (up to 3 params on Y)
* dynamic tables?
* saving template (the structure of the report needs to be sort of an array of element so they could be shuffled easier)

# Generate PDF
* header + logo
* customer details: TBD
* Chart: js to create chart server site -> AJAX to send base64 string to server -> server save as png (no background colour, so only white background) -> prawn save into PDF as png
* table: TBD

# Calendar
* test appointments
* test reminders

# Email notifications
* send report in PDF
* send reminders for customers

