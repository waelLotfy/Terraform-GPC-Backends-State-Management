# Terraform-GPC-Backends-State-Management
Managing Terraform state using local and Google Cloud Storage backends, including state migration, refresh, and cleanup workflows.

# Terraform State and Backend Management on Google Cloud

This project demonstrates how to manage **Terraform state files** using both
**local** and **remote (Google Cloud Storage)** backends.

The configuration highlights best practices for backend initialization,
state migration, drift detection, and safe infrastructure cleanup.

---

## 🛠 Technologies Used

- Terraform
- Google Cloud Platform (GCP)
- Google Cloud Storage
- HashiCorp Configuration Language (HCL)
- Google Cloud Shell

---

## 📐 Key Concepts Covered

- Terraform state management
- Local backend configuration
- Remote backend using Google Cloud Storage
- State migration between backends
- State refresh and drift detection
- Safe infrastructure cleanup

---

## 📂 Project Structure

- main.tf
- terraform
- state
- terraform.tfstate


---

## 🚀 Implementation Overview

### Local Backend Configuration
- Configured Terraform to store state locally using a custom path
- Initialized the backend and generated a local state file
- Verified state contents using `terraform show`

### Remote Backend (GCS)
- Created a Google Cloud Storage bucket for remote state storage
- Reconfigured Terraform to use a GCS backend
- Migrated existing state from local storage to Cloud Storage
- Verified remote state file in the GCS bucket

### State Refresh
- Introduced manual changes to infrastructure metadata
- Used `terraform refresh` to reconcile Terraform state with real infrastructure
- Updated the state file without modifying resources

### Cleanup and Teardown
- Migrated state back to a local backend
- Enabled force deletion of the storage bucket
- Safely destroyed all managed infrastructure
- Ensured clean workspace teardown

---

## 🧠 Key Learnings

- How Terraform backends control state storage location
- Why remote state is critical for collaboration and reliability
- How to migrate state safely between backends
- Detecting infrastructure drift using state refresh
- Best practices for state cleanup and resource destruction

---

## 📎 Notes

This project was completed as part of the **Google Cloud Skills Boost**
learning path focused on **Terraform state and backend management**.

