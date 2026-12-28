\# PowerShell Lab 01 – Services and Processes



\## Overview



This was my first practical PowerShell lab. The aim was to get comfortable with the PowerShell environment and start using commands to investigate and manage Windows services and processes.



I wanted to understand what the commands actually do rather than just memorise them.



\## 1. Discovering commands and using help



I started by learning how to find commands and understand how to use them.



Commands covered:



```powershell

Get-Command

Get-Command \*Service\*

Get-Help Get-Service

Get-Help Get-Service -Examples

```



I learned that PowerShell commands generally follow a \*\*Verb-Noun\*\* naming convention. The verb describes the action and the noun describes what the command works with.



For example:



\- `Get-Service` retrieves information about services.

\- `Start-Service` starts a service.

\- `Stop-Service` stops a service.



Using `Get-Help` is useful for checking command syntax and seeing examples before running something.



\## 2. Working with Windows services



I used `Get-Service` to list the services installed on the machine.



Commands covered:



```powershell

Get-Service

Get-Service -Name Spooler

```



I then looked at filtering services using `Where-Object`.



For example, I could display services that were running or stopped:



```powershell

Get-Service | Where-Object {$\_.Status -eq "Running"}



Get-Service | Where-Object {$\_.Status -eq "Stopped"}

```



I learned about the comparison operators:



\- `-eq` means equal to.

\- `-ne` means not equal to.



I also practised managing the Print Spooler service:



```powershell

Start-Service -Name Spooler

Stop-Service -Name Spooler

```



This helped me understand the difference between retrieving information about a service and actually changing its state.



\## 3. Working with processes



Next, I moved on to Windows processes.



Commands covered:



```powershell

Get-Process

Get-Process -Name notepad

```



I opened Notepad and used PowerShell to find its running process.



I then practised sorting processes by their memory usage:



```powershell

Get-Process | Sort-Object WS



Get-Process | Sort-Object WS -Descending

```



`WS` means Working Set. It represents the physical memory currently being used by a process, measured in bytes.



I learned that `Sort-Object` sorts in ascending order by default. Adding `-Descending` puts the highest values first.



I then combined commands to display the five processes using the most memory:



```powershell

Get-Process | Sort-Object WS -Descending | Select-Object -First 5

```



Finally, I selected only the information I wanted to see:



```powershell

Get-Process | Sort-Object WS -Descending | Select-Object -First 5 ProcessName, Id, WS

```



This introduced me to combining commands using the pipeline (`|`).



\## 4. Stopping processes



I practised stopping Notepad using both its process ID and its name.



```powershell

Stop-Process -Id 24848



Stop-Process -Name notepad

```



I also checked whether Notepad was still running:



```powershell

Get-Process -Name notepad

```



This helped me understand the difference between targeting a specific process instance using its ID and targeting processes by name.



\## What I learned



This lab gave me a first introduction to using PowerShell for basic Windows administration and troubleshooting.



The main things I took away were:



\- How to discover commands and use built-in help.

\- How PowerShell uses the Verb-Noun naming convention.

\- How to retrieve and filter Windows services.

\- How to start and stop services.

\- How to retrieve information about running processes.

\- How to sort and select process information.

\- How to stop processes using either their name or process ID.

\- How to combine commands using the pipeline.



These are useful foundations for investigating services and processes when troubleshooting Windows computers.



\## Evidence



The PowerShell transcript for this session is included in this folder:



`powershell-lab-session-1.txt`



It contains the commands and practical work completed during the session.



