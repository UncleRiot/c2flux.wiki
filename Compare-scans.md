# Compare scans

c² flux can save scan results in a local SQLite database and compare two points in time.

## Enable scan history

Open:

**File → Settings → Statistics**

Enable:

**Save scan history**

You can also configure:

- the database location
- the maximum number of saved scans per path

<img width="391" height="369" alt="Scan history settings" src="https://github.com/user-attachments/assets/679f3a93-39bc-47a8-8a54-e4907c6e7f61" />

## Start a comparison

Open:

**Tools → Compare scans**

Select two different scans and click **Compare**.


## What it shows

- new files
- changed files
- deleted files
- folder growth
- largest changes

<img width="834" height="663" alt="Scan comparison overview" src="https://github.com/user-attachments/assets/75c726cd-1fd9-4df4-97e4-9ae7be9e7baa" />

Detailed views help identify where storage usage changed.



## How it works

The saved scans are stored in a local SQLite database.

SQLite is a lightweight database file and does not require a server.

The database size depends on the number and size of stored scans.