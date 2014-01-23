The Windows Azure Management Libraries are organized into multiple NuGet packages. Each package provides client SDK support an individual area of the Windows Azure platform. The table below summarizes the functionality of each package so you can get an idea of which packages you'll need to manage the resources you'll need in a Windows Azure application. 

NuGet Package|What it Does
-------------|------------
[Microsoft.WindowsAzure.Management.Libraries](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Libraries/)|This is the one-stop shop that will pull down all of the packages in WAML. If you're unsure of what you need, grab this. 
[Microsoft.WindowsAzure.Management](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management/)|Provides management of Certificates, Affinity Groups, and Windows Azure Subscriptions. Also included in this package is a separate Subscription Client, that can iterate over a user's subscriptions. Also included in this package are methods for retrieving the list of Windows Azure locations and the features available at each location.
[Microsoft.WindowsAzure.Management.VirtualNetworks](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.VirtualNetworks/)|Management of Client Root Certificates, Gateways, and Reserved and Static IP Addresses.
[Microsoft.WindowsAzure.Management.Compute](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Compute/)|Manages Web and Worker Role Services, Deployments, Operating Systems, Virtual Machines and their extensions, and Virtual Machine Images and Disks. This is the package to use when you have IaaS instances or traditional Cloud Services to manage. 
[Microsoft.WindowsAzure.Management.Storage](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Storage/)|Manages Windows Azure Storage Accounts. This package is useful for creating Windows Azure storage accounts for tables, blobs, and queues.
[Microsoft.WindowsAzure.Management.WebSites](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.WebSites/)|Manages Windows Azure Web Sites. Useful for web developers who want to create and publish sites dynamically. 
[Microsoft.WindowsAzure.Management.Scheduler](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Scheduler/)|Manages the Scheduler service. Also provides base developer Scheduler service SDK features to manage Jobs and Job Collections.
[Microsoft.WindowsAzure.Management.Sql](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Sql/)|Manages SQL Database Servers, Databases, Firewall Rules, and Administrative account passwords. Also provides the ability to import/export SQL databases to storage accounts.
[Microsoft.WindowsAzure.Management.ServiceBus](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.ServiceBus/)|Manages Service Bus Namespaces, Queues, Topics, Notification Hubs, and provides Relay connection details.
[Microsoft.WindowsAzure.Management.Monitoring](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Monitoring/)|Manages Metrics, Autoscale Settings, and Metrics.
[Microsoft.WindowsAzure.Management.MediaServices](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.MediaServices/)|Manage Media Service accounts.
[Microsoft.WindowsAzure.Management.Store](http://www.nuget.org/packages/Microsoft.WindowsAzure.Management.Store/)|Manages Store resources and allows for managing store items in a subscription.

## Dependency Packages

In addition to the actual WAML assemblies, the following dependencies and additional extension packages exist. 

NuGet Package|What it Does
-------------|------------
[Microsoft.WindowsAzure.Common](http://www.nuget.org/packages/Microsoft.WindowsAzure.Common)|Provides infrastructure for common error handling, tracing, configuration, and HTTP/REST-based pipeline manipulation. The package also exposes the CloudContext type, which enables centralized discovery of available Windows Azure libraries.
[Microsoft.WindowsAzure.Common.Dependencies](http://www.nuget.org/packages/Microsoft.WindowsAzure.Common.Dependencies/)|Dependency package that pulls in BCL, HttpClient, and a few other packages used by the Common package.
[Microsoft.WindowsAzure.Common.Tracing.Etw](http://www.nuget.org/packages/Microsoft.WindowsAzure.Common.Tracing.Etw/)|Exposes Windows Azure Libraries events via ETW (Event Tracing for Windows). ETW events can be captured by subscribing to Microsoft-WindowsAzure event source.
[Microsoft.WindowsAzure.Common.Tracing.Log4Net](http://www.nuget.org/packages/Microsoft.WindowsAzure.Common.Tracing.Log4Net/)|Exposes Windows Azure Libraries HTTP messaging via [Log4Net](http://logging.apache.org/log4net/), a popular logging component in the .NET community.