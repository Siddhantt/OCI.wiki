# Meaning of Compartment in OCI

A **Compartment** in OCI is a logical container used to **organize and isolate cloud resources** within a tenancy.

Resources such as Compute Instances, VCNs, Databases, and Storage can be placed inside compartments.

---

## Why Do We Use Compartments?

Compartments are used to:

* Organize OCI resources
* Separate resources based on applications or environments
* Control access to resources using IAM policies
* Manage resources more efficiently
* Separate development, testing, and production environments

### Example

```text
OCI Tenancy
    |
    +-- Application Compartment
    |       |
    |       +-- Compute
    |       +-- Database
    |       +-- Storage
    |
    +-- Development Compartment
    |       |
    |       +-- Compute
    |
    +-- Production Compartment
            |
            +-- Compute
            +-- Database
```

---

## How Many Layers Can Be Created in a Compartment?

OCI supports **nested compartments**.

A compartment can contain child compartments, allowing resources to be organized in a hierarchy.

### Example

```text
Root Compartment
    |
    +-- Application
          |
          +-- Development
          |
          +-- Testing
          |
          +-- Production
```

> OCI allows compartments to be nested up to **six levels of hierarchy below the root compartment**.

# OCI Lab 1 - Creating and Organizing Compartments

## Objective

Create a parent compartment and organize resources by creating separate child compartments for **Compute & Storage** and **Network**.

---

## Steps to Create a Compartment in OCI

### Step 1: Open OCI Console

Log in to the **OCI Console**.

### Step 2: Open the Navigation Menu

Click the **Navigation Menu (☰)** in the top-left corner.

### Step 3: Open Compartments

Navigate to:

```text
Identity & Security
        ↓
Compartments
```
<img width="1534" height="642" alt="Comp1" src="https://github.com/user-attachments/assets/32525fa3-ac83-4318-ad90-b3191fe25dea" />


### Step 4: Click on Create Compartment

<img width="1652" height="247" alt="image" src="https://github.com/user-attachments/assets/85fbcb7a-4a96-495e-8d80-9d686693252d" />


### Step 5: Enter the Compartment Name, the Description and select the Parent Compartment

<img width="1913" height="913" alt="1" src="https://github.com/user-attachments/assets/274c9b87-2559-46cc-937d-be23aa7acaaa" />


### Step 6: Create the Compartment


<img width="406" height="103" alt="image" src="https://github.com/user-attachments/assets/200b5f5b-33d1-402f-86fb-64a50c5bd424" />

The compartment will be created under the selected parent compartment.

# Creating Child Compartments

After creating the `parent Compartment` compartment, will create two Child Compartments under it.

## 1. Compute and Storage Compartment

### Purpose

This compartment is used to organize **Compute and Storage resources** related to the hub application.

### Step 1: Select the Parent Compartment

<img width="1642" height="106" alt="1" src="https://github.com/user-attachments/assets/515c8f0f-ff1a-484d-947f-ddd54416df40" />

### Step 2: Click Create Compartment

<img width="1646" height="834" alt="2" src="https://github.com/user-attachments/assets/390fc9e1-0db8-42d4-9c8b-5a41bbcf33de" />

### Step 3: Enter Name and Description and Select Create 

<img width="1911" height="879" alt="3" src="https://github.com/user-attachments/assets/337d3bfa-c79e-4415-9fee-a128249141de" />


## 2. Network Compartment

### Purpose

This compartment is used to organize **Network resources** related to the Flipkart application.

### Step 1: Select the Parent Compartment

<img width="1642" height="106" alt="1" src="https://github.com/user-attachments/assets/515c8f0f-ff1a-484d-947f-ddd54416df40" />

### Step 2: Click Create Compartment

<img width="1646" height="834" alt="2" src="https://github.com/user-attachments/assets/390fc9e1-0db8-42d4-9c8b-5a41bbcf33de" />

### Step 3: Enter Name and Description and Select Create 

<img width="1914" height="882" alt="4" src="https://github.com/user-attachments/assets/95a057a8-1b02-4716-8e06-2263194e6d97" />


