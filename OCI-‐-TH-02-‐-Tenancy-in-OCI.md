# Tenancy in OCI

## What is a Tenancy?

A **Tenancy** in Oracle Cloud Infrastructure (OCI) is the **top-level container that represents an organization's OCI cloud environment**.

When an organization signs up for OCI, Oracle creates a tenancy for that organization. The tenancy is used to manage and organize the organization's OCI resources and services.

## Simple Example

```text
                    OCI TENANCY
                         |
        +----------------+----------------+
        |                |                |
     Compute          Database         Storage
        |                |                |
      VM(s)            DB(s)          Bucket(s)
```

The tenancy represents the overall OCI environment in which these resources are managed.

## What Does a Tenancy Represent?

A tenancy represents:

* An organization's OCI cloud environment
* The top-level scope of the OCI environment
* The overall boundary for managing OCI resources
* The environment in which OCI services and resources are created and managed

## Tenancy OCID

Every OCI tenancy has a unique identifier called a **Tenancy OCID**.

**OCID** stands for **Oracle Cloud Identifier**.

Example:

```text
ocid1.tenancy.oc1..xxxxxxxxxxxxxxxxxxxxxxxx
```

The Tenancy OCID uniquely identifies the tenancy within OCI.

## Tenancy Name

A tenancy also has a **tenancy name** associated with the organization's OCI account.

Example:

```text
Tenancy Name: ABC-Company
Tenancy OCID: ocid1.tenancy.oc1..xxxxxxxx
```

## Key Point

> **Tenancy is the top-level container that represents an organization's cloud environment in OCI.**

### In One Line

**OCI Tenancy = The top-level environment that represents an organization's account and cloud resources in Oracle Cloud Infrastructure.**

