# Problem: Missing Dependency for Office365Message in C# Source File

## Symptoms
- Compilation errors when building a UiPath project with embedded `.cs` files
- IntelliSense fails to resolve `Office365Message` or `UiPath.MicrosoftOffice365.Models`
- Error Message (example):

```

CS0234: The type or namespace name 'Models' does not exist in the namespace 'UiPath.MicrosoftOffice365'
CS0246: The type or namespace name 'Office365Message' could not be found

```

## Root Cause
The C# source file (e.g., `GenericMailMessage.cs`) uses types from the `UiPath.MicrosoftOffice365` package. If this package is not installed in the UiPath project, the compiler cannot resolve those types or namespaces.

## Solution

### ✅ Recommended Fix
1. **Open** your UiPath project in Studio.
2. **Go to** *Manage Packages*.
3. **Search** for `Microsoft 365` by UiPath.
4. **Install** version `3.2.10` or newer.
5. **Confirm** that `project.json` includes the correct package reference.

### 🔄 Alternative Workarounds
- Option 1: Comment out the `using UiPath.MicrosoftOffice365.Models;` directive and any related logic (not recommended if type usage is required).
- Option 2: Replace `Office365Message` references with mock or stub objects for test purposes.

## References
- [[Microsoft 365 Activities Overview]](https://docs.uipath.com/activities/docs/about-the-microsoft-365-activity-package)
- [[UiPath Forum Thread: CS0246 Office365Message]](https://forum.uipath.com/)
