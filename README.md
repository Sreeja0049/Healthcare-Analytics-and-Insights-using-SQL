# Healthcare-Analytics-and-Insights-using-SQL
SQL project on healthcare data management and analytics (30+ queries, ER diagram, sample dataset)
-- Create Database
CREATE DATABASE Healthcaredb;
USE Healthcaredb;

-- Hospitals Table
CREATE TABLE Hospitals (
    hospital_id INT PRIMARY KEY,
    name VARCHAR(100),
    branch_city VARCHAR(50),
    state VARCHAR(50)
);

-- Doctors Table
CREATE TABLE Doctors (
    doctor_id INT PRIMARY KEY,
    name VARCHAR(100),
    speciality VARCHAR(50),
    experience INT,
    hospital_id INT,
    FOREIGN KEY (hospital_id) REFERENCES Hospitals(hospital_id)
);

-- Patients Table
CREATE TABLE Patients (
    patient_id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    gender VARCHAR(10),
    city VARCHAR(50),
    hospital_id INT,
    FOREIGN KEY (hospital_id) REFERENCES Hospitals(hospital_id)
);

-- Appointments Table
CREATE TABLE Appointments (
    appointment_id INT PRIMARY KEY,
    patient_id INT,
    doctor_id INT,
    appointment_date DATE,
    status VARCHAR(20),
    FOREIGN KEY (patient_id) REFERENCES Patients(patient_id),
    FOREIGN KEY (doctor_id) REFERENCES Doctors(doctor_id)
);

-- Treatments Table
CREATE TABLE Treatments (
    treatment_id INT PRIMARY KEY,
    appointment_id INT,
    diagnosis VARCHAR(100),
    cost DECIMAL(10,2),
    FOREIGN KEY (appointment_id) REFERENCES Appointments(appointment_id)
);

-- Billing Table
CREATE TABLE Billing (
    bill_id INT PRIMARY KEY,
    appointment_id INT,
    amount DECIMAL(10,2),
    payment_status VARCHAR(20),
    FOREIGN KEY (appointment_id) REFERENCES Appointments(appointment_id)
);

-- Insert Hospitals
INSERT INTO Hospitals VALUES
(1, 'Apollo Hospital', 'Delhi', 'Delhi'),
(2, 'Apollo Hospital', 'Mumbai', 'Maharashtra'),
(3, 'Apollo Hospital', 'Bangalore', 'Karnataka'),
(4, 'Apollo Hospital', 'Hyderabad', 'Telangana'),
(5, 'Apollo Hospital', 'Chennai', 'Tamil Nadu'),
(6, 'Apollo Hospital', 'Kolkata', 'West Bengal');

-- Insert Doctors
INSERT INTO Doctors VALUES
-- Delhi
(101, 'Dr. Meera Singh', 'Cardiologist', 12, 1),
(102, 'Dr. Arjun Sharma', 'Dermatologist', 8, 1),
(103, 'Dr. Kavita Joshi', 'Neurologist', 15, 1),
-- Mumbai
(104, 'Dr. Rakesh Menon', 'Orthopedic', 10, 2),
(105, 'Dr. Priya Nair', 'Pediatrician', 7, 2),
(106, 'Dr. Vivek Agarwal', 'General Physician', 9, 2),
-- Bangalore
(107, 'Dr. Kiran Rao', 'Cardiologist', 18, 3),
(108, 'Dr. Sameer Khan', 'Dermatologist', 6, 3),
(109, 'Dr. Anjali Verma', 'Gynecologist', 14, 3),
-- Hyderabad
(110, 'Dr. Neha Kapoor', 'Orthopedic', 11, 4),
(111, 'Dr. Sanjay Patel', 'Neurologist', 16, 4),
(112, 'Dr. Smita Reddy', 'Pediatrician', 12, 4),
-- Chennai
(113, 'Dr. Rohit Roy', 'Cardiologist', 20, 5),
(114, 'Dr. Anjali Das', 'Dermatologist', 9, 5),
(115, 'Dr. Deepak Iyer', 'General Physician', 8, 5),
-- Kolkata
(116, 'Dr. Suman Gupta', 'Neurologist', 17, 6),
(117, 'Dr. Partha Ghosh', 'Orthopedic', 13, 6),
(118, 'Dr. Alka Sen', 'Gynecologist', 10, 6);

-- Insert Patients
INSERT INTO Patients VALUES
(201, 'Ravi Kumar', 45, 'Male', 'Mumbai', 2),
(202, 'Anita Sharma', 32, 'Female', 'Hyderabad', 4),
(203, 'Rohit Sharma', 25, 'Male', 'Kolkata', 6),
(204, 'Sunita Sharma', 50, 'Female', 'Delhi', 1),
(205, 'Aman Yadav', 36, 'Male', 'Bangalore', 3),
(206, 'Suresh Gupta', 55, 'Male', 'Chennai', 5),
(207, 'Pooja Gupta', 28, 'Female', 'Delhi', 1),
(208, 'Alok Mehta', 42, 'Male', 'Hyderabad', 4),
(209, 'Meena Agarwal', 60, 'Female', 'Mumbai', 2),
(210, 'Rohit Agarwal', 34, 'Male', 'Kolkata', 6),
(211, 'Rahul Verma', 40, 'Male', 'Hyderabad', 4),
(212, 'Kavita Joshi', 35, 'Female', 'Chennai', 5),
(213, 'Ajay Joshi', 33, 'Male', 'Delhi', 1),
(214, 'Neelam Gupta', 29, 'Female', 'Mumbai', 2),
(215, 'Tarun Malhotra', 50, 'Male', 'Bangalore', 3),
(216, 'Arjun Reddy', 29, 'Male', 'Kolkata', 6),
(217, 'Deepa Reddy', 50, 'Female', 'Delhi', 1),
(218, 'Neha Reddy', 26, 'Female', 'Bangalore', 3),
(219, 'Ramesh Rao', 47, 'Male', 'Chennai', 5),
(220, 'Vikram Rao', 31, 'Male', 'Hyderabad', 4),
(221, 'Priya Rao', 42, 'Female', 'Delhi', 1),
(222, 'Priya Menon', 31, 'Female', 'Mumbai', 2),
(223, 'Vivek Menon', 52, 'Male', 'Hyderabad', 4),
(224, 'Geeta Nair', 29, 'Female', 'Kolkata', 6),
(225, 'Arvind Nair', 38, 'Male', 'Chennai', 5),
(226, 'Alok Das', 47, 'Male', 'Bangalore', 3),
(227, 'Sunita Das', 39, 'Female', 'Delhi', 1),
(228, 'Shalini Ghosh', 29, 'Female', 'Hyderabad', 4),
(229, 'Rohit Sen', 44, 'Male', 'Mumbai', 2),
(230, 'Parul Sen', 33, 'Female', 'Bangalore', 3),
(231, 'Karan Mukherjee', 27, 'Male', 'Chennai', 5);

-- Insert Appointments (some patients now have multiple visits)
INSERT INTO Appointments VALUES
(1001, 201, 101, '2025-01-12', 'Completed'),
(1002, 202, 102, '2025-01-15', 'Completed'),
(1003, 203, 103, '2025-01-18', 'Completed'),
(1004, 204, 101, '2025-01-20', 'Cancelled'),
(1005, 205, 102, '2025-01-22', 'Completed'),
(1006, 206, 104, '2025-01-23', 'Completed'),
(1007, 207, 105, '2025-01-25', 'Completed'),
(1008, 208, 106, '2025-01-26', 'Completed'),
(1009, 209, 104, '2025-01-28', 'Cancelled'),
(1010, 210, 106, '2025-01-29', 'Completed'),
(1011, 211, 107, '2025-01-30', 'Completed'),
(1012, 212, 108, '2025-02-01', 'Completed'),
(1013, 213, 109, '2025-02-02', 'Completed'),
(1014, 214, 107, '2025-02-04', 'Cancelled'),
(1015, 215, 109, '2025-02-05', 'Completed'),
(1016, 216, 110, '2025-02-06', 'Completed'),
(1017, 217, 111, '2025-02-07', 'Completed'),
(1018, 218, 112, '2025-02-09', 'Completed'),
(1019, 219, 111, '2025-02-10', 'Cancelled'),
(1020, 220, 112, '2025-02-11', 'Completed'),
(1021, 221, 113, '2025-02-12', 'Completed'),
(1022, 222, 114, '2025-02-13', 'Completed'),
(1023, 223, 115, '2025-02-15', 'Completed'),
(1024, 224, 113, '2025-02-16', 'Completed'),
(1025, 225, 115, '2025-02-17', 'Cancelled'),
(1026, 226, 116, '2025-02-18', 'Completed'),
(1027, 227, 117, '2025-02-19', 'Completed'),
(1028, 228, 118, '2025-02-20', 'Completed'),
(1029, 229, 116, '2025-02-21', 'Completed'),
(1030, 230, 117, '2025-02-22', 'Completed'),
(1031, 231, 118, '2025-02-23', 'Completed'),
-- Extra appointments for patients with multiple visits
(1032, 201, 106, '2025-03-01', 'Completed'), -- Ravi Kumar follow-up
(1033, 202, 111, '2025-03-02', 'Completed'), -- Anita Sharma multiple
(1034, 210, 118, '2025-03-03', 'Completed'), -- Rohit Agarwal again
(1035, 221, 101, '2025-03-04', 'Completed'), -- Priya Rao with another doctor
(1036, 218, 109, '2025-03-05', 'Completed'); -- Neha Reddy extra
INSERT INTO Appointments VALUES
(1037, 201, 101, '2025-03-10', 'Completed'), -- Ravi Kumar 3rd visit (cardio checkup again)
(1038, 202, 114, '2025-03-12', 'Completed'), -- Anita Sharma 3rd visit (dermatologist this time)
(1039, 218, 112, '2025-03-14', 'Completed'), -- Neha Reddy 3rd visit (pediatric follow-up)
(1040, 221, 113, '2025-03-16', 'Completed'), -- Priya Rao 3rd visit (same cardiologist)
(1041, 210, 118, '2025-03-18', 'Completed'); -- Rohit Agarwal 3rd visit (gyne issue follow-up)
-- Insert Treatments (added for multiple appointments)
INSERT INTO Treatments VALUES
(301, 1001, 'Heart Disease', 8500),
(302, 1002, 'Skin Allergy', 2200),
(303, 1003, 'Migraine', 4500),
(304, 1004, 'Fever', 0),
(305, 1005, 'Skin Allergy', 2300),
(306, 1006, 'Bone Fracture', 7000),
(307, 1007, 'Fever', 1200),
(308, 1008, 'General Checkup', 1500),
(309, 1009, 'Arthritis', 0),
(310, 1010, 'Diabetes', 3200),
(311, 1011, 'Angioplasty', 150000),
(312, 1012, 'Skin Allergy', 3000),
(313, 1013, 'Pregnancy Care', 9500),
(314, 1014, 'Heart Checkup', 0),
(315, 1015, 'Knee Replacement', 180000),
(316, 1016, 'Spinal Injury', 8000),
(317, 1017, 'Brain Tumor Surgery', 200000),
(318, 1018, 'Child Vaccination', 4000),
(319, 1019, 'Epilepsy', 0),
(320, 1020, 'Stroke', 16000),
(321, 1021, 'Bypass Surgery', 175000),
(322, 1022, 'Skin Allergy', 2100),
(323, 1023, 'Fever', 1000),
(324, 1024, 'Blood Pressure', 1900),
(325, 1025, 'Asthma', 0),
(326, 1026, 'Seizure Disorder', 13000),
(327, 1027, 'Hip Replacement Surgery', 120000),
(328, 1028, 'Maternity Care', 11500),
(329, 1029, 'Brain Stroke Surgery', 145000),
(330, 1030, 'Spinal Surgery', 160000),
(331, 1031, 'Uterus Surgery', 110000),
-- New treatments for multiple visits
(332, 1032, 'Follow-up Heart Check', 3000),
(333, 1033, 'Migraine', 5000),
(334, 1034, 'Gynecological Issue', 8500),
(335, 1035, 'Hypertension', 4000),
(336, 1036, 'Pregnancy Care Follow-up', 6000);
-- Extra Treatments for 3+ visits
INSERT INTO Treatments VALUES
(337, 1037, 'Post-Angioplasty Checkup', 4000),
(338, 1038, 'Skin Rash Treatment', 2500),
(339, 1039, 'Child Vaccination Booster', 3500),
(340, 1040, 'Cholesterol Management', 6000),
(341, 1041, 'Hormonal Treatment', 9000);
-- Insert Billing
INSERT INTO Billing VALUES
(401, 1001, 8500, 'Paid'),
(402, 1002, 2200, 'Paid'),
(403, 1003, 4500, 'Insurance'),
(404, 1004, 0, 'Cancelled'),
(405, 1005, 2300, 'Paid'),
(406, 1006, 7000, 'Paid'),
(407, 1007, 1200, 'Paid'),
(408, 1008, 1500, 'Paid'),
(409, 1009, 0, 'Cancelled'),
(410, 1010, 3200, 'Paid'),
(411, 1011, 150000, 'Paid'),
(412, 1012, 3000, 'Paid'),
(413, 1013, 9500, 'Insurance'),
(414, 1014, 0, 'Cancelled'),
(415, 1015, 180000, 'Insurance'),
(416, 1016, 8000, 'Paid'),
(417, 1017, 200000, 'Paid'),
(418, 1018, 4000, 'Paid'),
(419, 1019, 0, 'Cancelled'),
(420, 1020, 16000, 'Paid'),
(421, 1021, 175000, 'Insurance'),
(422, 1022, 2100, 'Paid'),
(423, 1023, 1000, 'Paid'),
(424, 1024, 1900, 'Paid'),
(425, 1025, 0, 'Cancelled'),
(426, 1026, 13000, 'Paid'),
(427, 1027, 120000, 'Paid'),
(428, 1028, 11500, 'Insurance'),
(429, 1029, 145000, 'Paid'),
(430, 1030, 160000, 'Paid'),
(431, 1031, 110000, 'Insurance'),
-- Billing for extra appointments
(432, 1032, 3000, 'Paid'),
(433, 1033, 5000, 'Insurance'),
(434, 1034, 8500, 'Paid'),
(435, 1035, 4000, 'Paid'),
(436, 1036, 6000, 'Insurance');
-- Extra Billing for 3+ visits
INSERT INTO Billing VALUES
(437, 1037, 4000, 'Paid'),
(438, 1038, 2500, 'Paid'),
(439, 1039, 3500, 'Insurance'),
(440, 1040, 6000, 'Paid'),
(441, 1041, 9000, 'Paid');

-- hospital and doctor insights 
-- 1. Get all hospitals and their branch cities
SELECT hospital_id, name, branch_city, state FROM Hospitals;

-- 2. List all doctors with their hospital names
SELECT d.doctor_id, d.name AS doctor, d.speciality, h.branch_city
FROM Doctors d
JOIN Hospitals h ON d.hospital_id = h.hospital_id;

-- 3. Count doctors in each hospital
SELECT h.name, h.branch_city, COUNT(d.doctor_id) AS total_doctors
FROM Hospitals h
LEFT JOIN Doctors d ON h.hospital_id = d.hospital_id
GROUP BY h.name, h.branch_city;

-- 4. Find doctors with more than 15 years of experience
SELECT name, speciality, experience
FROM Doctors
WHERE experience > 15;

-- 5.Show doctor experience levels
SELECT name, speciality, experience,
CASE
    WHEN experience < 5 THEN 'Junior'
    WHEN experience BETWEEN 5 AND 15 THEN 'Mid-level'
    ELSE 'Senior Specialist'
END AS experience_level
FROM Doctors;

-- 6. Show hospitals that have Cardiologists
SELECT DISTINCT h.name, h.branch_city,d.name 
FROM Doctors d
JOIN Hospitals h ON d.hospital_id = h.hospital_id
WHERE d.speciality = 'Cardiologist';

-- 7.List all doctors and their patients
SELECT d.doctor_id, d.name AS doctor_name, p.name AS patient_name, 
a.appointment_date FROM Doctors d
LEFT JOIN Appointments a ON d.doctor_id = a.doctor_id
LEFT JOIN Patients p ON a.patient_id = p.patient_id
ORDER BY d.doctor_id;

-- 8.Which doctor performed the follow-up appointments
SELECT d.doctor_id, 
       d.name AS doctor_name, 
       COUNT(*) AS followup_count,
       GROUP_CONCAT(DISTINCT t.diagnosis) AS treatments
FROM Treatments t
JOIN Appointments a ON t.appointment_id = a.appointment_id
JOIN Doctors d ON a.doctor_id = d.doctor_id
WHERE t.diagnosis LIKE '%Follow-up%'
GROUP BY d.doctor_id, d.name
ORDER BY followup_count DESC;

-- 9. Find the doctor who handled the most appointments
SELECT d.name, COUNT(a.appointment_id) AS total_appointments
FROM Doctors d
JOIN Appointments a ON d.doctor_id = a.doctor_id
WHERE a.status = 'Completed'
GROUP BY d.name
ORDER BY total_appointments DESC Limit 5;

-- patients insights 

-- 10. List all patients and the hospital they are associated with

SELECT p.name AS patient,h.branch_city AS hospital_city
FROM Patients p
JOIN Hospitals h ON p.hospital_id = h.hospital_id;

-- 11. Find patients treated by Cardiologists
SELECT DISTINCT p.name, d.name AS doctor, d.speciality
FROM Patients p
JOIN Appointments a ON p.patient_id = a.patient_id
JOIN Doctors d ON a.doctor_id = d.doctor_id
WHERE d.speciality = 'Cardiologist' AND a.status = 'Completed';

-- 12.Find patients who had more than 2 appointments
SELECT p.patient_id, p.name AS patient_name, 
COUNT(a.appointment_id) AS total_appointments
FROM Appointments a
JOIN Patients p ON a.patient_id = p.patient_id
GROUP BY p.patient_id, p.name
HAVING COUNT(a.appointment_id) > 2;

-- 13. Show patients who had at least one follow-up treatment
SELECT DISTINCT p.patient_id, p.name AS patient_name,
d.name AS doctor_name,t.diagnosis AS treatment
FROM Patients p
JOIN Appointments a ON p.patient_id = a.patient_id
JOIN Treatments t ON a.appointment_id = t.appointment_id
JOIN Doctors d ON a.doctor_id = d.doctor_id
WHERE t.diagnosis LIKE '%Follow-up%'
ORDER BY p.patient_id;


-- 14. Retrieve patients treated by more than one doctor
SELECT p.patient_id, p.name AS patient_name, 
COUNT(DISTINCT a.doctor_id) AS doctors_seen
FROM Appointments a
JOIN Patients p ON a.patient_id = p.patient_id
GROUP BY p.patient_id, p.name
HAVING COUNT(DISTINCT a.doctor_id) > 1;


-- 15. List cancelled appointments with patient & doctor names

SELECT a.appointment_id, p.name AS patient, 
d.name AS doctor, a.appointment_date
FROM Appointments a
JOIN Patients p ON a.patient_id = p.patient_id
JOIN Doctors d ON a.doctor_id = d.doctor_id
WHERE a.status = 'Cancelled';



-- 16. Display the top 5 patients who have spent the most on billing
SELECT p.patient_id, p.name AS patient_name, SUM(b.amount) AS total_spent
FROM Billing b
JOIN Appointments a ON b.appointment_id = a.appointment_id
JOIN Patients p ON a.patient_id = p.patient_id
GROUP BY p.patient_id, p.name
ORDER BY total_spent DESC
LIMIT 5;

-- 17. Patients who had the most expensive treatment
SELECT p.name, t.diagnosis, t.cost
FROM Treatments t
JOIN Appointments a ON t.appointment_id = a.appointment_id
JOIN Patients p ON a.patient_id = p.patient_id
WHERE t.cost = (SELECT MAX(cost) FROM Treatments);

-- 18. Find patients treated for common diseases
SELECT DISTINCT p.name, t.diagnosis
FROM Patients p
JOIN Appointments a ON p.patient_id = a.patient_id
JOIN Treatments t ON a.appointment_id = t.appointment_id
WHERE t.diagnosis IN ('Fever', 'Skin Allergy', 'Diabetes');

-- Appointment & treatments insights

-- 19.Count total appointments
SELECT COUNT(*) AS total_appointments FROM Appointments;

-- 20.List appointments for a specific patient (e.g., patient_id = 201)
SELECT a.appointment_id, a.appointment_date, 
a.status
FROM Appointments a
WHERE a.patient_id = 201;

-- 21.Appointments in March 2025
SELECT a.appointment_id, p.name AS patient_name, 
a.appointment_date, a.status
FROM Appointments a
JOIN Patients p ON a.patient_id = p.patient_id
WHERE a.appointment_date BETWEEN '2025-03-01' AND '2025-03-31';

-- 22.Patients who visited more than once with treatment
SELECT 
    p.patient_id,
    p.name AS patient_name,
    COUNT(a.appointment_id) AS total_visits,
    GROUP_CONCAT(DISTINCT t.diagnosis ORDER BY t.diagnosis SEPARATOR ', ') AS treatment
FROM Patients p
JOIN Appointments a ON p.patient_id = a.patient_id AND a.status = 'Completed'
JOIN Treatments t ON a.appointment_id = t.appointment_id
GROUP BY p.patient_id, p.name
HAVING COUNT(a.appointment_id) > 1
ORDER BY total_visits DESC;

-- 23.Count of treatments by diagnosis type
SELECT diagnosis, COUNT(*) AS total_cases
FROM Treatments
GROUP BY diagnosis
ORDER BY total_cases desc limit 10;

-- 24.Highest surgery-related treatment costs
SELECT diagnosis, MAX(cost) AS highest_surgery_cost
FROM Treatments
WHERE diagnosis LIKE '%Surgery%'
GROUP BY diagnosis;

-- 25.patients who underwent surgery
SELECT p.name AS patient_name,a.appointment_id,
d.name AS doctor_name,t.diagnosis AS treatment,
    b.amount,b.payment_status
FROM Treatments t
JOIN Appointments a ON t.appointment_id = a.appointment_id
JOIN Patients p ON a.patient_id = p.patient_id
JOIN Doctors d ON a.doctor_id = d.doctor_id
JOIN Billing b ON a.appointment_id = b.appointment_id
WHERE t.diagnosis LIKE '%Surgery%'OR t.diagnosis LIKE '%Replacement%'
   OR t.diagnosis LIKE '%Angioplasty%'OR t.diagnosis LIKE '%Bypass%';

-- Billing and revenue insights 

-- 26.View all billing details with patient names and doctors

SELECT p.name AS patient_name, d.name AS doctor_name, 
       b.bill_id, b.amount, b.payment_status, a.appointment_date
FROM Billing b
JOIN Appointments a ON b.appointment_id = a.appointment_id
JOIN Patients p ON a.patient_id = p.patient_id
JOIN Doctors d ON a.doctor_id = d.doctor_id
ORDER BY b.bill_id ;

-- 27. Total revenue collected (Paid + Insurance)
SELECT SUM(amount) AS total_revenue
FROM Billing
WHERE payment_status IN ('Paid', 'Insurance');


-- 28.Revenue by Payment Method
SELECT payment_status, 
SUM(amount) AS total_amount, 
COUNT(*) AS no_of_bills
FROM Billing
GROUP BY payment_status;

-- 29.Revenue contribution by each hospital branch

SELECT h.branch_city, SUM(b.amount) AS total_revenue
FROM Billing b
JOIN Appointments a ON b.appointment_id = a.appointment_id
JOIN Patients p ON a.patient_id = p.patient_id
JOIN Hospitals h ON p.hospital_id = h.hospital_id
WHERE b.payment_status IN ('Paid', 'Insurance')
GROUP BY h.branch_city
ORDER BY total_revenue DESC;

-- 30. Show Payment Type in simple labels
SELECT b.bill_id, b.amount,
       CASE 
           WHEN b.payment_status = 'Paid' THEN 'Cash/Card Payment'
           WHEN b.payment_status = 'Insurance' THEN 'Covered by Insurance'
           WHEN b.payment_status = 'Cancelled' THEN 'No Payment'
           ELSE 'Other'
       END AS payment_mode
FROM Billing b;
