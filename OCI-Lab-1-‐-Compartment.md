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


### Step 4: Select the Parent Compartment

Select the compartment under which you want to create the new compartment.

### Step 5: Click Create Compartment

Click:

```text
Create Compartment
```

### Step 6: Enter the Compartment Name

Enter the required name in the **Name** field.

Example:

```text
flipkart-comp
```

### Step 7: Enter the Description

Enter a description explaining the purpose of the compartment.

Example:

```text
Compartment for managing Flipkart OCI resources
```

### Step 8: Select the Parent Compartment

Select the appropriate parent compartment.

For the main application compartment, the parent can be the **Root Compartment (St_practice9 is used)**.

### Step 9: Add Tags


Adding tags is optional.

Tags can be used to organize and identify OCI resources.

### Step 10: Create the Compartment

Review the details and click:

```text
Create Compartment
```

The compartment will be created under the selected parent compartment.

<img width="759" height="663" alt="COMP Flip 1" src="https://github.com/user-attachments/assets/e5aa28ff-d440-4ac8-a073-205bca5db899" />


# Creating Child Compartments

After creating the `flipkart-comp` compartment, two child compartments were created under it.

## 1. Compute and Storage Compartment

### Name

```text
flipkart-Compute&Storage-comp
```

### Parent Compartment

```text
flipkart-comp
```

### Description

```text
Compartment for managing flipkart compute and storage resources
```

### Purpose

This compartment is used to organize **Compute and Storage resources** related to the Flipkart application.

<img width="761" height="703" alt="COMP Flip 2" src="https://github.com/user-attachments/assets/87f5776a-abdf-4371-8e5e-d686e2a811b5" />

---

## 2. Network Compartment

### Name

```text
flipkart-network-comp
```

### Parent Compartment

```text
flipkart-comp
```

### Description

```text
Compartment for managing flipkart network
```

### Purpose

This compartment is used to organize **Network resources** related to the Flipkart application.

<img width="758" height="705" alt="Screenshot 2026-09-23 215539COMP Flip 3" src="https://github.com/user-attachments/assets/c305f9c8-3dcb-4748-b3ae-383729c44f91" />

---

# Final Compartment Structure

```text
OCI Tenancy
    |
    +-- flipkart-comp
          |
          +-- flipkart-Compute&Storage-comp
          |       
          |       
          |       
          |
          +-- flipkart-network-comp
                  |
                  +-- Network Resources
```

## What Was Done in This Lab

1. Created the parent compartment **`flipkart-comp`**.
2. Created **`flipkart-Compute&Storage-comp`** under `flipkart-comp`.
3. Created **`flipkart-network-comp`** under `flipkart-comp`.
4. Separated the resources based on their purpose:

   * **Compute & Storage**
   * **Network**

## Key Point

> The `flipkart-comp` compartment acts as the parent compartment, while `flipkart-Compute&Storage-comp` and `flipkart-network-comp` are its child compartments. This structure helps organize Flipkart's OCI resources based on their function.
