Oracle Cloud Infrastructure (OCI) provides a Cost Management service that helps users monitor cloud expenditure, analyze resource usage, and understand the costs associated with their tenancy.

Using Cost Analysis, we can identify which services are consuming resources and how much they cost over a specific period.

# 1. Access Billing & Cost Management

Log in to the OCI Console.

Navigate to the Navigation Menu.

Select Billing & Cost Management.

Under Cost Management, select Overview.

# 2. Cost Management Overview

The Cost Management Overview dashboard provides a centralized view of cloud expenditure.

Steps

Open Billing & Cost Management.

Select Cost Management → Overview.

Review the Active Subscriptions section.

Select the required subscription.

Review the usage period and cost information.

# 3. Cost Analysis – Costs by Service

Cost Analysis allows users to analyze expenditure based on OCI services.

Steps

Navigate to Billing & Cost Management.

Select Cost Management → Cost Analysis.

Select the report Costs by Service.

Configure Parameters

Click Apply

# 4. View Cost Details by Date

This section demonstrates how to identify the daily expenditure associated with OCI services.

Steps

Open Cost Analysis.

Select the Costs by Service report.

Set the date range from October 1, 2026, to October 29, 2026.

Set Granularity to Daily.

Set Grouping Dimensions to Service.

Click Apply.

Review the cost graph.

Scroll down to the Details table.

# 5. Cost Analysis by Compartment

A compartment is a logical container used to organize and manage OCI resources.

Cost Analysis can group cloud expenditure by compartment to understand which compartment is generating costs.

Steps

Navigate to Cost Management → Cost Analysis.

Select the required cost report.

Configure the date range:

Start Date: October 1, 2026

End Date: October 29, 2026

Set Granularity to Daily.

Under Grouping Dimensions, select Compartment.

Set Display As to Compartment Name.

Set Compartment Level to Level 1 (root only).

Click Apply.

# 6. Cost Analysis by User

OCI Cost Analysis also supports grouping costs by user.

This helps identify the cloud expenditure associated with resources or activities attributed to a particular user.

Steps

Open Cost Analysis.

Select the report Costs by Service (edited).

Set the date range:

Start Date: October 1, 2026

End Date: October 29, 2026

Set Granularity to Daily.

Under Grouping Dimensions, select the user grouping available in the report.

Click Apply.

# 7. Cost Analysis by Service and Product Description

This report provides a more detailed breakdown of cloud expenditure.

Instead of grouping only by service, the report groups expenditure by service and product description.

Steps

Navigate to Cost Management → Cost Analysis.

Select the report Costs by Service (edited).

Configure the date range:

Start Date: October 1, 2026

End Date: October 29, 2026

Set Granularity to Daily.

Under Grouping Dimensions, select Service and Product Description.

Click Apply.

# 8. Cost and Usage Reports

OCI generates Cost and Usage Reports in CSV format.

These reports provide detailed information about cloud resource consumption and associated costs.

The reports are generated daily and stored in an OCI Object Storage bucket.

Steps

Navigate to Billing & Cost Management.

Select Cost Management → Cost and Usage Reports.

Review the available report files.

Identify the required cost or usage report.

Select the report to download or access its available actions.