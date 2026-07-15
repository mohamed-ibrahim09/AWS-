# ⚡ Guided Lab: Implementing a Serverless Architecture on AWS

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Serverless-orange?style=for-the-badge&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![Lambda](https://img.shields.io/badge/Lambda-Functions-blue?style=for-the-badge)
![DynamoDB](https://img.shields.io/badge/DynamoDB-NoSQL-success?style=for-the-badge)
![SNS](https://img.shields.io/badge/SNS-Notifications-yellow?style=for-the-badge)

### 🔄 AWS Lambda, Amazon S3, DynamoDB, SNS & Cognito — Hands-On Lab

*A guided, associate-level hands-on lab focused on implementing a serverless inventory tracking system using AWS Lambda, Amazon S3 event triggers, Amazon DynamoDB, DynamoDB Streams, Amazon SNS notifications, and a serverless dashboard authenticated with Amazon Cognito.*

</div>

---

> **📎 Lab Level:** This lab is designed for the **Associate** level.
> **⏱️ Duration:** This lab requires approximately **40 minutes** to complete.

---

# 📖 Overview

Traditionally, applications run on servers. These servers can be physical or virtual environments that run on top of physical servers. However, you must purchase and provision all these types of servers, and you must also manage their capacity. In contrast, you can run your code on AWS Lambda without needing to pre-allocate servers. With Lambda, you need to provide only the code and define a trigger. The Lambda function can run when it is needed whether it is once a week or hundreds of times each second. You pay for only what you use.

This lab demonstrates how to invoke a Lambda function when a file is uploaded to Amazon Simple Storage Service (Amazon S3). The file will be loaded into an Amazon DynamoDB table. The data will be available for you to view on a dashboard page that retrieves the data directly from DynamoDB. This solution does not use Amazon Elastic Compute Cloud (Amazon EC2). It is a **serverless solution** that automatically scales when it is used. It also incurs little cost when it is in use. When it is idle, there is practically no cost because you will be billed for data storage only.

The environment simulates a real-world production scenario where organizations require:

* **Event-driven architectures** that automatically process data upon upload
* **Serverless compute** that scales automatically without managing infrastructure
* **Real-time notifications** when business-critical thresholds are crossed
* **NoSQL data storage** for high-performance, low-latency data retrieval
* **Serverless dashboards** authenticated through managed identity services

This lab introduces foundational serverless concepts required for:

* Cloud Solutions Architecture
* DevOps Engineering
* Backend Development
* Event-Driven Architecture Design
* AWS Certified Solutions Architect — Associate (SAA-C03)

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Implement a serverless architecture on AWS**

  * Build an end-to-end serverless data pipeline without provisioning any servers.

* **Invoke Lambda functions from Amazon S3 and DynamoDB**

  * Configure S3 event notifications to trigger a Lambda function on file upload.
  * Configure DynamoDB Streams to trigger a second Lambda function on table updates.

* **Configure Amazon Simple Notification Service (Amazon SNS) to send notifications**

  * Create an SNS topic, subscribe an email endpoint, and send automated alerts when inventory is out of stock.

---

# 🏢 Business Scenario

You are creating an **inventory-tracking system**. Stores from around the world will upload an inventory file to Amazon S3. Your team wants to be able to view the inventory levels and send a notification when inventory levels are low.

In this lab, you upload an inventory file to an S3 bucket, which initiates the following sequence of events:

1. **Invoke a Lambda function** that reads the file and inserts items into a DynamoDB table.
2. **Another Lambda function** receives updates from the DynamoDB table, which then sends a message to an SNS topic when an inventory item is out of stock.
3. **Amazon SNS** then sends a notification through short message service (SMS) or email that requests additional inventory.
4. A **serverless, web-based dashboard application** that uses Amazon Cognito to authenticate to AWS gains access to the DynamoDB table to display inventory levels.

---

# 🛠️ AWS Services Utilized

| Service | Purpose |
| :--- | :--- |
| **🪣 Amazon S3** | Stores uploaded inventory CSV files and hosts the static dashboard website |
| **⚡ AWS Lambda** | Runs serverless functions to process inventory files and check stock levels |
| **📊 Amazon DynamoDB** | Stores inventory data (Store, Item, Count) in a NoSQL table |
| **🔔 Amazon SNS** | Sends email/SMS notifications when an item is out of stock |
| **🔐 Amazon Cognito** | Authenticates the serverless dashboard for DynamoDB access |
| **🔗 DynamoDB Streams** | Captures table changes and triggers the stock-check Lambda function |
| **🔑 IAM** | Provides execution roles with permissions for Lambda to access S3, DynamoDB, and SNS |

---

# 🏗️ Lab Architecture

## Starting Architecture

The lab begins with:
* An **S3 bucket** — to receive inventory CSV file uploads
* A **DynamoDB table** (Inventory) — pre-created to store inventory data
* **IAM roles** — pre-configured for Lambda function permissions
* A **static dashboard** — hosted on S3 and authenticated via Amazon Cognito

## Final Architecture

At the end of this lab, your architecture will look like the following:

![Lab Architecture — Serverless Inventory Tracking System](assets/lab-architecture.png)

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                            AWS Cloud                                     │
  │                                                                          │
  │   ┌────────────┐     ┌──────────────────┐     ┌──────────────────────┐  │
  │   │  S3 Bucket │────▶│  Load-Inventory  │────▶│  DynamoDB Table     │  │
  │   │ (CSV Upload)│  ①  │  Lambda Function │  ②  │  (Inventory)        │  │
  │   └────────────┘     └──────────────────┘     └──────────┬───────────┘  │
  │                                                          │ ③            │
  │                                              DynamoDB Streams           │
  │                                                          │              │
  │                                               ┌──────────▼───────────┐  │
  │                                               │  Check-Stock         │  │
  │                                               │  Lambda Function     │  │
  │                                               └──────────┬───────────┘  │
  │                                                          │ ④            │
  │   ┌─────────────────┐                        ┌──────────▼───────────┐  │
  │   │  Dashboard      │                        │  SNS Topic           │  │
  │   │  (S3 Static     │◀─── Cognito Auth ──▶   │  (NoStock)           │  │
  │   │   Website)      │     to DynamoDB        └──────────┬───────────┘  │
  │   └─────────────────┘                                   │              │
  │                                                         ▼              │
  │                                                   📧 Email / 📱 SMS   │
  └──────────────────────────────────────────────────────────────────────────┘
```

### Workflow

| Step | Explanation |
| :--- | :--- |
| **①** | Upload an inventory file to an S3 bucket. |
| **②** | An Amazon S3 upload event calls the Load-Inventory Lambda function. The Lambda function inserts items into the DynamoDB table. |
| **③** | The next Lambda function is invoked through Amazon DynamoDB Streams when a record is inserted. |
| **④** | If no inventory is found (count = 0), a notification is sent to an SNS topic, which forwards it via email or SMS. |

---

# ⚡ Task 1 — Creating a Lambda Function to Load Data

In this task, you create a Lambda function that processes an inventory file. The Lambda function reads the file and inserts information into a DynamoDB table.

## Step 1: Navigate to Lambda and Create a Function

* Navigate to the **AWS Lambda console**
* Choose **Create function**

> **Note:** Blueprints are code templates for writing Lambda functions. Blueprints are provided for standard Lambda triggers, such as creating Amazon Alexa skills and processing Amazon Kinesis Data Firehose streams. This lab provides you with a pre-written Lambda function, so you use the **Author from scratch** option.

## Step 2: Configure the Function Settings

Configure the following settings:

| Setting | Value |
| :--- | :--- |
| **Function name** | `Load-Inventory` |
| **Runtime** | Python 3.8 |
| **Execution role** | Use an existing role |
| **Existing role** | `Lambda-Load-Inventory-Role` |

> **Note:** This role gives the Lambda function permission to access Amazon S3 and DynamoDB.

* Choose **Create function**

![Creating the Load-Inventory Lambda function](assets/lab_creating%20load_inventory%20lambda%20fun.png)

## Step 3: Add the Function Code

* In the **Code source** section, in the Environment pane, choose `lambda_function.py`
* Delete all the default code
* Copy and paste the following code:

```python
# Load-Inventory Lambda function
#
# This function is invoked by an object being created in an Amazon S3 bucket.
# The file is downloaded and each line is inserted into a DynamoDB table.
import json, urllib, boto3, csv

# Connect to S3 and DynamoDB
s3 = boto3.resource('s3')
dynamodb = boto3.resource('dynamodb')

# Connect to the DynamoDB tables
inventoryTable = dynamodb.Table('Inventory');

# This handler is run every time the Lambda function is invoked
def lambda_handler(event, context):

  # Show the incoming event in the debug log
  print("Event received by Lambda function: " + json.dumps(event, indent=2))

  # Get the bucket and object key from the Event
  bucket = event['Records'][0]['s3']['bucket']['name']
  key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'])
  localFilename = '/tmp/inventory.txt'

  # Download the file from S3 to the local filesystem
  try:
    s3.meta.client.download_file(bucket, key, localFilename)
  except Exception as e:
    print(e)
    print('Error getting object {} from bucket {}. Make sure they exist and your bucket is in the same region as this function.'.format(key, bucket))
    raise e

  # Read the Inventory CSV file
  with open(localFilename) as csvfile:
    reader = csv.DictReader(csvfile, delimiter=',')

    # Read each row in the file
    rowCount = 0
    for row in reader:
      rowCount += 1

      # Show the row in the debug log
      print(row['store'], row['item'], row['count'])

      try:
        # Insert Store, Item and Count into the Inventory table
        inventoryTable.put_item(
          Item={
            'Store':  row['store'],
            'Item':   row['item'],
            'Count':  int(row['count'])})

      except Exception as e:
         print(e)
         print("Unable to insert data into DynamoDB table".format(e))

    # Finished!
    return "%d counts inserted" % rowCount
```

**Examine the code.** It performs the following steps:

1. Downloads the file from Amazon S3 that invokes the event
2. Loops through each line in the file
3. Inserts the data into the DynamoDB **Inventory** table

## Step 4: Save and Deploy

* At the top of the **Code source** section, choose **File** → **Save**
* Then choose **Deploy** your changes

![Load-Inventory Lambda function after creation and deployment](assets/lab_load_inventory%20lambda%20after%20creation.png)

> **Note:** Next, you configure Amazon S3 to invoke the Lambda function when a file is uploaded.

---

# 🪣 Task 2 — Configuring an Amazon S3 Event

Stores from around the world provide inventory files to load into the inventory tracking system. Instead of uploading their files through FTP, the stores can upload them directly to Amazon S3. They can upload the files through a webpage, through a script, or as part of a program. When a file is received, it invokes the Lambda function. This Lambda function then loads the inventory into a DynamoDB table.

In this task, you create an S3 bucket and configure it to invoke the Lambda function.

## Step 1: Create an S3 Bucket

* Navigate to the **Amazon S3 console**
* Choose **Create bucket**

| Setting | Value |
| :--- | :--- |
| **Bucket name** | `inventory-<number>` (replace `<number>` with a random number) |

* Choose **Create bucket**

![Creating the S3 bucket for inventory files](assets/lab_creating%20s3%20bucket.png)

> **Note:** Each bucket must have a unique name. You might receive an error that states, *"The requested bucket name is not available."* If you get this error, change the bucket name and try again until the bucket name is accepted.

## Step 2: Configure the S3 Event Notification

* Choose the name of your `inventory-<number>` bucket
* Choose the **Properties** tab
* In the **Event notifications** section, choose **Create event notification**

Configure these settings:

| Setting | Value |
| :--- | :--- |
| **Event name** | `Load-Inventory` |
| **Event types** | All object create events |
| **Destination** | Lambda function |
| **Lambda function** | `Load-Inventory` |

* Choose **Save changes**

![Creating the Load-Inventory event notification on the S3 bucket](assets/lab_creating%20load_inventory%20event%20notification.png)

> **Note:** When an object is created in the bucket, this configuration tells Amazon S3 to invoke the **Load-Inventory** Lambda function that you created earlier. Your bucket is now ready to receive inventory files.

---

# 🧪 Task 3 — Testing the Loading Process

You are now ready to test the loading process. You upload an inventory file and then check that it loaded successfully.

## Step 1: Download the Inventory Files

Download the inventory files by right-clicking and saving each of these links:

* `inventory-berlin.csv`
* `inventory-calcutta.csv`
* `inventory-karachi.csv`
* `inventory-pusan.csv`
* `inventory-shanghai.csv`
* `inventory-springfield.csv`

These files are the inventory files that you can use to test the system. They are comma-separated values (CSV) files. The following example shows the contents of the Berlin file:

```csv
store,item,count
Berlin,Echo Dot,12
Berlin,Echo (2nd Gen),19
Berlin,Echo Show,18
Berlin,Echo Plus,0
Berlin,Echo Look,10
Berlin,Amazon Tap,15
```

![Contents of the Berlin inventory CSV file](assets/lab_berlin%20csv.png)

## Step 2: Upload an Inventory File to S3

* Choose the **Objects** tab
* Choose **Upload** → **Add files**
* Select one of the inventory `.csv` files
* Choose **Upload**

![Uploading inventory files to the S3 bucket](assets/lab_uploading%20files%20to%20s3.png)

> **Note:** Amazon S3 automatically invokes the Lambda function, which loads the data into a DynamoDB table.

## Step 3: View Results on the Dashboard

* At the top of the lab instructions, choose **AWS Details**
* From the window, copy the **Dashboard URL**
* Paste the URL into a new web browser tab

The dashboard application opens and displays the inventory data that you loaded into the bucket. The data is retrieved from DynamoDB, which proves that the upload successfully invoked the Lambda function.

![Inventory Dashboard showing Berlin store data](assets/lab_inventory%20dashboard%20berlin.png)

> **Note:** The dashboard application is served as a static webpage from Amazon S3. The dashboard authenticates through Amazon Cognito as an anonymous user, which provides sufficient permissions for the dashboard to retrieve data from DynamoDB.

## Step 4: Verify Data in DynamoDB

* Navigate to the **Amazon DynamoDB console**
* In the left navigation pane, choose **Tables**
* Choose the **Inventory** table
* Choose **Explore table items**

![Inventory data loaded into the DynamoDB table](assets/lab_inventory%20in%20dynamodb.png)

The data from the inventory file is displayed. It shows the **Store**, **Item**, and **Count**.

---

# 🔔 Task 4 — Configuring Notifications

You want to notify inventory management staff when a store runs out of stock for an item. For this serverless notification functionality, you use **Amazon SNS**.

## Step 1: Create an SNS Topic

* Navigate to the **Amazon SNS console**
* In the **Create topic** section, for **Topic name**, enter `NoStock`
* Choose **Next step**
* On the **Create topic** page, keep **Standard** selected
* Choose **Create topic**

![Creating the NoStock SNS topic](assets/lab_nostock%20sns.png)

## Step 2: Create an Email Subscription

To receive notifications, you must subscribe to the topic. You can choose to receive notifications through several methods, such as SMS and email.

* On the **NoStock** topic page, in the **Subscriptions** section, choose **Create subscription**

| Setting | Value |
| :--- | :--- |
| **Protocol** | Email |
| **Endpoint** | Your email address |

* Choose **Create subscription**

![Creating the email subscription for the NoStock topic](assets/lab_sns%20subscription%20creation.png)

## Step 3: Confirm the Subscription

After you create an email subscription, you will receive a confirmation email message.

* Open the email message and choose the **Confirm subscription** link

![SNS subscription confirmation email](assets/lab_sns%20subscription%20mail.png)

![Subscription confirmed successfully](assets/lab_sns%20subscription%20confirmation.png)

> **Note:** Any message that is sent to the SNS topic will be forwarded to your email.

---

# 📬 Task 5 — Creating a Lambda Function to Send Notifications

You could modify the existing Load-Inventory Lambda function to check inventory levels while the file is being loaded. However, this configuration is **not a good architectural practice**. Instead of overloading the Load-Inventory function with business logic, you create another Lambda function that is invoked when data is loaded into the DynamoDB table. A **DynamoDB stream** invokes this function.

This architectural approach offers several benefits:

* **Each Lambda function performs a single, specific function.** This practice makes the code clearer and more maintainable.
* **Additional business logic can be added by creating additional Lambda functions.** Each function operates independently, so existing functionality is not impacted.

## Step 1: Create the Check-Stock Function

* Navigate to the **AWS Lambda console**
* Choose **Create function**

| Setting | Value |
| :--- | :--- |
| **Function name** | `Check-Stock` |
| **Runtime** | Python 3.8 |
| **Execution role** | Use an existing role |
| **Existing role** | `Lambda-Check-Stock-Role` |

* Choose **Create function**

> **Note:** This role was configured with permissions to send a notification to Amazon SNS.

![Creating the Check-Stock Lambda function](assets/lab_check%20store%20lambda.png)

## Step 2: Add the Function Code

* In the **Code source** section, in the Environment pane, choose `lambda_function.py`
* Delete the default code
* Copy and paste the following code:

```python
# Stock Check Lambda function
#
# This function is invoked when values are inserted into the Inventory DynamoDB table.
# Inventory counts are checked and if an item is out of stock, a notification is sent to an SNS Topic.
import json, boto3

# This handler is run every time the Lambda function is invoked
def lambda_handler(event, context):

  # Show the incoming event in the debug log
  print("Event received by Lambda function: " + json.dumps(event, indent=2))

  # For each inventory item added, check if the count is zero
  for record in event['Records']:
    newImage = record['dynamodb'].get('NewImage', None)
    if newImage:      
      count = int(record['dynamodb']['NewImage']['Count']['N'])  
      
      if count == 0:
        store = record['dynamodb']['NewImage']['Store']['S']
        item  = record['dynamodb']['NewImage']['Item']['S']  

        # Construct message to be sent
        message = store + ' is out of stock of ' + item
        print(message)  

        # Connect to SNS
        sns = boto3.client('sns')
        alertTopic = 'NoStock'
        snsTopicArn = [t['TopicArn'] for t in sns.list_topics()['Topics']
                        if t['TopicArn'].lower().endswith(':' + alertTopic.lower())][0]  

        # Send message to SNS
        sns.publish(
          TopicArn=snsTopicArn,
          Message=message,
          Subject='Inventory Alert!',
          MessageStructure='raw'
        )

  # Finished!
  return 'Successfully processed {} records.'.format(len(event['Records']))
```

**Examine the code.** It performs the following steps:

1. It loops through the incoming records.
2. If the inventory count is zero, it sends a message to the **NoStock** SNS topic.

## Step 3: Save and Deploy

* To save your changes, choose **File** → **Save**
* Then choose **Deploy**

## Step 4: Configure the DynamoDB Trigger

* In the **Function overview** section, choose **Add trigger**

| Setting | Value |
| :--- | :--- |
| **Select a source** | DynamoDB |
| **DynamoDB table** | `Inventory` |

* Choose **Add**

![DynamoDB trigger configuration for the Check-Stock Lambda function](assets/lab_trigger%20conf.png)

![Check-Stock Lambda function with DynamoDB trigger attached](assets/lab_check%20store%20lambda%20with%20trigger.png)

> **Note:** You are now ready to test the system. The Check-Stock function will be automatically invoked whenever a new record is inserted into the Inventory DynamoDB table.

---

# 🚀 Task 6 — Testing the System

You now upload an inventory file to Amazon S3, which invokes the original **Load-Inventory** function. This function loads data into DynamoDB, which then invokes the new **Check-Stock** Lambda function. If the Lambda function detects an item with zero inventory, it sends a message to Amazon SNS. Then, Amazon SNS notifies you through SMS or email.

## Step 1: Upload Another Inventory File

* Navigate to the **Amazon S3 console**
* Choose the name of your `inventory-<number>` bucket
* Choose **Upload** → **Add files**
* Upload a **different** inventory file

## Step 2: Verify the Dashboard

* Return to the **Inventory System dashboard** browser tab
* Refresh the page

You should now be able to use the **All Stores** menu to view the inventory from both stores.

## Step 3: Receive Notification

You should receive a notification through SMS or email that the store has an out-of-stock item (each inventory file has one item that is out of stock).

> **Note:** If you did not receive a notification, wait a few minutes and upload a different inventory file. The DynamoDB trigger can sometimes take a few minutes to enable.

## Step 4: Upload Multiple Files

Try to upload multiple inventory files at the same time.

> **💡 What happens?** Lambda automatically scales to handle concurrent invocations. Each file upload triggers a separate Lambda invocation. Because Lambda is serverless, it can process multiple files in parallel without any configuration — AWS handles the scaling automatically. The DynamoDB table is updated with data from all files, and you may receive multiple SNS notifications if multiple files contain out-of-stock items.

---

# 🧪 Testing with Custom Data — Cairo Inventory

To further validate the system, a custom `cairo.csv` file was created and uploaded to test the end-to-end workflow:

## Step 1: Upload the Cairo Inventory File

The custom Cairo inventory file was uploaded to the S3 bucket, which triggered the Load-Inventory Lambda function.

## Step 2: Verify Dashboard

The Inventory System dashboard now shows the Cairo store data alongside other stores:

![Inventory Dashboard showing Cairo store data](assets/lab_inventory%20dashboard%20cairo.png)

## Step 3: Receive Out-of-Stock Alert

Since the Cairo inventory file contained an item with zero stock, the Check-Stock Lambda function detected it and sent a notification via SNS:

![Out-of-stock email notification for Cairo store](assets/lab_cairo%20out%20of%20stock%20mail.png)

> **Note:** This confirms the entire serverless pipeline works end-to-end — from S3 upload → Lambda processing → DynamoDB insertion → DynamoDB Streams → Lambda stock check → SNS notification → Email delivery.

---

# ✅ Lab Validation

The serverless architecture was successfully validated through:

* ✅ Creating the **Load-Inventory** Lambda function with Python 3.8 runtime
* ✅ Configuring an **S3 event notification** to trigger Lambda on file upload
* ✅ Creating an **S3 bucket** and uploading inventory CSV files
* ✅ Verifying data was loaded into the **DynamoDB Inventory table**
* ✅ Viewing inventory data on the **serverless dashboard** (authenticated via Cognito)
* ✅ Creating the **NoStock SNS topic** and subscribing an email endpoint
* ✅ Confirming the **SNS email subscription**
* ✅ Creating the **Check-Stock** Lambda function with DynamoDB trigger
* ✅ Receiving **out-of-stock notifications** via email for items with zero inventory
* ✅ Testing with a **custom Cairo inventory file** to validate the full pipeline
* ✅ Uploading **multiple files simultaneously** to verify Lambda auto-scaling

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS serverless and event-driven architecture concepts:

* Understanding how **AWS Lambda** eliminates the need to manage servers — you only provide code and triggers
* Configuring **S3 event notifications** to invoke Lambda functions on object creation
* Using **DynamoDB Streams** to trigger downstream Lambda functions on table changes
* Implementing the **single responsibility principle** with separate Lambda functions for data loading and business logic
* Using **Amazon SNS** for automated notifications in event-driven workflows
* Leveraging **Amazon Cognito** for serverless authentication without managing user infrastructure
* Experiencing **automatic scaling** — Lambda handles concurrent executions without any configuration
* Understanding the **cost efficiency** of serverless — you pay only for compute time consumed, with no idle costs

---

# 📚 Conclusion

This lab provides practical, associate-level experience with building a complete serverless architecture on AWS — demonstrating how multiple managed services work together to create an event-driven data pipeline.

The workflow closely mirrors real-world serverless production systems where engineers must:

* Design **event-driven architectures** that respond to data events in real time
* Implement **decoupled microservices** using Lambda functions with single responsibilities
* Configure **automated alerting** for business-critical thresholds
* Build **serverless dashboards** that read directly from NoSQL databases
* Leverage **managed services** to minimize operational overhead and maximize scalability

Mastering these serverless concepts forms a critical foundation for careers in:

* Cloud Solutions Architecture
* DevOps Engineering
* Backend Development
* Event-Driven Architecture Design
* Site Reliability Engineering (SRE)
* Full-Stack Serverless Development

---

<div align="center">

### ⚡ Built with AWS Serverless Infrastructure

**AWS Lambda • Amazon S3 • Amazon DynamoDB • Amazon SNS • Amazon Cognito • DynamoDB Streams • IAM**

</div>
