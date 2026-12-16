# Borland Database Engine (BDE) Windows 11 Fix

## BDE 5.2.0.2 – Delphi, Paradox and Database Desktop 7 

BDE_Setup.exe
Borland Database Engine 5.2.0.2, corrected
One setup that installs the Borland Database Engine (BDE), corrects old faults in it, writes the right settings, and corrects Database Desktop. The faults below were in Borland's own files; they are not faults of your data.
How to run it
1.	Close every program that uses the BDE, and Database Desktop.
2.	Run BDE_Setup.exe and press Yes when Windows asks for permission.
3.	Press Next, then Install, then Finish. The last page says what was done.
If it says that a program is open, close that program and run the setup again. Nothing was changed.
1. The engine (idapi32.dll)
Problem	Why it happened	What the setup does
Crash while indexes are rebuilt, on Windows 11 (tables with a text index)	The engine compares text keys in a very small memory area, and it overflows.	The comparison uses the normal, larger memory.
Crash with very big tables, on every Windows	A size was kept in 16 bits, so a large number was cut.	The full size is used.
A table over about 2 million records could not be rebuilt	The temporary sort file was limited to 512 MB.	The limit is 2 GB. Tested with 5.5 million records: 15 seconds.
"Insufficient disk space" on a disk with plenty of space	The engine counted free space in 32 bits, which is wrong on disks over 4 GB.	The free space is read correctly.

2. The BDE settings
The setup writes the recommended values each time it runs. The main ones:
Setting	Value
SHAREDMEMLOCATION	7BDE
SHAREDMEMSIZE	8192
MAXBUFSIZE	2048
MINBUFSIZE	128
MAXFILEHANDLES	48
LOCAL SHARE	TRUE

3. Database Desktop 7 (DBD32.EXE)
Corrected where it is already installed.
Problem	Why it happened	What the setup does
The program starts but nothing opens	It creates its main window in a way that Windows 10 refuses.	The window is created correctly and opens.
It crashes when a table is closed	It has room for 512 fonts. Newer computers have more, and it writes outside its memory.	The memory is made large enough.
The buttons of the Restructure window are empty	With "Compatibility mode: Windows 7", it reads the text of its buttons from the wrong place.	The text is read from the right place.
"Working directory" and "Private directory is invalid" at every start	The two folders were never set.	The folders are created and set.

4. What stays safe
•	Your net folder, aliases, and date and number formats stay as they are.
•	The old files are kept beside the corrected ones, with .before-fix at the end of the name.
•	If a program is using the engine, the setup stops and changes nothing.
•	A computer without the BDE gets the full engine.
•	The setup can be run again at any time.
5. What it does not do
•	It does not repair damaged tables. Use PardoxPro.exe for that.
•	It does not install Database Desktop on a computer that does not have it.
•	Database Desktop may say "Unable to open table" when the folder name is very long. Use a short path.


