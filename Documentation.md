tentools is PowerShell module that automates tenable.sc and Nessus tasks. 

## Purpose

The ultimate goal is to turn time-intensive, recurring tasks into scheduled tasks with minimal involvement. By removing the requirement to click through the ACAS website, a ton of possibilities.

<center><img align="center" src="https://user-images.githubusercontent.com/8278033/105721455-e0ce2600-5f24-11eb-965a-0e45bb7c3146.png"></center>

## Roles

With over 100 commands, the scope of this project touches on multiple roles, including the Systems Engineer that sets up ACAS, the Security Manager that manages the organizational stuff, and the Analyst that uses the results of stuff.

### Systems Engineer

When a new server is deployed, the following must occur.

While tentools does not help automate the installation of services, it does help systems engineers automate the deployment of tenable.sc, which tends to be a multi-hour process.

* Creates the initial administrator account and sets the license
* Sets appropriate CA and web server certificates
* Can create and manage the following en masse:
  * Organizations
  * Users
  * Credentials
  * Audit files
  * Credentials
  * Policies
  * Scanners
  * Scan Zones
  * Repositories
  * Dashboards


### Security Manager

What up

  * 
  * 
  * 
  * 
  * 
  * 

### Analyst

## Ease

Basically a JSON file.

```json
{
    "ComputerName": "securitycenter",
    "ServerType": "tenable.sc",
    "AdministratorCredential": "admin",
    "Scanner": "localhost",
    "ScannerCredential": "admin",
    "Repository": [
        "Vulnerabilities",
        "Audits"
    ],
    "Organization": "Acme",
    "SecurityManagerCredential": "secman",
    "IpRange": "192.168.100.0/24",
    "PolicyFilePath": "C:\\sc\\scan_policies",
    "AuditFilePath": "C:\\sc\\portal_audits\\Database\\DISA*MSSQL*",
    "DashboardFilePath": "C:\\sc\\dashboards",
    "AssetFilePath": "C:\\sc\\asset_lists",
    "ReportFilePath": "C:\\sc\\reports",
    "ScanZone": "All Computers",
    "ScanCredentialHash": [
        {
            "Credential": "ad\\nessus",
            "Name": "Windows Scanner Account",
            "Type": "windows",
            "AuthType": "password"
        },
        {
            "Credential": "acasaccount",
            "PrivilegeEscalation": "sudo",
            "Name": "Linux Scanner Account",
            "Type": "ssh",
            "AuthType": "password"
        },
        {
            "Credential": "sa",
            "Name": "SQL Server sqladmin account",
            "CredentialHash": {
                "SQLServerAuthType": "SQL",
                "dbType": "SQL Server"
            },
            "Type": "database",
            "AuthType": "password"
        }
    ]
}
```

<div align="center">
  <a href="https://user-images.githubusercontent.com/8278033/105720012-3acdec00-5f23-11eb-85f1-398a661588fe.mp4"><img src="https://user-images.githubusercontent.com/8278033/105724894-a1093d80-5f28-11eb-8e5c-7a24deff6c82.png" alt="Start-TNDeploy demo" target="new"></a>
</div>
