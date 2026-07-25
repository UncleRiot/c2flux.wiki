# Scan History Database

c² flux can save scan results in a local SQLite database.

## Enable it

Open:

**File → Settings → Statistics**

Enable:

**Save scan history**

## Options

You can configure:

- database location
- maximum saved scans per path

<img width="391" height="369" alt="grafik" src="https://github.com/user-attachments/assets/679f3a93-39bc-47a8-8a54-e4907c6e7f61" />


## Comparison example

<img width="834" height="663" alt="grafik" src="https://github.com/user-attachments/assets/75c726cd-1fd9-4df4-97e4-9ae7be9e7baa" />


## Purpose

The database is used for:

- comparing two scans
- detecting new, changed and deleted files
- showing folder growth over time

The database can grow depending on the number and size of saved scans.