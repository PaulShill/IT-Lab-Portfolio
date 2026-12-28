\# PowerShell Lab 02 – Files, Folders and Variables



\## Overview



In this session I focused on using PowerShell to navigate the file system and manage files and folders.



I also started working with variables and arrays, using practical examples based around the Cosmere books.



The aim was to become more comfortable managing files and directories from the command line and understand how variables can make commands more flexible.



\## 1. Navigating the file system



I started by practising how to find my current location and view the contents of directories.



Commands covered:



```powershell

Get-Location

pwd

Get-ChildItem

ls

```



I learned that `pwd` and `ls` are aliases for `Get-Location` and `Get-ChildItem`.



I also practised moving between directories:



```powershell

cd

cd ..

cd .\\TestFolder2

```



I learned that:



\- `.` refers to the current directory.

\- `..` refers to the parent directory.

\- `cd` changes the current location.



\## 2. Creating folders and files



I practised creating directories using both `mkdir` and `New-Item`.



```powershell

mkdir TestFolder



New-Item -ItemType Directory -Name "TestFolder2"

```



I then created a text file:



```powershell

New-Item notes.txt

```



This introduced me to using `New-Item` to create new items in the file system.



\## 3. Reading and editing files



I practised writing information to files, adding additional content and reading it back.



Commands covered:



```powershell

Set-Content notes.txt "First line"



Add-Content notes.txt "Second line"



Get-Content notes.txt

```



I learned the difference between `Set-Content` and `Add-Content`:



\- `Set-Content` writes content to a file and replaces existing content.

\- `Add-Content` adds content to the end of an existing file.

\- `Get-Content` displays the contents of a file.



I also practised copying, moving and deleting files:



```powershell

Copy-Item notes.txt notes-backup.txt



Move-Item notes-backup.txt ..\\TestFolder2\\



Remove-Item .\\TestFolder\\notes.txt

```



One important thing I learned is that `Remove-Item` normally deletes files without sending them to the Recycle Bin, so I need to check the path carefully before using it.



\## 4. Warbreaker folder exercise



I created a small folder structure based on Brandon Sanderson's Warbreaker.



The structure contained:



```text

Warbreaker

├── Characters

└── Backup

```



Inside the Characters folder, I created three character files:



\- Siri.txt

\- Vivenna.txt

\- Lightsong.txt



I then used variables and `Set-Content` to populate the files with character information.



This gave me some practical experience creating a directory structure and managing multiple files.



\## 5. Introduction to variables



I started learning how variables work in PowerShell.



For example:



```powershell

$character = "Siri"

$planet = "Nalthis"

```



I could then display the values:



```powershell

$character



Write-Output $character



Write-Output "$character is from $planet"

```



I learned that variables start with `$` and can store information that I can reuse in later commands.



I also practised changing variable values and using multiple variables together.



For example, I used first name and surname variables to build a username:



```powershell

$firstName = "Paul"

$lastName = "Example"

$username = "$firstName.$lastName"

```



I also used a variable to help specify a folder destination when working with file paths.



\## 6. Introduction to arrays



I had my first introduction to arrays.



An array allows me to store multiple values in a single variable.



For example:



```powershell

$characters = @("Siri", "Vivenna", "Lightsong")

```



I practised displaying the array and accessing individual values:



```powershell

$characters



$characters\[0]



$characters\[1]



$characters\[2]

```



I learned that PowerShell arrays use zero-based indexing, so the first item is at position `0`, not `1`.



This was an introduction to the subject and something I will continue practising in future sessions.



\## 7. Practical assessment – Cosmere Digital Library



To finish the session, I completed a practical exercise independently using the commands I had learned.



I was given a set of tasks but completed the work without being supplied with the commands.



I created a digital library based on the Cosmere books I had read.



The folder structure was:



```text

Cosmere-Library

├── Stormlight-Archive

│ ├── Characters

│ └── Books

├── Mistborn

│ ├── Characters

│ └── Books

├── Warbreaker

│ ├── Characters

│ └── Books

├── Elantris

│ └── Books

└── Archive

```



\### Character records



I created individual character text files for:



\*\*Stormlight Archive\*\*

\- Kaladin

\- Shallan

\- Dalinar

\- Lift



\*\*Mistborn\*\*

\- Vin

\- Kelsier

\- Elend

\- Sazed



\*\*Warbreaker\*\*

\- Siri

\- Vivenna

\- Lightsong



Each character file contained the character's name, the book they appear in and a short description.



\### Book records



I also created individual book records containing the title, author and my personal rating.



The books included:



\- The Way of Kings

\- Words of Radiance

\- Edgedancer

\- Mistborn: The Final Empire

\- The Well of Ascension

\- The Hero of Ages

\- Warbreaker

\- Elantris

\- The Emperor's Soul

\- Shadows for Silence in the Forests of Hell



\### File management tasks



As part of the assessment, I independently completed the following tasks:



1\. Created a backup of the Kaladin character record.

2\. Moved the backup into the Archive folder.

3\. Copied Vin's character record into Archive.

4\. Created and populated a `Cosmere-Favourites.txt` file.

5\. Added further entries without overwriting the existing content.

6\. Checked the contents of the file.

7\. Deleted the copied Vin record from Archive.

8\. Deleted an additional test file.

9\. Checked the final folder structure and contents.



This was a useful exercise because I had to work out the commands myself rather than simply follow instructions.



\## What I learned



This session built on the basics from the first lab.



The main things I took away were:



\- How to navigate the Windows file system using PowerShell.

\- How to create directories and files.

\- How to read, write and append information to text files.

\- How to copy, move and delete files.

\- How relative paths work.

\- How to use variables to store and reuse information.

\- How to use variables when creating files and folders.

\- How arrays store multiple values.

\- How to access individual array elements using their index.

\- How to combine these skills to complete a practical file management task independently.



I also learned the importance of checking my current location and verifying file paths when working with directories.



\## Evidence



The PowerShell transcript for this session is included in this folder:



`powershell-lab-session-2.txt`



It contains the commands and practical work completed during the session.

