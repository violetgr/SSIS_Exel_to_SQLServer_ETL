# SSIS_Exel_to_SQLServer_ETL
My First SSIS ETL Project
SSIS Excel to SQL Server ETL Project

📌 Project Overview
This is my first SSIS (SQL Server Integration Services) ETL project.
The main goal of this project is to demonstrate how to extract data from an Excel file and load it into a SQL Server database using SSIS.
This project represents a basic ETL (Extract, Transform, Load) workflow.

🛠️ Technologies Used
SQL Server
SQL Server Integration Services (SSIS)
Visual Studio
Microsoft Excel

🔄 ETL Workflow
The project follows these steps:
Extract: Read customer data from an Excel file.
Transform: Process the data through an SSIS Data Flow.
Load: Insert the extracted data into a SQL Server table.

📂 Project Structure
SSIS_Excel_to_SQLServer_ETL/
│
├── FirstSSISProject1.sln
├── FirstSSISProject1.dtproj
├── Package.dtsx
├── Project.params
├── Data/
│   └── Customer.xlsx
└── README.md

📊 Source Data
The Excel file contains customer information with the following columns:
CustomerID
FirstName
LastName
City
Email
🗄️ Destination
The data is loaded into a SQL Server database named SSIS_Practice, inside a table named Customer.

▶️ How to Run
Clone or download this repository.
Open the solution file in Visual Studio.
Make sure SQL Server and SSIS are installed.
Update the Excel and SQL Server connection managers if necessary.
Make sure the destination database and table are available.
Run the SSIS package.

🎯 Project Goal
This project was created as part of my learning journey in Data Engineering, with a focus on understanding ETL processes and working with SSIS and SQL Server.

👩‍💻 Author
Niki
Aspiring Data Engineer | Learning SQL Server, SSIS, and ETL Development.

⭐ Thank you for visiting my project!

## Project Screenshots

### Screenshot 1
![SSIS Project Screenshot 1](ScreenShots/photo_2026-11-28_20-20-29.jpg)

### Screenshot 2
![SSIS Project Screenshot 2](ScreenShots/photo_2026-11-28_20-20-53.jpg)
