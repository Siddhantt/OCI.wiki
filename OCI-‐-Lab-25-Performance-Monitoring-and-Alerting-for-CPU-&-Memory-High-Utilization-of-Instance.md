## Step 1: Navigate to Alarm Definitions

1. Log in to the OCI Console.
2. Open the navigation menu.
3. Navigate to **Observability & Management > Monitoring > Alarm Definitions**.


<img width="1910" height="678" alt="1" src="https://github.com/user-attachments/assets/25dc0617-976a-4ec8-bd66-7dd9328d3d1b" />



## Step 2: Create an Alarm

1. Select the appropriate alarm compartment.
2. Click **Create alarm**.

<img width="1919" height="912" alt="2" src="https://github.com/user-attachments/assets/ad0f5519-f0e5-4f08-9724-33a2dd9da740" />


## Step 3: Define the Alarm

Basic mode allows you to configure metric-based alarm conditions without manually writing a Monitoring Query Language (MQL) expression.

<img width="1909" height="613" alt="3" src="https://github.com/user-attachments/assets/9737220b-0875-466e-8f07-de1b27c6a54e" />


## Step 4: Configure the Metric Description


<img width="1912" height="761" alt="4" src="https://github.com/user-attachments/assets/9b767159-b397-4c05-bb9c-405c16747870" />


## Step 5: Configure the Trigger Rule

Under **Trigger rule 1**, configure the following settings:

| Field | Value |
| --- | --- |
| Operator | Greater than or equal to |
| Value | 75 |
| Trigger delay minutes | 1 |
| Alarm severity | Warning |
| Alarm body | High CPU usage alert. Verify the metrics and resolve the issue. |

The alarm is configured to enter the firing state when the evaluated CPU utilization meets or exceeds 75% for the configured trigger delay.



### Add Additional Trigger Rules (Optional)

Click **Add additional trigger rule** if additional thresholds or severity levels are required. No additional rule is configured in this example.

<img width="1898" height="133" alt="6" src="https://github.com/user-attachments/assets/98fd65ff-8bd8-4d43-a03a-4edb9a984886" />

Proceed to **Define alarm notifications**.

## Step 6: Configure Alarm Notifications

Under **Destination**, configure the following fields:

| Field | Value |
| --- | --- |
| Destination service | Notifications |
| Compartment | Root compartment |
| Topic | `Monitoring_Team` |
| Notification subject | CPU utilization reached 75% |

If the notification topic does not exist, click **Create a topic** and configure the required subscription. Confirm the subscription if required by its protocol.

<img width="1911" height="918" alt="7" src="https://github.com/user-attachments/assets/c77eb532-5d5b-4a45-8742-d3abbf42c404" />


## Step 7: Configure Message Settings

| Field | Value |
| --- | --- |
| Message grouping | Group notifications across metric streams |
| Message format | Send formatted messages |
| Repeat notification | Disabled |
| Suppress notifications | Disabled |
| Enable alarm | Enabled |

Grouped notifications combine alarm information across metric streams. Formatted messages provide human-readable notification content.

<img width="1910" height="883" alt="8" src="https://github.com/user-attachments/assets/4aa2ae8e-607d-4571-8b55-53921f09023d" />


## Step 8: Review and Complete Alarm Creation

1. Review the alarm configuration.
2. Complete alarm creation using the final confirmation action in the OCI Console.

<img width="1890" height="66" alt="image" src="https://github.com/user-attachments/assets/17faa702-afdf-4625-a397-5f2e3580d6f6" />




