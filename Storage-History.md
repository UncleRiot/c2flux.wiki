# Storage History

Storage History shows how the free and used space of a drive changes over time.

<img width="1358" height="647" alt="grafik" src="https://github.com/user-attachments/assets/0b18d32b-ffcc-42d7-ae6d-d4a54c54cf15" />


It is useful for spotting:

- sudden storage loss
- long-term growth
- temporary space recovery
- drives that are gradually filling up

## Important

Storage History is not the same as Scan Comparison.

- **Storage History** tracks total free and used drive space over time.
- **Scan Comparison** uses SQLite to compare files and folders between two scans.

## Open Storage History

Open:

**View → Storage History**

Select a drive or scan path to view its history.

## Data storage

The history is stored locally in:

`ScanHistory\storage_history.json`