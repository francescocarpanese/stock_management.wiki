The application is a simple GUI program for drug stock management.

When opening the application, the main window will appear:

![](images/main_w.jpg)

In this window you can browse the available drugs. 

# Search drug

Typing on the initial part of the drug name in the search tab allows to search for a specific drug.

![](images/main_search.jpg)

# Filter available/out of stock drugs/expired drugs

3 checkboxes allow to filter the drugs by availability, expiration date and stock.

![](images/main_filter.jpg)

# Drug definition vs drug movement
The app defines a drug as a specific type of drug, with a specific name, dosage, date of expiration, etc.

Drugs with the same name, and dosage but different expiration date and or lote are considered as different drugs.

These information are displayed in the main window.

For each drug, the user can add a movement. A movement is a specific operation on the drug. These operations can be: 'entry','exit','inventory'.

- 'Entry' is used when a certain ammount of the drug is received from the supplier.
- 'Exit' is used when a certain ammount of the drug is given to the hospital.
- 'Inventory' is used when the user wants to update the ammount of the drug in the inventory. This is usally performed after a check of the true inventory.

Each movement is requires to specify the ammount of pieces of the drug that are involved in the operation.

For example, if the pediatry required 50 pills of paracetamol, the user will add a movement of type 'exit' with 50 pieces.

# Add new drug

In order to add a new drug on the inventory

- Push the bottom `Nuovo farmaco` (New drug).

The application wil open a new window:

![](images/new_drug.jpg)

- Fill in the fields

- Push the bottom `Guarda` (Save)

- On the main window select the drug you just added. The row will be highlighted in blue.

![](images/main_selected.jpg)

- Click on the bottom `Nuovo Movimento` (New movement)

The application will open a new page:

![](images/new_mov.jpg)

- Fill in the page, specifying as type of movement 'Entry'.


# Update drug

In order to update the a drug definition, for example is a mistake is present in the expiration date, the user can:

- From the main window, select the drug to be updated

- Push the bottom `Correcao farmaco` (Update drug)

- The application will open a page identical to the one of the new drug, but with the fields already filled in with the current values.

![](images/update_drug.jpg)

- Update the fields, and save the drug.


# Add movement

In order to add a new movement to a drug:

- Select the drug from the main window

- Push the bottom `Nuovo Movimento` (New movement)

- The application will open a new page:

![](images/new_mov.jpg)

- Fill in the page, specifying the type of movement, the ammount of pieces involved in the movement, and the date of the movement.

- Save the movement

# Generate report

The application can generate a report in `.xlsx` format. These reports provides the consumption analysis for a given selected interval of time.
Moreover, the report provides the quantity currently available in the stock.

In order to generate a report:

- Click on the bottom `Report` (Report)

- The application will open a new page:

![](images/report.jpg)

- Select the start date and the end date of the report. By default, if not specify, the will consider the full available database of movements.
- Click on the bottom `Generate` (Generate)
- The application will generate the reports and display a link to the location of the report.
- Click on the link to open the folder containing the reports.


