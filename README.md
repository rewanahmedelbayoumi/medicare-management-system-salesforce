# MediCare Management System

A comprehensive database management system designed to streamline hospital and medical center operations by efficiently managing patients, doctors, departments, appointments, and medications.

---

## Project Overview

The MediCare Management System is built to improve healthcare workflow efficiency through structured data management and relational database design.  
It ensures seamless integration between hospital entities while enabling accurate data retrieval and reporting.

This system is implemented using Salesforce and relies on relational database principles to model real-world hospital operations.

---

## Key Features

### Patient Management
- Centralized storage of patient records  
- Tracks diagnosis, admission details, and personal information  

### Doctor Scheduling
- Manages doctor availability and specialization  
- Organizes structured work schedules  

### Appointment Coordination
- Handles booking between patients and doctors  
- Tracks appointment date and time efficiently  

### Medication Tracking
- Records prescribed medications and dosages  
- Links prescriptions to specific patients  

---

## Database Design

### Patients
**Fields:**
- Name (Text)  
- National ID (Number)  
- Age (Number)  
- Gender (Picklist: Male / Female)  
- Phone Number (Number)  
- Address (Text)  
- Admission Date (Date)  
- Diagnosis (Text)  

**Relationships:**
- One-to-Many with Appointments  
- One-to-Many with Medications  

---

### Doctors
**Fields:**
- Name (Text)  
- National ID (Number)  
- Specialization (Picklist)  
- Phone Number (Number)  
- Schedule (Text)  

**Relationships:**
- One-to-Many with Appointments  
- Many-to-One with Departments  

---

### Departments
**Fields:**
- Name (Text)  
- Department Number (Number)  
- Description (Text)  

**Relationships:**
- One-to-Many with Doctors  

---

### Appointments
**Fields:**
- Patient (Lookup → Patients)  
- Doctor (Lookup → Doctors)  
- Appointment Date (Date)  
- Appointment Time (Time)  

**Relationships:**
- Many-to-One with Patients  
- Many-to-One with Doctors  

---

### Medications
**Fields:**
- Name (Text)  
- Dosage (Text)  
- Usage Instructions (Text)  
- Prescribed For (Lookup → Patients)  

**Relationships:**
- Many-to-One with Patients  

---

## Technology Stack

- Salesforce Platform  
- Relational Database Design  
- Entity Relationship Modeling (ERD Concepts)  

---

## Impact

This system demonstrates how modern information systems can transform healthcare operations by:
- Reducing administrative workload  
- Improving data accuracy  
- Enhancing patient care efficiency  
- Enabling structured reporting and analysis  

---

## Author

Developed as an academic project to demonstrate database design, relational modeling, and real-world healthcare system implementation.
