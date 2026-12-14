# LMS-DB (CourseManagementDB)

A Microsoft SQL Server (T-SQL) implementation of a Learning Management System database (`CourseManagementDB`).  
This repository contains the complete database schema, seed data, business logic, security implementations, operational scripts, and documentation used to build and maintain an enterprise-grade LMS database.

- **Primary schema and seed data:** `Phase 1/scripts` (`DDLquery.sql`, `DMLscript.sql`)
- **Advanced & operational features:** `Phase 2/scripts` (views, stored procedures, triggers, audit logging, backup/restore, encryption, linked servers, roles, transaction tests)
- **Design documentation and ER diagram:** `Phase 1/Phase 1 Report.docx` and `Phase 1/RE-Diagram.png`
- **Author & Developer:** Tamenech Missa

## Table of Contents
- [About](#about)
- [Repository Layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Schema Overview](#schema-overview)
- [Seed Data & Demo Queries](#seed-data--demo-queries)
- [Reporting Views](#reporting-views)
- [Stored Procedures](#stored-procedures)
- [Triggers & Auditing](#triggers--auditing)
- [Data Encryption](#data-encryption)
- [Backup & Restore](#backup--restore)
- [Roles, Permissions & Linked Servers](#roles-permissions--linked-servers)
- [Transaction Tests & Verification](#transaction-tests--verification)

---

## About
`CourseManagementDB` is a normalized relational database designed for a university or institutional Learning Management System. It manages departments, instructors, students, courses, enrollments, assignments, and submissions. 

Beyond basic CRUD operations, this implementation includes an analytical reporting layer (views), transactional business logic (stored procedures), automated audit trails (triggers), AES-256 column-level encryption for sensitive student records, role-based access control (RBAC), and disaster recovery procedures.

---

## Repository Layout
```text
LMS-DB/
├── Phase 1/
│   ├── Phase 1 Report.docx       # System design, objectives, and requirements
│   ├── RE-Diagram.png            # Entity-Relationship (ER) diagram
│   ├── Screenshots/              # Execution verification screenshots
│   └── scripts/
│       ├── DDLquery.sql          # Database schema, constraints, and indexes
│       └── DMLscript.sql         # Seed and sample data
└── Phase 2/
    ├── Phase 2.docx              # Advanced implementation documentation
    └── scripts/
        ├── audit_table.sql       # Audit trail table definition
        ├── views.sql             # Reporting and dashboard views
        ├── stored_procedures.sql # Transactional business logic
        ├── trigger.sql           # Automated DML audit triggers
        ├── encript_&_decript.sql # Symmetric key & certificate encryption
        ├── backup_&_restore.sql  # Full and differential backup scripts
        ├── linked_server.sql     # Remote database integration
        ├── remote_connection.sql # Remote query configuration
        ├── role_creation.sql     # Role-based access control (RBAC)
        └── transaction_tests.sql # Concurrency and ACID verification tests
```

---

## Prerequisites
- **Microsoft SQL Server** (2016 or later recommended for `AES_256` encryption support)
- **SQL Server Management Studio (SSMS)** or `sqlcmd` CLI
- Local filesystem write permissions for backup operations (update default paths such as `C:\DB_backups\` to match your environment)
- Administrative privileges on the SQL Server instance (`CREATE DATABASE`, `CREATE MASTER KEY`, `BACKUP/RESTORE`, and login management)

> **Security Note:** Sample scripts contain placeholder credentials and local paths. Always update passwords and directory paths before deploying to a production environment.

---

## Quick Start

1. **Connect to SQL Server:** Open SSMS (or `sqlcmd`) and connect to your SQL Server instance.
2. **Build the Schema:** Execute `Phase 1/scripts/DDLquery.sql` to create `CourseManagementDB`, tables, keys, and indexes.
   ```bash
   sqlcmd -S <server_name> -i "Phase 1/scripts/DDLquery.sql"
   ```
3. **Load Sample Data:** Execute `Phase 1/scripts/DMLscript.sql` while connected to `CourseManagementDB`.
4. **Deploy Phase 2 Objects:** Run the operational scripts in the following order:
   1. `Phase 2/scripts/audit_table.sql` *(must be created before triggers)*
   2. `Phase 2/scripts/views.sql`
   3. `Phase 2/scripts/stored_procedures.sql`
   4. `Phase 2/scripts/trigger.sql`
5. **Configure Security & Maintenance:** Review and adapt credentials/paths in `encript_&_decript.sql`, `role_creation.sql`, and `backup_&_restore.sql` before execution.

---

## Schema Overview
Core tables implemented in `DDLquery.sql` (visualized in `Phase 1/RE-Diagram.png`):

- **`DEPARTMENT`**: Academic departments (`department_id`, `name`, `code`, `head_instructor_id`, contact details)
- **`INSTRUCTOR`**: Faculty profiles linked to departments
- **`STUDENT`**: Student records (`phone_number`, `enrollment_date`, `major_department_id`, `GPA`)
- **`COURSE`**: Course catalog and scheduling (`course_code`, `instructor_id`, `capacity`, `semester`, `academic_year`)
- **`ENROLLMENT`**: Student-course registrations with unique composite constraints and status tracking
- **`ASSIGNMENT`**: Coursework and assessments linked to courses
- **`SUBMISSION`**: Student assignment submissions and grading records
- **`AUDIT_LOG`**: System activity log populated by database triggers (`Phase 2`)

---

## Seed Data & Demo Queries
`DMLscript.sql` populates realistic sample records across all core tables for immediate testing.

### Row Count Verification
```sql
SELECT 'DEPARTMENT' AS Table_Name, COUNT(*) AS Record_Count FROM DEPARTMENT
UNION ALL SELECT 'INSTRUCTOR', COUNT(*) FROM INSTRUCTOR
UNION ALL SELECT 'STUDENT', COUNT(*) FROM STUDENT
UNION ALL SELECT 'COURSE', COUNT(*) FROM COURSE
UNION ALL SELECT 'ENROLLMENT', COUNT(*) FROM ENROLLMENT
UNION ALL SELECT 'ASSIGNMENT', COUNT(*) FROM ASSIGNMENT
UNION ALL SELECT 'SUBMISSION', COUNT(*) FROM SUBMISSION;
```

### Student Enrollment Lookup
```sql
SELECT TOP 20 
    s.student_id, 
    s.first_name, 
    s.last_name, 
    c.course_code, 
    c.course_name, 
    e.enrollment_status
FROM STUDENT s
JOIN ENROLLMENT e ON s.student_id = e.student_id
JOIN COURSE c ON e.course_id = c.course_id
ORDER BY c.course_code, s.first_name;
```

---

## Reporting Views
Defined in `Phase 2/scripts/views.sql` to simplify analytics and application dashboards:

- `vw_student_dashboard`: Aggregates student course lists and current enrollment statuses.
- `vw_course_enrollment_summary`: Tracks course capacity, enrolled counts, and available seats.
- `vw_instructor_course_load`: Summarizes teaching assignments per instructor by semester and academic year.
- `vw_department_course_summary`: Provides department-level course offerings and total enrollment metrics.

```sql
SELECT * FROM vw_student_dashboard WHERE student_id = 1;
SELECT * FROM vw_course_enrollment_summary ORDER BY available_seats DESC;
```

---

## Stored Procedures
Defined in `Phase 2/scripts/stored_procedures.sql` to enforce business rules and transactional integrity:

- `sp_add_student`: Validates and inserts new student profiles.
- `sp_enroll_student`: Enrolls a student in a course while verifying capacity limits and preventing duplicate registrations using explicit transactions and `RAISERROR`.
- `sp_cancel_enrollment`: Updates enrollment status to `'Dropped'` and adjusts course seat availability.

```sql
-- Register a new student
EXEC sp_add_student
    @first_name = 'Tamenech',
    @last_name  = 'Missa',
    @email      = 'Tamenech.Missa@university.edu',
    @phone_number = '+251-911-000000',
    @date_of_birth = '2001-05-15',
    @address = 'Addis Ababa, Ethiopia',
    @major_department_id = 1;

-- Enroll and drop course examples
EXEC sp_enroll_student @student_id = 1, @course_id = 2;
EXEC sp_cancel_enrollment @student_id = 1, @course_id = 2;
```

---

## Triggers & Auditing
Defined in `Phase 2/scripts/trigger.sql` and `Phase 2/scripts/audit_table.sql`:

- Triggers (`trg_enrollment_insert`, `trg_enrollment_update`, `trg_enrollment_delete`) automatically log all `INSERT`, `UPDATE`, and `DELETE` events on the `ENROLLMENT` table into `AUDIT_LOG`.
- Captures `audit_id`, `table_name`, `action_type`, `changed_by`, `change_time`, `record_id`, and `description`.

```sql
SELECT TOP 50 * FROM AUDIT_LOG ORDER BY change_time DESC;
```

---

## Data Encryption
Defined in `Phase 2/scripts/encript_&_decript.sql`:

- Secures sensitive student contact information (`phone_number` stored as `VARBINARY` in `encrypted_phone`) using a Database Master Key, Certificate (`StudentDataCert`), and `AES_256` Symmetric Key (`StudentDataKey`).

```sql
OPEN SYMMETRIC KEY StudentDataKey
DECRYPTION BY CERTIFICATE StudentDataCert;

SELECT 
    student_id, 
    CONVERT(VARCHAR(20), DecryptByKey(encrypted_phone)) AS Decrypted_Phone
FROM STUDENT;

CLOSE SYMMETRIC KEY StudentDataKey;
```

---

## Backup & Restore
Defined in `Phase 2/scripts/backup_&_restore.sql`:
- Provides full and differential database backup commands along with point-in-time recovery procedures. Ensure the target backup directory exists and SQL Server service accounts have write access before running.

---

## Roles, Permissions & Linked Servers
- **RBAC (`role_creation.sql`):** Configures least-privilege database roles (e.g., admin, instructor, student, read-only analyst) with granular `GRANT`/`DENY` permissions.
- **Distributed Queries (`linked_server.sql` & `remote_connection.sql`):** Configures linked server connections for cross-database reporting and remote data access.

---

## Transaction Tests & Verification
Defined in `Phase 2/scripts/transaction_tests.sql`:

- Verifies `COMMIT` and `ROLLBACK` behavior under simulated constraint violations, capacity overflows, and concurrent enrollment attempts to guarantee ACID compliance.

---

## Author
**Tamenech Missa**  
Database Design & T-SQL Development
