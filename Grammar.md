## Basic grammar

always start the mapping with the mother element that can be iterated if its 0..* pointing to the corresponding openEHR 0..* !

FHIR has no composition equivalent so you always start at one profile and work from thereon. 
Which one and how to define ? 

DV_IDENTIFIER:
type, type
system + ¨::¨ + value, value 
assigner, assigner
## model context and extensions
extension: inclusive, exclusive

## Cardinalities and repeating elements 

## Links and references

## Pathing
Path parts are like iterations 
```YAML
  - name: "diagnose" 
    extension: "add"
    with:
      fhir: "$resourcePath.diagnosis" #iterate diagnosis in this case
      openEHR: "$reference"
      type: "NONE"
      followedBy:
        mapping:
        - name: "referencedDiagnose" # condition reference
          with:
            fhir: "condition"
            openEHR: "$reference"
          reference:
            resourceType: "Condition"
            mappings:
              - name: "referencedDiagnose"
                with:
                  fhir: "$fhirRoot"
                  openehr: "$archetypePath/content[openEHR-EHR-EVALUATION.problem_diagnosis.v1]/data[at0001]/links"
                  type: "REFERENCED_MAPPING"
                  openehrLink:
                    meaning: "link to the diagnosis composition"
                    type: "diagnose"
        - name: "archetype" # use fields etc. CANT reuse cluster mappings since this is not a clear condition to problem dia mapping
          with:
            fhir: "diagnosis.condition.code"
            openEHR: "/content[openEHR-EHR-EVALUATION.problem_diagnosis.v1]/data[at0001]/items[at0002]"
```

## naming conventions
File names model = archetype
extension 
context with .context


effective to time -> period start will be taken if its not specifically .end used. 