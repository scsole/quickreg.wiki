By default, some example registrations are inserted to the database during
the setup. These entries can be viewed in the `.docker/mysql/db-setup.sql`
file. The insert statement should be removed if the database is to be
deployed.

For additional testing, the following statements should all be rejected due
to violated constrains or invalid data.

```sql
INSERT INTO `registrations` (`first_name`, `last_name`, `gender`, `dob`, `club`, `email_address`, `medical_conditions`, `emergency_contact_name`, `emergency_contact_number`, `registration_timestamp`) VALUES
('James', 'Smith', 'male', '1978-01-18', NULL, 'unused@example.com', NULL, 'Unused', 'Unused', NOW());
INSERT INTO `registrations` (`first_name`, `last_name`, `gender`, `dob`, `club`, `email_address`, `medical_conditions`, `emergency_contact_name`, `emergency_contact_number`, `registration_timestamp`) VALUES
('John', 'Doe', 'male', '1995-00-01', NULL, 'john.doe@example.com', NULL, 'Unused', 'Unused', NOW());
INSERT INTO `registrations` (`first_name`, `last_name`, `gender`, `dob`, `club`, `email_address`, `medical_conditions`, `emergency_contact_name`, `emergency_contact_number`, `registration_timestamp`) VALUES
('John', 'Doe', 'male', '1995-13-01', NULL, 'john.doe@example.com', NULL, 'Unused', 'Unused', NOW());
INSERT INTO `registrations` (`first_name`, `last_name`, `gender`, `dob`, `club`, `email_address`, `medical_conditions`, `emergency_contact_name`, `emergency_contact_number`, `registration_timestamp`) VALUES
('John', 'Doe', 'male', '01-01-1995', NULL, 'john.doe@example.com', NULL, 'Unused', 'Unused', NOW());
INSERT INTO `registrations` (`first_name`, `last_name`, `gender`, `dob`, `club`, `email_address`, `medical_conditions`, `emergency_contact_name`, `emergency_contact_number`, `registration_timestamp`) VALUES
('John', 'Doe', 'f', '1995-01-01 ', NULL, 'john.doe@example.com', NULL, 'Unused', 'Unused', NOW());
INSERT INTO `registrations` (`first_name`, `last_name`, `gender`, `dob`, `club`, `email_address`, `medical_conditions`, `emergency_contact_name`, `emergency_contact_number`, `registration_timestamp`) VALUES
('John', 'Doe', 'm', '1995-01-01 ', NULL, 'john.doe@example.com', NULL, 'Unused', 'Unused', NOW());
```
