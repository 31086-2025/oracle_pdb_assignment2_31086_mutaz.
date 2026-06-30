# Oracle Pluggable Database (PDB) Administration Assignment
**Student Name:** MUTAZ ABOUD  
**Student ID:** 31086  

---

## 1. Assignment Overview
This individual practical assignment demonstrates the administration of Oracle Multitenant Architecture, including creating, managing, and dropping Pluggable Databases (PDBs), provisioning local users, granting system privileges, and observing the environment through Oracle Enterprise Manager (OEM).

---

## 2. Oracle Environment
* **Oracle Version:** Oracle Database 21c Express Edition (Release 21.3.0.0.0)
* **Operating System:** Windows 11
* **Tools Used:** SQL*Plus, Oracle Enterprise Manager (OEM) Express, GitHub

---

## 3. Task Documentation

### Task 1: Permanent PDB & User Configuration
* **PDB Name:** `mu_pdb_31086`
* **Configured Username:** `mutaz_plsqlauca_31086`
* **Steps Taken:** 
  1. Altered the system to define the creation destination via `db_create_file_dest`.
  2. Created the persistent database instance `mu_pdb_31086`.
  3. Switched session container to the newly created instance and opened the PDB.
  4. Created the local user and assigned administrative privileges (`CONNECT`, `RESOURCE`, `DBA`).

#### Evidence:
* **PDB Creation & Status:**
  ![PDB Creation](screenshots/pdb_creation.png)
* **User Creation & Privileges:**
  ![User Creation](screenshots/user_creation.png)
* **Successful Environment Verification:**
  ![User Login](screenshots/user_login.png)

---

### Task 2: Temporary PDB Creation and Deletion
* **Temporary PDB Name:** `mu_to_delete_pdb_31086`
* **Steps Taken:** 
  1. Created a temporary pluggable database instance to verify lifecycle management.
  2. Verified existence using `SHOW PDBS;`.
  3. Safely closed the database instance with `CLOSE IMMEDIATE`.
  4. Completely dropped the instance including physical operating system files using `INCLUDING DATAFILES`.

#### Evidence:
* **Temporary PDB Creation:**
  ![Temporary PDB Creation](screenshots/temporary_pdb_creation.png)
* **Temporary PDB Deletion & Confirmation:**
  ![Temporary PDB Deletion](screenshots/temporary_pdb_deletion.png)

---

### Task 3: Oracle Enterprise Manager (OEM)
* Verified container health status, instance memory allocation, and verified the structure of `mu_pdb_31086` using the web-based interface dashboard.

#### Evidence:
* **OEM Dashboard Screenshot:**
  ![OEM Dashboard](screenshots/oem_dashboard.png)

---

## 4. Challenges and Solutions
* **Challenge 1:** Encountered `ORA-65016: FILE_NAME_CONVERT must be specified` during creation.
  * **Solution:** Explicitly altered the system parameter `db_create_file_dest` to simplify the conversion layer dynamically in memory.
* **Challenge 2:** Encountered network connection issues (`ORA-12541` / `ORA-12154`) when utilizing structural network listeners.
  * **Solution:** Used local container checking environments and standard loop connections to complete user state authentication safely.

---

## 5. Lessons Learned
* Understanding container boundaries separating CDB roots from pluggable database namespaces.
* Complete local administration workflows regarding user isolation inside individual PDB containers.
* Mastering clean physical database resource lifecycle destruction using proper purge statements.

---

## 6. Integrity Statement
"I confirm that this assignment represents my own practical work, screenshots, and documentation. All external resources consulted have been properly acknowledged."
