# mca-3rdsem-pro

# **Software Requirements Specification (SRS)**

## **Project Title:** Smart College Attendance & Guardian Notification System

---

## **1. Introduction**

### **1.1 Purpose**

The Smart College Attendance & Guardian Notification System is a web-based application designed to automate student attendance tracking using biometric fingerprint data and instantly notify guardians about attendance status (Present / Absent / Late). The system improves accuracy, transparency, and communication between the college and guardians.

### **1.2 Scope**

The system provides:

* Secure login for Admin, Teacher, and Staff
* Student record management
* Attendance processing from biometric CSV/Excel files
* Automatic attendance status calculation
* Guardian notification system
* Teacher feedback mechanism
* Analytical reports
* System configuration settings

---

## **2. User Roles**

The system supports three main user roles:

| Role        | Description                                   |
| ----------- | --------------------------------------------- |
| **Admin**   | Full system control and configuration         |
| **Teacher** | Attendance viewing & feedback management      |
| **Staff**   | Upload biometric attendance files (CSV/Excel) |

---

## **3. Functional Requirements**

---

## **3.1 Login Page**

### **Purpose**

Authenticate users and ensure system security.

### **Components**

* Username / Email Field
* Password Field
* Role Selection (Admin / Teacher / Staff)
* Login Button
* Forgot Password Link
* Error Message Section

### **Behavior**

After successful login:

* Admin → Redirect to **Admin Dashboard**
* Teacher → Redirect to **Teacher Dashboard**
* Staff → Redirect to **Staff Dashboard**

---

## **3.2 Dashboard Page**

---

### **3.2.1 Admin Dashboard**

### **Purpose**

Provide system overview and quick navigation.

### **Displays**

* Total Students Count
* Today’s Present Count
* Today’s Absent Count
* Today’s Late Count
* Total Notifications Sent
* Attendance Graph / Charts

### **Quick Access Modules**

* Student Management
* Attendance Records
* Reports
* Notifications Log
* System Settings
* Feedback Messages

---

### **3.2.2 Teacher Dashboard**

### **Purpose**

Provide class-level attendance insights.

### **Displays**

* Class-wise Attendance Summary
* Today’s Attendance List
* Pending Feedback Notifications

### **Quick Actions**

* View Attendance
* Submit Feedback
* View Student List

---

### **3.2.3 Staff Dashboard**

### **Purpose**

Allow staff to upload biometric data.

### **Functions**

* Upload CSV File
* Upload Excel File
* Validate File Format
* Import Attendance Data

---

## **3.3 Student Management Page**

### **Purpose**

Manage student and guardian information.

### **Features**

#### **Add Student Form**

* Student Name
* Class / Section
* Roll Number
* Gender
* Course
* Guardian Name
* Guardian Phone Number
* Address
* Photo Upload (Optional)

#### **Fingerprint Registration**

* Capture Fingerprint
* Store Biometric Template

#### **Student List Table**

* Name
* Class
* Guardian Number
* Attendance Percentage
* Edit / Delete Options

### **Actions**

* Add Student
* Edit Student
* Delete Student
* Register Fingerprint
* View Attendance History

---

## **3.4 Attendance Page**

### **Purpose**

Display attendance records in real-time.

### **Features**

* Date Filter

* Class / Section Filter

* Attendance Table:

  * Student Name
  * Time of Scan
  * Status (Present / Absent / Late)
  * Remarks

* Manual Attendance (Admin / Teacher):

  * Mark Present
  * Mark Absent
  * Mark Late

* Auto Refresh / Update

### **Behavior**

Attendance updates immediately after CSV/Excel import.

---

## **3.5 Notification System Page**

### **Purpose**

Track notifications sent to guardians.

### **Notification Log Table**

* Student Name
* Guardian Phone
* Notification Type
* Time Sent
* Delivery Status

### **Notification Types**

1. Present Notification
2. Absent Notification
3. Late Arrival Notification
4. Feedback Notification

---

## **3.6 Feedback Page (Teacher Module)**

### **Purpose**

Allow teachers to send guardian feedback.

### **Components**

* Student Selection Dropdown
* Feedback Text Box
* Send Notification Button
* Feedback History Table

### **Sample Feedback**

* “Student was attentive today.”
* “Did not attend class.”
* “Late in class.”
* “Needs improvement in discipline.”

---

## **3.7 Reports Page**

### **Purpose**

Generate attendance analytics.

### **Report Types**

* Daily Attendance Report
* Weekly Attendance Summary
* Monthly Attendance Chart
* Student-wise Attendance Percentage
* Class-wise Comparison

### **Export Formats**

* PDF
* Excel
* CSV

### **Visualizations**

* Pie Charts
* Bar Graphs
* Line Charts

---

## **3.8 Settings Page (Admin Only)**

### **Purpose**

Configure system behavior.

### **Settings Include**

* SMS API Setup

* Email Notifications

* Attendance Cut-off Time

* User Management:

  * Add Admin
  * Add Teacher
  * Reset Password

* Biometric Device Configuration:

  * Device IP
  * Data Sync Interval

---

## **4. Attendance Processing Logic**

### **Input Source**

Biometric fingerprint device exports attendance data in:

* CSV File
* Excel File

### **Processing Steps**

1. Staff/Admin uploads file
2. System reads scan timestamps
3. System evaluates cut-off time
4. Status Calculation:

| Condition           | Status  |
| ------------------- | ------- |
| Scan before cut-off | Present |
| Scan after cut-off  | Late    |
| No scan             | Absent  |

5. Notification triggered automatically

---

## **5. Overall Workflow**

1. User logs in → Dashboard
2. Student data stored in database
3. Students scan fingerprint daily
4. Biometric device exports CSV/Excel
5. Staff uploads file
6. System calculates attendance
7. Guardians receive notifications
8. Teachers send feedback (optional)
9. Admin generates reports

---

## **6. System Objectives**

The system ensures:

✔ Accurate attendance tracking
✔ Reduced manual work
✔ Real-time guardian communication
✔ Attendance transparency
✔ Analytical academic monitoring

