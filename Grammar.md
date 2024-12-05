# Basic grammar
Mappings are organized in three type of files. 
The **model mapping**, which is the vanilla mapping describing the transformation between an archetype and a un-profiled resource. 
This is the most basic form of mapping that is to be shared and maintained by the communities. 

**Extension mappings** are used to extend model mappings by adding, overwriting or appending mapping logic to the vanilla model mappings. This is required to map between templates and profiles. The model mappings act like a sustainable set of base mappings that can be extended for a given scope using extension mappings. Extension mappings act similar to a String Builder. 

**Context mappings** define the import of model mappings and extension mappings, and what profile is transformed to which template and with what mapping file to start. The assignment of what profile to which template is one context file per profile-to-template mapping. From a developer perspective they act as an import and main. 

![](https://github.com/SevKohler/FHIRconnect/blob/main/graphics/FileStructure.drawio.png)

## The header
The header is contained in each FHIRconnect mapping file. It is standardized for both FHIRconnect and [OMOCL](https://github.com/SevKohler/OMOCL). 

An example of a model mapping header:

```YAML
engine: FHIRConnect/v0.0.1 # what grammar and version is used in this file
type: model # the type of mapping: model, extension or context
metadata:
  name: EVALUATION.problem_diagnosis.v1 #the name of the mapping 
  version: 0.0.1a # the version of the mapping for maintainment
spec:  
  system: FHIR # What is mapped
  version: R4 # which version of FHIR is mapped
  openEhrConfig: 
    archetype: openEHR-EHR-EVALUATION.problem_diagnosis.v1 # what openEHR archetype is mapped in this model mapping
```

An example of a extension mapping header:
```YAML
type: extension
metadata:
  name:  KDS_lebensphase.v0
  version: 0.0.1a
spec: 
  system: FHIR
  version: R4
  extension: 
    extend: CLUSTER.lebensphase.v0 # the name of the model mapping that is to be extended
```

Example of a context mapping header:
```YAML
engine: FHIRConnect/v0.0.1
type: context
metadata:
  name:  KDS_diagnose.context
  version: 0.0.1a
spec: 
  system: FHIR
  version: R4
```

Naming conventions are here to following:
Names of model mappings always start with the type of openEHR class (e.g. EVALUATION) and the full name and version. Sometimes it happens that two resources can be transformed into one archetype, in this case the name of the mapping is to be extended with what fhir type to what openEHR archetype 

* CLUSTER.medication.v2 (this maps medication-to-medication)

* CLUSTER.medication.v2.substance-to-medication (this does not map a FHIR medication but an FHIR substance, to differ between both model mappings the string has to be added to the end)

This allows to separately call this archetype mappings for different use cases. 
The initial one created always stays as `CLUSTER.medication.v2` and is to be seen as the default. All future mappings created that also map to medication but from another FHIR input have to add a string to their name as described above. 
For extension and context mapping names, there is no specific style guide since this is a project specific decision users have to take. 
 
## Extensions 

## Context





always start the mapping with the mother element that can be iterated if its 0..* pointing to the corresponding openEHR 0..* !

FHIR has no composition equivalent so you always start at one profile and work from thereon. 
Which one and how to define ? 

DV_IDENTIFIER:
type, type
system + ¨::¨ + value, value 
assigner, assigner

Condition is always on the input NOT on the OUTPUT !
That is super important! 

## model context and extensions
extension: inclusive, exclusive
## Style guide:

camelcase, _, hierarchy mappings, composition mappings, then the rest. 


File names model = archetype
extension 
context with .context

## Cardinalities and repeating elements 

## Links and references

## Demographics
```YAML
  - name: "partyIdentifiedComposer"
    with:
      fhir: "$resourcePath.recorder"
      openehr: "$composition/composer" # map PARTY_IDENTIFIED, if ResourceType is PATIENT map PARTY_SELF.
      # Id is here the Patient/a1-23-213-21 so it can be easily re-tracked, please use internal ID.
      # also provide the identifier on top since its a list !
      # so 1x identifier + 1x resource id FHIR
      # type for the back mapping of the DV_IDENTIFIER is FHIRResource !

  - name: "asserter"
    with:
      fhir: "$resourcePath.asserter"
      openehr: "$composition/context/participations" # map reference to recorder
    participationsFunction: "asserter" # participations_mode this one has to be done in the mapping and cannot be mapped automatically.
      #https://specifications.openehr.org/releases/RM/Release-1.1.0/common.html#_participation_class
      # rest is similar to composer take Reference check if its not patient if not map identifier list to identifier list + add fhir resource
      # type for the back mapping of the DV_IDENTIFIER is FHIRResource

```
Add how this is mapped 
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


effective to time -> period start will be taken if its not specifically .end used. 


## COMPOSITION COMPOSER and EVENT_CONTEXT
composition/context/start_time will be set with mapping time if nothing is provided
after that entry level
then items
If composer is not set leave it empty, if not possible set FHIRconnect
If subject is not speicifed party_self

Set start_time, subject and composer automatically in engine