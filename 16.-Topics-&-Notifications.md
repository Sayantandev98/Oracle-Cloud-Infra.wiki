# 1. 📢 Topics & Notifications in OCI

**Notifications** in Oracle Cloud Infrastructure (OCI) allow you to **send messages or alerts** to **subscribers** (like email, SMS, or HTTPS endpoints) via a central messaging system.

A **Topic** is a logical **communication channel** to which subscribers are attached, and publishers can send messages.

---

🧭 How It Works

1. 🔔 **Create a Topic**
2. 📥 **Add Subscribers** to that topic (e.g., an email address)
3. 📤 **Publish a Message** to the topic via CLI, SDK, or console
4. 📬 **Subscribers receive notifications** instantly

---

# 2.📈 Monitor Instance (instance-monitoring) with Notifications in OCI

This guide walks us through the steps to:

1. 📢 Create a Topic and Subscription
2. 📊 Set up Monitoring Alarms on:
   - CPU Utilization
   - Memory Utilization
   - Storage (Disk) Usage

---

## 🛠️ Part 1: Create a Topic and Notification

 1️⃣ Navigate to Notifications

- Go to **☰ Menu → Application Integration → Notifications → Topics**

<img width="1920" height="447" alt="image" src="https://github.com/user-attachments/assets/df61c5a1-af4a-4a81-8877-ab6bfc4b375d" />

---

 2️⃣ Create a Topic

- Click **Create Topic**
  - **Name**: `instance-monitoring-topic`
  - **Compartment**: Select the appropriate compartment
- Click **Create**

<img width="1015" height="391" alt="image" src="https://github.com/user-attachments/assets/8f392bbf-500a-4efd-b220-b9799a1b11cc" />

<img width="1253" height="762" alt="image" src="https://github.com/user-attachments/assets/5689e318-b611-4d25-8a2c-af4fd305c843" />

---

 3️⃣ Add a Subscription

- Click on the newly created topic
- Go to the **Subscriptions** tab → Click **Create Subscription**
  - **Protocol**: `Email`
  - **Email**: your notification email (e.g., `admin@example.com`)
- Click **Create**

📧 A **confirmation email** will be sent—**confirm the subscription** to activate it.

<img width="1919" height="415" alt="image" src="https://github.com/user-attachments/assets/b7a7f919-3a0f-49a8-9d62-0fb7819f6e7a" />

<img width="1234" height="764" alt="image" src="https://github.com/user-attachments/assets/96264387-73ce-41ce-ba84-943fa636f53e" />

<img width="1289" height="349" alt="image" src="https://github.com/user-attachments/assets/bbdd10e7-b5c9-48a3-a46c-44adebad413b" />

<img width="563" height="252" alt="image" src="https://github.com/user-attachments/assets/799f66fd-c5ae-41ed-b10c-79882a04e91d" />

---

## 📊 Part 2: Create Monitoring Alarms

Go to:
**☰ Menu → Observability & Management → Monitoring → Alarms**

---

 🚨 CPU Utilization Alarm

1. **Click "Create Alarm"**
2. **Name**: `cpu-alarm-instance-monitoring`
3. **Metric Namespace**: `oci_computeagent`
4. **Metric Name**: `CpuUtilization`
5. **Resource Group**: (leave blank or default)
6. **Dimension**:
   - `instanceId`: choose `instance-monitoring`
7. **Statistic**: `Mean`
8. **Threshold Type**: `Static`
9. **Operator**: `Greater than`
10. **Value**: `80`
11. **Trigger Delay**: 1 min
12. **Destination**: Select `instance-monitoring-topic`

---

 🚨 Memory Utilization Alarm

1. **Click "Create Alarm"**
2. **Name**: `memory-alarm-instance-monitoring`
3. **Metric Namespace**: `oci_computeagent`
4. **Metric Name**: `MemoryUtilization`
5. Follow the same setup as CPU alarm
6. Set **Threshold Value**: `80` (or based on your limit)

📝 Note: For memory metric visibility, **Oracle Cloud Agent plugins** must be enabled.

---

 🚨 Disk Utilization Alarm

1. **Click "Create Alarm"**
2. **Name**: `disk-alarm-instance-monitoring`
3. **Metric Namespace**: `oci_computeagent`
4. **Metric Name**: `DiskUtilization`
5. **Dimension**: Add `filesystem`, `mountPoint`, and `instanceId`
6. **Threshold Value**: `80` or `90` based on disk usage policy
7. **Destination**: Use `instance-monitoring-topic`

---

 🛡️ Notes

- Ensure the instance has **Oracle Cloud Agent** and **Monitoring Plugin** enabled:
  - Go to **Compute → Instances → instance-monitoring → Plugins**
- Alarms will notify the subscribed email when thresholds are crossed.

---

