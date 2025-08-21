<h1>📔 Diary ni Iging</h1>

<div align="center">
  <p>A modern, lightweight personal journal built with .NET 8.0</p>
  
  [![.NET](https://img.shields.io/badge/.NET-8.0-%23512bd4)](https://dotnet.microsoft.com/)
  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.txt)
  [![SQL Server](https://img.shields.io/badge/Database-SQL_Server-CC2927?logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/sql-server/)

  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat" alt="Contributions Welcome" />
</div>

## 🌟 Overview

Diary ni Iging is a web app for personal journaling. Built with .NET 8.0 and Entity Framework Core, it offers a clean interface for managing diary entries. Users can create, read, update, and delete entries with automatic timestamps, all stored securely in SQL Server. Ideal for documenting daily thoughts with a modern, responsive design.

## ✨ Features

- 📝 Create and manage personal diary entries
- 🔍 View all entries in a clean, organized list
- ✏️ Edit existing entries with ease
- 🗑️ Delete entries you no longer need
- ⏰ Automatic timestamping of all entries
- 🔒 Secure data storage with Entity Framework Core
- 🎨 Clean, responsive user interface
- ⚡ Built with .NET 8.0 for optimal performance

## 🚀 Getting Started

### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/sql-server/sql-server-downloads) (or SQL Server Express)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [VS Code](https://code.visualstudio.com/)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/diary-ni-iging.git
   cd diary-ni-iging
   ```

2. **Configure the database**

   - Update the connection string in `appsettings.json` with your SQL Server details

   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=your_server;Database=DiaryDB;Trusted_Connection=True;TrustServerCertificate=True;"
     }
   }
   ```

3. **Apply database migrations**

   ```bash
   dotnet ef database update
   ```

4. **Run the application**

   ```bash
   dotnet run
   ```

   Or press F5 in Visual Studio

5. **Open in browser**
   Navigate to `https://localhost:5001` or `http://localhost:5000`

## 🛠️ Usage

1. **Viewing Entries**

   - All your diary entries are displayed on the home page
   - Entries are sorted by creation date (newest first)

2. **Creating a New Entry**

   - Click the "Create New" button
   - Enter a title and your diary content
   - Click "Create" to save

3. **Editing an Entry**

   - Click the "Edit" button next to any entry
   - Make your changes
   - Click "Save" to update

4. **Deleting an Entry**
   - Click the "Delete" button next to the entry you want to remove
   - Confirm the deletion when prompted

## 🏗️ Project Structure

```
diary-ni-iging/
├── Controllers/          # MVC Controllers
├── Data/                 # Database context and data models
├── Migrations/           # Entity Framework migrations
├── Models/               # Application models
├── Properties/           # Configuration files
├── Views/                # Razor views
├── wwwroot/              # Static files (CSS, JS, images)
├── Program.cs            # Application entry point
└── appsettings.json      # Configuration settings
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.

## 🙏 Acknowledgments

- Built with [.NET 8.0](https://dotnet.microsoft.com/)
- [Entity Framework Core](https://docs.microsoft.com/ef/core/)
- [Bootstrap](https://getbootstrap.com/) for styling

---

<div align="center">
  Made with ❤️ using .NET 8.0
</div>
