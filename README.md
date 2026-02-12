Healthcare Clinical Ontology Design Using OWL in Protégé

This project focuses on the design and implementation of a Healthcare Clinical Ontology using OWL 2 in Protégé to formally represent medical knowledge in a structured, semantic, and machine-interpretable way. The primary goal is to model core healthcare concepts such as patients, doctors, diseases, diagnoses, treatments, medications, hospitals, and medical records, and to define logical relationships between them using Description Logic principles.

The ontology is organized into a hierarchical class structure (TBox). The main superclass is Person, with subclasses Patient, Doctor, and Nurse. Other core classes include Disease (with subclasses InfectiousDisease and ChronicDisease), Diagnosis, Treatment (Therapy, SurgicalProcedure, MedicationTreatment), Medication, ClinicalEvent (Appointment, Admission, Surgery), Hospital, and MedicalRecord. This taxonomy ensures clear semantic classification and supports inheritance of properties.

Object properties define relationships between entities. For example, treats links a Doctor to a Patient, hasDiagnosis connects a Patient to a Diagnosis, diagnosedWith links a Diagnosis to a Disease, and admittedTo connects a Patient to a Hospital. 

Data properties describe attributes of individuals, such as FullName,Age,Gender, and PatientID for patients, and Specialization and LicenseNumber for doctors. Functional properties (e.g., PatientID, LicenseNumber) ensure uniqueness constraints within the ontology.
