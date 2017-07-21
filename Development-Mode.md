Schedoscope's has a development mode which assist you in testing views on a dev cluster. The feature let's you mark a view for in development. If a materialize command addresses this particular view it load it's dependencies from a different enviroment or even cluster. In particular it will transform it's dependencies using a distcp transformation copying data from a configured environment/ hadoop cluster.

## Usage

The development mode is enabled and configured via the `schedoscope.conf`. Check [Schedoscope Configuration](https://github.com/ottogroup/schedoscope/wiki/Configuring-Schedoscope) for more information. 
```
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
``` 
The `viewUrl` marks the view to be under development. The remaining settings help schedoscope to determine the location of views in the schedoscope instance you wan't to copy from. In principle you can copy these values from the schedoscop.conf of the instance you wan't to get data from.

## Trigger distcp via ssh

In some cases the namenode of the production cluster is not accessabilarizoetj