## Comparison

| Feature | NTFS Scan | MFT Scan | MFT + c² flux Scan |
|---|---|---|---|
| Admin rights | Not required | Required | Required |
| Scope | Any folder or drive | Whole NTFS drives | Whole NTFS drives |
| Data source | Reads folder by folder | Reads the NTFS file index directly | Reads the NTFS file index directly |
| Processing | Parallel | Sequential | Sequential, streamlined |
| Path handling | Resolved while scanning | Resolved for every entry | Resolved only when needed |
| Live preview | Yes | Yes | No |
| Relative speed | Fast | Very fast | Fastest |

## Pros and Cons

| Scan | Pros | Cons |
|---|---|---|
| NTFS Scan | Works without admin rights. Works on any folder. Reliable fallback when MFT access is not available. | Slower on large drives, since every folder is read individually. Protected folders may be skipped. |
| MFT Scan | Very fast on whole drives. Live preview while scanning. Complete path information for every entry. | Requires admin rights and an NTFS drive. More processing overhead than c² flux. |
| MFT + c² flux Scan | Fastest scan mode with the lowest overhead. Optimized for very large drives. | Requires admin rights and an NTFS drive. No live preview during the scan. |