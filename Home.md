Welcome to the powershell_backup wiki!

This script was written to address the issue that the "Windows 7 Backup" feature is not available in the GUI on Windows 8.1.

To use the scripts either download or "git pull" them into your scripts directory.

I usually make one on the root of C:\ or in C:\bin\scripts and put my stand-alone executable files in C:\bin similar to /usr/local/sbin/

Then, open up task scheduler and add the scripts to a task.  Ensure that you are using the correct permissions to run the task.

The script does a simple full system image backup of whichever storage drives you define in the script so some editing may be required depending on your configuration.

