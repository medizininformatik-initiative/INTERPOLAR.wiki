## Medication: reiner Wirkstoff "Amoxicillin" mit mg-Dosierung

Wir geben für einen Wirkstoff explizit an: 1mg aktive Bestandteil (Wirkbestandteil) sind in 1mg Stoff enthalten.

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
    },
    "ingredient":  [
        {
            "isActive": true,
            "itemCodeableConcept": {
                "coding":  [
                    {
                        "code": "8935",
                        "system": "http://fhir.de/CodeSystem/ask",
                        "display": "Amoxicillin"
                    },
                    {
                        "code": "9EM05410Q9",
                        "system": "http://fdasis.nlm.nih.gov",
                        "display": "Amoxicillin"
                    }
                ]
            },
            "strength": {
                "numerator": {
                    "value": 1,
                    "code": "mg",
                    "system": "http://unitsofmeasure.org",
                    "unit": "milligram"
                },
                "denominator": {
                    "value": 1,
                    "code": "mg",
                    "system": "http://unitsofmeasure.org",
                    "unit": "milligram"
                }
            }
        }
    ]
}
```

#TODO: Kodierung des Wirkstoffs mit seinen Ingredients. Unser Vorschlag ist die explizite Angabe innerhalb der Medikation als Ingredient.

## 1. Amoxicilin 500 mg verordnet am 25.4.24 um 14:37:41 Uhr für eine einmalige sofortige Gabe
dosageInstruction.timing.event entspricht in diesem Fall dem Zeitpunkt von 'authoredOn'. Weil in der MedicationRequest kein explizites Datum für die Gabe angegeben wurde.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "authoredOn": "2024-04-25T14:37:41+01:00",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "Amoxicilin 500 mg verordnet am 25.4.24 um 14:37:41 Uhr für eine einmalige sofortige Gabe",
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
                "2024-04-25T14:37:41+01:00"
            ]},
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

## 2. Amoxicilin 500 mg verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens
```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "authoredOn": "2024-04-25T14:37:41+01:00",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "Amoxicilin 500 mg verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens",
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
                "2024-04-26"
            ],
            "repeat": {
                "count": 1,
                "when": ["CM"]
            }},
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

## 3. Amoxicilin 500 mg verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens
```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "authoredOn": "2024-04-25T14:37:41+01:00",
    "dosageInstruction": [{
        "sequence": 1,
        "asNeeded": "True",
        "text": "Amoxicilin 500 mg verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens",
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
                "2024-04-26"
            ],
            "repeat": {
                "count": 1,
                "when": ["CM"]
            }},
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

## 4. MedicationRequest: Amoxicillin 500 mg 4x täglich (bzw. 1-1-1-1) für 7 Tage ab 1.5.24

### Variante 1

Reiner Wirkstoff 500 mg wird 4 Mal täglich in derselben Dosis verordnet immer zu den 3 Hauptmahlzeiten und vor dem Schlafengehen.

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
        "text": "Amoxicillin 500 mg 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24",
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
                "2024-05-01T06:00:00+01:00"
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

### Variante 2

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
        "text": "Amoxicillin 500 mg 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24",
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
            "repeat": {
                "boundsPeriod": {
                    "start": "2024-05-01T06:00:00+01:00",
                    "end": "2024-05-08T06:00:00+01:00",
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

## 5. MedicationRequest: Amoxicillin 1000 mg 1x täglich 1 Dosis (bzw. 1-0-0-0)und Amoxicillin 500 mg 3x täglich (bzw. 0-1-1-1) für 7 Tage ab 1.5.24

Entspricht dem gleichen wie Beispiel (1) nur morgens die doppelte Dosis, zu allen anderen Zeiten weiterhin die einfache Dosis.

Um das Auszudrücken wird empfohlen, für alle Einzelgaben mit gleicher Dosis eine dosageInstruction anzulegen, die sich nur in Verabreichungszeiten (*timing.repeat.when* oder *timing.repeat.timeOfDay*) und der Verabreichungsfrequenz (*timing.repeat.frequency*) sowie in der Dosismenge (*doseAndRate.doseQuantity.value*) unterscheiden.  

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
            "sequence": 1, // Diese dosageInstruction wird mit allen anderen dosageInstruction der Sequenz 1 (sequence = 1) parallel ausgeführt
            "text": "Amoxicillin 500 mg 3x täglich (bzw. 0-1-1-1) für 7 Tage ab 1.5.24",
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
            "text": "Amoxicillin 1000 mg 1x täglich 1 Dosis (bzw. 1-0-0-0) für 7 Tage ab 1.5.24",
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
## 6. MedicationRequest: Amoxicillin 1000mg 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24 und 500mg 4x täglich (1-1-1-1) für weitere 7 Tage (also ab dem 8.5.24) 

MedicationRequest die hintereinander ausgeführt werden sollen, ergeben sich durch die aufsteigende Sequenz-Nummer (dosageInstruction.sequence).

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
                    "when": ["CM", "CD", "CV", "HS"] // if "when" is defined, we assume that 'frequency', 'period' and 'periodunit' are neglectable.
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
## 7. Amoxicilin 500mg 1-0-0-0 ab 1.5.24 für 7 Tage, danach 3 Tage auf 0 gesetzt, und danach 2-0-1-0 für weitere 10 Tage, verordnet am 25.4.24

Diese Pausierung ist von vornherein geplant in dem Dosierschema. Hier beginnt die erste Dosisintervall vom 1.5. bis zum 8.5. und dann beginnt das zweite Dosisintervall vom 11.5. für 10 Tage.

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
            "text": "Amoxicillin 500mg 1x täglich (1-0-0-0) für 7 Tage ab 1.5.24",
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
                    "2024-05-01"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 7,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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
        },{
            "sequence": 2,
            "text": "Amoxicillin 1000mg 1x täglich am Morgen für 10 Tage",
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
                    "2024-05-11"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 10,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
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
        },{
            "sequence": 2,
            "text": "Amoxicillin 500mg 1x täglich am Abend für 10 Tage",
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
                    "2024-05-11"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 10,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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
        },
    ]
}
```

## 8. Amoxicilin 500 mg 1-0-0-0 ab 1.5.24 für 21 Tage, danach 7 Tage pausiert. Wiederhole dieses Schema 6 mal.

### Variante 1 (deprecated) Medication Request (6x wiederholend) verweist auf 1 MedicationRequest m. Dosierschema
- "deprecated": unklar, ob count = 6 auf basedOn referenziert

```json

{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "basedOn": {
        "reference": "MedicationRequest/internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin"
    },
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "6 x Amoxicillin 500mg täglich für 21 Tage und danach 7 Tage Pause ab 1.5.24",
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
                    "2024-05-01"
                ],
                "count": "6"
            }
        }]
}

{
    "resourceType": "MedicationRequest",
    "id" : "internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500mg 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "2024-05-01"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 21,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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
        },{
            "sequence": 2,
            "text": "Amoxicillin 7 Tage auf 0 (implizite Pause)",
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
                "repeat": {
                    "boundsDuration": {
                        "value": 7,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "period" : "1",
                    "periodUnit" : "d",
                }
            },
            "doseAndRate": {
                "type": "ordered",
                "doseQuantity": {
                    "value": "0",
                    "unit": "milligram",
                    "system": "http://unitsofmeasure.org",
                    "code": "mg"
                }
            }
        }]
        }
```

### Variante 2: Mehrere MedRequests hintereinander
- mit Status aktiv und Status paused

```json
{
    "resourceType": "MedicationRequest",
    "id" : "internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500mg 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                "repeat": {
                    "boundsPeriod": {
                        "start": "2024-05-01",
                        "end": "2024-05-22",
                    },
                    "when": ["CM"]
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
    },
    ...
    {
    "resourceType": "MedicationRequest",
    "id" : "internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500mg 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "2024-05-01"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 21,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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

### Variante 3: Laufende Sequenz an DosageInstructions
- 6x hintereinander laufend

```json

{
    "resourceType": "MedicationRequest",
    "id" : "internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin",
    "medicationReference": {
        "reference": "Medication/internal_id_of_fhir_object_of_medication_amoxicillin"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500mg 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "2024-05-01" // wird für jede Sequenz 28 Tage hochgezählt
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 21,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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
        },{
            "sequence": 2,
            "text": "Amoxicillin 500mg 21 Tage 1x täglich (1-0-0-0) ab 28.5.24",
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
                    "2024-05-29"
                ],
                "repeat": {
                    "boundsDuration": { //Alternative als boundPeriod
                        "value": 21,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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
        },
        ...
        {
            "sequence": 6,
            "text": "Amoxicillin 500mg 21 Tage 1x täglich (1-0-0-0) ab 22.10.24",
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
                    "2024-10-22"
                ],
                "repeat": {
                    "boundsDuration": {
                        "value": 21,
                        "unit": "Day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "when": ["CM"]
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




**Todo**:

## 9. Amoxicilin 1-0-0-0 ab 1.5.24 für mindestens 7 Tage und maximal 10 Tage, verordnet am 25.4.24

## 10. Amoxicilin 1-0-0-0 ab 1.5.24 für 21 Tage, danach 7 Tage pausiert, verordnet am 25.4.24. Dieses Dosierschema wiederholt sich 6 mal.

## 11. Amoxicilin 1-0-0-0 ab 1.5.24 als Dauermedikation wird am 10.5.24 ausgesetzt / gestoppt.

Vorschlag für Med.-Request-Verlinkung
---
- Start und Stopp der Medikationsverordnung
- Pausierungen
- Status-Change
- Verlinkung auf Prior-Description
---
## 12. Amoxicilin 1-0-0-0 ab 1.5.24 als Dauermedikation wird am 10.5.24 ausgesetzt / gestoppt.
