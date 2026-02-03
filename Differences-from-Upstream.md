# Differences from Upstream

This page summarizes differences between the Shep Bivens fork and
the original CSV Exporter project by Brian Skinn.

---

## Added

- **Option to use each output cell’s number format**  
  Each cell is output using the same number format that is used to
  display the value in the Excel worksheet.

- **Option to quote only values that require quoting**  
  A cell value is quoted only if it contains a quote, a
  separator, a carriage return, or a line feed.  
  This behavior matches Excel’s CSV output.

- **Option to use tab or blank as the separator**

- **Choice of output encoding**  
  ANSI, UTF-8, or UTF-8 with BOM.

- **File overwrite warning**  
  If append-to-file is not selected and an export would overwrite an
  existing file, a warning is displayed allowing the user to overwrite
  the file or cancel the export.

- **Warning for non-ANSI output with ANSI encoding selected**  
  If an export requires a non-ANSI character while ANSI encoding is
  selected, a warning message is displayed and no file is written or
  appended.

- **Settings persistence**  
  Current settings (folder, filename, format selection, etc.) are saved
  each time **Export** or **Close** is clicked and are restored when the
  exporter is loaded.  
  When closing with **Ctrl-Close**, the user is given the option to
  remove saved settings and close, save settings and close, or return to the
  exporter.

- **Context-sensitive help (up to two lines)**  
  When a Shift key is held down and the cursor is moved over an item in
  the exporter UI, help text for that item is displayed at the bottom of
  the exporter.

---

## Changed

- **Separator warnings**  
  A warning is issued only if a separator appears in an output value
  *and* the value is not quoted.

---

## Fixed

- **Extra output columns**  
  Eliminated extra output columns when exporting a full-sheet selection
  or a full-row selection.
