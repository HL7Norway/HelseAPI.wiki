# HelseAPI Encounter

## Mål

Lage en HelseAPI Encounter basert på
* [Basisprofiler R4](https://simplifier.net/guide/no-basis-entities-individuals/introduction) (Encounter finnes ikke per dags dato)
* [International Patient Summary (IPS)](http://hl7.org/fhir/uv/ips/2019Sep/index.html) (Encounter finnes ikke)
* [International Patient Access (IPA) - Encounter](https://build.fhir.org/ig/grahamegrieve/ipa-candidate/ipa-encounter.htm)
* [Argonaut Data Query](http://fhir.org/guides/argonaut/r2/index.html) (Encounter finnes ikke)
* [US Core](http://hl7.org/fhir/us/core/StructureDefinition-us-core-encounter.html)

### Foreløpig mapping

| Encounter       | IPS 0.1.0 | IPA 0.3.0 | US Core 3.1.0 | Argonaut DQ 1.0.2 | Basisprofil R4 | HelseAPI 0.? |
|-----------------|-----------|-----------|---------------|-------------------|----------------|--------------|
| identifier      | -         | -         | S 0..*        | -                 | -              | ?            |
| status          | -         | S 1..1    | S 1..1        | -                 | -              | ?            |
| class           | -         | S 1..1    | S 1..1        | -                 | -              | ?            |
| type            | -         | S 0..*    | S 1..*        | -                 | -              | ?            |
| subject         | -         | S 1..1    | S 1..1        | -                 | -              | ?            |
| participant     | -         | -         | S 0..*        | -                 | -              | ?            |
| period          | -         | S 0..1    | S 0..1        | -                 | -              | ?            |
| reasonCode      | -         | -         | S 0..1        | -                 | -              | ?            |
| hospitalization | -         | -         | S 0..1        | -                 | -              | ?            |
| location        | -         | -         | S 0..*        | -                 | -              | ?            |

**S** = *Must support*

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

