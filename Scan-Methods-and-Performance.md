# Scan Methods and Performance

c² flux automatically uses the fastest available scan method.

## First scan

The first scan may take longer because all file and folder information must be read.

## Repeated scans

Later scans can be much faster because c² flux uses cached data and only checks for changes.

## MFT scan

When c² flux runs with administrator rights, it can use the NTFS Master File Table.

<img width="482" height="259" alt="grafik" src="https://github.com/user-attachments/assets/f72e66c3-4b49-46a5-b492-ca96a0d1d40c" />


This is usually the fastest method because Windows already stores file and folder information in this index.

## Automatic fallback

If MFT access is not available, c² flux automatically switches to another fast Windows method or to the normal scan mode.

Speed is never preferred over reliability.