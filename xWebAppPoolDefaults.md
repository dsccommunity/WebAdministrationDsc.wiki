# xWebAppPoolDefaults

>[!IMPORTANT]
This resource has been renamed in the latest release, see [WebAppPoolDefaults](https://github.com/dsccommunity/WebAdministrationDsc/wiki/WebAppPoolDefaults). Bug fixes and new functionality will only be added to the renamed resource.

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' | `Yes` |
| **ManagedRuntimeVersion** | Write | String | applicationPools/applicationPoolDefaults/managedRuntimeVersion | ``, `v2.0`, `v4.0` |
| **IdentityType** | Write | String | applicationPools/applicationPoolDefaults/processModel/identityType | `ApplicationPoolIdentity`, `LocalService`, `LocalSystem`, `NetworkService` |

## Description

The `xWebAppPoolDefaults` DSC resource is used to...

## Requirements

* Target machine must be running Windows Server 2012 R2 or later.

## Known issues

All issues are not listed here, see [here for all open issues](https://github.com/dsccommunity/xWebAdministration/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+xWebAppPoolDefaults).

## Examples

### Example 1

An example of configuring the application pool default settings.
This examples show how to use xWebAppPoolDefaults for configuring the application pool default settings.
The resource is currently limited to configuring the managed runtime version and the identity used for the application pools.

```powershell
Configuration Sample_xWebAppPoolDefaults
{
    param
    (
        # Target nodes to apply the configuration
        [string[]]$NodeName = 'localhost'
    )

    # Import the module that defines custom resources
    Import-DscResource -Module xWebAdministration, PSDesiredStateConfiguration

    Node $NodeName
    {
        # Configures the application pool defaults.
        xWebAppPoolDefaults PoolDefaults
        {
            IsSingleInstance      = 'Yes'
            ManagedRuntimeVersion = 'v4.0'
            IdentityType          = 'ApplicationPoolIdentity'
        }
    }
}
```

