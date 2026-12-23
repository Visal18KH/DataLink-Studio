# DataLink-Studio
DataLink Studio is a program tools.
DataLink Studio 1.1.0 is a desktop developer tool that visually connects C# Visual Studio (WinForms) forms to SQL Server tables and generates Read, Insert, Update, Delete, and Search code.

Dependencies & Requirements:
- Built on .NET Framework 4.8 (already included in Windows 10 version 1903+ and Windows 11).
- No non-Microsoft drivers, no NT services, and no administrator privileges are required.
- Does not require any login or test account to open and explore the application.

How to test / evaluate:
1. Launch DataLink Studio from the Start menu (or run DataLinkStudio.exe).
2. Open Help > Getting Started (F1) to view step-by-step instructions and a small sample SQL Server database script provided for testing.
3. To test full code generation, users need a local/accessible SQL Server instance and a C# WinForms project (.sln or .csproj targeting .NET Framework 4.8 or newer .NET). Note: Newer .NET projects require the Microsoft.Data.SqlClient NuGet package. Visual Basic (.vbproj) and F# (.fsproj) are not supported.

Data, Privacy & Safety:
- The app works offline and sends no telemetry or user data to the internet. It connects only to the SQL Server address entered by the user.
- Settings and logs are stored locally in %AppData%\DataLinkStudio (Help > Open Log Folder).
- Saved SQL Server passwords are encrypted using the user's Windows account.
- Before modifying any project file, the app automatically creates a backup in the _ConnectorBackup folder next to the project, and a "Clean Code" option can remove generated code.
- While running with unsaved chart changes, an auto-recovery backup is created every 2 minutes.

Uninstall:
- Standard uninstall via Settings > Apps > DataLink Studio > Uninstall (settings remain in %AppData%\DataLinkStudio unless deleted manually).
