# Traffic Management System

A Java console application for running a simulated traffic district. Administrators manage zones and review traffic reports, officers record violations, and vehicle owners check their notifications. The application keeps the district's state in local text files between sessions.

## My contribution

I worked on the administration and reporting code in this Ain Shams University team project. My changes include the [administrator menu](src/Admin/Admin.java), the [console screens](src/Admin/Display.java), and [traffic reports](src/Admin/TrafficReport.java). The reports summarize violations by zone and type. [One change covering the menu, display and reports](https://github.com/YoussefS14/Traffic_Management_System/commit/e7b42a11d8a0f70b434876e5d076f492300dab17) · [My commits in the team repository](https://github.com/YoussefS14/Traffic_Management_System/commits/main/?author=Marwansobhy1911)

## Try the local demo

From the repository root in PowerShell, with a current JDK installed:

```powershell
$sources = (Get-ChildItem src -Recurse -Filter *.java).FullName
javac -encoding UTF-8 -d out $sources
java -cp out Main
```

Choose **Login** and enter `DemoAdmin`, `DemoOfficer`, or `DemoOwner`. Each fictional account uses `DemoOnly123`. Start as the administrator to explore the zones, then switch to the officer to record a violation. Exiting via the main menu saves changes to the local [File](File) directory.

## About the project

<br><br>

- 📚 **Course Project** – Object Oriented Programming.
- 🏫 Implemented at **Faculty of Computer and Information Science – Ain Shams University**.
- 🚗 System to manage **traffic**, **vehicles**, **violations**, **zones**, and **traffic lights**.
- 👮 Supports **Admins**, **Traffic Officers**, and **Vehicle Owners**.
- 📊 Generates **reports** about most violated zones, frequent violation types, and traffic density.
- 💾 Uses **file processing** to save & load accounts, zones, notifications, and violations.

<br>

---

## Tools

Java, IntelliJ IDEA, Git and GitHub.

---

## 🧩 Main Features

- 🔐 **Authentication System**
  - Sign Up / Login / Logout for Admins, Officers, and Owners.
- 👨‍💼 **Admin Panel**
  - Manage zones and traffic lights.
  - Add new admins & traffic officers.
  - View statistics (number of users, violations, averages…).
  - Generate different traffic reports.
- 👮 **Traffic Officer Panel**
  - Record violations for vehicles inside assigned zones.
  - View and search violations they added.
- 🚗 **Owner Panel**
  - View profile and update password.
  - Add and view vehicles.
  - Receive and view notifications about violations.
- 📊 **Traffic Reports**
  - Most violated zone.
  - Most frequent violation type.
  - High-density zones based on time.
  - Average fine / violations.

---

## 🧭 UML Class Diagram

<p align="center">
  📄 <a href="Traffic%20Management%20System%20UML.pdf" target="_blank">Click here to open UML PDF</a>
</p>

> The diagram shows the relationships between: `Account`, `Admin`, `Owner`, `TrafficOfficer`, `Zone`, `Traffic_Lights`, `Vehicle`, `Traffic_Violation`, `Notification`, `TrafficReport`, `File_Processing`, `Display`, and `Exc`.

---

## 🧱 Object-Oriented Design

- 🧬 **Inheritance**
  - `Admin`, `Owner`, `TrafficOfficer` inherit from `Account`.
- 🧺 **Aggregation / Composition**
  - `Owner` has many `Vehicle` and `Notification`.
  - `Zone` contains a list of `Traffic_Lights`.
  - `Vehicle` contains a list of `Traffic_Violation`.
- 🔗 **Associations**
  - `TrafficOfficer` records `Traffic_Violation` in a specific `Zone`.
  - `TrafficReport` uses data from `Zone` & `Traffic_Violation`.

---
