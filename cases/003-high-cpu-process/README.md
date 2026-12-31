# Case 003: Slow Computer — High CPU Process

> Lab guide. This is a guided exercise. Follow the steps on your Windows 11 virtual machine, record your own numbers, and add the screenshots from the checklist. CPU percentages depend on the number of cores in the VM.

## Summary

In a guided Windows 11 virtual-machine lab, a PowerShell process with an endless loop uses a large share of CPU. The computer responds slowly. Task Manager sorts the process to the top of the CPU list. Ending the process returns CPU use to the baseline and the computer responds normally again.

## Environment

- Windows 11 virtual machine
- Task Manager (Ctrl + Shift + Esc)
- Windows PowerShell

## Lab steps

1. **Baseline.** Open Task Manager > Performance > CPU. Leave the VM idle for 10 seconds and record the idle CPU %. Also note the number of cores.
2. **Inject the fault.** Open Windows PowerShell and run `while ($true) {}`. Leave the window open. The loop never finishes, so PowerShell keeps using CPU.
3. **Reproduce.** In Task Manager > Processes, click the CPU column to sort by CPU. Record the top process name and its CPU %. Note the total CPU %.
4. **Investigate.** Confirm the top process is Windows PowerShell (`powershell.exe`). Check that it has a window with the loop command. The Details tab shows the process name and its resource use.
5. **Fix.** In Task Manager > Processes, select Windows PowerShell and click End task. Confirm the window closes.
6. **Verify.** Wait 10 seconds and record the CPU % again. Confirm it is near the baseline. Open an app such as Notepad and confirm it responds normally.

## Root cause

A PowerShell process ran an endless loop. It used a large share of CPU and left fewer resources for other apps.

## Resolution and verification

Ended the PowerShell process. CPU use returned near the baseline, and other apps opened normally.

## Evidence notes

Screenshots are not yet uploaded. See [the evidence checklist](screenshots/README.md).

## Skills practiced

- Reading CPU use in Task Manager
- Sorting processes to find a process that uses too much CPU
- Checking process details before ending a task
- Ending a process safely and confirming recovery
- Recording before-and-after numbers
