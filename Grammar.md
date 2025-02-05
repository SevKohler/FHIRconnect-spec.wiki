# 1 Basic grammar
Mappings are organized in three type of files. 
The **model mapping**, which is the vanilla mapping describing the transformation between an archetype and a un-profiled resource. 
This is the most basic form of mapping that is to be shared and maintained by the communities. 

**Extension mappings** are used to extend model mappings by adding, overwriting or appending mapping logic to the vanilla model mappings. This is required to map between templates and profiles. The model mappings act like a sustainable set of base mappings that can be extended for a given scope using extension mappings. Extension mappings act similar to a String Builder. 

**Context mappings** define the import of model mappings and extension mappings, what profile is transformed to which template and with what mapping file to start. There is one context file required for each profile and template mapped. From a developer perspective they act as an import and main. 

![](https://github.com/SevKohler/FHIRconnect/blob/main/graphics/FileStructure.drawio.png)

## The header
The header is contained in each FHIRconnect mapping file. It is standardized for both FHIRconnect and [OMOCL](https://github.com/SevKohler/OMOCL). 

An example of a model mapping header:

```YAML

engine: FHIRConnect/v0.0.1  # what grammar and version is used in this file
type: model  # the type of mapping: model, extension or context
metadata:
  name: ACTION.informed_consent.v0  #the name of the mapping 
  version: 0.0.1a # version of this particular mapping
spec: # schema specific to the FHIRConnect v0.0.1 engine
  system: FHIR  # What is mapped
  version: R4
  openEhrConfig:
    archetype: ACTION.informed_consent.v0 # what openEHR archetype is mapped in this model mapping
  fhirConfig:
    structureDefinition: http://hl7.org/fhir/StructureDefinition/Consent # to what FHIR structureDefinition this is mapped
```

An example of a extension mapping header:
```YAML
engine: FHIRConnect/v0.0.1
type: extension
metadata:
  name:  KDS_anatomical_location
  version: 0.0.1a # version of this particular mapping
spec: # schema specific to the FHIRConnect v0.0.1 engine
  system: FHIR
  version: R4
  extends: CLUSTER.anatomical_location.v1 # the name of the model mapping that is to be extended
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

Naming conventions are here the following:
Names of model mappings always start with the type of openEHR class (e.g. EVALUATION) and the full name and version. Sometimes it happens that two resources can be transformed into one archetype, in this case the name of the mapping is to be extended with what fhir type to what openEHR archetype 

* CLUSTER.medication.v2 (this maps medication-to-medication)

* CLUSTER.medication.v2.substance-to-medication (this does not map a FHIR medication but an FHIR substance)

This allows to separately call this archetype mappings for different use cases. 
The initial one created always stays as `CLUSTER.medication.v2` and is to be seen as the default. All future mappings created that also map to medication but from another FHIR input have to add a string to their name as described above. 
We deem the first mapping as the default one, furthermore we want to prevent dependency problems by renaming the file later on. 
For extension and context mapping names, there is no specific style guide since this is a project specific decision users have to take. 

## 2 Paths
In general mappings done in extension and model mappings always act with the idea that we can map two paths in openEHR and FHIR against each other. 
Pointing to source and result attributes happens with *paths*.
On the root level of a Model Mapping, paths are preceded with a context variable like `$resource` and `$archetype`.
Paths are always terminated with the node *before* the actual data type attribute,
i.e. pointing to the `DV_QUANTITY` container, rather than the `magnitude` attribute.

The following paths are defined in
- openEHR: Custom path, derived by simplifying the FLAT format and using the common separator (`.`)
  - Example: `"$openEhrArchetype.blood_pressure.any_event.systolic"`
- FHIR: Simple [FHIRPath](https://hl7.org/fhirpath/#path-selection) compatible selection paths
  - Example: `"$fhirResource.component.value"`

openEHR paths omit cardinality information to simplify the mapping data.
For instance, the following valid FLAT path `xyz.blood_pressure/any_event:0/systolic|magnitude`
will be simplified to `xyz.blood_pressure.any_event.systolic`.
This simplification makes use of having the modeling information (in form of Templates) available at runtime.
(Additionally, this example makes use of Data Type simplification, as explained in [Data Types](#data-types)).

The path element separator is always a single, simple `.`.

### Variables

Modeling variables/references are required to create reusable paths:

| Variable          | Description                                                                              |
|-------------------|------------------------------------------------------------------------------------------|
| `$resource`   | FHIR object at root, if Resource                                                         |
| `$fhirRoot`       | FHIR object at root, if no Resource                                                      |
| `$archetype`     | openEHR placeholder marking the beginning of the context's Archetype                     |
| `$openehrRoot`       | openEHR object at root, if no archetype                                                |
| `$composition`    | path of the composition                                                                  |
| `$reference`      | Helper to indicate a skipped path, due to a [Reference Mapping](#fhir-reference-mapping) or a manual mapping |

It is also possible to ask the implementation to provide further information from the execution context.
Here, the openEHR execution environment - with `$openEhrContext` as root and available with each of the following attached after a separator:

| openEHR Context | Description                 |
|-----------------|-----------------------------|
| `$ehr`          | EHR ID of request's context |

Context variables are meant to be of primitive type only, i.e. natively transformable to String, to avoid cross-type compatibility problems.
Additionally, due to overlapping data types (see [Data Types](#data-types)), context variables can only have non-overlapping types. Because they have no openEHR modeling information to infer the specific type from.

Future versions of this spec could reflect support for further data like: language, committer, subject and so on.

Terminologies and coding systems can be referenced by:

| System | Identifier |
|--------|------------|
| SNOMED | `$snomed`  |
| LOINC  | `$loinc`   |

Currently, no algorithmic difference is made by this choice. This information aids the authoring of the mappings only, as of now.
This will be needed for the advanced terminology support though (see [Future Work](#future-work)).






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


## manual mappings mention that people should use fhirConcept maps if possible

## composition layer and why it was not introduced

## duplicated reference + resource in a bundle will generate two compositions. 


## context start time and a bundle ofr resources see https://github.com/medblocks/openFHIR/issues/89