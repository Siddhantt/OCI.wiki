## OCI IAM – Create a Policy

## Step 1: Navigate to Identity & Security

1. Log in to the OCI Console.
2. Open the navigation menu.
3. Select **Identity & Security**.
4. Under the **Identity** section, click **Policies**.

![Step 1: Navigate to Policies](https://github.com/user-attachments/assets/9b9ff51d-83d6-46dd-af0e-3a4ecb5bb033)

## Step 2: Select the Compartment

1. On the Policies page, open the compartment selector.
2. Expand the root compartment.
3. Select `flipkart_comp`.
4. Verify that `flipkart_comp` appears under Applied filters.
5. Click **Create Policy**.

![Step 2: Select flipkart_comp](https://github.com/user-attachments/assets/14bf9f01-e36d-4a56-bcf8-6a5e47d32ab7)

## Step 3: Configure the Policy

Enter the following details on the Create Policy page:

| Field | Value |
|---|---|
| Name | `testpolicy` |
| Description | `test` |
| Compartment | `flipkart_comp` |

Under **Policy Builder**:

1. Enable the manual editor.
2. Enter the following policy statement:

```text
Allow group test_group to manage all-resources in compartment flipkart_comp
```

3. Review the details and policy statement.
4. Click **Create**.

![Step 3: Enter policy details and create the policy](https://github.com/user-attachments/assets/3236360f-9ba2-4912-adc9-b5ea0c18edd5)

## Step 4: Verify Policy Creation

After creating the policy, verify the details on the policy information page.

- **Policy Name:** `testpolicy`
- **Status:** Active
- **Compartment:** `flipkart_comp`
- **Description:** `test`

![Step 4: Verify the created policy](https://github.com/user-attachments/assets/050a7a82-a18d-4c77-83a7-cf6d3d97cdbf)

## Final Policy Statement

```text
Allow group test_group to manage all-resources in compartment flipkart_comp
```

**Note:** This policy grants broad management permissions over applicable resources in `flipkart_comp`. Ensure that this access level is intended for `test_group`.
