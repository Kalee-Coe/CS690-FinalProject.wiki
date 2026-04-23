# Deployment Documentation

### Access the Project
- Open the GitHub repository:  
  https://github.com/Kalee-Coe/CS690-FinalProject

---

### Run Using GitHub Codespaces (Recommended)

1. Click the green **Code** button.
2. Select the **Codespaces** tab.
3. Click **Create codespace on main**.

- A cloud-based VS Code environment will launch automatically.
- No setup or installation is required.

---

### Run the Application

1. Open the terminal (bottom panel in Codespaces).

2. Navigate to the application folder:
   - `cd ClaraReadingProject/ReadingCompanion`

3. Start the program:
   - `dotnet run`

- The console menu will appear and is ready for interaction.

***

### Run Automated Tests

1. Navigate to the solution root:
   - `cd ClaraReadingProject`

2. Execute the tests:
   - `dotnet test`

- This builds the solution and runs all unit tests.
- You can also use the **Testing panel** in VS Code for a visual interface.

***

### Optional: Run Locally

1. Clone the repository:
   - `git clone https://github.com/Kalee-Coe/CS690-FinalProject.git`

2. Navigate to the application:
   - `cd ClaraReadingProject/ReadingCompanion`

3. Run the program:
   - `dotnet run`

***

### Notes
- Codespaces includes .NET by default—no installation needed.
- Local setup requires a .NET-compatible environment.
- Project data files (e.g., `library.txt`, `toread.txt`) load automatically at runtime.