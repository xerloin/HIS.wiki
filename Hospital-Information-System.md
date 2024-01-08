# Workflow Hospital Information System

![WhatsApp Image 2024-01-08 at 09 31 21](https://github.com/xerloin/HIS/assets/155693776/738866d6-a3c6-4b10-91be-6e4c70d42942)

| No | Step | Details | Actor |
| :---:| :---:| :---: | :---: |
|1 | Registrasi | Pasien Registrasi untuk menyimpan data demografi seperti nama, umur, jenis kelamin, dan keluhan penyakit| Pasien & Receptionist |
|2 | Penjadwalan Dokter | Resepsionis akan menjadwalkan pertemuan pasien dengan dokter | Receptionist |
|3 | Diagnosis | mendiognosis penyakit yang diderita pasien | Physician |
|4 | Treatment | melakukan pengobatan dan pemberian obat kepada pasien | Physician |
|5 | Rawat inap ? | dokter akan menentukan pasien perlu rawat inap atau tidak, jika tidak akan diberikan resep obat. | Physician |
|6 | Penempatan Kamar | perawat mengatur kamar inap untuk pasien | Nurse |
|7 | Monitoring | dokter melakukan pemeriksaan berkala pasien | Physician |
|8 | Discharge | dokter menentukan pasien bisa pulang atau tidak | Physician |
|9 | Monitoring Pre Discharge | perawat mengatur jadwal untuk pengecekan berkala pasien | Nurse |
|10 | Pembayaran | pembayaran setelah mendapatkan resep obat, biaya rawat inap, dan pengobatan | Receptionist |
|11 | Pengambilan Obat | setelah melakukan pembayaran pasien bisa mengambil obat | Patient |

## User & Permission

<details>

<summary>Roles & Permission</summary>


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

</details>

### Patient Registration & Data Management
