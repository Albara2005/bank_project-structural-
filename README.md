# Bank Management System — Structural Programming

A Windows console bank management program written in C++. It demonstrates client and user management, deposits, withdrawals, balance reports, permissions, and text-file storage.

## Download and run

1. Download this repository as a ZIP and extract it.
2. Open `Bank_Project.sln` from the extracted repository root.
3. Install Visual Studio 2022 with the **Desktop development with C++** workload and a Windows 10/11 SDK.
4. Select **x64** and **Debug** or **Release**, then choose **Build > Build Solution**.
5. Run the `Bank_Project` target with **Debug > Start Without Debugging** (Ctrl+F5).

The solution and its `Bank_Project.vcxproj` are both in the repository root. The solution now points directly to the project file, so it opens after ZIP extraction without requiring a special folder arrangement. The included text files are used for application data; keep them beside the project when running.

## Files

- `Bank_Project.sln` — Visual Studio solution.
- `Bank_Project.vcxproj` — C++ console application project (Visual Studio v143 toolset).
- `Bank_Project.cpp` — application source.
- `Bank_Project.vcxproj.filters` — Visual Studio file organization.
- `CleintFile.txt` — client records (filename retained as used by the project).
- `Users.txt` — user and permission records.

The application may update the text files while running. Back them up before experimenting with the sample data. Do not store real customer, account, or password information in these files or publish it.

## Author

Albaraa Gharaibeh — [@Albara2005](https://github.com/Albara2005)
