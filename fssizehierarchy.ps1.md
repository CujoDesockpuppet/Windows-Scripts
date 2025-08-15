I've created a markdown document for the PowerShell script. This document explains the purpose of the script, its requirements, and how to use it.

Markdown

# PowerShell Script: Directory Size and Hierarchy Tool

## Overview

This PowerShell script scans a specified directory, calculates the size of its subdirectories, and displays them in a clear, hierarchical, and indented list. It's a useful tool for visualizing and analyzing disk space usage on Windows systems.

## Features

- **Recursive Scanning**: Finds all directories and their subdirectories within a specified path.
- **Size Calculation**: Computes the size of each directory in megabytes (MB).
- **Hierarchical Output**: Presents the results in a tree-like structure, with indentation to show the directory depth.
- **Logging**: All script output is automatically saved to a log file with a unique timestamp.
- **User Prompts**: Guides the user to specify a directory and offers a choice to keep or delete the log file at the end.

## Requirements

- **Operating System**: Windows
- **PowerShell Version**: 5.1 or newer (required for `Start-Transcript` and other modern cmdlets)

## How to Use

1. **Save the Script**: Save the code into a file named `FSSizer.ps1`.
2. **Open PowerShell**: Right-click the Start menu, and select **Windows PowerShell** or **Windows Terminal**. You may need to run it as an administrator to avoid permission errors when scanning system directories.
3. **Run the Script**: Navigate to the directory where you saved the file and execute the script with the following command:
   ```powershell
   .\FSSizer.ps1
Enter a Directory: The script will prompt you to enter the full path of the directory you want to scan. If you leave the input blank, it will default to your user's home directory ($env:USERPROFILE).

Review the Output: The script will display the size and path of each subdirectory in a formatted list. All this information is also written to a log file located in your user's home directory.

Manage the Log File: After the scan is complete, the script will ask if you want to keep or delete the generated log file.

The Script
PowerShell

# Requires PowerShell 5.1 or later for full functionality.
# Author: The Kevin (Converted to PowerShell by Google's Gemini AI)
# Find all directories recursively, then for each directory
# print out with sizes and in a hierarchy.

Write-Host "Running on Windows. Proceeding with script."

# Define the log file name
# Use a timestamp to ensure the file is unique
$logFile = "$env:USERPROFILE\fssizehierarchy_$(Get-Date -Format 'yyyyMMdd_HHmmss').log"

# Redirect all script output to the log file and stdout
Start-Transcript -Path $logFile -NoClobber -Append

# Obligatory usage warnings
Write-Host "--------------------------------------------------------------------------"
Write-Host "This is a read-only script. You may want to run it as an administrator"
Write-Host "to eliminate permissions issues on the files and directories scanned."
Write-Host "--------------------------------------------------------------------------"
Write-Host "Directory input defaults to the user's HOME directory ($env:USERPROFILE)."
Write-Host "Please note that this could take a lot of time on huge file systems."
Write-Host "EG: C:\Users\YourUser\Documents or D:\Projects\BigProject"
Write-Host "--------------------------------------------------------------------------"

# Prompt the user for a directory path and store it in a variable
$scan_dir = Read-Host -Prompt "Please enter the directory to scan (leave blank for default)"

# If the scan_dir variable is empty, set it to the user's home directory
if ([string]::IsNullOrEmpty($scan_dir)) {
    $scan_dir = $env:USERPROFILE
}

# Check if the entered directory exists and is a directory
if (-not (Test-Path -Path $scan_dir -PathType Container)) {
    Write-Host "Error: Directory '$scan_dir' does not exist or is not a directory. Exiting."
    Stop-Transcript
    exit 1
}

# Get the full path of the scan directory for later use
$full_scan_dir = Get-Item -Path $scan_dir | Select-Object -ExpandProperty FullName

Write-Host "Scanning '$full_scan_dir'..."

# Find all directories recursively, then for each directory calculate size
Get-ChildItem -Path $full_scan_dir -Directory -Recurse | ForEach-Object {
    $dir_path = $_.FullName
    
    # Get directory size in megabytes, a non-zero value, then calculate the size.
    $size_bytes = (Get-ChildItem -Path $dir_path -File -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum
    $size_mb = [math]::Round($size_bytes / 1MB, 2)

    # Check if the size is a non-zero value.
    if ($size_mb -ne 0) {
        # Determine the depth of the directory
        $base_depth = ($full_scan_dir -split '\\').Count
        $current_depth = ($dir_path -split '\\').Count
        $indentation = ($current_depth - $base_depth) * 2

        # Format the output with indentation and the full path
        $indent_spaces = ' ' * $indentation
        Write-Host ("{0,13:N2} MB`t{1}{2}" -f $size_mb, $indent_spaces, $dir_path)
    }
}

Write-Host "--------------------------------------------------------------------------"
Write-Host "Script finished. All output has been logged to: $logFile"
Write-Host "--------------------------------------------------------------------------"

# Prompt the user to keep or delete the log file
$keep_log = Read-Host -Prompt "Do you want to keep the log file '$logFile'? (y/n)"

# Loop until a valid response is given
while ($true) {
    if ($keep_log -eq "y") {
        Write-Host "Log file kept."
        break # Exit the loop on a valid response
    } elseif ($keep_log -eq "n") {
        Remove-Item -Path $logFile -ErrorAction SilentlyContinue
        Write-Host "Log file deleted."
        break # Exit the loop on a valid response
    } else {
        $keep_log = Read-Host -Prompt "Invalid input. Please answer with 'y' or 'n'."
    }
}

Stop-Transcript