tentools is PowerShell module that automates tenable.sc and Nessus tasks. 

## Purpose

One goal is to turn time-intensive, recurring tasks into fast, repeatable tasks with minimal user involvement. Removing the requirement to click through the tenable.sc / ACAS website **reduces human-error** and can help **standardize processes** by encouraging the reuse of configuration files that can be stored in source control. 

<p align="center"><img align="center" src="https://user-images.githubusercontent.com/8278033/105721455-e0ce2600-5f24-11eb-965a-0e45bb7c3146.png"></p>

Automating tenable.sc deployments also results in **higher quality** deployments, as upfront consideration is required, then saved to a configuration file that can be **reused** in future deployments. When a process is easy and simplified, people will be more willing to follow it.

If important changes are required on short notice, addressing them quickly becomes possible. This also leads to a **more secure** deployment, as updating becomes much easier and more predictable, which can also lead to less downtime.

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
