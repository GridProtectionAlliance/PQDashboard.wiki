#Welcome to the PQ Dashboard wiki!
#PREREQUISITES
The following hardware and software items are required before the Open PQ Dashboard and openXDA can be successfully installed.  The operating system, database server, and web server are assumed to be standard IT infrastructure and are not addressed in the installation document.  The .NET framework, Highcharts, and jQWidgets are commercially available third party software packages.  If a prerequisite software element is already installed, the respective section of the installation document can be skipped.

*Note:* The openXDA service and PQ Dashboard both require mixed mode authentication to be enabled on the SQL Server instance where the openXDA database is installed. This setting can be selected during SQL Server installation and is turned off by default. If your instance is configured to allow only Windows authenticated users or if you are unsure whether mixed mode authentication is enabled, refer to the following link for instructions on how to modify the setting: https://msdn.microsoft.com/en-us/library/ms188670.aspx.

Also note, the default configuration of IIS does not include the ASP.NET 4.5 or Windows Authentication features which are both required by the PQ Dashboard. These features should be enabled before attempting to install the PQ Dashboard.

##Operating System
64-bit Windows 7 or Windows Server 2008 R2 (or later versions)
##Minimum Hardware
* 2.0 GHz processor
* 2.0 GB of memory
* 50 GB of available disk space for installation and testing
* Operational disk space requirements will be proportional to the volume of input data

##Software
* .NET 3.5 SP1 (required by SQL Server 2012)
* .NET 4.6
* SQL Server 2012 with management tools (free Express version is fine but has 10GB size limit)
* IIS web server (ASP.NET 4.5 and Windows Authentication required)
* Highcharts v4.0.4 (newer versions have caused some problems)
* jQWidgets 3.6.0 or newer
* openHistorian 2.0

##Compatible Browsers
* Internet Explorer 9 or newer
* Google Chrome 
* Mozilla Firefox

