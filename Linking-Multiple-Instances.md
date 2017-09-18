Schedoscope provides functionality to use views mantained by a different Schedoscope instance. This enables you run two (or more) instances independently where one Schedoscope relies on a view defined in a different instance.
We call these external dependencies.

## Prerequisites
The two schedoscope instances don't have to able to communicate with each other. They don't have to run at the same time. In effect they are almost independent from each other. They only synchronize via the hive metastore. So they only have to use the same metastore.

## Setup

> Note: There is no setup or configuration necessary on the foreign schedoscope instance. You only have edit your own instance.

### 1. Include the foreign Schedoscope library.
To build on top of views of another schedoscope you first have to include the foreign schedoscope instance in your classpath/dependencies. This can be done by simply using maven or the built tool of your liking.

### 2. Enable the feature in the schedoscope.conf. 
This section has be included in your schedoscope.conf. There are no 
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

  home = ["${env}.datahub"]

  #
  # Toggles checks whether internal views are used as external views and vice versa
  #

  checks = true
}
```

The second


3. You can now refer to the external View in schedoscope:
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

## Usage

## Under the hood