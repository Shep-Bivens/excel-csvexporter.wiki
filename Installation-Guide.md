# Installation Guide — CSV Exporter (Shep Bivens Fork)

These instructions apply to the **Shep Bivens fork** of CSV Exporter.

> Note: This add-in is supported on **Microsoft Excel for Windows**.
>       Excel for macOS is not supported.

---

## Install from GitHub Release (Recommended)

1. Go to the project’s GitHub repository latest release:
     https://github.com/Shep-Bivens/excel-csvexporter/releases/latest

2. Under **Assets**, download the `.xlam` file
     (for example: `CSV.Exporter.v1.3.0.xlam`).
   
---

## Install the Add-In in Excel

1. Close Excel
2. Copy the downloaded `.xlam` file to one of the following locations:
     - `%APPDATA%\Microsoft\AddIns`
     - Or any folder of your choice
3. Open Excel
4. Open any workbook (for example, click **New blank workbook**)
5. Go to:
     File → Options → Add-Ins
6. At the bottom of the dialog:
     Manage: Excel Add-ins → Go…  
     Click on Go…
7. Click **Browse…**
8. Select the downloaded `.xlam` file
9. Ensure it is checked, then click **OK**

The add-in will load automatically when Excel starts.

---

## Macro Security Notes

If the add-in does not load:
   - Ensure macros are enabled
   - Consider adding the folder containing the `.xlam` file to:
     Excel → Options → Trust Center → Trusted Locations

---

## Upgrading from an Older Version

- Remove or disable any previously installed version of CSV Exporter
- Restart Excel before installing the new add-in
