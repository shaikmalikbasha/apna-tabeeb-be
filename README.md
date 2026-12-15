-- ============================================================================
-- 1. CLINICS: Each branch / clinic location (e.g., Kurnool branch, Narasaraopet branch)
-- ============================================================================
CREATE TABLE clinics (
  id BIGINT PRIMARY KEY,                        -- Unique clinic ID | Example: 101
  name VARCHAR(120) NOT NULL,                   -- Clinic display name | Example: 'Sri Sai Clinic - Kurnool'
  city VARCHAR(60) NOT NULL,                    -- Town or city | Example: 'Kurnool'
  phone VARCHAR(20),                            -- Clinic contact number | Example: '+919848011122'
  is_active BOOLEAN DEFAULT TRUE,               -- Whether clinic is currently operating | Example: TRUE
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP -- Record creation time | Example: '2026-12-13 08:30:00'
);

-- ============================================================================
-- 2. STAFF_USERS: Doctors, assistant doctors, nurses, and front-desk staff
-- ============================================================================
CREATE TABLE staff_users (
  id BIGINT PRIMARY KEY,                        -- Unique staff user ID | Example: 501
  clinic_id BIGINT NOT NULL,                    -- Primary clinic ID | Example: 101
  full_name VARCHAR(100) NOT NULL,              -- Staff member's full name | Example: 'Dr. Ramesh Rao'
  role VARCHAR(30) NOT NULL,                    -- Role: MAIN_DOCTOR, ASSISTANT_DOCTOR, NURSE, FRONT_DESK | Example: 'MAIN_DOCTOR'
  phone VARCHAR(20),                            -- Login or contact phone | Example: '+919848022233'
  pin_or_password_hash VARCHAR(255) NOT NULL,   -- Hashed PIN or password for fast login | Example: '$2b$10$...'
  is_active BOOLEAN DEFAULT TRUE,               -- Active status (FALSE if staff left) | Example: TRUE
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Record creation time | Example: '2026-12-13 08:35:00'
  FOREIGN KEY (clinic_id) REFERENCES clinics(id)
);

-- ============================================================================
-- 3. PATIENTS: Core patient identity shared across visits within a clinic
-- ============================================================================
CREATE TABLE patients (
  id BIGINT PRIMARY KEY,                        -- Unique patient ID | Example: 9001
  clinic_id BIGINT NOT NULL,                    -- Clinic where patient is registered | Example: 101
  full_name VARCHAR(100) NOT NULL,              -- Patient full name | Example: 'Lakshmi Devi'
  age_years INT,                                -- Age in years (quick entry for lean clinics) | Example: 48
  gender VARCHAR(15),                           -- Gender: MALE, FEMALE, OTHER | Example: 'FEMALE'
  phone VARCHAR(20) NOT NULL,                   -- Mobile number (key lookup for repeat visits) | Example: '+919440155566'
  known_allergies TEXT,                         -- Key drug/food allergies shown on one-pager | Example: 'Penicillin, Sulfa'
  chronic_conditions TEXT,                      -- Baseline conditions like DM/HTN | Example: 'Type 2 Diabetes, Hypertension'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- First registration timestamp | Example: '2026-12-13 09:00:00'
  FOREIGN KEY (clinic_id) REFERENCES clinics(id)
);

-- ============================================================================
-- 4. VISITS: Daily patient token / encounter tracking through the 4 stages
-- ============================================================================
CREATE TABLE visits (
  id BIGINT PRIMARY KEY,                        -- Unique visit ID | Example: 45001
  clinic_id BIGINT NOT NULL,                    -- Clinic where visit takes place | Example: 101
  patient_id BIGINT NOT NULL,                   -- Patient coming in for consultation | Example: 9001
  visit_date DATE NOT NULL,                     -- Queue day (resets token numbering per day/clinic) | Example: '2026-12-13'
  token_number INT NOT NULL,                    -- Daily queue token number | Example: 14
  main_doctor_id BIGINT,                        -- Assigned main doctor (for 1-3 doctor clinics) | Example: 501
  assistant_doctor_id BIGINT,                   -- Assistant doctor who prepped the chart | Example: 502
  stage VARCHAR(30) NOT NULL,                   -- Current stage: WAITING_NURSE, WAITING_ASST_DOC, WAITING_MAIN_DOC, POST_VISIT_RX, DONE | Example: 'WAITING_MAIN_DOC'
  chief_complaint VARCHAR(255),                 -- Short reason for visit | Example: 'Fever and body pain for 2 days'
  consultation_fee DECIMAL(10,2) DEFAULT 0.00,  -- Fee collected for this visit | Example: 300.00
  fee_paid BOOLEAN DEFAULT FALSE,               -- Whether consultation fee is paid | Example: TRUE
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Token creation time | Example: '2026-12-13 09:15:00'
  FOREIGN KEY (clinic_id) REFERENCES clinics(id),
  FOREIGN KEY (patient_id) REFERENCES patients(id),
  FOREIGN KEY (main_doctor_id) REFERENCES staff_users(id),
  FOREIGN KEY (assistant_doctor_id) REFERENCES staff_users(id)
);

-- ============================================================================
-- 5. VITALS_RECORDS: Pre-condition vitals captured by Nurse before doctor consult
-- ============================================================================
CREATE TABLE vitals_records (
  id BIGINT PRIMARY KEY,                        -- Unique vitals entry ID | Example: 70001
  visit_id BIGINT NOT NULL,                     -- Linked patient visit | Example: 45001
  recorded_by_user_id BIGINT NOT NULL,          -- Nurse / staff who captured vitals | Example: 503
  bp_systolic INT,                              -- Top blood pressure reading (mmHg) | Example: 140
  bp_diastolic INT,                             -- Bottom blood pressure reading (mmHg) | Example: 90
  pulse_bpm INT,                                -- Heart rate (beats per minute) | Example: 88
  temperature_f DECIMAL(4,1),                   -- Body temperature in Fahrenheit | Example: 101.2
  spo2_percent INT,                             -- Oxygen saturation percentage | Example: 98
  weight_kg DECIMAL(5,2),                       -- Weight in kilograms | Example: 62.50
  blood_sugar_mg_dl INT,                        -- Random/fasting sugar if checked | Example: 185
  recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Time vitals were recorded | Example: '2026-12-13 09:20:00'
  FOREIGN KEY (visit_id) REFERENCES visits(id),
  FOREIGN KEY (recorded_by_user_id) REFERENCES staff_users(id)
);

-- ============================================================================
-- 6. PRE_CONSULT_NOTES: Assistant doctor's structured summary for Main Doctor's one-pager
-- ============================================================================
CREATE TABLE pre_consult_notes (
  id BIGINT PRIMARY KEY,                        -- Unique pre-consult note ID | Example: 80001
  visit_id BIGINT NOT NULL,                     -- Linked patient visit | Example: 45001
  assistant_doctor_id BIGINT NOT NULL,          -- Assistant doctor who prepared summary | Example: 502
  history_summary TEXT,                         -- Concise history of present illness | Example: 'High fever since yesterday evening, mild headache, no vomiting'
  current_meds TEXT,                            -- Medicines patient is already taking | Example: 'Telmisartan 40mg OD, Metformin 500mg BD'
  key_lab_notes TEXT,                           -- Quick lab summary if patient brought reports | Example: 'CBC normal, platelets 2.1L'
  one_pager_summary TEXT,                       -- Crisp bullet summary shown to Main Doctor | Example: '48F, known DM/HTN, 2d fever, BP 140/90, SpO2 98%, no drug allergy'
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Last update time before main consult | Example: '2026-12-13 09:26:00'
  FOREIGN KEY (visit_id) REFERENCES visits(id),
  FOREIGN KEY (assistant_doctor_id) REFERENCES staff_users(id)
);

-- ============================================================================
-- 7. PRESCRIPTIONS: Paper photo + post-visit digitized prescription header
-- ============================================================================
CREATE TABLE prescriptions (
  id BIGINT PRIMARY KEY,                        -- Unique prescription ID | Example: 95001
  visit_id BIGINT NOT NULL,                     -- Linked patient visit | Example: 45001
  prescribed_by_doctor_id BIGINT NOT NULL,      -- Main doctor who wrote the prescription | Example: 501
  entered_by_user_id BIGINT NOT NULL,           -- Assistant/scribe who digitized it after visit | Example: 502
  paper_photo_url TEXT,                         -- Photo of handwritten paper Rx for backup | Example: 'https://cdn.example.com/rx/45001.jpg'
  diagnosis_note VARCHAR(255),                  -- Short diagnosis note (optional) | Example: 'Viral fever'
  advice_note TEXT,                             -- Diet/hydration/follow-up advice | Example: 'Drink plenty of fluids; review after 3 days if fever persists'
  status VARCHAR(20) NOT NULL DEFAULT 'DRAFT',  -- DRAFT or VERIFIED | Example: 'VERIFIED'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Digitization timestamp | Example: '2026-12-13 09:35:00'
  FOREIGN KEY (visit_id) REFERENCES visits(id),
  FOREIGN KEY (prescribed_by_doctor_id) REFERENCES staff_users(id),
  FOREIGN KEY (entered_by_user_id) REFERENCES staff_users(id)
);

-- ============================================================================
-- 8. PRESCRIPTION_ITEMS: Individual medicines inside a digitized prescription
-- ============================================================================
CREATE TABLE prescription_items (
  id BIGINT PRIMARY KEY,                        -- Unique medicine line ID | Example: 105001
  prescription_id BIGINT NOT NULL,              -- Parent prescription ID | Example: 95001
  medicine_name VARCHAR(150) NOT NULL,          -- Brand or generic medicine name | Example: 'Dolo 650mg Tab'
  dosage_pattern VARCHAR(50),                   -- Morning-Afternoon-Night pattern | Example: '1-1-1'
  meal_timing VARCHAR(40),                      -- Before/after food instruction | Example: 'After Food'
  duration_days INT,                            -- Number of days to take | Example: 3
  notes VARCHAR(200),                           -- Extra instructions (e.g., SOS for fever) | Example: 'SOS if temp > 100F'
  FOREIGN KEY (prescription_id) REFERENCES prescriptions(id)
);
