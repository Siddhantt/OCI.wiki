<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>OCI IAM – Create User, Create Group &amp; Assign User to Group</span></h1><h2><span>1. Objective</span></h2><p><span>This wiki explains how to:</span></p><ul><li><p><span>Create an </span><strong><span>IAM user</span></strong><span> in Oracle Cloud Infrastructure (OCI)</span></p></li><li><p><span>Create an </span><strong><span>IAM group</span></strong></p></li><li><p><span>Assign a user to an IAM group</span></p></li><li><p><span>Verify the user's group membership</span></p></li></ul><p><span>In OCI IAM, groups are commonly used to manage permissions collectively. Policies can be assigned to groups, and users receive the permissions associated with the groups they belong to.</span></p><blockquote><p><strong><span>Reference:</span></strong><span> </span><a href="https://docs.oracle.com/en-us/iaas/Content/Identity/"><span>Oracle Cloud Infrastructure Identity and Access Management Documentation</span></a></p></blockquote><div><hr></div><h2><span>2. Navigate to Identity Domains</span></h2><h3><span>Step 1: Open OCI Console</span></h3><p><span>Log in to the </span><strong><span>Oracle Cloud Infrastructure (OCI) Console</span></strong><span>.</span></p><p><span>From the OCI Home page, navigate to:</span></p><p><strong><span>Navigation Menu → Identity &amp; Security → Domains</span></strong></p><h3><span>Step 2: Open Identity &amp; Security</span></h3><p><span>From the navigation menu:</span></p><ol start="1"><li><p><span>Select </span><strong><span>Identity &amp; Security</span></strong><span>.</span></p></li><li><p><span>Under the </span><strong><span>Identity</span></strong><span> section, select </span><strong><span>Domains</span></strong><span>.</span></p></li></ol><h3><span>Step 3: Select the Identity Domain</span></h3><p><span>The </span><strong><span>Domains</span></strong><span> page displays the available Identity Domains.</span></p><p><span>In this example, the Identity Domain is:</span></p><p><code><span>Default</span></code></p><p><span>Click </span><strong><span>Default</span></strong><span> to open the Identity Domain.</span></p><div><hr></div><h2><span>3. Create an IAM User</span></h2><h3><span>Step 4: Open User Management</span></h3><p><span>Inside the </span><strong><span>Default</span></strong><span> Identity Domain:</span></p><ol start="1"><li><p><span>Select </span><strong><span>User management</span></strong><span>.</span></p></li><li><p><span>Open the </span><strong><span>Users</span></strong><span> section.</span></p></li><li><p><span>Click </span><strong><span>Create</span></strong><span>.</span></p></li></ol><p><span>The OCI user creation workflow is available under:</span></p><p><strong><span>Domains → User management → Users → Create</span></strong></p><blockquote><p><strong><span>Reference:</span></strong><span> </span><a href="https://docs.oracle.com/en-us/iaas/Content/Identity/users/create-user-accounts.htm"><span>Oracle Documentation – Create User Accounts</span></a></p></blockquote><h3><span>Step 5: Enter User Details</span></h3><p><span>Enter the required user information.</span></p>
Field | Example
-- | --
First Name | test
Last Name | user
Username / Email | siddhantntt@gmail.com
Use email address as username | Enabled

<p><span>This confirms that the user has successfully been added to the group.</span></p><div><hr></div><h2><span>7. Final IAM Structure</span></h2><p><span>The resulting IAM structure can be represented as:</span></p><pre><code><span>OCI Tenancy
│
└── Identity Domain: Default
    │
    ├── Users
    │   ├── Siddhant Tayade
    │   └── test user
    │
    └── Groups
        ├── Administrators
        ├── All Domain Users
        └── test_group
            │
            └── test user</span></code></pre></body></html><!--EndFragment-->
</body>
</html># OCI IAM – Create User, Create Group & Assign User to Group

## 1. Objective

This wiki explains how to:

- Create an **IAM user** in Oracle Cloud Infrastructure (OCI)
- Create an **IAM group**
- Assign a user to an IAM group
- Verify the user's group membership

In OCI IAM, groups are commonly used to manage permissions collectively. Policies can be assigned to groups, and users receive the permissions associated with the groups they belong to.

> **Reference:** [[Oracle Cloud Infrastructure Identity and Access Management Documentation](https://docs.oracle.com/en-us/iaas/Content/Identity/)](https://docs.oracle.com/en-us/iaas/Content/Identity/)

---

## 2. Navigate to Identity Domains

### Step 1: Open OCI Console

Log in to the **Oracle Cloud Infrastructure (OCI) Console**.

From the OCI Home page, navigate to:

**Navigation Menu → Identity & Security → Domains**

### Step 2: Open Identity & Security

From the navigation menu:

1. Select **Identity & Security**.
2. Under the **Identity** section, select **Domains**.

### Step 3: Select the Identity Domain

The **Domains** page displays the available Identity Domains.

In this example, the Identity Domain is:

`Default`

Click **Default** to open the Identity Domain.

---

## 3. Create an IAM User

### Step 4: Open User Management

Inside the **Default** Identity Domain:

1. Select **User management**.
2. Open the **Users** section.
3. Click **Create**.

The OCI user creation workflow is available under:

**Domains → User management → Users → Create**

> **Reference:** [[Oracle Documentation – Create User Accounts](https://docs.oracle.com/en-us/iaas/Content/Identity/users/create-user-accounts.htm)](https://docs.oracle.com/en-us/iaas/Content/Identity/users/create-user-accounts.htm)

### Step 5: Enter User Details

Enter the required user information.

| Field | Example |
|---|---|
| First Name | `test` |
| Last Name | `user` |
| Username / Email | `siddhantntt@gmail.com` |
| Use email address as username | Enabled |

Depending on the configuration, OCI allows users to sign in using either an email address or a separate username.

Click **Create**.

### Step 6: Verify the User

After creation, the user should appear in the **Users** list.

Example:

| Property | Value |
|---|---|
| Username | `siddhantntt@gmail.com` |
| Display Name | `test user` |
| Status | `Active` |

---

## 4. Create an IAM Group

Groups allow administrators to organize users and manage access through group membership.

### Step 7: Open Groups

Within the Identity Domain:

1. Navigate to the **Groups** section.
2. Click **Create group**.

### Step 8: Enter Group Details

Provide the required group information.

| Field | Value |
|---|---|
| Name | `test_group` |
| Description | `for_test_group` |
| User can request access | Disabled |

> **Note:** The group name must be unique within the tenancy and cannot be changed after creation.

Click **Create**.

> **Reference:** [[Oracle Documentation – Managing Groups](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managinggroups.htm)](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managinggroups.htm)

---

## 5. Assign User to Group

After creating the group, open:

**test_group → Users**

Initially, the group may not contain any users.

### Step 9: Assign the User

Click:

**Assign user to group**

The **Add users** window appears.

1. Select the checkbox beside the user you want to add.
2. In this example, select:
   
   `test user — siddhantntt@gmail.com`

3. Click **Add**.

> **Reference:** [[Oracle Documentation – Add Users to Groups](https://docs.oracle.com/en-us/iaas/Content/Identity/groups/add-users-to-groups.htm)](https://docs.oracle.com/en-us/iaas/Content/Identity/groups/add-users-to-groups.htm)

---

## 6. Verify Group Membership

After adding the user, navigate to:

**test_group → Users**

The assigned user should now be displayed in the group's **Users** list.

Example:

| Group | Assigned User | Status |
|---|---|---|
| `test_group` | `test user` | Assigned |

This confirms that the user has successfully been added to the group.

---

## 7. Final IAM Structure

The resulting IAM structure can be represented as:

```text
OCI Tenancy
│
└── Identity Domain: Default
    │
    ├── Users
    │   ├── Siddhant Tayade
    │   └── test user
    │
    └── Groups
        ├── Administrators
        ├── All Domain Users
        └── test_group
            │
            └── test user
```