# Oracle Cloud Infrastructure (OCI) Notifications

## Open the Notifications service

In the OCI Console, navigate to:

**Navigation menu → Developer Services → Application Integration →
Notifications**

<img width="1532" height="731" alt="Topic" src="https://github.com/user-attachments/assets/097b0c36-b379-460e-830e-0b278f286243" />

------------------------------------------------------------------------

## Topics

A **topic** is a communication channel used to send messages to its
subscriptions. A topic can have zero, one, or multiple subscriptions.
Each subscription is notified whenever a message is published to the
topic.

### Create a topic

1.  On the **Notifications** page, go to the **Topics** section and
    select **Create topic**.

 <img width="1534" height="729" alt="2" src="https://github.com/user-attachments/assets/fdb1d23b-4a70-4b18-8941-60bdc9a4f27e" />



2.  On the **Create topic** page, enter the **Topic Name** and **Description** and select the **compartment** where the users who need to manage the       
    topic already have access. Then Select **Create** at the bottom-right corner.


 <img width="1528" height="734" alt="3" src="https://github.com/user-attachments/assets/0c19bef4-458d-415e-84d6-1aaf4ae2d0ed" />

   
------------------------------------------------------------------------

## Subscriptions

A **subscription** is an endpoint associated with a topic. Messages
published to a topic are delivered to each of its subscriptions.

### Create a subscription

1.  On the **Notifications** page, go to the **Subscriptions** section
    and select **Create subscription**.
   
<img width="1530" height="730" alt="4" src="https://github.com/user-attachments/assets/1111e5f2-f848-48ab-8615-146331770c12" />

    
2.  On the **Create subscription** page, select the **Subscription topic**. Select the **Protocol** and provide the required details for that protocol.
    Then Select **Create** at the bottom-right corner.

    
<img width="1530" height="733" alt="5" src="https://github.com/user-attachments/assets/5f63d255-3cc3-4e11-a397-0de6d7550fce" />

 
3.  After creation, you will be redirected to the **Subscriptions**
    page. The subscription initially appears with the state **Pending**.

<img width="1526" height="733" alt="6" src="https://github.com/user-attachments/assets/c8120def-fb4c-4240-9298-cd99cb53df4e" />


    Check the email address associated with the subscription and confirm
    the subscription using the confirmation email sent by Oracle.

<img width="1224" height="666" alt="7" src="https://github.com/user-attachments/assets/75862b9e-bcf4-46f0-b049-f479e6099fde" />

<img width="638" height="670" alt="8" src="https://github.com/user-attachments/assets/a3174ba2-b96e-4cbf-a9cc-42a8d43ad3ea" />

    After confirmation, the subscription state changes to **Active**.

<img width="1529" height="727" alt="9" src="https://github.com/user-attachments/assets/19556798-6ffc-451c-9342-c07fa0f2d1cf" />
