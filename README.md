# 🖥️ Windows Server 2019 Active Directory Infrastructure Lab

A complete Windows Server 2019 lab demonstrating the deployment and configuration of an enterprise Active Directory environment.

This project covers user and organizational management, Group Policy Objects (GPO), shared folders, NTFS permissions, quotas, Remote Desktop Services, logon hour restrictions, and Shadow Copies.

---

## 📌 Project Overview

The objective of this project is to simulate a real enterprise Windows Server environment by implementing Active Directory Domain Services (AD DS) and configuring common administrative tasks used in production networks.

---

## 🚀 Technologies Used

- Windows Server 2019
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy Management (GPMC)
- Organizational Units (OUs)
- NTFS Permissions
- Shared Folders
- Shadow Copies
- Disk Quotas
- Remote Desktop Services (RDP)

---

## ✨ Features

### ✅ Active Directory Installation

- Installed Active Directory Domain Services
- Promoted the server to Domain Controller
- Configured DNS

---

### ✅ Organizational Units (OUs)

Created separate OUs for departments including:

- HR
- IT
- Sales
- Reception

Each department contains its own users and policies.

---

### ✅ User Management

- Created domain users
- Assigned users to departmental OUs
- Managed user accounts

---

### ✅ Shared Folder Permissions

Configured:

- NTFS Permissions
- Share Permissions
- Read/Write access
- Department-specific access control

---

### ✅ Group Policy (GPO)

Implemented policies such as:

- Disable Command Prompt
- User Restrictions
- Administrative Templates
- Security Policies

---

### ✅ Remote Desktop

Configured Remote Desktop access for authorized domain users.

---

### ✅ Disk Quotas

Configured storage quotas for departmental shared folders.

Features include:

- Limit disk usage
- Warning levels
- Deny additional storage when quota is exceeded

---

### ✅ Shadow Copies

Configured Shadow Copies for shared folders allowing:

- Previous Versions
- File Recovery
- Restore deleted files

---

### ✅ Logon Hours

Restricted user login times using Active Directory Logon Hours.

---

## 📷 Screenshots

<p align="center">
  <img src="images/1.jpg" width="800">
</p>

<p align="center">
  <img src="images/2.jpg" width="800">
</p>

<p align="center">
  <img src="images/3.jpg" width="800">
</p>

<p align="center">
  <img src="images/4.jpg" width="800">
</p>

<p align="center">
  <img src="images/5.jpg" width="800">
</p>

<p align="center">
  <img src="images/6.jpg" width="800">
</p>

<p align="center">
  <img src="images/7.jpg" width="800">
</p>

<p align="center">
  <img src="images/8.jpg" width="800">
</p>

<p align="center">
  <img src="images/9.jpg" width="800">
</p>

<p align="center">
  <img src="images/10.jpg" width="800">
</p>
---

## 📂 Project Structure

```
Windows-Server-Lab/
│
├── README.md
├── images/
│   ├── server-dashboard.jpg
│   ├── active-directory-users.jpg
│   ├── ou-structure.jpg
│   ├── group-policy.jpg
│   ├── share-permissions.jpg
│   ├── disk-quota.jpg
│   ├── shadow-copies.jpg
│   ├── remote-desktop.jpg
│   └── logon-hours.jpg
└── documentation/
    └── Configuration-Steps.pdf
```

---

## 🛠️ Skills Demonstrated

- Windows Server Administration
- Active Directory Administration
- Domain Services
- DNS Configuration
- Organizational Unit Design
- User and Group Management
- Group Policy Management
- NTFS Permissions
- Shared Folder Management
- Remote Desktop Configuration
- Storage Quotas
- Shadow Copies
- Enterprise Network Administration

---

## 🎯 Learning Outcomes

After completing this project, I gained practical experience with:

- Deploying Active Directory
- Managing enterprise users
- Implementing Group Policies
- Securing shared resources
- Configuring storage management
- Restoring files using Shadow Copies
- Restricting user logon hours
- Managing Remote Desktop access

---

## 👨‍💻 Author

**Ahmed Tarek Hassan**

Junior Telecom & Network Engineer

- LinkedIn: https://linkedin.com/in/ahmed-tarek-hassan-57371a3b2
- Email: ahm.tarek2026@gmail.com

---

## ⭐ If you found this project useful, consider giving it a Star!
