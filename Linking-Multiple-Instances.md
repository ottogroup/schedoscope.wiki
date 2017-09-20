Schedoscope provides functionality to use views mantained by a different Schedoscope instance. This enables you run two (or more) instances independently where one Schedoscope relies on a view defined and transformed by a different instance.
We named these external dependencies.

## Prerequisites
The two schedoscope instances don't have to able to communicate with each other. They don't have to run at the same time. In effect they are almost independent from each other. They only synchronize via the hive metastore. So they only have to use the same metastore.

## Setup

There is no setup or configuration necessary on the foreign schedoscope instance. You only have to adapt the instance, which want'.

### 1. Include the foreign Schedoscope Library
To build on top of views of another schedoscope you first have to include the foreign schedoscope instance in your classpath/dependencies. This can be done by simply using maven or the built tool of your liking.

### 2. Enable the Feature in the schedoscope.conf. 
This section has be included in your schedoscope.conf.
```
external-dependencies {

  #
  # This setting allows you to use external dependencies and operate several schedoscope instances in conjunction.
  #

  enabled = true

  #
  # A list of prefixes of packages with internal views. Every package not starting with a string in this list
  # will be treated as external and can not be referenced from the client or used as dependency if not flagged as
  # external
  #

  home = ["${env}.datahub", "${env}.datamart"]

  #
  # Toggles checks whether internal views are used as external views and vice versa
  #

  checks = true
}
```

You have to include all internal packages in the list of the second option. Views which are declared outside of  these packages can only be used as external. In return Views inside these package can not be used as external. As long as you have the checks enabled schedoscope will notify you if you violate these rules.


## Usage

### Include an internal Dependency
```scala
case class Products(shopCode: Parameter[String],
                                year: Parameter[String],
                                month: Parameter[String],
                                day: Parameter[String]) extends View
  with PointOccurrence
  with JobMetadata
  with DailyParameterization {

  val shop = dependsOn(() => external(ExternalShop(shopCode)))

  val productId = fieldOf[String]
  val productName = fieldOf[String]

  transformVia(() =>
    HiveTransformation(insertInto(
      this,
      s"""SELECT * FROM ${shop().n}""")))
}
```

### Materialize a View with external Dependencies
The Process of Materializing



## Under the hood