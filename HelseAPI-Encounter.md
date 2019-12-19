# HelseAPI Encounter

KLADD!

## Mål

Lage en HelseAPI Encounter basert på
* [Basisprofiler R4](https://simplifier.net/guide/no-basis-entities-individuals/introduction) (Encounter finnes ikke per dags dato)
* [International Patient Summary (IPS)](http://hl7.org/fhir/uv/ips/2019Sep/index.html) (Encounter finnes ikke)
* [International Patient Access (IPA) - Encounter](https://build.fhir.org/ig/grahamegrieve/ipa-candidate/ipa-encounter.htm)
* [Argonaut Data Query](http://fhir.org/guides/argonaut/r2/index.html) (Encounter finnes ikke)

### Foreløpig mapping av krav

| ﻿Encounter | IPS 0.1.0 | IPA 0.3.0 | Argonaut DQ 1.0.2 | Basisprofil R4 | HelseAPI 0.1 |
|-----------|-----------|-----------|-------------------|----------------|--------------|
| status    | n/a       | S 1..1    | n/a               | n/a            | ?            |
| class     | n/a       | S 1..1    | n/a               | n/a            | ?            |
| subject   | n/a       | S 1..1    | n/a               | n/a            | ?            |
| type      | n/a       | S 0..*    | n/a               | n/a            | ?            |
| period    | n/a       | S 0..1    | n/a               | n/a            | ?            |

## Kladding

https://github.com/HL7Norway/HelseAPI/blob/IPA/StructureDefinition/StructureDefinition-ipa-encounter.json (IPA-branch)

## Obligatorisk

* status
* class
* subject

## Must support

* type
* period
* ?
* ?
* ?

