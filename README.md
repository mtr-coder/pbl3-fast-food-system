# Fast Food Management System (PBL3)

A desktop application for managing fast food restaurant operations, built with C# (.NET 10 Windows Forms) and Microsoft SQL Server using a 3-layer architecture.

## Overview

The system supports daily store operations across two user roles (**Admin** and **Staff**):

- **Authentication & Access Control**: Phone number and password login with BCrypt hashing, password recovery via OTP, and role-based UI access.
- **Point of Sale (POS)**: Create sales orders, support multiple serving sizes, apply customer loyalty point discounts, and view invoice history.
- **Menu & Inventory**: Manage dishes, categories, serving units, ingredient stock levels with low-stock alerts, and dish recipes (`DINH_MUC_MON`).
- **Purchasing & Suppliers**: Manage suppliers and record ingredient purchase orders.
- **Employee & Shift Management**: Manage employee profiles, assign work shifts, handle leave requests (up to 3 days/month), and calculate monthly salaries.
- **Customer Management**: Track customer profiles and loyalty points (100,000 VND = 10 points; 10 points = 10,000 VND discount).
- **Statistics**: View revenue charts, best-selling items, and shift summaries by date range.

## Tech Stack

- **Language & Framework**: C#, .NET 10, Windows Forms
- **Database**: Microsoft SQL Server (`System.Data.SqlClient` / ADO.NET)
- **Security**: `BCrypt.Net-Next` (v4.1.0)
- **Charts**: `System.Windows.Forms.DataVisualization`

## Project Structure

```text
PBL3/
├── UI/           # Windows Forms views and user controls
├── Business/     # Service classes and business logic
├── DataAccess/   # ADO.NET repositories with parameterized queries
├── Models/       # Data models and DTOs
├── DataBase/     # SQL schema script (QL_FASTFOOD.sql) and App.config
├── Resources/    # Application icons and images
└── Program.cs    # Application entry point
```

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Microsoft SQL Server (2019 or later recommended) and SSMS
- Visual Studio 2022 or later (optional)

### Installation & Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Initialize the database**

   Open SQL Server Management Studio (SSMS) and execute `DataBase/QL_FASTFOOD.sql` to create the `QL_FASTFOOD` database (18 tables).

3. **Configure the database connection**

   Update the connection string in `DataBase/App.config` to match your SQL Server instance:

   ```xml
   <connectionStrings>
     <add name="QL_FASTFOOD"
          connectionString="Data Source=YOUR_SERVER_NAME;Initial Catalog=QL_FASTFOOD;Integrated Security=True;TrustServerCertificate=True"
          providerName="System.Data.SqlClient" />
   </connectionStrings>
   ```

4. **Configure SMTP for password recovery (optional)**

   If you use the OTP password recovery feature, set `SmtpUser` and `SmtpPass` (e.g., Mailtrap sandbox credentials) under `<appSettings>` in `DataBase/App.config`.

5. **Password hashing note**

   Passwords are verified using BCrypt. If you seed initial accounts directly via SQL, make sure the `MatKhau` column stores a valid BCrypt hash rather than plain text.

6. **Build and run**

   ```bash
   dotnet run
   ```

   Or open `PBL3.slnx` in Visual Studio and press `F5`.
