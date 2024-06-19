## Medication: reiner Wirkstoff "Amoxicillin"

```json
{
    "resourceType": "Medication",
    "id": "internal_id_of_fhir_object_of_medication_amoxicilin",
    "meta": {
        "profile": [
            "https://www.medizininformatik-initiative.de/fhir/core/modul-medikation/StructureDefinition/Medication"
        ]
    },
    "code": {
        "coding": [{
                "system": "http://fhir.de/CodeSystem/bfarm/atc",
                "code": "J01CA04",
                "display": "Amoxicillin"
            }
        ]
    }
}
```
## (1) MedicationRequest: Amoxicillin 500mg 4x täglich (bzw. 1-1-1-1) für 7 Tage ab 1.5.24

Reiner Wirkstoff wird 4 Mal täglich in derselben Dosis verordnet immer zu den 3 Hauptmahlzeiten und vor dem Schlafengehen.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "Amoxicillin 500mg 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24",
        "route": {
            "coding": [{
                "code": "20053000",
                "system": "http://standardterms.eqdm.eu",
                "display": "Oral use"
            }, {
                "code": "26643006",
                "system": "http://snomed.info/sct",
                "display": "Oral route"
            }]
        },
        "timing": {
            "event": [
                "2021-12-21T11:41:00+01:00"
            ],
            "repeat": {
                "boundsDuration": {
                    "value": 7,
                    "unit": "Day",
                    "system": "http://unitsofmeasure.org",
                    "code": "d"
                },
                "frequency": 4,
                "period": 1,
                "periodUnit": "d",
                "when": ["CM", "CD", "CV", "HS"]
            }
        },
        "doseAndRate": {
            "type": "ordered",
            "doseQuantity": {
                "value": "500",
                "unit": "milligram",
                "system": "http://unitsofmeasure.org",
                "code": "mg"
            }
        }
    }]
}
```

## (2) MedicationRequest: Amoxicillin 500mg 4x täglich (2-1-1-1) für 7 Tage ab 1.5.24

Entspricht dem gleichen wie Beispiel (1) nur morgens die doppelte Dosis, zu allen anderen Zeiten weiterhin die einfache Dosis.

Um das Auszudrücken wird empfohlen, für alle Einzelgaben mit gleicher Dosis jeweils eine eigene dosageInstruction anzulegen, die sich nur in Verabreichungszeiten (*timing.repeat.when* oder *timing.repeat.timeOfDay*) und der Verabreichungsfrequenz (*timing.repeat.frequency*) sowie in der Dosismenge (*doseAndRate.doseQuantity.value*) unterscheiden.  

Beachte:        
* beide dosageInstruction haben die selbe sequence = 1, da sie zeitgleich ausgeführt werden

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500mg 3x täglich 1 Dosis (bzw. 0-1-1-1) für 7 Tage ab 1.5.24",
            "route": {
                "coding": [{
                        "code": "20053000",
                        "system": "http://standardterms.eqdm.eu",
                        "display": "Oral use"
                    }, {
                        "code": "26643006",
                        "system": "http://snomed.info/sct",
                        "display": "Oral route"
                    }
                ]
            },
            "timing": {
                "event": [
                    "2021-12-21T11:41:00+01:00"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 7,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 3,
                    "period": 1,
                    "periodUnit": "d",
                    "when": ["CD", "CV", "HS"]
                }
            },
            "doseAndRate": {
                "type": "ordered",
                "doseQuantity": {
                    "value": "500",
                    "unit": "milligram",
                    "system": "http://unitsofmeasure.org",
                    "code": "mg"
                }
            }
        }, {
            "sequence": 1,
            "text": "Amoxicillin 1000mg 1x täglich 1 Dosis (bzw. 1-0-0-0) für 7 Tage ab 1.5.24",
            "route": {
                "coding": [{
                        "code": "20053000",
                        "system": "http://standardterms.eqdm.eu",
                        "display": "Oral use"
                    }, {
                        "code": "26643006",
                        "system": "http://snomed.info/sct",
                        "display": "Oral route"
                    }
                ]
            },
            "timing": {
                "event": [
                    "2021-12-21T11:41:00+01:00"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 7,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d",
                    "when": ["CM"]
                }
            },
            "doseAndRate": {
                "type": "ordered",
                "doseQuantity": {
                    "value": "1000",
                    "unit": "milligram",
                    "system": "http://unitsofmeasure.org",
                    "code": "mg"
                }
            }
        }
    ]
}
```
## (3) MedicationRequest: Amoxicillin 1000mg 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24 und 500mg 4x täglich (1-1-1-1) für weitere 7 Tage (also ab dem 8.5.24) 

MedicationRequest die hintereinander ausgeführt werden sollen, ergeben sich durch die unterschiedliche Sequenz-Nummer.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 1000mg 4x täglich 1 Dosis (bzw. 1-1-1-1) für 7 Tage ab 1.5.24",
            "route": {
                "coding": [{
                        "code": "20053000",
                        "system": "http://standardterms.eqdm.eu",
                        "display": "Oral use"
                    }, {
                        "code": "26643006",
                        "system": "http://snomed.info/sct",
                        "display": "Oral route"
                    }
                ]
            },
            "timing": {
                "event": [
                    "2021-12-21T11:41:00+01:00"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 7,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 4,
                    "period": 1,
                    "periodUnit": "d",
                    "when": ["CM", "CD", "CV", "HS"]
                }
            },
            "doseAndRate": {
                "type": "ordered",
                "doseQuantity": {
                    "value": "1000",
                    "unit": "milligram",
                    "system": "http://unitsofmeasure.org",
                    "code": "mg"
                }
            }
        }, {
            "sequence": 2,
            "text": "Amoxicillin 500mg 1x täglich 1 Dosis (bzw. 1-1-1-1) für weitere 7 Tage",
            "route": {
                "coding": [{
                        "code": "20053000",
                        "system": "http://standardterms.eqdm.eu",
                        "display": "Oral use"
                    }, {
                        "code": "26643006",
                        "system": "http://snomed.info/sct",
                        "display": "Oral route"
                    }
                ]
            },
            "timing": {
                "event": [
                    "2021-12-21T11:41:00+01:00"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 7,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 4,
                    "period": 1,
                    "periodUnit": "d",
                    "when": ["CM", "CD", "CV", "HS"]
                }
            },
            "doseAndRate": {
                "type": "ordered",
                "doseQuantity": {
                    "value": "500",
                    "unit": "milligram",
                    "system": "http://unitsofmeasure.org",
                    "code": "mg"
                }
            }
        }
    ]
}
```