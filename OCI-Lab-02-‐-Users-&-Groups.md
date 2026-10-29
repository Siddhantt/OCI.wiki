# OCI IAM – Create User, Create Group & Assign User to Group

## 1. Objective

This wiki explains how to create an **IAM user**, create an **IAM group**, and assign the user to the group in an **Oracle Cloud Infrastructure (OCI) Identity Domain**.

---

## 2. Procedure

### Step 1 – Open the OCI Navigation Menu

From the OCI Console home page, click the **Navigation Menu (☰)** in the top-left corner.

<img width="1534" height="654" alt="1" src="https://github.com/user-attachments/assets/99213989-3e71-4801-ad0c-062c3c37eab8" />

---

### Step 2 – Navigate to Identity & Security

From the Navigation Menu, select **Identity & Security**.

Under the **Identity** section, click **Domains**.

<img width="1534" height="511" alt="2" src="https://github.com/user-attachments/assets/9c11387b-cc88-4f4b-b72e-b30ad4886fe8" />

---

### Step 3 – Select the Identity Domain

On the **Domains** page, locate the required Identity Domain.

Click the **Default** domain to open its configuration and user management options.

<img width="1534" height="625" alt="3" src="https://github.com/user-attachments/assets/6f3deed7-24d8-4337-aafd-1537c261a5d7" />

---

### Step 4 – Open User Management

Inside the **Default** domain, open the **User management** tab.

Under the **Users** section, click **Create** to create a new IAM user.

<img width="1534" height="654" alt="4" src="https://github.com/user-attachments/assets/e285245c-e338-4798-a70d-e8c66c2f3b68" />

---

### Step 5 – Enter User Details

On the **Create user** page, enter the required user information:

- **First Name**
- **Last Name**
- **Username / Email**

The **Groups** section is also available on this page for assigning the user to an existing group.

<img width="1535" height="626" alt="5" src="https://github.com/user-attachments/assets/5d88feb0-ce08-4e74-8954-fefcae1d90f6" />

---

### Step 6 – Verify the User and Groups

After creating the user, return to the **User management** page.

Verify that the user appears under the **Users** section and that the required group is available under the **Groups** section.

<img width="1531" height="625" alt="6" src="https://github.com/user-attachments/assets/6a4aadad-e0bf-424a-a614-bbe85c09cdc8" />

---

### Step 7 – Create a New Group

Under the **Groups** section, click **Create group** to create a new IAM group.

<img width="1305" height="331" alt="7.1" src="https://github.com/user-attachments/assets/00deac1c-1438-4def-8a1d-643f153dcac8" />

---

### Step 8 – Enter Group Details

On the **Create group** page, enter the required group information:

- **Name**
- **Description**

The **Users** section is also available for selecting users to assign to the group during group creation.

Click **Create** to create the group.

<img width="1530" height="634" alt="7" src="https://github.com/user-attachments/assets/c9b2693f-7c06-4e89-9bd5-24605ded69a6" />

---

### Step 9 – Open the Group and Assign a User

Open the newly created group and navigate to the **Users** tab.

Click **Assign user to group** to add a user to the group.

<img width="1534" height="633" alt="8" src="https://github.com/user-attachments/assets/5dcd5e0c-ad0a-4ef1-b0ad-f46727c8e9b5" />

---

### Step 10 – Select the User

In the **Add users** window, select the required user from the list.

Click **Add** to assign the selected user to the group.

<img width="1530" height="629" alt="9" src="https://github.com/user-attachments/assets/cb74df64-8a3b-4f52-a178-24bf07f794cc" />

---

### Step 11 – Verify Group Membership

After adding the user, the user appears under the **Users** tab of the group.

This confirms that the IAM user has been successfully assigned to the group.

<img width="1533" height="474" alt="10" src="https://github.com/user-attachments/assets/f6335270-c4d9-4958-8dc8-e298cb4315e2" />

---


