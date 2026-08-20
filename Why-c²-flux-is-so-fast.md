# Why c² flux is so fast

c² flux is designed to avoid unnecessary file system work and automatically uses the fastest available scan method.

<img width="1180" height="546" alt="grafik" src="https://github.com/user-attachments/assets/cfce45a1-84cf-4961-9e63-d38d53cfb334" />


## First scan

The first scan may take longer because all file and folder information must be read.

## Repeated scans

Later scans can be much faster because c² flux uses cached data and only checks for changes.

<img width="760" height="123" alt="Completed scan in c² flux" src="https://github.com/user-attachments/assets/d2a6c7af-7cc7-4d1f-b9ba-49f3e09ce9dc" />

## MFT scan

When c² flux runs with administrator rights, it can use the NTFS Master File Table.

The MFT is Windows’ own file system index. Instead of opening every folder one by one, c² flux can read file and folder information directly from this index.

<img width="385" height="207" alt="Administrator and MFT scan option" src="https://github.com/user-attachments/assets/f72e66c3-4b49-46a5-b492-ca96a0d1d40c" />

This usually means:

- fewer file system calls
- less waiting
- lower overhead
- very fast results, even on large drives

## Automatic fallback

If MFT access is not available, c² flux automatically switches to another fast Windows method or, if necessary, to the normal scan mode.

Speed never comes before reliability.