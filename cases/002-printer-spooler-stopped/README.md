# Case 002: Printer Offline — Print Spooler Stopped

> Lab guide. This is a guided exercise. Follow the steps on your Windows 11 virtual machine, record what you see, and add the screenshots from the checklist. Exact screen text and file names can differ on your machine.

## Summary

In a guided Windows 11 virtual-machine lab, the Print Spooler service is stopped on purpose. Print jobs no longer complete: Windows shows an error, or the job stays in the queue. The service status shows Stopped. Starting the service again and clearing stuck jobs restores printing.

## Environment

- Windows 11 virtual machine
- Local administrator account
- Printer: Microsoft Print to PDF (built-in virtual printer; no physical printer needed)
- Tools: Settings, Services (`services.msc`), Windows PowerShell as administrator, print queue

## Lab steps

1. **Baseline.** Open Settings > Bluetooth & devices > Printers & scanners. Select Microsoft Print to PDF and click Print test page. Save the output as `baseline.pdf` and confirm it opens.
2. **Inject the fault.** Open PowerShell as administrator. Run `Stop-Service -Name Spooler`. Run `Get-Service -Name Spooler` and confirm the status is Stopped. (Alternative: open `services.msc`, right-click Print Spooler, and click Stop.)
3. **Reproduce.** Print a test page again. The job does not complete. Record the exact message on screen, or check the print queue and note the stuck job.
4. **Investigate.** In `services.msc`, find Print Spooler and check its Status and Startup type. In PowerShell, `Get-Service -Name Spooler` shows Stopped. Check the queue: Settings > printer > Open print queue, or run `Get-PrintJob -PrinterName "Microsoft Print to PDF"`.
5. **Fix.** Start the service: `Start-Service -Name Spooler`, or right-click Print Spooler in `services.msc` and click Start. Cancel any stuck job in the print queue.
6. **Verify.** `Get-Service -Name Spooler` shows Running. Print a test page again and confirm it completes. Save the output as `after-fix.pdf`.

## Root cause

The Print Spooler service was stopped. Windows uses this service to queue and send print jobs. Without it, print jobs fail or stay in the queue.

## Resolution and verification

Started the Print Spooler service and confirmed its Startup type is Automatic. Cancelled any stuck job. A new test page printed with the service running.

## Evidence notes

Screenshots are not yet uploaded. See [the evidence checklist](screenshots/README.md).

## Skills practiced

- Reading Windows service state in `services.msc` and PowerShell
- Reproducing a print fault and recording the exact error
- Checking the print queue for stuck jobs
- Restarting a service and checking its Startup type
- Verifying the fix with a test page
