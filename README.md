# Hospital Management System Database

A relational database project for a **Hospital Management System**, designed to centralize and streamline core hospital operations — patient records, doctor assignments, appointments, medications, departments, and billing — along with a simple GUI to interact with the database.

## 📋 Overview

The goal of this project is to design and implement a normalized relational database that simplifies hospital operations, plus a lightweight frontend interface demonstrating integration between the database and end users.

**Target audience:**
- **Hospital Staff** – manage patients, doctors, appointments, and bills
- **Doctors** – track schedules, patient records, and medications
- **Patients** – smoother experience with appointments, medications, and bills
- **Tech Teams** – maintain and extend the system in the future

## 🎯 Key Functionalities

- **Patient Management** – personal details, medical history, legal guardians, contact info
- **Doctor Management** – specialization, assigned department, and schedule
- **Appointment Scheduling** – manage appointments between patients and doctors
- **Medication Tracking** – records of medications prescribed to patients
- **Department Management** – hospital structure and assigned doctors
- **Billing** – generate and manage patient bills and payment status

## 🗂️ Entity-Relationship Diagram (ERD)

**Entities:** Patient, Doctor, Appointment, Medicine, Department, Family Members, Billing

| Entity | Key Attributes |
|---|---|
| Patient | P_ID (PK), Fname, Lname, Age, Gender, Phone, Address |
| Doctor | DID (PK), D_name, Speciality |
| Department | Dep_ID (PK), Name |
| Appointment | AppID (PK), Date, Time |
| Medicine | MID (PK), Name, Dosage |
| Family Members | F_ID (PK), Name, Relationship |
| Billing | B_ID (PK), Amount, Payment Status |

**Relationships:**
- **Support** (Patient ↔ Family Members) – partial / total participation
- **Consult** (Patient ↔ Doctor) – total / partial participation
- **Work At** (Doctor ↔ Appointment) – partial / total participation
- **Works At** (Doctor ↔ Department) – total / partial participation
- **Takes** (Patient ↔ Medicine) – many-to-many
- **Has** (Patient ↔ Billing) – total / partial participation

## 🏗️ Database Schema & Tables

The database includes the following normalized tables:

1. **patient** – core patient info
2. **billing** – billing amount & payment status (FK → patient)
3. **phonenumber** – multi-valued attribute table for patient phones
4. **family_members** – weak entity linked to patient
5. **appointment** – appointment date/time (FK → patient)
6. **doctor** – doctor info (FK → department)
7. **department** – department details
8. **medication** – medicine name & dosage
9. **work_at** – many-to-many link (doctor ↔ appointment)
10. **consult** – many-to-many link (doctor ↔ patient)
11. **takes** – many-to-many link (patient ↔ medicine)

Foreign keys maintain referential integrity across all relationships, and the schema follows normalization rules to eliminate redundancy.

## 🧩 Normalization

The design was normalized through **1NF, 2NF, and beyond**:
- **1NF:** Ensured atomic values, eliminated repeating groups (e.g., separated phone numbers into their own table), and defined unique primary keys.
- **2NF:** Removed partial dependencies by splitting composite-key tables (e.g., Patient/Medicine, Doctor/Appointment, Doctor/Department) into independent entities connected via junction tables.
- Further decomposition ensured every non-key attribute depends only on the whole primary key, improving data integrity and scalability.

## 💻 SQL Implementation

Implemented in SQL Server, including:
- `CREATE DATABASE` and `CREATE TABLE` statements with primary/foreign key constraints
- Sample data inserted for all core tables (Departments, Doctors, Patients, Billing, Medicines, Appointments, Family, Prescriptions, etc.)
- Additional joined queries/views combining related tables, such as:
  - Patient + Billing + Phone Numbers
  - Patient + Family
  - Doctor + Patient (via HealLink)
  - Patient + Medicine
  - Doctor + Department
  - Appointments + Patients / Doctors

## 🖥️ Graphical User Interface (GUI)

A simple desktop GUI was built to interact with the patient data, supporting:
- **Add Patient** – input new patient records
- **Edit Patient** – update existing patient information
- **Delete Patient** – remove patient records
- **Search Patient** – look up by first/last name
- **View Table** – display all patient records

## 🛠️ Tools Used
- SQL Server (database design & implementation)
- Draw.io / ERD tool (Entity-Relationship Diagram & normalization diagrams)
- Desktop GUI framework (patient data interface)

## 👥 Team Members

| ID | Name | Role |
|---|---|---|
| 23012036 | Jessica Ashraf Gorgy | Business Requirements + Report |
| 23011606 | Hadeer Mohamed Ramadan | GUI |
| 23011607 | Hana Aly Abdelmoteleb | GUI |
| 23012280 | Wafaa Gamal Elrashidy | ERD |
| 23010118 | Ziad Mostafa Mohamed | Database Schema |
| 23011155 | Mariam Mahmoud Abdelkhaleq | SQL Implementation |
| 23011066 | Habiba Yehia Shaaban | Normalization |
| 23010137 | Habiba Samy Mohamed Youssef | SQL Implementation |

## 💡 Conclusion

This system provides a comprehensive, scalable, and normalized solution for managing hospital operations — improving efficiency in patient care, doctor scheduling, medication tracking, and billing.

## 📌 How to Use
1. Clone this repository
2. Run the SQL script to create the database and populate sample data
3. Run the GUI application to interact with patient records

---
*Feel free to fork this project or reach out with suggestions for improvement!*