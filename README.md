# Residence Issue Reporting System

A Windows Forms desktop application built in C# for a university residence environment. Students sign in and log a maintenance issue against their residence; staff review and act on what has been logged.

This was a second year coursework project. It is kept public as a record of the work, not as a finished product. The limitations section below is honest about what it does not do.

## Stack

- **C#** with **Windows Forms** on the .NET Framework
- **SQL Server** for persistence
- ADO.NET for data access

## Screens

- Login
- Registration
- Student dashboard
- Issue submission
- Profile
- Password recovery

Screenshots of each screen are in the repository root.

## Running it

1. Open `WindowsFormsApp4.sln` in Visual Studio 2022
2. Restore NuGet packages
3. Create the database and run the schema script
4. Update the connection string in `App.config`
5. Build and run

## Known limitations

These are real, and they are listed rather than hidden:

1. **Passwords are not hashed.** Credentials are stored and compared in plain text. This was coursework from before I understood password storage, and it is the first thing I would change. A modern version uses PBKDF2 or bcrypt with a per-user salt.
2. **No parameterised queries in every path.** Some data access builds SQL by string concatenation, which is an injection risk. A rewrite uses `SqlParameter` throughout.
3. **No authorisation layer.** Any authenticated user can reach any screen. There is no role check on the server side because there is no server side, which is the next structural problem.
4. **The project name is still the Visual Studio default.** `WindowsFormsApp4` and `Facility fix.csproj` were never renamed. Renaming a solution safely needs a machine with Visual Studio on it, so it has been left as is.
5. **No tests.** There is no test project. Nothing here is verified by anything other than manual clicking.

## What this repository is and is not

It **is** evidence that I built a multi-screen desktop application with a relational database behind it in my second year.

It **is not** a demonstration of secure coding. The platform I would point a reviewer at instead is [ImpactNexus](https://github.com/Scarff2005/ImpactNexus), which has server side authorisation, 72 integration tests, and CI on every push.

## Repository hygiene

Build output, the Visual Studio cache and a development signing key were previously committed here. They were removed from tracking in November 2026 and `.gitignore` now blocks them. The signing key is a temporary Visual Studio development key that was never used to sign anything distributed; the file remains in older commits.
