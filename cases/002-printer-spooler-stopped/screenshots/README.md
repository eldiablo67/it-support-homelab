# Screenshot Evidence Checklist

Status: Image files have not yet been uploaded. The names below are proposed filenames.

| Proposed filename | Evidence | What to capture |
| --- | --- | --- |
| 01-baseline-test-page.jpg | Baseline printing works | The saved `baseline.pdf` test page open on screen |
| 02-spooler-stopped.jpg | Fault injected | `services.msc` or `Get-Service` showing Print Spooler as Stopped |
| 03-print-fails.jpg | Fault reproduced | The error message, or the stuck job in the print queue |
| 04-spooler-running.jpg | Service restarted | `services.msc` or `Get-Service` showing Print Spooler as Running |
| 05-verified-print.jpg | Fix verified | Test page completed after the fix |

Review images before public upload: they may show your VM name, user name, or IP address.
