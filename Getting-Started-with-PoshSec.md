# Getting Started with PoshSec #

1. Download Module
2. Unblock .zip file
3. Navigate to %userprofile%\Documents
4. If there is not a WindowsPowerShell folder in the Documents folder, you will need to create it. You will also need to create a Modules folder under the new WindowsPowerShell folder.
5. Empty contents of the PoshSec-PoshSec folder in the zip file to %userprofile%\Documents\WindowsPowerShell\Modules\PoshSec.
6. Run the following command: 
```PowerShell
Import-Module -Name PoshSec
```

To see all the commands type the following command: 
```PowerShell
Get-Command -Module PoshSec
```
