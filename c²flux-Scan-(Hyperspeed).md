## c²flux Scan

c²flux Scan is an optional high-speed NTFS scan mode for full drives.

<img width="670" height="420" alt="grafik" src="https://github.com/user-attachments/assets/6846a0d3-9aa0-48c8-8ca5-7d9ff36346fa" />

<br><br>
When enabled and c²flux is running with administrator rights, it reads the NTFS Master File Table (MFT) with reduced metadata processing and optimized node/tree handling.

This means:

- much less file system traversal
- fewer unnecessary metadata operations
- lazy file and directory path creation
- faster tree construction and result display
- full size aggregation and chart/treemap support

c²flux Scan is disabled by default.

Requirements:

- NTFS volume
- full drive scan
- administrator rights

If these requirements are not met, c²flux automatically falls back to the normal scan method.

> Note: c²flux Scan focuses on fast disk usage analysis and may skip additional file metadata and detailed scan data.