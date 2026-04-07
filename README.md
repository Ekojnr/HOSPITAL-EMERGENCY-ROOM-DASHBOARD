# HOSPITAL-EMERGENCY-ROOM-DASHBOARD
### **Hospital Emergency Room Dashboard: Turning Data into Better Care**

This project is a look into how data can help hospital teams work more efficiently and, more importantly, take better care of their patients. Using **Microsoft Power BI**, I built this interactive dashboard to help ER administrators see exactly what’s happening on the floor—from how long people are waiting to which hours of the week are the most stressful for staff.

---

## **The Journey from Raw Data to Insights**

### **1. Getting the Data "Hospital-Ready"**
Before making any charts, I focused on the "cleaning" phase. Healthcare data can be messy, so I used **Power Query** to:
* **Fix the Gaps:** I standardized thousands of patient records to make sure demographic info (like age and race) was accurate.
* **Calculate the "Clock":** I transformed raw check-in and check-out timestamps into meaningful metrics, like exactly how many minutes a patient sat in the waiting room.

### **2. Defining Success with Smart Metrics**
I didn't just want to count people; I wanted to measure quality. Using **DAX (Power BI’s logic language)**, I created:
* **The 30-Minute Goal:** A "Target vs. Actual" tracker to see if we’re meeting the gold standard of seeing patients within 30 minutes.
* **Sentiment Tracking:** A satisfaction score to keep the human element front and center.
* **Busy Signals:** Logic that powers the heatmap to show exactly when the ER is at risk of being overwhelmed.

### **3. Designing for Busy People**
In a hospital, nobody has time to hunt for information. I designed three specific "Views" to make finding answers easy:
* **The Big Picture (Consolidated View):** A high-level look at overall performance and trends.
* **The Monthly Deep-Dive:** A way to look back at a specific month and see if a new policy or seasonal flu spike changed our wait times.
* **The Detail Desk:** A simple, searchable list of patient records for when staff need to look into a specific case.

### **4. Making it Easy to Use**
I added a few "quality of life" features to make the dashboard feel less like a spreadsheet and more like an app:
* **One-Click Navigation:** A sidebar that lets you hop between views instantly.
* **Color-Coded Stress Alerts:** A heatmap that turns darker as the room gets busier, so managers can see at a glance when they might need to call in extra shifts.

---

## **What the Data is Telling Us**
* **The Bottleneck:** Right now, about **58% of patients** are waiting longer than 30 minutes. This is a clear signal that we need to look at our intake process.
* **The "Weekend Rush":** The data shows a massive spike in patients every **Saturday afternoon**. Knowing this, the hospital can proactively schedule more nurses for those hours.
* **Balanced Admissions:** We’re seeing a consistent **50/50 split** between patients who stay and those who are sent home, which helps the hospital plan for bed availability.

---

### **The Bottom Line**
This dashboard isn't just about numbers; it's about reducing wait times and ensuring every patient gets seen as quickly as possible. It’s a tool built to help the people who save lives make more informed, data-driven decisions every day.
