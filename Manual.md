## Requirements
1. Run As account.<br>
Azure Automation Run As account should be created. Read [here](https://docs.microsoft.com/en-us/azure/automation/automation-sec-configure-azure-runas-account) how to do it.

2. Azure Storage account.<br>
You can use existing or [create new](https://docs.microsoft.com/en-us/azure/storage/storage-create-storage-account) storage account. 

## Prepare to run
1. Upload your SQL scripts into specific [container](https://docs.microsoft.com/en-us/azure/storage/storage-dotnet-how-to-use-blobs) in Azure Blob storage. <br>
And change script variables: `$ResourceGroupName, $StorageAccountName, $Container`

2. Save storage account [key](https://docs.microsoft.com/en-us/azure/storage/storage-create-storage-account#manage-your-storage-account) as Azure Automation [variable asset](https://docs.microsoft.com/en-us/azure/automation/automation-variables) named StorageAccountKey (type can be chosen "encrypted").

4. Save your Azure SQL Database [credentials](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-manage-logins) as Azure Automation [credential asset](https://docs.microsoft.com/en-us/azure/automation/automation-credentials).

4. Save script in Azure Automation Runbooks.

## Run
You can run it [manually](https://docs.microsoft.com/en-us/azure/automation/automation-starting-a-runbook#starting-a-runbook-with-the-azure-portal) or create a [schedule](https://docs.microsoft.com/en-us/azure/automation/automation-schedules).
During this you have to specify input parameters:
* `SQLSERVER` - your Azure SQL Database server name;
* `SQLSERVERPORT` - your Azure SQL Database server port (if it 1433 - don't put anything); 
* `DATABASE` - your Azure SQL Database name;
* `SCRIPT` - name of file in blob storage should be executed (case sensitive).

## Known issues
If you have an error
`Timeout expired.  The timeout period elapsed prior to completion of the operation or the server is not responding.`
modify the `$Cmd.CommandTimeout` value in the script.