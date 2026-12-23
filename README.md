# COVID Bed Slot Booking

A database design for booking hospital beds during the COVID-19 pandemic. The idea was to let patients or their families
reserve a bed from home, instead of travelling between full hospitals to find one.

**This repository is not a complete application.** It contains a MySQL/MariaDB schema and a template home page. The
backend that would connect them is not included.

## Database

The database is called `covid`.

| Table | Stores |
|---|---|
| `hospitaldata` | Each hospital's code, name and bed counts |
| `bookingpatient` | Bookings: patient name, phone, address, SRF ID, oxygen level, bed type and hospital code |
| `user` | Patient accounts, identified by SRF ID |
| `hospitaluser` | Hospital staff accounts |
| `trig` | History of changes to hospital bed counts |
| `test` | Two sample rows, not part of the design |

An SRF ID is the reference number given with a COVID-19 test in India.

Beds are counted in four groups: normal (`normalbed`), HICU (`hicubed`), ICU (`icubed`) and ventilator (`vbed`).

**Automatic history.** Three triggers copy the bed counts into `trig` whenever a hospital is added, updated or deleted, so
there is a dated record of each change.

**Stored procedures.** `getPatientDetails(hospital_code)` lists the patients booked at one hospital. `getUsers()` lists all
patient accounts.

**Rules.** Each hospital code can appear only once, and each SRF ID can have only one booking and one account.

## Files

| File | Contents |
|---|---|
| `code.sql` | phpMyAdmin export of the schema (lines 1 to 254), followed by a stray copy of the home page |
| `index.html` | The unmodified [Medicio](https://bootstrapmade.com/medicio-free-bootstrap-theme/) template by BootstrapMade |

## Using the schema

`code.sql` will not import as it is. First, in your own copy:

1. Delete everything from line 255 onwards. It is HTML, not SQL.
2. Put backticks around the trigger names `Insert` and `Update`, which are reserved words in MySQL and MariaDB.

Then create a database named `covid` and import the file with phpMyAdmin or the `mysql` client. These steps come from
reading the file and have not been tested on a server.

## Limitations

- Booking a bed does not reduce the number available. The application would have to do that.
- There are no foreign keys, so a booking can name a hospital that does not exist.
- `index.html` still has the template's placeholder text and general appointment form. Its styles, images and form
  handlers are not in the repository, so it will not display properly or submit anything.
