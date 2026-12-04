# Traffic Management System

A Java console application for running a simulated traffic district. Administrators manage zones and review traffic reports, officers record violations, and vehicle owners check their notifications. The application keeps the district's state in local text files between sessions.

## My contribution

I worked on the administration and reporting code in this Ain Shams University team project. My changes include the [administrator menu](src/Admin/Admin.java), the [console screens](src/Admin/Display.java), and [traffic reports](src/Admin/TrafficReport.java). The reports summarize violations by zone and type. [My commits in the team repository](https://github.com/YoussefS14/Traffic_Management_System/commits/main/?author=Marwansobhy1911)

## Try the local demo

From the repository root in PowerShell, with a current JDK installed:

```powershell
$sources = (Get-ChildItem src -Recurse -Filter *.java).FullName
javac -encoding UTF-8 -d out $sources
java -cp out Main
```

Choose **Login** and enter `DemoAdmin`, `DemoOfficer`, or `DemoOwner`. Each fictional account uses `DemoOnly123`. Start as the administrator to explore the zones, then switch to the officer to record a violation. Exiting via the main menu saves changes to the local [File](File) directory.

## <picture><img src="https://github.com/7oSkaaa/7oSkaaa/blob/main/Images/about_me.gif?raw=true" width="50px"></picture> About the Project

<picture>
  <img align="right" src="https://github.com/7oSkaaa/7oSkaaa/blob/main/Images/Right_Side.gif?raw=true" width="250px">
</picture>

<br><br>

- 📚 **Course Project** – Object Oriented Programming.
- 🏫 Implemented at **Faculty of Computer and Information Science – Ain Shams University**.
- 🚗 System to manage **traffic**, **vehicles**, **violations**, **zones**, and **traffic lights**.
- 👮 Supports **Admins**, **Traffic Officers**, and **Vehicle Owners**.
- 📊 Generates **reports** about most violated zones, frequent violation types, and traffic density.
- 💾 Uses **file processing** to save & load accounts, zones, notifications, and violations.

<br>

---

## <picture><img src="https://github.com/7oSkaaa/7oSkaaa/blob/main/Images/Skills.gif?raw=true" width="50px"></picture> Tech Stack

<p align="center">
  &emsp;
  <a href="https://www.java.com" target="_blank">
    <img alt="Java" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="40" height="40">
  </a>
  &emsp;
  <a href="https://www.jetbrains.com/idea/" target="_blank">
    <img alt="IntelliJ IDEA" src="https://img.shields.io/badge/IntelliJ_IDEA-000000.svg?style=for-the-badge&logo=intellij-idea&logoColor=white">
  </a>
  &emsp;
  <a href="https://git-scm.com/" target="_blank">
    <img alt="Git" src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white">
  </a>
  &emsp;
  <a href="https://github.com" target="_blank">
    <img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white">
  </a>
</p>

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
  📄 <a href="Traffic Management System UML.pdf" target="_blank">Click here to open UML PDF</a>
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
