# Summary

Schedoscope includes a way to leverage DistCp from within. The DistCp Transformation starts a DistCp. The transformation can be used to produce view data by copying files from diverse sources into a view's `fullPath`. As such, they are particularily suitable in the stage areas of a data warehouse.

# Syntax

    case class DistCpTransformation(v: View,
                                var sources: List[String],
                                var target: String,
                                deleteViewPath: Boolean = false,
                                config: Configuration = new Configuration())

# Description
The DistCp transformation copies source files and folders matching a GLOB pattern to a target path.
* `v`: The view using the transformation.

* `sources`: A list of source files / folders.

* `target`: Target `folder`.

* `deleteViewPath`: Deletes the `fullPath` of the view before copying.

* `config`: Configuration for the MapReduce job. Can be left at default for most cases.

For detailed information regarding DistCp check out the official documentation: [here](https://hadoop.apache.org/docs/current/hadoop-distcp/DistCp.html).

# Configuration

The behavior of DistCp is highly configurable. To expose all the available options Schedoscope includes the DistConfiguration class. The class expose the following options:

| Value        | Description           |
| ------------- |-------------  | 
| `sourcePaths`      | List of source paths. Setting this will overwrite the `sources` parameter of [[DistCpTransformation]].                 |
| `targetPath`     | Target path. Setting this will overwrite the `target` parameter of [[DistCpTransformation]].                               |
| `atomicCommit` | Enable atomic commit. Data will either be available at final target in a complete and consistent form, or not at all.      |
| `update` |  Set if source and target folder contents be sync'ed up. |
| `deleteMissing` | Delete the files existing in the dst but not in src. |
| `ignoreFailures` | Set if failures during copy be ignored. |
| `overwrite` | Overwrite folders/files at destination. |
| `skipCRC` | Whether to skip CRC checks between source and target paths. |
| `blocking` | Set if Disctp should run blocking or non-blocking |
| `useDiff` | <p> Use snapshot diff report between given two snapshots to identify the difference between source and target, and apply the diff to the target to make it in sync with source. <\p> <p>This option is valid only with [[syncFolder]] option and the following conditions should be satisfied.<\p> <p><ul> <li> Both the source and the target FileSystem must be DistributedFileSystem. <li> Two snapshots [[fromSnapshot]] and [[toSnapshot]] have been created on the source FS,
      and [[fromSnapshot]] is older than [[toSnapshot]]. <li> The target has the same snapshot [[fromSnapshot]]. No changes have been made
         on the target since [[fromSnapshot]] was created, thus [[fromSnapshot]] has the same content
          as the current state of the target.
         All the files/directories in the target are the same with source’s [[fromSnapshot]].
     </ul><p> |

     
    
  var useDiff = false

  /**
    * Use snapshot diff report between given two snapshots to identify what has been changed on the target
    * since the snapshot [[fromSnapshot]] was created on the target, and apply the diff reversely to the target,
    * and copy modified files from the source’s [[fromSnapshot]], to make the target the same as [[fromSnapshot]].
    *
    * This option is valid only with [[syncFolder]] option and the following conditions should be satisfied.
    * <p><ul>
    * <li> Both the source and the target FileSystem must be DistributedFileSystem. The source and the target can be
    *      two different clusters/paths, or they can be exactly the same cluster/path. In the latter case,
    *      modified files are copied from target’s <oldSnapshot> to target’s current state).
    * <li> Two snapshots <newSnapshot> and <oldSnapshot> have been created on the target FS,
    *      and <oldSnapshot> is older than <newSnapshot>. No change has been made on target
    *      since <newSnapshot> was created on the target.
    * <li> The source has the same snapshot <oldSnapshot>, which has the same content as the <oldSnapshot> on the target.
    *      All the files/directories in the target’s <oldSnapshot> are the same with source’s <oldSnapshot>.
    * </ul><p>
    */
  var useRdiff = false

  /**
    * Set the number of threads to use for listStatus. We allow max 40
    * threads. Setting numThreads to zero signify we should use the value
    * from conf properties.
    */
  var numListstatusThreads: Int = 0

  /**
    * Set the max number of maps to use for copy
    */
  var maxMaps: Int = DistCpConstants.DEFAULT_MAPS

  /**
    *   Specify bandwidth per map, in MB/second.
    */
  var mapBandwidth: Int = DistCpConstants.DEFAULT_BANDWIDTH_MB

  /**
    * Set the SSL configuration file path to use with hftps:// (local path)
    */
  var sslConfigurationFile: String = _

  /**
    * Set the copy strategy to use. Should map to a strategy implementation
    * in distp-default.xml
    */
  var copyStrategy = DistCpConstants.UNIFORMSIZE

  /**
    *  A set of file attributes that need to be preserved.
    */
  var preserveStatus: Set[FileAttribute] = Set()

  /**
    * Indicate that raw.* xattrs should be preserved
    */
  var preserveRawXattrs: Boolean = _

  /**
    * Set the tmp folder for atomic commit.
    */
  var atomicWorkPath: Path = _

  /**
    * Set the log path where distcp output logs are stored
    * Uses JobStagingDir/_logs by default.
    */
  var logPath: Path = _

  /**
    * File containing list of source paths. This will overwrite [[sourcePaths]].
    */
  var sourceFileListing: Path = _

  /**
    * The path to a list of patterns to exclude from copy.
    */
  var filtersFile: String = _

  /**
    * Set if we want to append new data to target files. This is valid only with
    * [[syncFolder]] option and CRC is not skipped.
    */
  var append = false

  /**
    * Set the old snapshot folder for [[useDiff]]/[[useRdiff]]
    */
  var fromSnapshot: String = _

  /**
    * Set the new snapshot folder for [[useDiff]]/[[useRdiff]]
    */
  var toSnapshot: String = _

# Helpers

None  into a view's `fullPath` (i.e., the partition folder in HDFS).

* `from`: The source file or resource files to copy. When given a file path or file pattern, the source is interpreted as an HDFS path. If given a `file://` URL, the source is interpreted as local file system path. If given a `classpath://`, the source is interpreted as a classpath resource. The latter is useful if you want to create source-code managed configuration and lookup tables in Hive.

* `toView`: The files are copied to the `fullPath` of `toView`.

* `recursive`: Copy folders recursively or not. Defaults to `true`.

# Examples

An example of a stage NoOp view expecting to get its data delivered by an external ETL process:

    case class Productfeed(
      year: Parameter[String],
      month: Parameter[String],
      day: Parameter[String]) extends View
      with DailyParameterization {

      val productId = fieldOf[String]
      val productName = fieldOf[String]
      val productPrice = fieldOf[Double]
      
      comment("Raw product master data")
      
      storedAs(TextFile(fieldTerminator = "|", lineTerminator = "\\n"))
    }

Note that it defines the storage format as a `|` delimited CSV text file.

# Packaging and Deployment

NoOp transformations are self-contained, so there are no packaging and deployment aspects to consider.

# Change detection

//flump?
NoOp transformations have no changeable logic. As a consequence, Schedoscope will not detect any changes to NoOp views and not automatically schedule rematerialization. If you want to rematerialize a NoOp view -- for example, because an external ETL job copied corrected raw data files after the view has already been materialized -- you need to explicitly invalidate the view.