# Survey / Plan Import Tool

Converts messy survey and plan files (Excel or CSV) into a clean,
standard import template format.

## Problem
Customer files arrive in inconsistent layouts: extra header rows,
different column names, and unusual file encodings. Reformatting
them by hand was slow and error-prone.

## What it does
- Finds the data table automatically, even with extra rows above it
- Matches columns (MD, Inc, Azi, TVD, etc.) by recognizing different names
- Lets you review and fix the column matching before exporting
- Exports a clean CSV ready to import

Built with help from AI as a self-initiated process improvement.