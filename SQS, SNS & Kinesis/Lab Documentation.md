# 🔗 Guided Lab: Building Decoupled Applications by Using Amazon SQS

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Decoupling-orange?style=for-the-badge&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![SQS](https://img.shields.io/badge/SQS-Message%20Queue-blue?style=for-the-badge)
![SNS](https://img.shields.io/badge/SNS-Notifications-success?style=for-the-badge)
![S3](https://img.shields.io/badge/S3-Event%20Triggers-yellow?style=for-the-badge)

### 📨 Amazon SQS, Amazon SNS, S3 Events & Decoupled Architecture — Hands-On Lab

*A guided, associate-level hands-on lab focused on building a tightly coupled image processing application and then refactoring it into a decoupled architecture using Amazon SQS, Amazon SNS, S3 event notifications, and DynamoDB.*

</div>

---

> **📎 Lab Level:** This lab is designed for the **Associate** level.
> **⏱️ Duration:** This lab requires approximately **60 minutes** to complete.

---

# 📖 Overview

Building modern architectures involves decoupled applications, which are smaller, independent building blocks that are convenient to develop, deploy, and maintain. Message queues provide communication and coordination for these distributed applications. Message queues, along with notification systems, can significantly reduce the coding of decoupled applications while improving performance, reliability, and scalability.

In this lab, you work with an image processing application on an EC2 instance and then use Amazon Simple Queue Service (Amazon SQS) and Amazon Simple Notification Service (Amazon SNS) to create a decoupled architecture.

The environment simulates a real-world production scenario where organizations require:

* **Loose coupling** between application tiers for independent scaling and fault isolation
* **Message queuing** to buffer requests and handle asynchronous processing
* **Event-driven notifications** triggered by S3 object uploads
* **Fan-out patterns** using SNS topics with multiple subscribers (SQS + Email)
* **Polling mechanisms** for consuming and processing queued messages

This lab introduces foundational decoupling concepts required for:

* Cloud Solutions Architecture
* Backend & Distributed Systems Engineering
* DevOps Engineering
* Event-Driven Architecture Design
* AWS Certified Solutions Architect — Associate (SAA-C03)

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Review how the image processing web application works**
  * Understand the tightly coupled architecture and its limitations.

* **Configure Amazon S3 bucket events to send messages to an SNS topic**
  * Set up event notifications that fire on every object upload.

* **Configure Amazon SQS to subscribe to an SNS topic and store the message**
  * Create an SQS queue subscribed to SNS for message buffering.

* **Use Amazon SQS and Amazon SNS to create a decoupled architecture**
  * Refactor the application so web server and application server communicate only through queues.

* **Implement polling to consume messages in an SQS queue**
  * Use long polling to retrieve and process messages from the queue.

* **Use Amazon SNS to send an email notification**
  * Subscribe an email endpoint to receive upload notifications.

---

# 🏢 Business Scenario

You work with an application that accepts images and processes them to create tinted images. You work on this application in the following phases:

| Phase | Architecture | Description |
| :--- | :--- | :--- |
| **Phase 1** | Tightly Coupled | Web server communicates directly and synchronously with the application server |
| **Phase 2** | Decoupled | Web server and application server communicate indirectly through SQS and SNS |

**The problem with tight coupling:** If one component breaks, the entire application breaks. The application is unusable until you fix the broken component.

**The solution with decoupling:** Each component works independently. If the application server is down, messages remain in the queue until it is back up and then resume processing — leading to better scaling, availability, and performance.

---

# 🛠️ AWS Services Utilized

| Service | Purpose |
| :--- | :--- |
| **📨 Amazon SQS** | Message queue that buffers processing requests between web and application servers |
| **🔔 Amazon SNS** | Notification service that fans out S3 upload events to SQS and email subscribers |
| **🪣 Amazon S3** | Stores uploaded and processed images; triggers event notifications on upload |
| **📊 Amazon DynamoDB** | Stores image metadata and processing status |
| **💻 Amazon EC2** | Hosts the Node.js web server and application server (Lab IDE) |
| **🔑 IAM** | Provides permissions for services to communicate with each other |

---

# 🏗️ Lab Architecture

## Starting Architecture

The lab begins with an EC2 instance running a Lab IDE (VS Code) and pre-created S3 buckets for Phase 1 and Phase 2.

![Starting architecture — EC2 instance with Lab IDE](assets/lab_starting%20architecture.png)

## Phase 1: Tightly Coupled Architecture

![Phase 1 — Tightly coupled architecture](assets/lab_sqs-tightly-coupledarchitecture.png)

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                       EC2 Instance                                │
  │                                                                   │
  │   ┌──────────────┐    Direct Call    ┌──────────────────────┐    │
  │   │  Web Server  │ ◀──────────────▶  │  Application Server  │    │
  │   │  (Port 8008) │   Tight Coupling  │  (Port 8009)         │    │
  │   └──────┬───────┘                   └──────────┬───────────┘    │
  │          │                                      │                 │
  └──────────┼──────────────────────────────────────┼─────────────────┘
             │                                      │
     ┌───────▼────────┐                  ┌──────────▼─────────┐
     │   Amazon S3    │                  │  Amazon DynamoDB   │
     │  (Images)      │                  │  (Metadata)        │
     └────────────────┘                  └────────────────────┘
```

### Phase 1 Workflow

| Step | Explanation |
| :--- | :--- |
| **1** | Start the web application, which checks for images. |
| **2** | The user uploads the image through the web application. |
| **3** | The web server stores the image in the S3 bucket and updates the image file information (metadata) in DynamoDB along with the initial status. |
| **4** | The web server initiates the processing on the application server **synchronously** and waits for the processed image (tight coupling). The application server processes, updates DynamoDB, and sends the processed image to S3. |
| **5** | A new tinted image is available to the user. |

## Phase 2: Decoupled Architecture (Final)

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                            AWS Cloud                                     │
  │                                                                          │
  │  ┌────────────┐     ┌──────────┐     ┌──────────────────┐               │
  │  │ Web Server │────▶│ Amazon   │────▶│  SNS Topic       │               │
  │  │ (Port 8007)│  ②  │ S3       │  ④  │ (uploadnotif.)   │               │
  │  └─────┬──────┘     └──────────┘     └────────┬─────────┘               │
  │        │ ③                                ⑤  │  ⑤                       │
  │        ▼                              ┌──────┴──────┐                    │
  │  ┌──────────┐                         │             │                    │
  │  │ DynamoDB │                    ┌────▼────┐  ┌────▼────┐               │
  │  │(Metadata)│                    │  SQS    │  │  Email  │               │
  │  └──────────┘                    │ Queue   │  │  📧     │               │
  │                                  └────┬────┘  └─────────┘               │
  │                                    ⑥  │                                  │
  │                               ┌───────▼──────────┐                      │
  │                               │  App Server      │                      │
  │                               │  (Port 8010)     │                      │
  │                               │  Polls SQS ⑦    │                      │
  │                               └──────────────────┘                      │
  │                                       │ ⑧                               │
  │                                  Tinted Image                            │
  └──────────────────────────────────────────────────────────────────────────┘
```

### Phase 2 Workflow

| Step | Explanation |
| :--- | :--- |
| **①** | The user starts the web application, which checks for images (image lookup). |
| **②** | The user uploads the image through the web application. |
| **③** | The web application writes the image to S3 and sends a request to update metadata in DynamoDB. |
| **④** | As soon as the file is stored in S3, a notification is sent to the SNS topic. |
| **⑤** | The SNS topic publishes the message to Amazon SQS and sends an email notification. |
| **⑥** | The user starts the polling mechanism for the application server. |
| **⑦** | The application server polls for messages, pulls the image from S3, processes it for tinting/resizing, and updates DynamoDB. |
| **⑧** | Once complete, the browser displays the new tinted image to the user. |

---

# 🔧 Phase 1: Building a Tightly Coupled Application

---

# 📦 Task 1 — Installing the Image Processing Application

In this task, you download the required files and install the image processing application on the IDE.

## Task 1.1: Logging in to the Lab IDE

* At the top of the instructions, choose **AWS Details**
* Copy the following values to a text editor:

| Variable | Description |
| :--- | :--- |
| **LabIDEURL** | URL to access VS Code IDE |
| **LabIDEPassword** | Password for the IDE |
| **EC2IP** | Public IPv4 address of the EC2 instance |
| **Phase1bucket** | S3 bucket name for Phase 1 |
| **Phase2bucket** | S3 bucket name for Phase 2 |

* Open the **LabIDEURL** in a new browser tab → enter the password → choose **Submit**

## Task 1.2: Downloading Files and Installing the Application

In the Lab IDE bash terminal, run the following commands to install the **web server**:

```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/17-lab-mod13-guided-SQS/code.zip
unzip code.zip 
cd phase_1/web_server_1/
npm install
```

Open a **new terminal** (`+` → New Terminal) and install the **application server**:

```bash
cd phase_1/app_server_1/
npm install
```

## Task 1.3: Configuring the S3 Bucket Permissions

* Navigate to the **Amazon S3 console** → choose the bucket with **phase1bucket** in the name
* Choose the **Permissions** tab

![Configuring S3 bucket policy for Phase 1](assets/lab_S3%20bucket%20policy%20changephase1.png)

* For **Block public access**, choose **Edit** → clear **Block all public access** → **Save changes** → enter `confirm` → **Confirm**
* For **Bucket policy**, choose **Edit** and enter the following policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicRead",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": "[bucket ARN]/*",
            "Condition": {
                "IpAddress": {
                    "aws:SourceIp": "[ServerIP]/32"
                }
            }
        }
    ]
}
```

* Replace `[bucket ARN]` with the Bucket ARN shown on the same page
* Replace `[ServerIP]` with your local computer's public IP address
* Choose **Save changes**

## Task 1.4: Configuring and Starting the Application

Configure three separate configuration files for each tier:

### Browser Tier — `web_server_1/static/js/config.js`

![Adjusting browser tier config.js](assets/lab_adjusting%20web_server_1staticjsconfig.js.png)

| Parameter | Value |
| :--- | :--- |
| `CONFIG.FULL_URL_STR` | `http://[EC2IP]:8008/upload` |
| `CONFIG.FULL_IMAGE_PATH_STR` | `https://[Phase1bucket].s3.amazonaws.com` |
| `CONFIG.FULL_IMAGE_URL_STR` | `http://[EC2IP]:8008/get-image-urls` |

### Web Tier — `web_server_1/libs/config.js`

| Parameter | Value |
| :--- | :--- |
| `CONFIG.PROCESSING_URL_STR` | `http://[EC2IP]:8009/process` |
| `CONFIG.S3.IMAGE_BUCKET_NAME_STR` | `[Phase1bucket]` |

### Application Server Tier — `app_server_1/libs/config.js`

| Parameter | Value |
| :--- | :--- |
| `CONFIG.S3.IMAGE_BUCKET_NAME_STR` | `[Phase1bucket]` |

> **Note:** Be careful while replacing these values — they affect the running of the application.

### Start the Servers

**Terminal 1** (web server — ensure working directory is `/phase_1/web_server_1/`):

```bash
npm start
```

> App is listening on **port 8008**.

![Starting Phase 1 web server](assets/lab_starting%20phase_1web_server_1.png)

**Terminal 2** (application server — ensure working directory is `/phase_1/app_server_1/`):

```bash
npm start
```

> App is listening on **port 8009**.

---

# 🧪 Task 2 — Testing the Phase 1 Application

* Open `http://[EC2IP]:8008` in a browser tab
* The **Image Tinter** application is displayed

![Testing the Phase 1 Image Tinter application](assets/lab_testing%20webserverphase1.png)

* Choose **Start checking for images**
* Choose **Choose File** → select any image → choose **Submit**
* The processed (tinted) image is displayed as it becomes available
* Choose **Stop checking for images** when done
* To delete a processed image, choose the **Bin** icon

> **⚠️ Analysis of Phase 1:** Once you upload images, the web server communicates **directly and synchronously** with the application server. This is **tight coupling** — if the application server breaks, the entire application becomes unusable. The solution is **decoupling** by introducing Amazon SQS and Amazon SNS.

---

# 🔓 Phase 2: Building the Decoupled Architecture

In this phase, you create a new version of your application based on a decoupled architecture, improving availability, scaling, and performance by using Amazon SQS and Amazon SNS.

---

# 📦 Task 3 — Installing the Application for Phase 2

## Task 3.1: Downloading Files and Installing

In the Lab IDE terminal, install the **web server**:

```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/17-lab-mod13-guided-SQS/code.zip
unzip code.zip 
cd phase_2/web_server_2/
npm install
```

Open a **new terminal** and install the **application server**:

```bash
cd phase_2/app_server_2/
npm install
```

---

# 📨 Task 4 — Configuring Amazon SQS

* Navigate to the **Amazon SQS console** → choose **Create queue**

![Creating the ImageApp SQS queue](assets/lab_sqs%20conf.png)

| Setting | Value |
| :--- | :--- |
| **Name** | `ImageApp` |
| **All other settings** | Leave unchanged |

* Choose **Create queue**
* In the **Details** panel, copy the **URL** to a text editor for later use

> **Note:** This SQS queue will act as a buffer between the web server and application server. The application server will poll this queue for new processing requests instead of receiving direct calls from the web server.

---

# 🔔 Task 5 — Configuring Amazon SNS

* Navigate to the **Amazon SNS console**
* In the **Create topic** section, enter `uploadnotification` → choose **Next step**
* Expand **Access policy – optional** → choose **Advanced**

![Editing the SNS topic access policy](assets/lab_editing%20SNS%20policy.png)

* Delete the existing policy and paste the following:

```json
{
    "Version": "2012-10-17",
    "Id": "S3UploadNotification",
    "Statement": [
        {
            "Sid": "S3 SNS topic policy",
            "Effect": "Allow",
            "Principal": {
                "Service": "s3.amazonaws.com"
            },
            "Action": ["SNS:Publish"],
            "Resource": "[SNS-topic-ARN]",
            "Condition": {
                "ArnLike": {
                    "aws:SourceArn": "arn:aws:s3:*:*:[Phase2bucket]"
                },
                "StringEquals": {
                    "aws:SourceAccount": "[Lab-account]"
                }
            }
        }
    ]
}
```

* Replace `[Phase2bucket]` with your Phase 2 bucket name
* Replace `[Lab-account]` with the 12-digit Account ID from the console
* Choose **Create topic**
* Copy the **ARN** from the Details pane → choose **Edit**
* Replace `[SNS-topic-ARN]` in the policy with the copied ARN

![Editing upload notification topic with ARN](assets/lab_editing%20upload%20notifications.png)

* Choose **Save changes**

---

# 🪣 Task 6 — Configuring Amazon S3 Permissions and Event Notifications

* Navigate to **Amazon S3** → choose the bucket with **phase2bucket** in the name
* Choose the **Permissions** tab

![Configuring S3 bucket policy for Phase 2](assets/lab_S3%20bucket%20policy%20changephase2.png)

* Clear **Block all public access** → **Save changes** → enter `confirm` → **Confirm**
* Edit the **Bucket policy** with the same policy structure as Phase 1, replacing the bucket ARN and server IP

### Configure Event Notification

* Choose the **Properties** tab → **Event notifications** → **Create event notification**

![Configuring S3 event notification to send to SNS](assets/lab_event%20notification%20conf.png)

| Setting | Value |
| :--- | :--- |
| **Event name** | `SendtoSns` |
| **Object creation** | All object create events |
| **Destination** | SNS topic |
| **SNS topic** | `uploadnotification` |

* Choose **Save changes**

---

# 🔗 Task 7 — Creating Amazon SNS Subscriptions

## Task 7.1: Configuring an Amazon SQS Subscription

* Navigate to the **Amazon SQS console** → choose the **ImageApp** queue
* Choose **SNS Subscriptions** → **Subscribe to Amazon SNS topic**

![Subscribing SQS queue to the SNS topic](assets/lab_subscripe%20to%20sns%20topic.png)

* From the dropdown, choose the **uploadnotification** topic → choose **Save**

## Task 7.2: Configuring an Amazon SNS Email Subscription

* Navigate to the **Amazon SNS console** → **Topics** → **uploadnotification**
* Choose **Create subscription**

![Creating email subscription for the SNS topic](assets/lab_creating%20subscribtion.png)

| Setting | Value |
| :--- | :--- |
| **Protocol** | Email |
| **Endpoint** | Your email address |

* Choose **Create subscription**
* Open the confirmation email → choose **Confirm subscription**

> **Note:** The SNS topic now has **two subscribers**: the SQS queue (for application processing) and your email (for notifications). This is the **fan-out pattern** — a single message published to SNS is delivered to all subscribers simultaneously.

---

# ⚙️ Task 8 — Configuring Parameters and Starting the Application

Configure three separate configuration files for Phase 2:

### Browser Tier — `web_server_2/static/js/config.js`

| Parameter | Value |
| :--- | :--- |
| `CONFIG.FULL_IMAGE_URL_STR` | `http://[EC2IP]:8007/get-image-urls` |
| `CONFIG.FULL_IMAGE_PATH_STR` | `https://[Phase2bucket].s3.amazonaws.com` |
| `CONFIG.ARN_TRUNC_URL_STR` | `[Phase2bucket]` |
| `CONFIG.APP_SERVER_URL_STR` | `http://[EC2IP]:8010` |
| `CONFIG.WEB_SERVER_URL_STR` | `http://[EC2IP]:8007` |

### Web Tier — `web_server_2/libs/config.js`

| Parameter | Value |
| :--- | :--- |
| `CONFIG.S3.IMAGE_BUCKET_NAME_STR` | `[Phase2bucket]` |

### Application Server Tier — `app_server_2/libs/config.js`

| Parameter | Value |
| :--- | :--- |
| `CONFIG.S3.IMAGE_BUCKET_NAME_STR` | `[Phase2bucket]` |
| `CONFIG.SQS.HTTPS_URL_STR` | `[Phase2 SQS URL]` (the ImageApp queue URL) |

### Start the Servers

**Terminal 1** (web server — working directory `/phase_2/web_server_2/`):

```bash
npm start
```

> App is listening on **port 8007**.

**Terminal 2** (application server — working directory `/phase_2/app_server_2/`):

```bash
npm start
```

> App is listening on **port 8010**.

---

# 🚀 Task 9 — Testing the Decoupled Application

* Open `http://[EC2IP]:8007` in a browser tab
* The **Image Tinter (Improved)** application is displayed

### Test the Decoupled Workflow

1. Choose **Images Lookup** — images uploaded to S3 are displayed (processing has **not yet started**)
2. Choose **Choose File** → select an image → choose **Submit**
3. Notice the **email notification** received when an image is uploaded (SNS fan-out)
4. Choose **Poll SQS** — the application server begins polling the queue and processing images
5. Processed (tinted) images are displayed as processing occurs
6. Notice additional **email notifications** when processed images are uploaded
7. Choose **Stop Polling SQS** when done
8. Choose **Stop Images Lookup**
9. To delete a processed image, choose the **Bin** icon

> **💡 Analysis:** Observe the Phase 2 architecture. Once you upload the image, the web server updates DynamoDB but does **not** communicate directly with the application server. The application server processes on demand by polling SQS. Both servers work **independently**. If the application server is down, messages remain in the queue until it is back up. This is **loose coupling (decoupling)** — leading to better scaling, availability, and performance.

---

# ✅ Lab Validation

The decoupled architecture was successfully validated through:

* ✅ Installed and configured the **Phase 1 tightly coupled** image processing application
* ✅ Configured **S3 bucket policies** for both Phase 1 and Phase 2 buckets
* ✅ Tested the **Phase 1 application** — image upload and synchronous processing
* ✅ Created the **ImageApp SQS queue** for message buffering
* ✅ Created the **uploadnotification SNS topic** with S3 publish permissions
* ✅ Configured **S3 event notifications** to send to SNS on object creation
* ✅ Subscribed the **SQS queue** to the SNS topic (fan-out pattern)
* ✅ Subscribed an **email endpoint** and confirmed the subscription
* ✅ Configured and started the **Phase 2 decoupled application**
* ✅ Tested **SQS polling** — application server processing messages from the queue
* ✅ Received **email notifications** on image upload (SNS fan-out)
* ✅ Verified the full **decoupled pipeline**: S3 upload → SNS → SQS + Email → Poll → Process → Display

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS decoupling and messaging concepts:

* Understanding the **limitations of tightly coupled architectures** — single point of failure, no independent scaling
* Using **Amazon SQS** as a message buffer between application tiers for asynchronous processing
* Using **Amazon SNS** for event-driven fan-out to multiple subscribers simultaneously
* Configuring **S3 event notifications** to trigger downstream workflows on object creation
* Implementing the **fan-out pattern** — one SNS topic distributing to SQS and email subscribers
* Understanding **polling mechanisms** for consuming and processing queued messages
* Experiencing **fault tolerance** — if the application server is down, messages persist in the queue
* Recognizing that **decoupled architectures** enable independent scaling, deployment, and maintenance

---

# 📚 Conclusion

This lab provides practical, associate-level experience with building decoupled architectures on AWS — demonstrating how message queues and notification services transform tightly coupled applications into resilient, scalable systems.

The workflow closely mirrors real-world production systems where engineers must:

* **Identify tight coupling** and understand its risks to availability and scalability
* **Introduce message queues** (SQS) to decouple synchronous communication between services
* **Use notification services** (SNS) to fan out events to multiple consumers
* **Configure event-driven triggers** from S3 to initiate downstream processing
* **Design for failure** — ensuring messages persist even when consumers are temporarily unavailable

Mastering these decoupling concepts forms a critical foundation for careers in:

* Cloud Solutions Architecture
* Backend & Distributed Systems Engineering
* DevOps Engineering
* Event-Driven Architecture Design
* Site Reliability Engineering (SRE)
* Microservices Development

---

<div align="center">

### 🔗 Built with AWS Messaging & Decoupling Infrastructure

**Amazon SQS • Amazon SNS • Amazon S3 • Amazon DynamoDB • Amazon EC2 • Event Notifications • Fan-Out Pattern**

</div>
