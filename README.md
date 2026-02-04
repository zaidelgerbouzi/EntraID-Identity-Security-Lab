# Microsoft Entra ID (Azure AD) Identity & Security Lab

## 📌 Overview
This project demonstrates my ability to manage a cloud identity environment using **Microsoft Entra ID**. The lab covers the full lifecycle of a user, from initial provisioning and group assignment to advanced security configuration and self-service automation.

## 🛠️ Technical Skills Applied
* **Cloud Identity Management:** User and Security Group provisioning.
* **RBAC (Role-Based Access Control):** Assigning administrative privileges (Global Administrator).
* **Identity Security:** Implementing Multi-Factor Authentication (MFA) and Authentication Methods.
* **Support Automation:** Deploying Self-Service Password Reset (SSPR) to reduce ticket volume.

---

## 📸 Lab Evidence

### 1. User Provisioning Success
Successful creation of new user identities in the Microsoft 365 Admin Center for an enterprise environment.
![User Provisioning](Lab01_User_Provisioning_Success.png)

### 2. Administrative Role Assignment
Assigning high-level administrative roles to dedicated accounts using RBAC principles.
![RBAC Assignment](Lab02_RBAC_Global_Admin_Assignment.png)

### 3. SSPR Tenant-Wide Enablement
Enabling SSPR for all users to allow for secure, automated account recovery without Help Desk intervention.
![SSPR Configuration](Lab03_SSPR_Tenant_Wide_Enablement.png)

### 4. MFA Authentication Methods
Configuring the specific methods (Email, Authenticator App, SMS) that users must use to verify their identity.
![MFA Configuration](Lab04_MFA_Authentication_Methods.png)

---

## 🔍 Troubleshooting & Key Learnings
During the deployment, I encountered a **403 Forbidden** error when trying to modify password reset policies. 
* **Challenge:** The default Entra ID Free tier limits access to advanced SSPR and MFA settings.
* **Solution:** I activated a **Microsoft Entra ID P2 Trial**, performed a hard browser refresh, and used an Incognito session to force-sync the new permissions. 
* **Outcome:** This allowed me to successfully save the security policies and verified my ability to troubleshoot platform licensing constraints.
