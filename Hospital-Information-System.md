# Hospital Information System

1. **Introduction**
   - Hospital Information System (HIS) is integrated software solution designed to optimize management of various healthcare processes within hospital or medical facility.

2. **Objective**
   - Objective of HIS to efficently manage patient information, facilitate seamless communucation between hospital staff, and ensure accurates and accesible electronic health record.

3. **Scope**
   - the scope of work for Hospital Information System (HIS) is integration and implementation software solution to address the needs of a hospital or medical facility.

4. **Specification**
   - Front end application using next.js.
   - Back end application using Golang.

5. **Workflow Hospital Information System**

![Diagram V3](https://github.com/xerloin/HIS/assets/155693776/c59c2430-f9a1-4a28-a9d9-b11c451df378)

| No | Step | Details | Actor |
| :---:| :---:| :---: | :---: |
|1 | Registration | Patient registry for collecting demographic data name, date of birth, gender and medical record.| Pasient & Receptionist |
|2 | Physician Scheduling | receptionist will make schedule for physician | Receptionist |
|3 | Diagnose | diagnose health problem from patient| Physician |
|4 | Treatment | physician do treatment from the result of diagnose | Physician |
|5 | Hospitalization? | physician will determine patient needs hospitalization or not, if not patient get the prescription. | Physician |
|6 | Ward Appointment | Nurse will make appointment ward for patient | Nurse |
|7 | Monitoring | physician will monitor patient health | Physician |
|8 | Discharge | physician will determine patient healthy or not | Physician |
|9 | Monitoring Pre Discharge | nurse will schedule periodic checkup after discharge | Nurse |
|10 | Paymentt | payment after get billing information about ward, prescription, and diagnose fee. | Receptionist |
|11 | Pengambilan Obat | after payment patient pick up the prescription | Patient |

***

## **System Architecture**

![system architecture v2](https://github.com/xerloin/HIS/assets/155693776/457f253a-32d6-4205-be00-e45323283bbb)

### **User & Permission**

* Administrator

  **User Management:**
     - Create, modify, and deactivate user accounts.
     - Assign and manage user roles.
  
  **System Configuration:**
     - Configure system settings, preferences, and defaults.
     - Manage system integrations.

  **Access Control:**
     - Define and manage access control policies.
     - Assign permissions to different user roles.

* Healthcare Provider (Physician)

  **Patient Records:**
     - Access and update patient demographic information.
     - View and edit electronic health records (EHR) and clinical notes.

  **Appointment Management:**
     - Schedule, reschedule, and cancel patient appointments.
     - Access own and team's appointment schedules.

  **Diagnoses and Treatment:**
     - Enter and update diagnoses.
     - Develop and modify treatment plans.

  **Medication Management:**
     - Prescribe medications.
     - View and manage medication history.
    
* Nurse

  **Patient Records:**
     - Access and update patient demographic information.
     - View and update electronic health records (EHR) and clinical notes.
  
  **Appointment Management:**
     - Schedule, reschedule, and cancel patient appointments.
     - Access own and team's appointment schedules.

  **Vital Signs and Measurements:**
     - Record and update vital signs and measurements.
     - Access and update nursing notes.

  **Medication Administration:**
     - Record and update medication administration.
     - View medication history.

* Front Desk Staff

  **Patient Registration:**
      - Register new patients and update demographic information.
      - Verify insurance details.
        
  **Appointment Management:**
     - Schedule, reschedule, and cancel patient appointments.
     - Access appointment schedules for providers.

  **Billing and Invoicing:**
     - Generate and manage billing statements.
     - Verify insurance coverage.

***

#### **Patient Registration & Data Management**

* Patient Registration Process

  **Patient Register**
    - Collecting initial information, including name, date of birth, and contack details.
    - Verifying Patient data with government id or medical record
    - Collecting demographic information and recording medical record

* Data Management
  
  **Data Accuracy**
    - System use validation check to ensure all data entered accurate and complete
    - Staff double information with the patient.

  **Data Privacy & Security**
    - Encrypted Data patient
    - Controlled access user and permisssion
    - Maintain healthcare regulation HIPAA

***

##### **Medical History & Record Management**

* Storage of medical record
  
  **Medical record are stored in centralized storage within HIS. The data is structured to allow quick access and ensured accucary. medical record are personal information, medical history, diagnoses, treatment plant, medication. data backed regularly to avoid loss and corrupt data.**

* Retrieval medical record

  **Hospital staff can retrieve medical record from secure login to the HIS. System ensure that only authorized personel have access to patient record. staff can search patient record using identifier like name, date of birth, or patient ID.**

* Updating medical record

  **Hospital staff can update patient record when there new information, only authorized staff can change information on patient record. system will track changes with timestamps and user identification to maintain audit trail. it ensure the records current change reflect on medical history patient.**

***

##### **Scheduling & Appointment Management**

* Appointment Scheduling

  **Feature appointment scheduling:**
    - Date & Time selection  : Allow staff or patient to choose preferred dates and time from available slots.
    - Physician Selection    : Allow staff or patient to choose physician or department healthcare.
    - Automated Confirmation : send confirmation to patient for appointment via email or SMS.

* Appointment Rescheduling

  **Features Rescheduling:**
    - Easy access        : give simple process for patient or staff to change appointment details.
    - Availability Check : display available date and time physician for rescheduling.
    - Automated updates  : send update appointment update and confirmation to patient and physician.

* Appointment Cancellations

  **Feature Appointment Cancellations:**
    - Simple Process : allow patient or staff easily cancel appointment
    - Policy Enforcement : Applies cancellation policies and potential penalty fee.
    - Automated Follow Up : offer rescheduling option to patient.

* Multiple & Reccuring Appointment

  **Features Include:**
    - Batch Scheduling : Allowing staff scheduling of multiple appointment simultaneously.
    - Reccuring Pattern : Support setting up appointment on a regular basis.

***




   


