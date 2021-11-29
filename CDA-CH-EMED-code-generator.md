# CDA-CH-EMED Code Generator

It is the main objective of this feature to generate Java code for a given ART-DECOR Document Template. ART-DECOR Document Templates are part of content profiles, such as IHE content profiles, Swiss exchange formats or Austrian implementation guides.

For more information about the underlying concept, see: [ART-DECOR to Java: Concept for the implementation and API specification](https://www.medshare.net/fileadmin/downloads/publikationen/20190708_eHC_ART-DECOR2Java_Concept_V1.0_Approved.pdf).

**Note**: Currently the mentioned Swiss exchange format examples are done correctly and are approved. If you create other document templates, the current release cannot guarantee that all circumstances are handled correctly. In case of exceptions, feel free to contribute.

## Swiss exchange formats

In Switzerland, content profiles are known as exchange format. The eHealth Connector provides java packages, representing Swiss exchange formats that base on HL7 CDA R2. Some of them are defined in the Federal Office of Public Health (FOPH) regulations for the Federal Act on the Electronic Patient Record (EPRO).

Currently, the only CDA-based exchange format is CDA-CH-EMED:

* CDA-CH-EMED - Swiss eMedication, draft version V0.96.1 of May 18, 2020: 
  * Module: _husky-emed-cda_
  * Generated Java classes: _org.husky.emed.cda.generated.artdecor_
  * Generated Java enums: _org.husky.emed.cda.generated.artdecor.enums_

The Swiss exchange formats are modelled in ART-DECOR and fully documented in English:

* [Swiss ART-DECOR Governance Group](https://art-decor.org/art-decor/decor-governance-group--?id=2.16.756.5.30.1.127)


More information about the Swiss exchange formats can be found in German and French at:

* [EPRO regulations](https://www.bag.admin.ch/bag/de/home/gesetze-und-bewilligungen/gesetzgebung/gesetzgebung-mensch-gesundheit/gesetzgebung-elektronisches-patientendossier.html), particularly Annex 3 (metadata)
* [Exchange formats](http://e-health-wiki.ch/)
* [Exchange formats on eHealth Suisse](https://www.e-health-suisse.ch/technik-semantik/semantische-interoperabilitaet/austauschformate.html)

## How-to generate Java code for the CDA-CH-EMED profile

### Pre Step

1. Build the Husky library with Maven
3. Build the code-generator with Maven
4. Select or create a content profile configuration (see below for more details)

### Generating the Java classes

* Launch org.husky.codegenerator.CdaChEmedCodeGenerator as a Java application having the following args:
  \<javaSourceDir\>

  * javaSourceDir: The full path to the Husky project directory (e.g. D:/Java/husky)
* Check console output

### Post step

1. Build the Husky library.
2. Run the tests.
3. Commit the modifications.

### How-to configure the code generator for a content profile

The content profile configuration files are YAML files and they are located at _code-generator/src/main/resources/cda/ContentProfilePackageConfigCdaChEmedVXXX.yml_.

The configuration files describe themselves. Look at the commented lines (#comment).