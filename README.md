--creating employees table:

CREATE TABLE employees (emp_id NUMBER(5)PRIMARY KEY,first_name VARCHAR2(20),last_name VARCHAR2(20),email VARCHAR2(30),phone_number VARCHAR2(15),hire_date DATE,
  job_id         VARCHAR2(10),
  salary         NUMBER(8,2),
  commission_pct NUMBER(2,2),
  manager_id     NUMBER(5),
  department_id  NUMBER(4)
);
INSERT INTO employees VALUES (1001, 'John', 'Doe', 'JDOE', '9876543210', TO_DATE('12-JAN-2020','DD-MON-YYYY'), 'IT_PROG', 55000, NULL, 1005, 10);
INSERT INTO employees VALUES (1002, 'Jane', 'Smith', 'JSMITH', '9123456780', TO_DATE('23-MAR-2019','DD-MON-YYYY'), 'HR_REP', 48000, NULL, 1006, 20);
INSERT INTO employees VALUES (1003, 'Robert', 'Brown', 'RBROWN', '9988776655', TO_DATE('10-DEC-2021','DD-MON-YYYY'), 'SA_REP', 62000, 0.10, 1007, 30);
INSERT INTO employees VALUES (1004, 'Emily', 'Clark', 'ECLARK', '9876501234', TO_DATE('05-MAY-2018','DD-MON-YYYY'), 'FI_MGR', 75000, NULL, 1008, 40);
INSERT INTO employees VALUES (1005, 'Michael', 'Johnson', 'MJOHNSON', '9765432109', TO_DATE('17-AUG-2017','DD-MON-YYYY'), 'IT_MGR', 90000, NULL, NULL, 10);
INSERT INTO employees VALUES (1006, 'Sophia', 'Turner', 'STURNER', '9654321890', TO_DATE('09-NOV-2016','DD-MON-YYYY'), 'HR_MGR', 85000, NULL, NULL, 20);
INSERT INTO employees VALUES (1007, 'David', 'Lee', 'DLEE', '9543210987', TO_DATE('14-JUN-2015','DD-MON-YYYY'), 'SA_MGR', 95000, NULL, NULL, 30);
INSERT INTO employees VALUES (1008, 'Olivia', 'Wong', 'OWONG', '9432109876', TO_DATE('02-FEB-2014','DD-MON-YYYY'), 'FI_DIR', 120000, NULL, NULL, 40);
INSERT INTO employees VALUES (1009, 'Liam', 'Garcia', 'LGARCIA', '9876541111', TO_DATE('11-JUL-2022','DD-MON-YYYY'), 'IT_PROG', 56000, NULL, 1005, 10);
INSERT INTO employees VALUES (1010, 'Ava', 'Martinez', 'AMARTINEZ', '9123452222', TO_DATE('18-APR-2021','DD-MON-YYYY'), 'SA_REP', 61000, 0.08, 1007, 30);
INSERT INTO employees VALUES (1011, 'Noah', 'Anderson', 'NANDERSON', '9988773333', TO_DATE('21-SEP-2019','DD-MON-YYYY'), 'HR_REP', 47000, NULL, 1006, 20);
INSERT INTO employees VALUES (1012, 'Isabella', 'Thomas', 'ITHOMAS', '9876504444', TO_DATE('12-OCT-2018','DD-MON-YYYY'), 'IT_PROG', 58000, NULL, 1005, 10);
INSERT INTO employees VALUES (1013, 'James', 'Taylor', 'JTAYLOR', '9765435555', TO_DATE('01-JAN-2020','DD-MON-YYYY'), 'SA_REP', 63000, 0.05, 1007, 30);
INSERT INTO employees VALUES (1014, 'Mia', 'Moore', 'MMOORE', '9654326666', TO_DATE('19-DEC-2020','DD-MON-YYYY'), 'HR_REP', 49000, NULL, 1006, 20);
INSERT INTO employees VALUES (1015, 'Ethan', 'Jackson', 'EJACKSON', '9543217777', TO_DATE('22-MAY-2022','DD-MON-YYYY'), 'IT_PROG', 60000, NULL, 1005, 10);
INSERT INTO employees VALUES (1016, 'Charlotte', 'White', 'CWHITE', '9432108888', TO_DATE('13-AUG-2019','DD-MON-YYYY'), 'FI_ACC', 52000, NULL, 1008, 40);
INSERT INTO employees VALUES (1017, 'Benjamin', 'Harris', 'BHARRIS', '9876549999', TO_DATE('07-FEB-2021','DD-MON-YYYY'), 'IT_PROG', 57000, NULL, 1005, 10);
INSERT INTO employees VALUES (1018, 'Amelia', 'Martin', 'AMARTIN', '9123450000', TO_DATE('17-MAR-2020','DD-MON-YYYY'), 'SA_REP', 64000, 0.12, 1007, 30);
INSERT INTO employees VALUES (1019, 'Lucas', 'Thompson', 'LTHOMPSON', '9988771010', TO_DATE('25-MAY-2018','DD-MON-YYYY'), 'HR_REP', 45000, NULL, 1006, 20);
INSERT INTO employees VALUES (1020, 'Harper', 'Garcia', 'HGARCIA', '9876501212', TO_DATE('30-SEP-2017','DD-MON-YYYY'), 'FI_ACC', 53000, NULL, 1008, 40);
INSERT INTO employees VALUES (1021, 'Henry', 'Martinez', 'HMARTINEZ', '9765431313', TO_DATE('08-NOV-2016','DD-MON-YYYY'), 'IT_PROG', 59000, NULL, 1005, 10);
INSERT INTO employees VALUES (1022, 'Ella', 'Robinson', 'EROBINSON', '9654321414', TO_DATE('06-APR-2019','DD-MON-YYYY'), 'SA_REP', 60000, 0.09, 1007, 30);
INSERT INTO employees VALUES (1023, 'Alexander', 'Clark', 'ACLARK', '9543211515', TO_DATE('03-FEB-2020','DD-MON-YYYY'), 'FI_ACC', 55000, NULL, 1008, 40);
INSERT INTO employees VALUES (1024, 'Grace', 'Rodriguez', 'GRODRIGUEZ', '9432101616', TO_DATE('12-AUG-2021','DD-MON-YYYY'), 'HR_REP', 46000, NULL, 1006, 20);
INSERT INTO employees VALUES (1025, 'Daniel', 'Lewis', 'DLEWIS', '9876541717', TO_DATE('09-JUN-2015','DD-MON-YYYY'), 'SA_REP', 67000, 0.11, 1007, 30);
INSERT INTO employees VALUES (1026, 'Chloe', 'Lee', 'CLEE', '9123451818', TO_DATE('04-OCT-2018','DD-MON-YYYY'), 'IT_PROG', 61000, NULL, 1005, 10);
INSERT INTO employees VALUES (1027, 'Matthew', 'Walker', 'MWALKER', '9988771919', TO_DATE('19-SEP-2016','DD-MON-YYYY'), 'HR_REP', 48000, NULL, 1006, 20);
INSERT INTO employees VALUES (1028, 'Scarlett', 'Hall', 'SHALL', '9876502020', TO_DATE('10-MAR-2019','DD-MON-YYYY'), 'SA_REP', 65000, 0.07, 1007, 30);
INSERT INTO employees VALUES (1029, 'Joseph', 'Allen', 'JALLEN', '9765432121', TO_DATE('15-JUL-2020','DD-MON-YYYY'), 'IT_PROG', 62000, NULL, 1005, 10);
INSERT INTO employees VALUES (1030, 'Victoria', 'Young', 'VYOUNG', '9654322222', TO_DATE('08-AUG-2017','DD-MON-YYYY'), 'FI_ACC', 54000, NULL, 1008, 40);
INSERT INTO employees VALUES (1031, 'Samuel', 'King', 'SKING', '9543212323', TO_DATE('11-DEC-2019','DD-MON-YYYY'), 'SA_REP', 61000, 0.06, 1007, 30);
INSERT INTO employees VALUES (1032, 'Evelyn', 'Scott', 'ESCOTT', '9432102424', TO_DATE('14-MAY-2021','DD-MON-YYYY'), 'IT_PROG', 63000, NULL, 1005, 10);
INSERT INTO employees VALUES (1033, 'Jack', 'Green', 'JGREEN', '9876542525', TO_DATE('03-APR-2018','DD-MON-YYYY'), 'HR_REP', 47000, NULL, 1006, 20);
INSERT INTO employees VALUES (1034, 'Luna', 'Adams', 'LADAMS', '9123452626', TO_DATE('05-NOV-2022','DD-MON-YYYY'), 'SA_REP', 68000, 0.15, 1007, 30);
INSERT INTO employees VALUES (1035, 'Owen', 'Baker', 'OBAKER', '9988772727', TO_DATE('18-MAY-2020','DD-MON-YYYY'), 'IT_PROG', 64000, NULL, 1005, 10);
INSERT INTO employees VALUES (1036, 'Avery', 'Nelson', 'ANELSON', '9876502828', TO_DATE('10-SEP-2019','DD-MON-YYYY'), 'FI_ACC', 56000, NULL, 1008, 40);
INSERT INTO employees VALUES (1037, 'William', 'Carter', 'WCARTER', '9765432929', TO_DATE('16-OCT-2018','DD-MON-YYYY'), 'SA_REP', 66000, 0.10, 1007, 30);
INSERT INTO employees VALUES (1038, 'Sofia', 'Mitchell', 'SMITCHELL', '9654323030', TO_DATE('21-FEB-2017','DD-MON-YYYY'), 'HR_REP', 49000, NULL, 1006, 20);
INSERT INTO employees VALUES (1039, 'Elijah', 'Perez', 'EPEREZ', '9543213131', TO_DATE('09-MAR-2016','DD-MON-YYYY'), 'IT_PROG', 65000, NULL, 1005, 10);
INSERT INTO employees VALUES (1040, 'Hazel', 'Roberts', 'HROBERTS', '9432103232', TO_DATE('07-AUG-2021','DD-MON-YYYY'), 'FI_ACC', 57000, NULL, 1008, 40);
INSERT INTO employees VALUES (1041, 'Mason', 'Turner', 'MTURNER', '9876543333', TO_DATE('13-APR-2020','DD-MON-YYYY'), 'SA_REP', 69000, 0.09, 1007, 30);
INSERT INTO employees VALUES (1042, 'Ella', 'Phillips', 'EPHILLIPS', '9123453434', TO_DATE('25-JUL-2019','DD-MON-YYYY'), 'IT_PROG', 66000, NULL, 1005, 10);
INSERT INTO employees VALUES (1043, 'Logan', 'Campbell', 'LCAMPBELL', '9988773535', TO_DATE('19-NOV-2022','DD-MON-YYYY'), 'HR_REP', 50000, NULL, 1006, 20);
INSERT INTO employees VALUES (1044, 'Aria', 'Parker', 'APARKER', '9876503636', TO_DATE('15-DEC-2018','DD-MON-YYYY'), 'SA_REP', 70000, 0.13, 1007, 30);
INSERT INTO employees VALUES (1045, 'Jacob', 'Evans', 'JEVANS', '9765433737', TO_DATE('28-JAN-2021','DD-MON-YYYY'), 'FI_ACC', 58000, NULL, 1008, 40);
INSERT INTO employees VALUES (1046, 'Scarlett', 'Edwards', 'SEDWARDS', '9654323838', TO_DATE('04-MAY-2020','DD-MON-YYYY'), 'IT_PROG', 67000, NULL, 1005, 10);
INSERT INTO employees VALUES (1047, 'Luke', 'Collins', 'LCOLLINS', '9543213939', TO_DATE('23-SEP-2019','DD-MON-YYYY'), 'HR_REP', 49000, NULL, 1006, 20);
INSERT INTO employees VALUES (1048, 'Zoe', 'Stewart', 'ZSTEWART', '9432104040', TO_DATE('02-FEB-2023','DD-MON-YYYY'), 'SA_REP', 71000, 0.14, 1007, 30);
INSERT INTO employees VALUES (1049, 'Jack', 'Morris', 'JMORRIS', '9876544141', TO_DATE('12-JUN-2022','DD-MON-YYYY'), 'FI_ACC', 59000, NULL, 1008, 40);
INSERT INTO employees VALUES (1050, 'Penelope', 'Rogers', 'PROGERS', '9123454242', TO_DATE('22-MAR-2021','DD-MON-YYYY'), 'IT_PROG', 68000, NULL, 1005, 10);
commit;
select * from employees;




--creating students table:

CREATE TABLE students (
  student_id     NUMBER(5)      PRIMARY KEY,
  first_name     VARCHAR2(20),
  last_name      VARCHAR2(20),
  gender         VARCHAR2(10),
  date_of_birth  DATE,
  email          VARCHAR2(40),
  phone_number   VARCHAR2(15),
  course_id      NUMBER(4),
  department_id  NUMBER(4),
  enrollment_date DATE,
  gpa            NUMBER(3,2)
);
INSERT INTO students VALUES (1001, 'Aarav', 'Sharma', 'Male', TO_DATE('15-MAR-2002','DD-MON-YYYY'), 'aarav.sharma@example.com', '9876543210', 101, 10, TO_DATE('10-JUL-2020','DD-MON-YYYY'), 3.8);
INSERT INTO students VALUES (1002, 'Isha', 'Patel', 'Female', TO_DATE('22-APR-2003','DD-MON-YYYY'), 'isha.patel@example.com', '9123456780', 102, 20, TO_DATE('11-JUL-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1003, 'Rohan', 'Verma', 'Male', TO_DATE('05-JUN-2001','DD-MON-YYYY'), 'rohan.verma@example.com', '9988776655', 103, 30, TO_DATE('12-JUL-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1004, 'Sneha', 'Gupta', 'Female', TO_DATE('12-JAN-2002','DD-MON-YYYY'), 'sneha.gupta@example.com', '9876501234', 104, 40, TO_DATE('13-JUL-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1005, 'Aditya', 'Nair', 'Male', TO_DATE('07-AUG-2001','DD-MON-YYYY'), 'aditya.nair@example.com', '9765432109', 105, 10, TO_DATE('14-JUL-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1006, 'Priya', 'Reddy', 'Female', TO_DATE('25-FEB-2002','DD-MON-YYYY'), 'priya.reddy@example.com', '9654321890', 106, 20, TO_DATE('15-JUL-2020','DD-MON-YYYY'), 3.4);
INSERT INTO students VALUES (1007, 'Karan', 'Singh', 'Male', TO_DATE('18-OCT-2001','DD-MON-YYYY'), 'karan.singh@example.com', '9543210987', 107, 30, TO_DATE('16-JUL-2020','DD-MON-YYYY'), 3.2);
INSERT INTO students VALUES (1008, 'Ananya', 'Das', 'Female', TO_DATE('08-SEP-2003','DD-MON-YYYY'), 'ananya.das@example.com', '9432109876', 108, 40, TO_DATE('17-JUL-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1009, 'Vihaan', 'Kumar', 'Male', TO_DATE('21-DEC-2002','DD-MON-YYYY'), 'vihaan.kumar@example.com', '9876541111', 109, 10, TO_DATE('18-JUL-2020','DD-MON-YYYY'), 3.3);
INSERT INTO students VALUES (1010, 'Diya', 'Mehta', 'Female', TO_DATE('10-JUL-2001','DD-MON-YYYY'), 'diya.mehta@example.com', '9123452222', 110, 20, TO_DATE('19-JUL-2020','DD-MON-YYYY'), 3.8);
INSERT INTO students VALUES (1011, 'Arjun', 'Chopra', 'Male', TO_DATE('22-NOV-2002','DD-MON-YYYY'), 'arjun.chopra@example.com', '9988773333', 111, 30, TO_DATE('20-JUL-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1012, 'Kavya', 'Menon', 'Female', TO_DATE('04-MAY-2002','DD-MON-YYYY'), 'kavya.menon@example.com', '9876504444', 112, 40, TO_DATE('21-JUL-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1013, 'Dev', 'Joshi', 'Male', TO_DATE('15-AUG-2001','DD-MON-YYYY'), 'dev.joshi@example.com', '9765435555', 113, 10, TO_DATE('22-JUL-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1014, 'Sara', 'Iyer', 'Female', TO_DATE('19-JAN-2003','DD-MON-YYYY'), 'sara.iyer@example.com', '9654326666', 114, 20, TO_DATE('23-JUL-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1015, 'Yash', 'Bhat', 'Male', TO_DATE('02-JUN-2002','DD-MON-YYYY'), 'yash.bhat@example.com', '9543217777', 115, 30, TO_DATE('24-JUL-2020','DD-MON-YYYY'), 3.4);
INSERT INTO students VALUES (1016, 'Meera', 'Pandey', 'Female', TO_DATE('30-APR-2002','DD-MON-YYYY'), 'meera.pandey@example.com', '9432108888', 116, 40, TO_DATE('25-JUL-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1017, 'Aman', 'Kapoor', 'Male', TO_DATE('11-FEB-2003','DD-MON-YYYY'), 'aman.kapoor@example.com', '9876549999', 117, 10, TO_DATE('26-JUL-2020','DD-MON-YYYY'), 3.3);
INSERT INTO students VALUES (1018, 'Nisha', 'Pillai', 'Female', TO_DATE('17-MAR-2002','DD-MON-YYYY'), 'nisha.pillai@example.com', '9123450000', 118, 20, TO_DATE('27-JUL-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1019, 'Rajat', 'Ghosh', 'Male', TO_DATE('09-APR-2001','DD-MON-YYYY'), 'rajat.ghosh@example.com', '9988771010', 119, 30, TO_DATE('28-JUL-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1020, 'Tara', 'Rao', 'Female', TO_DATE('25-DEC-2003','DD-MON-YYYY'), 'tara.rao@example.com', '9876501212', 120, 40, TO_DATE('29-JUL-2020','DD-MON-YYYY'), 3.8);
INSERT INTO students VALUES (1021, 'Nikhil', 'Desai', 'Male', TO_DATE('10-JAN-2002','DD-MON-YYYY'), 'nikhil.desai@example.com', '9765431313', 121, 10, TO_DATE('30-JUL-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1022, 'Riya', 'Bose', 'Female', TO_DATE('18-JUL-2003','DD-MON-YYYY'), 'riya.bose@example.com', '9654321414', 122, 20, TO_DATE('31-JUL-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1023, 'Siddharth', 'Chatterjee', 'Male', TO_DATE('23-FEB-2002','DD-MON-YYYY'), 'siddharth.c@example.com', '9543211515', 123, 30, TO_DATE('01-AUG-2020','DD-MON-YYYY'), 3.4);
INSERT INTO students VALUES (1024, 'Aditi', 'Nanda', 'Female', TO_DATE('02-APR-2003','DD-MON-YYYY'), 'aditi.nanda@example.com', '9432101616', 124, 40, TO_DATE('02-AUG-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1025, 'Harsh', 'Tiwari', 'Male', TO_DATE('13-MAY-2002','DD-MON-YYYY'), 'harsh.tiwari@example.com', '9876541717', 125, 10, TO_DATE('03-AUG-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1026, 'Anjali', 'Kurup', 'Female', TO_DATE('14-JUN-2001','DD-MON-YYYY'), 'anjali.kurup@example.com', '9123451818', 126, 20, TO_DATE('04-AUG-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1027, 'Kunal', 'Dasgupta', 'Male', TO_DATE('09-AUG-2002','DD-MON-YYYY'), 'kunal.dasgupta@example.com', '9988771919', 127, 30, TO_DATE('05-AUG-2020','DD-MON-YYYY'), 3.2);
INSERT INTO students VALUES (1028, 'Shruti', 'Rana', 'Female', TO_DATE('20-MAR-2003','DD-MON-YYYY'), 'shruti.rana@example.com', '9876502020', 128, 40, TO_DATE('06-AUG-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1029, 'Varun', 'Patil', 'Male', TO_DATE('17-SEP-2001','DD-MON-YYYY'), 'varun.patil@example.com', '9765432121', 129, 10, TO_DATE('07-AUG-2020','DD-MON-YYYY'), 3.3);
INSERT INTO students VALUES (1030, 'Pooja', 'Naidu', 'Female', TO_DATE('22-DEC-2002','DD-MON-YYYY'), 'pooja.naidu@example.com', '9654322222', 130, 20, TO_DATE('08-AUG-2020','DD-MON-YYYY'), 3.8);
INSERT INTO students VALUES (1031, 'Manish', 'Banerjee', 'Male', TO_DATE('11-JUL-2001','DD-MON-YYYY'), 'manish.banerjee@example.com', '9543212323', 131, 30, TO_DATE('09-AUG-2020','DD-MON-YYYY'), 3.4);
INSERT INTO students VALUES (1032, 'Nikita', 'Sethi', 'Female', TO_DATE('06-OCT-2003','DD-MON-YYYY'), 'nikita.sethi@example.com', '9432102424', 132, 40, TO_DATE('10-AUG-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1033, 'Rahul', 'Bajaj', 'Male', TO_DATE('03-FEB-2002','DD-MON-YYYY'), 'rahul.bajaj@example.com', '9876542525', 133, 10, TO_DATE('11-AUG-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1034, 'Sanya', 'Kohli', 'Female', TO_DATE('07-JUN-2003','DD-MON-YYYY'), 'sanya.kohli@example.com', '9123452626', 134, 20, TO_DATE('12-AUG-2020','DD-MON-YYYY'), 3.8);
INSERT INTO students VALUES (1035, 'Vikram', 'Yadav', 'Male', TO_DATE('15-MAY-2001','DD-MON-YYYY'), 'vikram.yadav@example.com', '9988772727', 135, 30, TO_DATE('13-AUG-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1036, 'Lavanya', 'Bhatt', 'Female', TO_DATE('26-APR-2002','DD-MON-YYYY'), 'lavanya.bhatt@example.com', '9876502828', 136, 40, TO_DATE('14-AUG-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1037, 'Aryan', 'Saxena', 'Male', TO_DATE('19-NOV-2001','DD-MON-YYYY'), 'aryan.saxena@example.com', '9765432929', 137, 10, TO_DATE('15-AUG-2020','DD-MON-YYYY'), 3.4);
INSERT INTO students VALUES (1038, 'Simran', 'Chauhan', 'Female', TO_DATE('21-MAR-2003','DD-MON-YYYY'), 'simran.chauhan@example.com', '9654323030', 138, 20, TO_DATE('16-AUG-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1039, 'Neel', 'Malhotra', 'Male', TO_DATE('02-APR-2002','DD-MON-YYYY'), 'neel.malhotra@example.com', '9543213131', 139, 30, TO_DATE('17-AUG-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1040, 'Rachita', 'Gill', 'Female', TO_DATE('04-JAN-2003','DD-MON-YYYY'), 'rachita.gill@example.com', '9432103232', 140, 40, TO_DATE('18-AUG-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1041, 'Devansh', 'Raina', 'Male', TO_DATE('29-JUL-2001','DD-MON-YYYY'), 'devansh.raina@example.com', '9876543333', 141, 10, TO_DATE('19-AUG-2020','DD-MON-YYYY'), 3.2);
INSERT INTO students VALUES (1042, 'Bhavna', 'Sen', 'Female', TO_DATE('11-NOV-2002','DD-MON-YYYY'), 'bhavna.sen@example.com', '9123453434', 142, 20, TO_DATE('20-AUG-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1043, 'Ritesh', 'Chandra', 'Male', TO_DATE('23-FEB-2002','DD-MON-YYYY'), 'ritesh.chandra@example.com', '9988773535', 143, 30, TO_DATE('21-AUG-2020','DD-MON-YYYY'), 3.3);
INSERT INTO students VALUES (1044, 'Tanya', 'Dewan', 'Female', TO_DATE('18-MAY-2003','DD-MON-YYYY'), 'tanya.dewan@example.com', '9876503636', 144, 40, TO_DATE('22-AUG-2020','DD-MON-YYYY'), 3.8);
INSERT INTO students VALUES (1045, 'Sahil', 'Raj', 'Male', TO_DATE('06-APR-2002','DD-MON-YYYY'), 'sahil.raj@example.com', '9765433737', 145, 10, TO_DATE('23-AUG-2020','DD-MON-YYYY'), 3.4);
INSERT INTO students VALUES (1046, 'Alisha', 'Bose', 'Female', TO_DATE('10-AUG-2003','DD-MON-YYYY'), 'alisha.bose@example.com', '9654323838', 146, 20, TO_DATE('24-AUG-2020','DD-MON-YYYY'), 3.9);
INSERT INTO students VALUES (1047, 'Parth', 'Rana', 'Male', TO_DATE('27-SEP-2001','DD-MON-YYYY'), 'parth.rana@example.com', '9543213939', 147, 30, TO_DATE('25-AUG-2020','DD-MON-YYYY'), 3.6);
INSERT INTO students VALUES (1048, 'Jhanvi', 'Chawla', 'Female', TO_DATE('08-OCT-2002','DD-MON-YYYY'), 'jhanvi.chawla@example.com', '9432104040', 148, 40, TO_DATE('26-AUG-2020','DD-MON-YYYY'), 3.7);
INSERT INTO students VALUES (1049, 'Rohit', 'Aggarwal', 'Male', TO_DATE('17-DEC-2001','DD-MON-YYYY'), 'rohit.aggarwal@example.com', '9876544141', 149, 10, TO_DATE('27-AUG-2020','DD-MON-YYYY'), 3.5);
INSERT INTO students VALUES (1050, 'Avni', 'Kapadia', 'Female', TO_DATE('21-MAR-2003','DD-MON-YYYY'), 'avni.kapadia@example.com', '9123454242', 150, 20, TO_DATE('28-AUG-2020','DD-MON-YYYY'), 3.8);
commit;
select * from students;






--creating orders table:

CREATE TABLE orders (
  order_id        NUMBER(6) PRIMARY KEY,
  customer_id     NUMBER(5),
  order_date      DATE,
  ship_date       DATE,
  status          VARCHAR2(20),
  payment_method  VARCHAR2(20),
  shipping_city   VARCHAR2(30),
  shipping_country VARCHAR2(30),
  total_amount    NUMBER(10,2)
);
INSERT INTO orders VALUES (10001, 201, TO_DATE('05-JAN-2023','DD-MON-YYYY'), TO_DATE('08-JAN-2023','DD-MON-YYYY'), 'Shipped', 'Credit Card', 'Mumbai', 'India', 1250.50);
INSERT INTO orders VALUES (10002, 202, TO_DATE('07-JAN-2023','DD-MON-YYYY'), TO_DATE('10-JAN-2023','DD-MON-YYYY'), 'Delivered', 'UPI', 'Delhi', 'India', 845.75);
INSERT INTO orders VALUES (10003, 203, TO_DATE('09-JAN-2023','DD-MON-YYYY'), TO_DATE('12-JAN-2023','DD-MON-YYYY'), 'Cancelled', 'Cash on Delivery', 'Bangalore', 'India', 459.00);
INSERT INTO orders VALUES (10004, 204, TO_DATE('10-JAN-2023','DD-MON-YYYY'), TO_DATE('13-JAN-2023','DD-MON-YYYY'), 'Shipped', 'Debit Card', 'Hyderabad', 'India', 990.40);
INSERT INTO orders VALUES (10005, 205, TO_DATE('11-JAN-2023','DD-MON-YYYY'), TO_DATE('14-JAN-2023','DD-MON-YYYY'), 'Delivered', 'Net Banking', 'Pune', 'India', 1675.25);
INSERT INTO orders VALUES (10006, 206, TO_DATE('12-JAN-2023','DD-MON-YYYY'), TO_DATE('16-JAN-2023','DD-MON-YYYY'), 'Pending', 'UPI', 'Chennai', 'India', 789.90);
INSERT INTO orders VALUES (10007, 207, TO_DATE('14-JAN-2023','DD-MON-YYYY'), TO_DATE('18-JAN-2023','DD-MON-YYYY'), 'Shipped', 'Credit Card', 'Kolkata', 'India', 1250.00);
INSERT INTO orders VALUES (10008, 208, TO_DATE('15-JAN-2023','DD-MON-YYYY'), TO_DATE('19-JAN-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'New York', 'USA', 2299.99);
INSERT INTO orders VALUES (10009, 209, TO_DATE('16-JAN-2023','DD-MON-YYYY'), TO_DATE('20-JAN-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'London', 'UK', 1850.50);
INSERT INTO orders VALUES (10010, 210, TO_DATE('18-JAN-2023','DD-MON-YYYY'), TO_DATE('21-JAN-2023','DD-MON-YYYY'), 'Cancelled', 'Cash on Delivery', 'Sydney', 'Australia', 420.00);
INSERT INTO orders VALUES (10011, 211, TO_DATE('19-JAN-2023','DD-MON-YYYY'), TO_DATE('22-JAN-2023','DD-MON-YYYY'), 'Delivered', 'UPI', 'Ahmedabad', 'India', 1085.75);
INSERT INTO orders VALUES (10012, 212, TO_DATE('20-JAN-2023','DD-MON-YYYY'), TO_DATE('23-JAN-2023','DD-MON-YYYY'), 'Shipped', 'Debit Card', 'Dubai', 'UAE', 3250.00);
INSERT INTO orders VALUES (10013, 213, TO_DATE('21-JAN-2023','DD-MON-YYYY'), TO_DATE('25-JAN-2023','DD-MON-YYYY'), 'Pending', 'Credit Card', 'Toronto', 'Canada', 950.00);
INSERT INTO orders VALUES (10014, 214, TO_DATE('23-JAN-2023','DD-MON-YYYY'), TO_DATE('27-JAN-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'Singapore', 'Singapore', 1100.00);
INSERT INTO orders VALUES (10015, 215, TO_DATE('24-JAN-2023','DD-MON-YYYY'), TO_DATE('28-JAN-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Chandigarh', 'India', 760.00);
INSERT INTO orders VALUES (10016, 216, TO_DATE('26-JAN-2023','DD-MON-YYYY'), TO_DATE('30-JAN-2023','DD-MON-YYYY'), 'Shipped', 'Net Banking', 'Pune', 'India', 1450.25);
INSERT INTO orders VALUES (10017, 217, TO_DATE('28-JAN-2023','DD-MON-YYYY'), TO_DATE('02-FEB-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Delhi', 'India', 2200.00);
INSERT INTO orders VALUES (10018, 218, TO_DATE('29-JAN-2023','DD-MON-YYYY'), TO_DATE('03-FEB-2023','DD-MON-YYYY'), 'Pending', 'UPI', 'Mumbai', 'India', 1340.60);
INSERT INTO orders VALUES (10019, 219, TO_DATE('31-JAN-2023','DD-MON-YYYY'), TO_DATE('05-FEB-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Bangalore', 'India', 2450.00);
INSERT INTO orders VALUES (10020, 220, TO_DATE('02-FEB-2023','DD-MON-YYYY'), TO_DATE('07-FEB-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'Tokyo', 'Japan', 1985.75);
INSERT INTO orders VALUES (10021, 221, TO_DATE('03-FEB-2023','DD-MON-YYYY'), TO_DATE('08-FEB-2023','DD-MON-YYYY'), 'Cancelled', 'Debit Card', 'Chennai', 'India', 520.00);
INSERT INTO orders VALUES (10022, 222, TO_DATE('05-FEB-2023','DD-MON-YYYY'), TO_DATE('10-FEB-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Pune', 'India', 2500.50);
INSERT INTO orders VALUES (10023, 223, TO_DATE('06-FEB-2023','DD-MON-YYYY'), TO_DATE('11-FEB-2023','DD-MON-YYYY'), 'Shipped', 'Net Banking', 'Kolkata', 'India', 980.00);
INSERT INTO orders VALUES (10024, 224, TO_DATE('07-FEB-2023','DD-MON-YYYY'), TO_DATE('12-FEB-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'Berlin', 'Germany', 2899.00);
INSERT INTO orders VALUES (10025, 225, TO_DATE('08-FEB-2023','DD-MON-YYYY'), TO_DATE('13-FEB-2023','DD-MON-YYYY'), 'Pending', 'Credit Card', 'Delhi', 'India', 1120.00);
INSERT INTO orders VALUES (10026, 226, TO_DATE('10-FEB-2023','DD-MON-YYYY'), TO_DATE('15-FEB-2023','DD-MON-YYYY'), 'Delivered', 'UPI', 'Mumbai', 'India', 1300.00);
INSERT INTO orders VALUES (10027, 227, TO_DATE('11-FEB-2023','DD-MON-YYYY'), TO_DATE('16-FEB-2023','DD-MON-YYYY'), 'Shipped', 'Net Banking', 'Hyderabad', 'India', 1950.50);
INSERT INTO orders VALUES (10028, 228, TO_DATE('13-FEB-2023','DD-MON-YYYY'), TO_DATE('18-FEB-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Pune', 'India', 2750.25);
INSERT INTO orders VALUES (10029, 229, TO_DATE('14-FEB-2023','DD-MON-YYYY'), TO_DATE('19-FEB-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'Dubai', 'UAE', 3200.00);
INSERT INTO orders VALUES (10030, 230, TO_DATE('15-FEB-2023','DD-MON-YYYY'), TO_DATE('20-FEB-2023','DD-MON-YYYY'), 'Cancelled', 'Cash on Delivery', 'Bangalore', 'India', 425.00);
INSERT INTO orders VALUES (10031, 231, TO_DATE('16-FEB-2023','DD-MON-YYYY'), TO_DATE('21-FEB-2023','DD-MON-YYYY'), 'Delivered', 'UPI', 'Chennai', 'India', 875.75);
INSERT INTO orders VALUES (10032, 232, TO_DATE('18-FEB-2023','DD-MON-YYYY'), TO_DATE('23-FEB-2023','DD-MON-YYYY'), 'Shipped', 'Debit Card', 'Pune', 'India', 1420.00);
INSERT INTO orders VALUES (10033, 233, TO_DATE('20-FEB-2023','DD-MON-YYYY'), TO_DATE('25-FEB-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Ahmedabad', 'India', 990.50);
INSERT INTO orders VALUES (10034, 234, TO_DATE('21-FEB-2023','DD-MON-YYYY'), TO_DATE('26-FEB-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'New York', 'USA', 2550.75);
INSERT INTO orders VALUES (10035, 235, TO_DATE('22-FEB-2023','DD-MON-YYYY'), TO_DATE('27-FEB-2023','DD-MON-YYYY'), 'Pending', 'UPI', 'Delhi', 'India', 1040.00);
INSERT INTO orders VALUES (10036, 236, TO_DATE('23-FEB-2023','DD-MON-YYYY'), TO_DATE('28-FEB-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Mumbai', 'India', 1980.90);
INSERT INTO orders VALUES (10037, 237, TO_DATE('25-FEB-2023','DD-MON-YYYY'), TO_DATE('02-MAR-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'Singapore', 'Singapore', 2450.00);
INSERT INTO orders VALUES (10038, 238, TO_DATE('26-FEB-2023','DD-MON-YYYY'), TO_DATE('03-MAR-2023','DD-MON-YYYY'), 'Shipped', 'Net Banking', 'Hyderabad', 'India', 1125.25);
INSERT INTO orders VALUES (10039, 239, TO_DATE('27-FEB-2023','DD-MON-YYYY'), TO_DATE('04-MAR-2023','DD-MON-YYYY'), 'Cancelled', 'Cash on Delivery', 'Chennai', 'India', 315.00);
INSERT INTO orders VALUES (10040, 240, TO_DATE('01-MAR-2023','DD-MON-YYYY'), TO_DATE('06-MAR-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Pune', 'India', 2350.00);
INSERT INTO orders VALUES (10041, 241, TO_DATE('02-MAR-2023','DD-MON-YYYY'), TO_DATE('07-MAR-2023','DD-MON-YYYY'), 'Pending', 'UPI', 'Delhi', 'India', 890.00);
INSERT INTO orders VALUES (10042, 242, TO_DATE('03-MAR-2023','DD-MON-YYYY'), TO_DATE('08-MAR-2023','DD-MON-YYYY'), 'Delivered', 'Debit Card', 'Kolkata', 'India', 1500.00);
INSERT INTO orders VALUES (10043, 243, TO_DATE('05-MAR-2023','DD-MON-YYYY'), TO_DATE('10-MAR-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Mumbai', 'India', 2700.50);
INSERT INTO orders VALUES (10044, 244, TO_DATE('06-MAR-2023','DD-MON-YYYY'), TO_DATE('11-MAR-2023','DD-MON-YYYY'), 'Shipped', 'PayPal', 'London', 'UK', 3100.00);
INSERT INTO orders VALUES (10045, 245, TO_DATE('07-MAR-2023','DD-MON-YYYY'), TO_DATE('12-MAR-2023','DD-MON-YYYY'), 'Delivered', 'UPI', 'Bangalore', 'India', 1220.75);
INSERT INTO orders VALUES (10046, 246, TO_DATE('08-MAR-2023','DD-MON-YYYY'), TO_DATE('13-MAR-2023','DD-MON-YYYY'), 'Delivered', 'Net Banking', 'Delhi', 'India', 1475.00);
INSERT INTO orders VALUES (10047, 247, TO_DATE('09-MAR-2023','DD-MON-YYYY'), TO_DATE('14-MAR-2023','DD-MON-YYYY'), 'Cancelled', 'Cash on Delivery', 'Chennai', 'India', 440.00);
INSERT INTO orders VALUES (10048, 248, TO_DATE('10-MAR-2023','DD-MON-YYYY'), TO_DATE('15-MAR-2023','DD-MON-YYYY'), 'Delivered', 'Credit Card', 'Dubai', 'UAE', 2800.25);
INSERT INTO orders VALUES (10049, 249, TO_DATE('11-MAR-2023','DD-MON-YYYY'), TO_DATE('16-MAR-2023','DD-MON-YYYY'), 'Delivered', 'PayPal', 'Toronto', 'Canada', 2750.00);
INSERT INTO orders VALUES (10050, 250, TO_DATE('12-MAR-2023','DD-MON-YYYY'), TO_DATE('17-MAR-2023','DD-MON-YYYY'), 'Delivered', 'UPI', 'Mumbai', 'India', 1690.40);
commit;
select * from orders;




--creating product table:

CREATE TABLE products (
  product_id     NUMBER(5) PRIMARY KEY,
  product_name   VARCHAR2(50),
  category       VARCHAR2(30),
  unit_price     NUMBER(10,2),
  quantity_in_stock NUMBER(6),
  supplier_id    NUMBER(5),
  reorder_level  NUMBER(6),
  discontinued   CHAR(1)
);
INSERT INTO products VALUES (1001, 'Apple iPhone 14', 'Electronics', 79999.00, 120, 501, 50, 'N');
INSERT INTO products VALUES (1002, 'Samsung Galaxy S23', 'Electronics', 74999.00, 90, 502, 40, 'N');
INSERT INTO products VALUES (1003, 'Dell Inspiron 15', 'Computers', 58999.00, 75, 503, 30, 'N');
INSERT INTO products VALUES (1004, 'HP Pavilion x360', 'Computers', 62999.00, 80, 503, 25, 'N');
INSERT INTO products VALUES (1005, 'Lenovo ThinkPad E14', 'Computers', 67999.00, 65, 504, 20, 'N');
INSERT INTO products VALUES (1006, 'Sony WH-1000XM5', 'Audio', 29999.00, 200, 505, 60, 'N');
INSERT INTO products VALUES (1007, 'Bose QuietComfort 45', 'Audio', 24999.00, 180, 505, 50, 'N');
INSERT INTO products VALUES (1008, 'JBL Flip 6', 'Audio', 9999.00, 250, 506, 75, 'N');
INSERT INTO products VALUES (1009, 'Apple MacBook Air M2', 'Computers', 114999.00, 55, 501, 20, 'N');
INSERT INTO products VALUES (1010, 'Asus ROG Strix G16', 'Computers', 135000.00, 40, 504, 15, 'N');
INSERT INTO products VALUES (1011, 'Canon EOS 90D', 'Cameras', 89999.00, 35, 507, 10, 'N');
INSERT INTO products VALUES (1012, 'Nikon D7500', 'Cameras', 84999.00, 38, 507, 12, 'N');
INSERT INTO products VALUES (1013, 'GoPro Hero 11', 'Cameras', 49999.00, 60, 508, 15, 'N');
INSERT INTO products VALUES (1014, 'LG 55-inch OLED TV', 'Electronics', 124999.00, 22, 509, 5, 'N');
INSERT INTO products VALUES (1015, 'Samsung 65-inch QLED TV', 'Electronics', 139999.00, 18, 509, 5, 'N');
INSERT INTO products VALUES (1016, 'Mi Smart LED TV 43', 'Electronics', 29999.00, 75, 510, 25, 'N');
INSERT INTO products VALUES (1017, 'OnePlus Nord Buds 2', 'Audio', 2999.00, 500, 506, 100, 'N');
INSERT INTO products VALUES (1018, 'Logitech MX Master 3S', 'Accessories', 9999.00, 120, 511, 40, 'N');
INSERT INTO products VALUES (1019, 'HP Wireless Keyboard & Mouse', 'Accessories', 3499.00, 300, 503, 80, 'N');
INSERT INTO products VALUES (1020, 'Apple Magic Mouse', 'Accessories', 8999.00, 150, 501, 50, 'N');
INSERT INTO products VALUES (1021, 'Sandisk 1TB SSD', 'Storage', 9999.00, 220, 512, 60, 'N');
INSERT INTO products VALUES (1022, 'Samsung 2TB Portable SSD', 'Storage', 17999.00, 180, 502, 50, 'N');
INSERT INTO products VALUES (1023, 'Seagate 4TB External HDD', 'Storage', 9999.00, 210, 513, 70, 'N');
INSERT INTO products VALUES (1024, 'WD 2TB My Passport', 'Storage', 8999.00, 230, 513, 60, 'N');
INSERT INTO products VALUES (1025, 'Apple AirPods Pro 2', 'Audio', 24999.00, 300, 501, 80, 'N');
INSERT INTO products VALUES (1026, 'Boat Airdopes 141', 'Audio', 1499.00, 1000, 506, 200, 'N');
INSERT INTO products VALUES (1027, 'Sony PlayStation 5', 'Gaming', 55999.00, 50, 505, 15, 'N');
INSERT INTO products VALUES (1028, 'Xbox Series X', 'Gaming', 51999.00, 45, 505, 12, 'N');
INSERT INTO products VALUES (1029, 'Nintendo Switch OLED', 'Gaming', 38999.00, 70, 508, 20, 'N');
INSERT INTO products VALUES (1030, 'Logitech G Pro X Headset', 'Gaming', 12999.00, 140, 511, 35, 'N');
INSERT INTO products VALUES (1031, 'Dell 27-inch Monitor', 'Computers', 19999.00, 90, 503, 25, 'N');
INSERT INTO products VALUES (1032, 'LG Ultragear 32-inch Monitor', 'Computers', 28999.00, 60, 509, 15, 'N');
INSERT INTO products VALUES (1033, 'Mi Power Bank 20000mAh', 'Accessories', 2199.00, 400, 510, 100, 'N');
INSERT INTO products VALUES (1034, 'Anker Power Bank 10000mAh', 'Accessories', 3499.00, 320, 511, 80, 'N');
INSERT INTO products VALUES (1035, 'Apple iPad 10th Gen', 'Tablets', 44999.00, 70, 501, 25, 'N');
INSERT INTO products VALUES (1036, 'Samsung Galaxy Tab S8', 'Tablets', 59999.00, 65, 502, 20, 'N');
INSERT INTO products VALUES (1037, 'Lenovo Tab P11', 'Tablets', 25999.00, 85, 504, 30, 'N');
INSERT INTO products VALUES (1038, 'Amazon Echo Dot 5th Gen', 'Smart Home', 4499.00, 400, 508, 100, 'N');
INSERT INTO products VALUES (1039, 'Google Nest Hub 2nd Gen', 'Smart Home', 8999.00, 220, 508, 50, 'N');
INSERT INTO products VALUES (1040, 'Philips Hue Smart Bulb', 'Smart Home', 1999.00, 500, 509, 100, 'N');
INSERT INTO products VALUES (1041, 'Mi Smart Band 7', 'Wearables', 4999.00, 300, 510, 80, 'N');
INSERT INTO products VALUES (1042, 'Apple Watch Series 9', 'Wearables', 41999.00, 90, 501, 25, 'N');
INSERT INTO products VALUES (1043, 'Samsung Galaxy Watch 6', 'Wearables', 37999.00, 85, 502, 20, 'N');
INSERT INTO products VALUES (1044, 'Fitbit Charge 6', 'Wearables', 14999.00, 130, 511, 40, 'N');
INSERT INTO products VALUES (1045, 'GoPro Accessories Kit', 'Accessories', 2499.00, 260, 508, 60, 'N');
INSERT INTO products VALUES (1046, 'Sony Handycam CX405', 'Cameras', 25999.00, 55, 507, 20, 'N');
INSERT INTO products VALUES (1047, 'Nikon Z30 Mirrorless', 'Cameras', 71999.00, 40, 507, 15, 'N');
INSERT INTO products VALUES (1048, 'HP DeskJet Printer 2723', 'Printers', 7999.00, 180, 503, 50, 'N');
INSERT INTO products VALUES (1049, 'Canon Pixma G3010', 'Printers', 13999.00, 160, 507, 45, 'N');
INSERT INTO products VALUES (1050, 'Epson EcoTank L3210', 'Printers', 15999.00, 140, 512, 40, 'N');
commit;
select * from products;




--create bookmyshow table:

CREATE TABLE bookmyshow (
  booking_id      NUMBER(6) PRIMARY KEY,
  customer_name   VARCHAR2(50),
  movie_name      VARCHAR2(100),
  theatre_name    VARCHAR2(60),
  city            VARCHAR2(40),
  show_date       DATE,
  show_time       VARCHAR2(10),
  seats_booked    NUMBER(3),
  ticket_price    NUMBER(8,2),
  total_amount    NUMBER(10,2),
  payment_mode    VARCHAR2(20),
  booking_status  VARCHAR2(20)
);
INSERT INTO bookmyshow VALUES (1001, 'Amit Sharma', 'Jawan', 'PVR Phoenix', 'Mumbai', TO_DATE('2025-10-20', 'YYYY-MM-DD'), '18:30', 3, 350.00, 1050.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1002, 'Neha Verma', 'Pushpa 2', 'INOX Forum', 'Bangalore', TO_DATE('2025-10-21', 'YYYY-MM-DD'), '20:00', 2, 400.00, 800.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1003, 'Ravi Patel', 'Leo', 'Carnival Cinemas', 'Ahmedabad', TO_DATE('2025-10-22', 'YYYY-MM-DD'), '17:00', 4, 300.00, 1200.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1004, 'Simran Kaur', 'Vikram', 'PVR City Centre', 'Chandigarh', TO_DATE('2025-10-23', 'YYYY-MM-DD'), '19:15', 2, 320.00, 640.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1005, 'Rahul Mehta', 'RRR', 'Cinepolis Orion', 'Bangalore', TO_DATE('2025-10-24', 'YYYY-MM-DD'), '21:00', 5, 350.00, 1750.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1006, 'Pooja Desai', 'Kantara', 'INOX City Mall', 'Pune', TO_DATE('2025-10-24', 'YYYY-MM-DD'), '18:45', 3, 280.00, 840.00, 'Cash', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1007, 'Vikrant Kapoor', 'KGF Chapter 3', 'PVR Lulu Mall', 'Kochi', TO_DATE('2025-10-25', 'YYYY-MM-DD'), '16:30', 2, 400.00, 800.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1008, 'Ananya Nair', 'Animal', 'Cinepolis Grand', 'Chennai', TO_DATE('2025-10-26', 'YYYY-MM-DD'), '19:00', 3, 370.00, 1110.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1009, 'Manoj Gupta', 'Pathaan', 'INOX Nexus', 'Delhi', TO_DATE('2025-10-26', 'YYYY-MM-DD'), '20:30', 2, 350.00, 700.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1010, 'Sneha Iyer', 'Kalki 2898 AD', 'PVR Oberoi', 'Mumbai', TO_DATE('2025-10-27', 'YYYY-MM-DD'), '22:00', 4, 450.00, 1800.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1011, 'Aarav Jain', 'Jailer', 'PVR Infinity', 'Mumbai', TO_DATE('2025-10-28', 'YYYY-MM-DD'), '19:30', 2, 400.00, 800.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1012, 'Tanvi Bhatia', 'Leo', 'Cinepolis Vega', 'Hyderabad', TO_DATE('2025-10-28', 'YYYY-MM-DD'), '18:00', 3, 320.00, 960.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1013, 'Rohit Sinha', 'Singham Again', 'PVR Forum', 'Bangalore', TO_DATE('2025-10-29', 'YYYY-MM-DD'), '20:45', 2, 380.00, 760.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1014, 'Kavya Menon', 'Pushpa 2', 'INOX Lulu Mall', 'Kochi', TO_DATE('2025-10-29', 'YYYY-MM-DD'), '17:00', 4, 340.00, 1360.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1015, 'Arjun Pillai', 'Brahmastra', 'Cinepolis Wave', 'Kolkata', TO_DATE('2025-10-30', 'YYYY-MM-DD'), '19:15', 3, 300.00, 900.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1016, 'Divya Reddy', 'Vikram', 'PVR Nexus', 'Hyderabad', TO_DATE('2025-10-30', 'YYYY-MM-DD'), '21:00', 2, 400.00, 800.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1017, 'Ramesh Das', 'Animal', 'INOX Phoenix', 'Pune', TO_DATE('2025-10-31', 'YYYY-MM-DD'), '18:30', 5, 350.00, 1750.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1018, 'Swati Joshi', 'RRR', 'Cinepolis Grand', 'Chennai', TO_DATE('2025-10-31', 'YYYY-MM-DD'), '19:00', 2, 330.00, 660.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1019, 'Nikhil Rao', 'KGF Chapter 3', 'PVR Orion', 'Bangalore', TO_DATE('2025-11-01', 'YYYY-MM-DD'), '16:45', 3, 360.00, 1080.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1020, 'Priya Sharma', 'Jawan', 'INOX Nexus', 'Delhi', TO_DATE('2025-11-01', 'YYYY-MM-DD'), '20:00', 4, 340.00, 1360.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1021, 'Vivek Nair', 'Singham Again', 'PVR Phoenix', 'Mumbai', TO_DATE('2025-11-02', 'YYYY-MM-DD'), '18:00', 2, 400.00, 800.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1022, 'Aditi Patel', 'Pushpa 2', 'Cinepolis Forum', 'Ahmedabad', TO_DATE('2025-11-02', 'YYYY-MM-DD'), '19:30', 3, 310.00, 930.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1023, 'Harish Rao', 'Kantara', 'PVR Vega City', 'Bangalore', TO_DATE('2025-11-03', 'YYYY-MM-DD'), '18:15', 2, 350.00, 700.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1024, 'Meena Agarwal', 'RRR', 'INOX City Centre', 'Chennai', TO_DATE('2025-11-03', 'YYYY-MM-DD'), '21:00', 3, 370.00, 1110.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1025, 'Gaurav Singh', 'Leo', 'PVR Phoenix', 'Mumbai', TO_DATE('2025-11-04', 'YYYY-MM-DD'), '17:00', 4, 350.00, 1400.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1026, 'Snehal Patil', 'Animal', 'Cinepolis City Mall', 'Pune', TO_DATE('2025-11-04', 'YYYY-MM-DD'), '19:30', 2, 300.00, 600.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1027, 'Kiran Reddy', 'Vikram', 'INOX Lulu Mall', 'Hyderabad', TO_DATE('2025-11-05', 'YYYY-MM-DD'), '20:45', 3, 360.00, 1080.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1028, 'Tanya Jain', 'Jailer', 'PVR Oberoi', 'Mumbai', TO_DATE('2025-11-05', 'YYYY-MM-DD'), '18:00', 2, 400.00, 800.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1029, 'Ajay Verma', 'Kalki 2898 AD', 'Cinepolis Wave', 'Delhi', TO_DATE('2025-11-06', 'YYYY-MM-DD'), '21:15', 5, 450.00, 2250.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1030, 'Ritika Sen', 'Pushpa 2', 'PVR Nexus', 'Bangalore', TO_DATE('2025-11-06', 'YYYY-MM-DD'), '19:00', 3, 380.00, 1140.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1031, 'Harpreet Kaur', 'KGF Chapter 3', 'INOX Forum', 'Chandigarh', TO_DATE('2025-11-07', 'YYYY-MM-DD'), '20:00', 2, 360.00, 720.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1032, 'Yash Gupta', 'Brahmastra', 'Cinepolis Orion', 'Delhi', TO_DATE('2025-11-07', 'YYYY-MM-DD'), '17:45', 4, 330.00, 1320.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1033, 'Renu Das', 'RRR', 'PVR Phoenix', 'Mumbai', TO_DATE('2025-11-08', 'YYYY-MM-DD'), '18:30', 2, 350.00, 700.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1034, 'Naveen Kumar', 'Vikram', 'INOX City Mall', 'Bangalore', TO_DATE('2025-11-08', 'YYYY-MM-DD'), '19:45', 3, 310.00, 930.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1035, 'Isha Singh', 'Jawan', 'Cinepolis Vega', 'Pune', TO_DATE('2025-11-09', 'YYYY-MM-DD'), '18:00', 2, 370.00, 740.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1036, 'Varun Thakur', 'Animal', 'PVR City Centre', 'Delhi', TO_DATE('2025-11-09', 'YYYY-MM-DD'), '20:15', 4, 400.00, 1600.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1037, 'Neeraj Jain', 'Pushpa 2', 'INOX Nexus', 'Bangalore', TO_DATE('2025-11-10', 'YYYY-MM-DD'), '21:00', 3, 350.00, 1050.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1038, 'Sakshi Rao', 'Leo', 'Cinepolis Forum', 'Chennai', TO_DATE('2025-11-10', 'YYYY-MM-DD'), '18:00', 2, 330.00, 660.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1039, 'Pankaj Singh', 'Jailer', 'PVR Phoenix', 'Mumbai', TO_DATE('2025-11-11', 'YYYY-MM-DD'), '19:30', 3, 360.00, 1080.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1040, 'Megha Iyer', 'Singham Again', 'INOX Orion', 'Bangalore', TO_DATE('2025-11-11', 'YYYY-MM-DD'), '20:45', 2, 400.00, 800.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1041, 'Arun Prakash', 'Animal', 'Cinepolis City Mall', 'Hyderabad', TO_DATE('2025-11-12', 'YYYY-MM-DD'), '18:15', 5, 350.00, 1750.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1042, 'Ritika Mehta', 'Vikram', 'PVR Vega City', 'Chennai', TO_DATE('2025-11-12', 'YYYY-MM-DD'), '19:00', 3, 370.00, 1110.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1043, 'Shivani Desai', 'RRR', 'INOX Lulu Mall', 'Kochi', TO_DATE('2025-11-13', 'YYYY-MM-DD'), '20:00', 4, 340.00, 1360.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1044, 'Rahul Kapoor', 'Jawan', 'Cinepolis Grand', 'Pune', TO_DATE('2025-11-13', 'YYYY-MM-DD'), '18:30', 2, 380.00, 760.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1045, 'Diya Nair', 'Kantara', 'PVR Orion', 'Bangalore', TO_DATE('2025-11-14', 'YYYY-MM-DD'), '19:15', 3, 350.00, 1050.00, 'Wallet', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1046, 'Raghav Jain', 'Pushpa 2', 'INOX City Centre', 'Delhi', TO_DATE('2025-11-14', 'YYYY-MM-DD'), '20:30', 2, 400.00, 800.00, 'Credit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1047, 'Sneha Kapoor', 'Animal', 'Cinepolis Wave', 'Hyderabad', TO_DATE('2025-11-15', 'YYYY-MM-DD'), '21:00', 5, 360.00, 1800.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1048, 'Amit Tiwari', 'RRR', 'PVR Phoenix', 'Mumbai', TO_DATE('2025-11-15', 'YYYY-MM-DD'), '19:45', 4, 350.00, 1400.00, 'Debit Card', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1049, 'Kriti Chauhan', 'Kalki 2898 AD', 'INOX Orion', 'Chennai', TO_DATE('2025-11-16', 'YYYY-MM-DD'), '18:00', 3, 450.00, 1350.00, 'UPI', 'CONFIRMED');
INSERT INTO bookmyshow VALUES (1050, 'Sandeep Verma', 'Singham Again', 'Cinepolis Vega', 'Bangalore', TO_DATE('2025-11-16', 'YYYY-MM-DD'), '20:00', 2, 400.00, 800.00, 'Credit Card', 'CONFIRMED');
commit;
select * from bookmyshow;

--creating views on employees table:
CREATE VIEW emp_view AS
SELECT *
FROM employees
WHERE salary>65000;

create view emp_views as
select *
from employees
where department_id=40;

--creating materialized view on employees table:
create materialized view emp_detail build immediate
refresh complete
start with sysdate
next sysdate + 5/1440
as select salary from employees;

insert into employees(emp_id,salary)values(1051,95000);
commit;
select * from emp_detail;

--creating index on employees table:
create index emp_index
ON employees(emp_id,first_name);

create index employee_index
on employees(email,hire_date);

--creating functions on employees table:
CREATE FUNCTION emp_function (Emp_ID IN INT)
RETURN VARCHAR2
AS
v_FullName VARCHAR2(100);
BEGIN
  SELECT First_Name || ' ' || Last_Name
  INTO v_FullName
  FROM Employees
  WHERE Emp_ID = Emp_ID;
  RETURN v_FullName;
END;

CREATE FUNCTION employee_function (department_ID IN INT)
RETURN VARCHAR2
AS
  v_FullName VARCHAR2(100);
BEGIN
  SELECT First_Name || ' ' || Last_Name
  INTO v_FullName
  FROM Employees
  WHERE Emp_ID = Emp_ID;
  
  RETURN v_FullName;
END;


--creating views on students table:
CREATE VIEW stud_view AS
SELECT *
FROM students
WHERE gpa>3.5;

CREATE VIEW student_view AS
SELECT *
FROM students
WHERE department_id=20;



--creating materialized view on students table:
create materialized view stud_detail build immediate
refresh complete
start with sysdate
next sysdate + 3/1440
as select student_id from students;

insert into students(student_id,gender)values(1051,'male');
commit;
select * from stud_detail;

select * from students;

--creating index on students table:
create index stud_index
ON students(student_id,first_name);

create index student_index
on students(email,course_id);



--creating functions on students table:
CREATE FUNCTION stud_function (stud_ID IN INT)
RETURN VARCHAR2
AS
v_FullName VARCHAR2(100);
BEGIN
  SELECT First_Name || ' ' || Last_Name
  INTO v_FullName
  FROM students
  WHERE stud_ID = stud_ID;
  RETURN v_FullName;
END;


CREATE FUNCTION student_function (department_ID IN INT)
RETURN VARCHAR2
AS
  v_FullName VARCHAR2(100);
BEGIN
  SELECT First_Name || ' ' || Last_Name
  INTO v_FullName
  FROM students
  WHERE student_ID = student_ID;
  
  RETURN v_FullName;
END;




--creating views on orders table:
CREATE VIEW od_view AS
SELECT *
FROM orders
WHERE order_id=10007;

CREATE VIEW order_view AS
SELECT *
FROM orders
WHERE status='shipped';

select * from orders;



--creating materialized view on orders table:
create materialized view order_detail build immediate
refresh complete
start with sysdate
next sysdate + 2/1440
as select order_id from orders;

insert into orders(order_id,status)values(10051,'cancelled');
commit;
select * from order_detail;

select * from orders;

--creating index on orders table:
create index od_index
ON orders(order_id,payment_method);

create index order_index
on orders(status,shipping_city);



--creating functions on order table:
CREATE FUNCTION new_od_function (order_ID IN INT)
RETURN VARCHAR2
AS
  v_FullName VARCHAR2(100);
BEGIN
  SELECT customer_id
  INTO v_FullName
  FROM orders
  WHERE order_ID = order_ID;
  
  RETURN v_FullName;
END;

CREATE FUNCTION new_order_func (customer_ID IN INT)
RETURN number(10)
AS
  v_FullName VARCHAR2(100);
BEGIN
    SELECT Total_Amount
    INTO v_FullName
    FROM Orders
    WHERE customer_ID = customer_ID;
    RETURN v_FullName;
END;



--creating views on products table:
CREATE VIEW prod_view AS
SELECT *
FROM products
WHERE product_id=1050;

CREATE VIEW product_view AS
SELECT *
FROM products
WHERE category='computers';

select * from products;


--creating materialized view on products table:
create materialized view product_detail build immediate
refresh complete
start with sysdate
next sysdate + 2/1440
as select product_id from products;

insert into products(product_id,category)values(1051,'computers');
commit;
select * from product_detail;



--creating index on products table:
create index prod_index
ON products(product_id,unit_price);

create index product_index
on products(product_name,supplier_id);




--creating functions on products table:
CREATE FUNCTION new_prod_function (prod_ID IN INT)
RETURN VARCHAR2
AS
v_FullName VARCHAR2(100);
BEGIN
  SELECT category
  INTO v_FullName
  FROM products
  WHERE prod_ID = prod_ID;
  RETURN v_FullName;
END;


CREATE FUNCTION new_product_function (supplier_ID IN INT)
RETURN VARCHAR2
AS
  v_FullName VARCHAR2(100);
BEGIN
  SELECT unit_price
  INTO v_FullName
  FROM products
  WHERE product_ID = product_ID;
  
  RETURN v_FullName;
END;



--creating views on bookmyshow table:
CREATE VIEW bookmy_view AS
SELECT *
FROM bookmyshow
WHERE booking_id=1008;

CREATE VIEW book_view AS
SELECT *
FROM bookmyshow
WHERE city='mumbai';

select * from bookmyshow;



--creating materialized view on bookmyshow table:
create materialized view bookmyshow_detail build immediate
refresh complete
start with sysdate
next sysdate + 2/1440
as select booking_id from bookmyshow;

insert into bookmyshow(booking_id,customer_name)values(1051,'simika');
commit;
select * from bookmyshow_detail;



--creating index on bookmyshow table:
create index bookmy_index
ON bookmyshow(booking_id,movie_name);

create index movie_index
on bookmyshow(customer_name,city);




--creating functions on bookmyshow table:
CREATE FUNCTION new_movie_function (booking_ID IN INT)
RETURN VARCHAR2
AS
v_FullName VARCHAR2(100);
BEGIN
  SELECT city
  INTO v_FullName
  FROM bookmyshow
  WHERE booking_ID = booking_ID;
  RETURN v_FullName;
END;


CREATE FUNCTION new_bookmyshow_function (seats_booked IN INT)
RETURN VARCHAR2
AS
  v_FullName VARCHAR2(100);
BEGIN
  SELECT movie_name
  INTO v_FullName
  FROM bookmyshow
  WHERE seats_booked = seats_booked;
  
  RETURN v_FullName;
END;
