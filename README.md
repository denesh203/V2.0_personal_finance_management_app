💰 Personal Finance Management V2.0
A professional financial tracking application built with C# and the .NET Framework, utilizing SQL Server for robust data management.
🚀 Getting Started
Follow these steps to set up the project on your local machine:
1. Prerequisites
Visual Studio (2019 or later recommended)
SQL Server Management Studio (SSMS)
.NET Framework (installed via Visual Studio Installer)
2. Database Setup
Locate the .bak file included in this repository.
Open SQL Server Management Studio (SSMS).
Right-click on Databases > Restore Database...
Select Device, click the ... button, and add your .bak file to restore the database.
3. Application Configuration
Extract the project .zip file to a folder of your choice.
Open the extracted folder and double-click the .sln file to open it in Visual Studio.
In the Solution Explorer, locate and open the AppData.cs file.
Find the connection string variable and update the Server Name to match your local SQL Server instance:
csharp
// Example: change "YourServerName" to your actual SQL instance
string connectionString = "Data Source=YourServerName;Initial Catalog=FinanceDB;Integrated Security=True;";
Use code with caution.

4. Run the Project
Press F5 or click the Start button in Visual Studio to build and launch the application.
🛠️ Built With
Language: C#
Framework: .NET Framework
Database: Microsoft SQL Server (MSSQL)
IDE: Visual Studio
✨ Key Features
Secure Transactions: Log and manage expenses with database persistence.
Financial Insights: Track your balance and spending habits.
SQL Integration: High-performance data handling via SQL Server.
