### Tools Needed
- .NET SDK (latest version)  
  https://dotnet.microsoft.com/download
- Git  
  https://git-scm.com/

***

### Getting Started

1. Clone the repository:
   - `git clone https://github.com/Kalee-Coe/CS690-FinalProject.git`

2. Go to the project folder:
   - `cd ClaraReadingProject/ReadingCompanion`

3. Run the program:
   - `dotnet run`

***

### Making Changes

- You cannot commit directly to the `main` branch.

1. Create a new branch:
   - `git checkout -b your-branch-name`

2. Make your changes.

3. Test your code:
   - `dotnet run`
   - `dotnet test`

4. Commit and push:
   - `git add .`
   - `git commit -m "Describe your changes"`
   - `git push`

5. Create a Pull Request on GitHub.

***

### Creating a Release

1. Go to the solution folder:
   - `cd ClaraReadingProject`

2. Publish the project:
   - `dotnet publish`

3. Zip the output (if needed).

4. Create a release on GitHub with:
   - Version number
   - Short description of changes

***

### Notes
- Make sure your code runs before pushing changes.
- Keep commit messages simple and clear.