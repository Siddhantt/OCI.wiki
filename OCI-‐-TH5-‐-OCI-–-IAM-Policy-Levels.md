# OCI – IAM Policy Levels

## What is an IAM Policy?

An **IAM Policy** in Oracle Cloud Infrastructure (OCI) is a set of rules that defines **who can access which resources and what actions they can perform**.

OCI uses policies to control access to cloud resources.

## Policy Levels in OCI

OCI policies can be understood at different levels based on **where the policy is applied**.

### 1. Tenancy Level

A policy can be created at the **tenancy level**.

It can provide access across the tenancy, depending on what the policy statement allows.

Example:

```text
Tenancy
   |
   +-- Policy
        |
        +-- Allow Group A to manage resources
```

### 2. Compartment Level

A policy can be written to provide access to resources within a specific **compartment**.

Example:

```text
Tenancy
   |
   +-- Production Compartment
          |
          +-- Policy
               |
               +-- Allow Group A to manage instances
```

### 3. Child Compartment Level

Policies can also be created in a compartment and can provide access to resources in that compartment and, where applicable, its child compartments.

Example:

```text
Tenancy
   |
   +-- Production
          |
          +-- Application
          |
          +-- Database
```

A policy at the `Production` compartment can be written to govern access to resources in `Production` and its child compartments, depending on the policy statement.

## Basic OCI Policy Structure

An OCI policy generally follows this format:

```text
Allow <subject> to <verb> <resource-type> in <location>
```

Example:

```text
Allow group Developers to manage instances in compartment Production
```

This means:

* **group Developers** → Who gets access
* **manage** → What level of access
* **instances** → What resource
* **compartment Production** → Where the access applies

## Common Policy Verbs

OCI provides several policy verbs:

```text
inspect
read
use
manage
```

### Inspect

Allows viewing basic information about resources.

### Read

Allows reading resource information and metadata.

### Use

Allows using existing resources but generally does not allow creating or deleting them.

### Manage

Provides the highest standard level of access and generally includes the permissions provided by the other verbs, subject to the specific resource type.

## Example

```text
Allow group Developers to manage instances in compartment Development
```

The policy allows members of the **Developers** group to manage Compute instances in the **Development** compartment.

## Important Points

* IAM policies control access to OCI resources.
* Policies specify **who** can access resources.
* Policies specify **what actions** can be performed.
* Policies specify **where** those actions are allowed.
* Policies can be written at the tenancy or compartment level.
* Compartment hierarchy is important when determining the scope of a policy.

## Easy Way to Remember

```text
WHO
 |
 +-- Group / Dynamic Group

WHAT
 |
 +-- Inspect / Read / Use / Manage

WHICH RESOURCE
 |
 +-- Compute / Storage / Network / Database

WHERE
 |
 +-- Tenancy / Compartment
```

### Key Point

> **OCI IAM Policies define who can perform what actions on which resources and where those actions are allowed.**
