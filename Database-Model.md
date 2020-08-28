# Database Model

The QuickReg database is designed to be reasonably flexible. Initially, the
database is used to store registrations. Further additions might include
login information so registered members can update their personal information
or results for a complete race solution.

However, since this project aims to replace custom solutions that
organization might already be using, it is likely that an existing member
database will be migrated into this system. This could mean existing members
will not have login information. For this reason, a separate `Logins` table
would be used alongside a `Registrations` table. This also allows for tighter
data integrity as we can easily place a unique constraint against the
`Logins` foreign key.

## Database Schema

### `registrations`

Column                   | Data Type             | Constraints
------------------------ | --------------------- | --------------------------------
id                       | int UNSIGNED          | AUTO_INCREMENT NOT NULL
first_name               | varchar(255)          | NOT NULL
last_name                | varchar(255)          | NOT NULL
gender                   | enum('female','male') | NOT NULL
dob                      | date                  | NOT NULL
club                     | varchar(255)          |
email_address            | varchar(254)          | NOT NULL
medical_conditions       | varchar(255)          |
emergency_contact_name   | varchar(255)          | NOT NULL
emergency_contact_number | varchar(40)           | NOT NULL
registration_timestamp   | datetime              | NOT NULL

Additional constraints

- `PRIMARY KEY (id)`
- `uc_name_dob UNIQUE (first_name, last_name, dob)`
