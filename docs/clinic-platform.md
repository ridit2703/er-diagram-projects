# Clinic System – ER Diagram

## Entities

### Clinic
- Stores clinic information including clinic name, address, contact details, and timestamps.

### Patient
- Maintains patient personal details such as name, phone number, email, gender, and date of birth.

### Doctor
- Contains doctor information including specialization, experience, and contact details.

### Specialization
- Defines medical specializations such as cardiology, dermatology, orthopedics, etc.

### Appointment
- Manages appointment scheduling between patients and doctors at specific clinics.

### Consultation
- Stores consultation records including diagnosis, doctor notes, and consultation details.

### Test
- Maintains information about medical tests including test name, description, and cost.

### Prescribed_Test
- Tracks tests prescribed during consultations along with their status.

### Report
- Stores generated medical test reports and related files.

### Payment
- Records payment transactions for appointments and consultations.

---

# Short Explanation

This ER diagram models a Clinic Management System designed to manage patient appointments, doctor consultations, medical tests, reports, and payment operations efficiently.

The system stores clinic details along with doctor and patient information. Doctors are associated with specific medical specializations, allowing patients to book appointments based on healthcare needs.

During consultations, doctors can record diagnoses, notes, and prescribe medical tests. Prescribed tests are managed through the `Prescribed_Test` entity, while generated reports are stored in the `Report` entity for future reference.

The system also includes a payment module to track payments related to appointments and consultations.

Overall, the design supports clinic management, appointment scheduling, consultations, medical testing, report generation, and payment tracking in a structured and scalable manner.