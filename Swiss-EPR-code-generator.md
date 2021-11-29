# Updating the Swiss EPR metadata

Note for other countries and other communities: You may create your own configuration and use the same code generator in order to have your metadata available as enumerations.

## Swiss EPR metadata

The Husky library provides enum classes, representing the current set of document metadata defined in the Federal Office of Public Health (FOPH) regulations for the Federal Act on the Electronic Patient Record (EPRO).

These enum classes can be found in the following packages:

* org.husky.common.ch.enums
* org.husky.communication.ch.enums

Information about the Swiss EPR metadata and the provided value set definitions can be found in German and French at

* EPRO regulations (see [https://www.bag.admin.ch/bag/de/home/gesetze-und-bewilligungen/gesetzgebung/gesetzgebung-mensch-gesundheit/gesetzgebung-elektronisches-patientendossier.html](https://www.bag.admin.ch/bag/de/home/gesetze-und-bewilligungen/gesetzgebung/gesetzgebung-mensch-gesundheit/gesetzgebung-elektronisches-patientendossier.html)), particularly Annex 3 (metadata)
* Metadata entry page (see [https://www.e-health-suisse.ch/technik-semantik/semantische-interoperabilitaet/metadaten.html](https://www.e-health-suisse.ch/technik-semantik/semantische-interoperabilitaet/metadaten.html))
* CH-EPR - Value Sets entry page (see [https://art-decor.org/art-decor/decor-valuesets--ch-epr-](https://art-decor.org/art-decor/decor-valuesets--ch-epr-))

## How-to update the enum classes

### Pre Step

1. Build Husky with Maven.
3. Build code-generator with Maven.

### Updating the enum classes

* Make sure you use the most current ValueSetPackage configuration (_SwissEprValueSetPackageConfig-YYYYMMDD.yaml_)
* Launch org.husky.codegenerator.SwissEprCodeGenerator as a Java application having the following args:

  \<javaSourceDir\>

  * javaSourceDir: The full path to the Husky project directory (e.g. D:/Java/husky)
* Check console output

### Post step

1. Build the Husky library.
2. Run the tests.
3. Commit the modifications.

## How-to configure the code generator for a next version of published metadata

The configuration files are YAML files and they are located at _code-generator/src/main/resources/valuesets_.

The configuration files describe themselves. Look at the commented lines (#comment).

The current and activated configuration file is defined by the attribute **SwissEprCodeGenerator.SWISS_EPR_VALUE_SET_PACKAGE_CONFIG**.

### Steps

1. Write a new configuration file based on the exiting ones
2. Set SWISS_EPR_VALUE_SET_PACKAGE_CONFIG to use the new configuration file
3. Update the enum classes as described before

### Notes

* The method **buildEnumName** in class _org.husky.valueset.model.ValueSet_ is used to derive the enum names. Some unwanted characters are already being cleaned up. In case of future naming issues, complement this method with the necessary rules.