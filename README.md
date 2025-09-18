# FTP (TLS/SSL) to Local backup with WinSCP (using PowerShell)

This repository contains a single WinSCP script that **pulls** (downloads) a directory with all its files and subdirs from an FTP server to a local machine. You run it via **PowerShell** by calling `WinSCP.com /script=...`.

## Requirements

- **WinSCP** installed  
  - 64-bit default path: `C:\Program Files\WinSCP\WinSCP.com`  
  - 32-bit default path: `C:\Program Files (x86)\WinSCP\WinSCP.com`
- A local destination folder (e.g., `D:\ftp_backup`)
- FTP (explicit TLS/SSL) access to the server (host, username, password)

## Files

- `backup_winscp_script.txt` – the only script you edit and use.

## How to use

### Script adjustment
Before using the script, you have to adjust it to your specific configuration - you need to:
* `myusername` - change to your FTP server username
* `mypassword` - change to your FTP server password
* `myftpserver.com` - change to your FTP server address
* `D:\MyLocalBackupFolder` - change to your local folder
* `/MyFtpFolderToBackUp` - change to the folder which you want to download from the FTP server

### Running the script
Open the PowerShell in the folder containg the script, and run the following command:
`& "C:\Program Files (x86)\WinSCP\winscp.com" /script=backup_winscp_script.txt`

Note: If your WinSCP is installed in a different folder, use the appropriate path in the command.