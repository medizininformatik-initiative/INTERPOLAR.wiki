## Einmalige Verordnung, wirkstofffokussiert

```json
{
 "resourceType": "Medication",
    "id": "internal_id_of_fhir_object_of_medication_amoxicilin",
    "meta": {
        "profile":  [
            "https://www.medizininformatik-initiative.de/fhir/core/modul-medikation/StructureDefinition/Medication"
        ]
    },
    "code": {
        "coding":  [
            {
                "system": "http://fhir.de/CodeSystem/bfarm/atc",
                "code": "J01CA04",
                "display": "Amoxicillin"
            }
        ]
    }
}
```

```json
{
"resourceType": "MedicationRequest",
"medicationReference": {
    "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicilin"
},
"status": "active",
"intent": "order",
"dosageInstruction": [{
        "sequence": 1,
        "text" : "Amoxicilin 1000mg 4x täglich (bzw. 1-1-1-1) für 7 Tage ab 1.5.24",
        "route" : {
            "coding": [
                 {
                  "code": "20053000",
                  "system": "http://standardterms.eqdm.eu",
                  "display": "Oral use"
                 },
                 {
                  "system": "http://snomed.info/sct",
                  "code": "XXX",
                  "display": "Oral use"
                 },
                ],
                },
        "timing": {
            "event": {
                "2021-12-21T11:41:00+01:00"
                },
            "repeat" : {
                    "boundsDuration" : {
                        "value" : "7",
                        "comparator": "",
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d",
                     },
                "duration": "7",
                "durationUnit": "d",
                "frequency" : 4,
                "period": 1,
                "periodUnit": "d",
                "when" : ["CM", "CD","CV","HS"],
                },
            },
        "doseAndRate": {
            "type" : "ordered",
            "doseQuantity" :
                {
                 "value": "1000",
                 "unit" : "milligram",
                 "system" : "http://unitsofmeasure.org",
                 "code" : "mg"
                }
            }
    }]
}
```