**IN BETA Not included in current release**

Schedoscope's has a development mode which assist you in testing views in a dev environment. The feature allows you mark a view for in development. If a materialize command addresses this particular view it will load its dependencies from a different enviroment or even cluster. In particular it will transform its dependencies using a [distcp transformation](https://github.com/ottogroup/schedoscope/wiki/DistCp-Transformation) copying data from a configured environment/ hadoop cluster.

## Usage

The development mode is enabled and configured via the `schedoscope.conf`. Check [Schedoscope Configuration](https://github.com/ottogroup/schedoscope/wiki/Configuring-Schedoscope) for more information. 
```
schedoscope {

  # ...

  #
  # Settings related to dev environment
  #

  development {

    #
    # Enables the development feature. Default is false.
    #
    enabled = true

    #
    # View under development i.e. the view which dependencies will be stubbed
    # by loading data from the prod environment. Default is "".
    #
    viewUrl = "schedoscope.example.osm.datamart/ShopProfiles"

    #
    # Adress of the production namenode. Default is "localhost:8020".
    #
    prodNameNode = "prod-hadoop:8020"

    #
    # The environment under prod. Default is "prod".
    #
    prodEnv = "prod"

    #
    # Hdfs root on prod. Default is "/hdp".
    #
    prodViewDataHdfsRoot = "/hdp"
  }

}
``` 
The `viewUrl` marks the view under development. The remaining settings help schedoscope to determine the location of views in the remote schedoscope instance you wan't to copy from. In principle you can copy these values from the  schedoscop.conf of the instance you wan't to get data from.

## Trigger distcp via ssh

In some cases the namenode of the production cluster is not accessible from the dev environment. In this case the distcp command can be executed via ssh. Provided the prod cluster has access to the namenodes of your dev cluster. At the moment all authentication is done via Kerberos including ssh. 

> **Note**: Ensure the target host for ssh is included in the known_hosts.

The feature can by enbled by extending the previous
configuration:

```
  development {
    
    ...

    #
    # Enables the usage of ssh to run the distcp on a remote machine. Default is false.
    #
    sshEnabled = true

    #
    # Ssh to this machine. Only needed if ssh is enabled. Default is "".
    #
    sshTarget = "remote-machine"
   
  }
```
> **Note**: The ssh command is executed by a shell transformation. Which by default has a concurrency of 1. To speed up the copy process you can increase this value.

