## Prerequisites
The following items are minimum requirements for successful installation and deployment of the Open PQ Dashboard.

__*Note:*__ The openXDA service and PQ Dashboard both require mixed mode authentication to be enabled on the SQL Server instance where the openXDA database is installed. This setting can be selected during SQL Server installation and is turned off by default. If your instance is configured to allow only Windows authenticated users or if you are unsure whether mixed mode authentication is enabled, refer to the following link for instructions on how to modify the setting: https://msdn.microsoft.com/en-us/library/ms188670.aspx.

Also note, the default configuration of IIS does not include the ASP.NET 4.5 or Windows Authentication features which are both required by the PQ Dashboard. These features should be enabled before attempting to install the PQ Dashboard.

### Operating System
64-bit Windows 7 or Windows Server 2008 R2 (or later versions)
##Minimum Hardware
* 2.0 GHz processor
* 2.0 GB of memory
* 50 GB of available disk space for installation and testing
* Operational disk space requirements will be proportional to the volume of input data

### Software
* .NET 3.5 SP1 (required by SQL Server 2012)
* .NET 4.6
* SQL Server 2012 with management tools (free Express version is fine but has 10GB size limit)
* IIS web server (ASP.NET 4.5 and Windows Authentication required)
* [openHistorian 2.0](https://github.com/GridProtectionAlliance/openXDA)
* [openXDA 2.0](https://github.com/GridProtectionAlliance/openHistorian) installed and configured.

### Compatible Browsers
* Internet Explorer 9 or newer
* Google Chrome 
* Mozilla Firefox

## Installation Steps
* [Download the installer](Installation Download)
* [Installing](Installation Walkthrough)

## Configuration Steps

* [How to configure the PQ Dashboard](Configuration)