# Why c² flux is so fast

c² flux is designed to read as little unnecessary data as possible.

## Fast scan methods

On NTFS drives, c² flux can use the Master File Table (MFT).

The MFT is the file system’s own index. Instead of opening every folder one by one, c² flux can read file and folder information directly from this index.

If MFT access is not available, c² flux automatically falls back to another fast Windows API and, if necessary, to the normal scan method.

## Why this matters

<img width="760" height="123" alt="grafik" src="https://github.com/user-attachments/assets/d2a6c7af-7cc7-4d1f-b9ba-49f3e09ce9dc" />


Traditional tools often walk through the full folder structure.

c² flux can often skip much of that work.

This means:

- fewer file system calls
- less waiting
- lower overhead
- very fast results, even on large drives

## Automatic fallback

Speed never comes before reliability.

c² flux chooses the fastest available method and falls back automatically when required.