# Summary

You can configure a parallel export of view data to a Google BigQuery dataset by specifying an `exportTo()` clause with `BigQuery` in a view. Whenever the view performs its transformation successfully and materializes, Schedoscope triggers a mapreduce job that writes the view's data (i.e., the data of the Hive partition the view represents) to a table within the specified dataset. 

# Syntax

    def BigQuery(
        v: View,
        projectId: String = Schedoscope.settings.bigQueryExportProjectId,
        gcpKey: String = Schedoscope.settings.bigQueryExportGcpKey,
        gcpKeyFile: String = null,
        storageBucket: String = Schedoscope.settings.bigQueryExportStorageBucket,
        storageBucketFolderPrefix: String = Schedoscope.settings.storageBucketFolderPrefix,
        storageBucketRegion: String = Schedoscope.settings.bigQueryExportStorageBucketRegion,
        dataLocation: String = Schedoscope.settings.bigQueryExportDataLocation,
        numReducers: Int = Schedoscope.settings.jdbcExportNumReducers,
        proxyHost: String = Schedoscope.settings.bigQueryExportProxyHost,
        proxyPort: String = Schedoscope.settings.bigQueryExportProxyPort,
        isKerberized: Boolean = !Schedoscope.settings.kerberosPrincipal.isEmpty(),
        kerberosPrincipal: String = Schedoscope.settings.kerberosPrincipal,
        metastoreUri: String = Schedoscope.settings.metastoreUri,
        exportSalt: String = Schedoscope.settings.exportSalt)

# Description

For the `BigQuery` export to work you need a GCP user with at least
* write access to a GCP Cloud Storage bucket of your choice for storing temporary data blobs;
* permissions to create BigQuery datasets in a GCP project;
* permissions to create and drop tables within these datasets.

The BigQuery target dataset and table with carry the same name as the Hive database and table you are exporting,
respectively. The export will try to create a BigQuery table schema that closely matches the schema of the original Hive table. 

There are, however, limitations in BigQuery schema expressiveness:
* BigQuery cannot represent generic maps. Field of such type are mapped to string fields formatted like JSON maps;
* BigQuery cannot represent lists of lists. Field of such type are mapped to string fields formatted like JSON lists;
* BigQuery cannot represent lists of maps. Field of such type are mapped to string fields formatted like JSON lists with embedded map structures.

All other constructs should map naturally to BigQuery counterparts.

The export tries to do its best when it comes to mapping partition columns of views. BigQuery only supports temporal partitions by day. Hence, monthly and daily partitioned views are mapped to BigQuery daily partitions, choosing the first of a given month for monthly partitioned views.

As for other non-temporal partition columns, their values are mapped to table suffixes (ordered alphabetically according to column name, separated by underscores) so that you can at least make use of table wildcards in your BigTable queries for logical partition selection.

Should a view be exported more than once, the rows of previous exports are overwritten in the target table to avoid duplicates. Each target table gets an additional column `_USED_HCAT_FILTERS` which contains the parameter values of the exported view.

Here is a description the parameters you must or can pass to `Jdbc` exports:

- `v`: a reference to the view being exported, usually `this` (mandatory)
- `jdbcConnection`: the JDBC connection string to the target (mandatory). Please note that you have to add the JDBC driver's jar file tp the Schedoscope classpath. Schedoscope will automatically identify the jar file based on `jdbcConnection` and upload it into the cache of the export mapreduce job
- `dbUser`: the database user for accessing the target database. No authentication by default.
- `dbPass`: the database user's password. No authentication by default
- `distributionKey`: if the target database system supports the notion of distribution keys for table partitioning suchas ExaSolutions, you can pass the view field that provides the values for the distribution key here. By default, no distribution key is enabled.
- `exportSalt`: the salt to use for MD5-hashing of view fields and parameters marked with `isPrivacySensitive`. Defaults to the config setting `schedoscope.export.salt`.
- `storageEngine`: if your target database system supports different storage engines (e.g., MySQL) you can set the one to use here. By default, the standard storage engine of the target system is used
- `numReducers`: the number of reducers to use during the exports. This defines the parallelism of the export. Defaults to the config setting `schedoscope.export.jdbc.numberOfReducers` (i.e., 10)
- `commitSize`: The batch size to use by each reducer for inserting into its temp table. Defaults to the config setting `schedoscope.export.jdbc.insertBatchSize` (i.e., false)
- `isKerberized`: is this a kerberized cluster environment? Defaults to true, if `schedoscope.kerberos.principal` is set in the configuration
- `kerberosPrincipal`: the Kerberos principal to use in a Kerberos cluster enviroment. Defaults to `schedoscope.kerberos.principal` as set in the configuration
- `metastoreUri`: the connection URI to use for the Hive metastore. Defaults to `schedoscope.metastore.metastoreUri` as set in the configuration

 
# Example
    
    package test.export

    case class ClickWithJdbcExport(
      year: Parameter[String],
      month: Parameter[String],
      day: Parameter[String]) extends View
           with DailyParameterization {

      val id = fieldOf[String]
      val url = fieldOf[String]

      val stage= dependsOn(() => Stage(year, month, day))

      transformVia(
        () => HiveTransformation(
          insertInto(this, s"""SELECT id, url FROM ${stage().tableName} WHERE date_id='${dateId}'""")))

       // This will create a table named dev_test_export_click_with_jdbc_export in the MySQL database test_db
       // (assuming an environment named dev).
       // The columns of this table would be:
       // id text, url text, year text, month text, day text, date_id text, used_filter text
       exportTo(() => Jdbc(this, "jdbc:mysql://localhost:3306/test_db", "root", "root"))

    }
