## Medication: Tablette "Amoxicillin" aus einer 10 Filmtabletten Packung von 1 A Pharma

```json
{
    "resourceType": "Medication",
    "id": "medication-amoxi-500-tablet",
    "meta": {
        "profile":  [
            "https://www.medizininformatik-initiative.de/fhir/core/modul-medikation/StructureDefinition/Medication"
        ]
    },
    "code": {
        "coding":  [
            {
                "code": "03410891",
                "system": "http://fhir.de/CodeSystem/ifa/pzn",
                "display": "Amoxi 500 - 1 A Pharma® 10 Filmtbl. N1"
            },
            {
                "system": "http://fhir.de/CodeSystem/bfarm/atc",
                "code": "J01CA04",
                "display": "Amoxicillin"
            }
        ]
    },
    "form": {
        "coding":  [
            {
                "code": "10219000",
                "system": "http://standardterms.edqm.eu",
                "display": "Tablet"
            }
        ]
    },
    "amount": {
        "numerator": {
            "value": 10,
            "code": "10219000",
            "system": "http://standardterms.edqm.eu",
            "unit": "Tablet"
        },
        "denominator": {
            "value": 1,
            "code": "1",
            "system": "http://unitsofmeasure.org",
            "unit": "Package"
        }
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
                    }
                ]
            },
            "strength": {
                "numerator": {
                    "value": 500,
                    "code": "mg",
                    "system": "http://unitsofmeasure.org",
                    "unit": "milligram"
                },
                "denominator": {
                    "value": 1,
                    "code": "10219000",
                    "system": "http://standardterms.edqm.eu",
                    "unit": "Tablet"
                }
            }
        }
    ]
}
```

## 1. Amoxicilin 1 Tabl verordnet am 25.4.24 um 14:37:41 Uhr für eine einmalige sofortige Gabe
dosageInstruction.timing.event entspricht in diesem Fall dem Zeitpunkt von 'authoredOn'. Weil in der MedicationRequest kein explizites Datum für die Gabe angegeben wurde.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "authoredOn": "2024-04-25T14:37:41+01:00",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "Amoxicilin 1 Tablette verordnet am 25.4.24 um 14:37:41 Uhr für eine einmalige sofortige Gabe",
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
                "value": "1",
                "unit": "Tablet",
                "system": "http://standardterms.edqm.eu",
                "code": "10219000"
            }
        }
    }]
}
```

## 2. Amoxicilin 1 Tablette verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens
```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "authoredOn": "2024-04-25T14:37:41+01:00",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "Amoxicilin 1 Tablette verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens",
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
                "value": "1",
                "unit": "Tablet",
                "system": "http://standardterms.edqm.eu",
                "code": "10219000"
            }
        }
    }]
}
```

## 3. Amoxicilin 1 Tablette verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens
```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "authoredOn": "2024-04-25T14:37:41+01:00",
    "dosageInstruction": [{
        "sequence": 1,
        "asNeeded": "True",
        "text": "Amoxicilin 1 Tablette verordnet am 25.4.24 um 14:37:41 Uhr einmalige Gabe am nächsten Tag morgens",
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
                "value": "1",
                "unit": "Tablet",
                "system": "http://standardterms.edqm.eu",
                "code": "10219000"
            }
        }
    }]
}
```

## 4. MedicationRequest: Amoxicillin 1 Tablette 4x täglich (bzw. 1-1-1-1) für 7 Tage ab 1.5.24

### Variante 1

1 Tablette Amoxicilin 500 wird 4 Mal täglich in derselben Dosis verordnet immer zu den 3 Hauptmahlzeiten und vor dem Schlafengehen.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "Amoxicillin 1 Tablette 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24",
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
                "value": "1",
                "unit": "Tablet",
                "system": "http://standardterms.edqm.eu",
                "code": "10219000"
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
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
        "sequence": 1,
        "text": "1 Tablette Amoxicilin 500 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24",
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
                "value": "1",
                "unit": "Tablet",
                "system": "http://standardterms.edqm.eu",
                "code": "10219000"
            }
        }
    }]
}
```

## 5. MedicationRequest: 2 Tabletten Amoxicillin 500 1x täglich 1 Dosis (bzw. 1-0-0-0) und 1 Tablette Amoxicillin 500 3x täglich (bzw. 0-1-1-1) für 7 Tage ab 1.5.24

Entspricht dem gleichen wie Beispiel (1) nur morgens die doppelte Dosis, zu allen anderen Zeiten weiterhin die einfache Dosis.

Um das Auszudrücken wird empfohlen, für alle Einzelgaben mit gleicher Dosis eine dosageInstruction anzulegen, die sich nur in Verabreichungszeiten (*timing.repeat.when* oder *timing.repeat.timeOfDay*) und der Verabreichungsfrequenz (*timing.repeat.frequency*) sowie in der Dosismenge (*doseAndRate.doseQuantity.value*) unterscheiden.  

Beachte:        
* beide dosageInstruction haben die selbe sequence = 1, da sie zeitgleich ausgeführt werden

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1, // Diese dosageInstruction wird mit allen anderen dosageInstruction der Sequenz 1 (sequence = 1) parallel ausgeführt
            "text": "1 Tablette Amoxicillin 500 3x täglich (bzw. 0-1-1-1) für 7 Tage ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }, {
            "sequence": 1,
            "text": "2 Tabletten Amoxicillin 500 1x täglich 1 Dosis (bzw. 1-0-0-0) für 7 Tage ab 1.5.24",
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
                    "value": "2",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }
    ]
}
```

Hinweis: Sollte eine die Verordnung lauten 1 Tablette Amoxi 500 morgens und 1 Tablette Amoxi 1000 abends, dann sollte es hierfür zwei Verordnungen (MedicationRequest) mit der Referenz auf das jeweilige Arzneimittel geben.

## 6. MedicationRequest: 2 Tabletten Amoxicillin 500 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24 und 1 Tablette Amoxicilin 500 4x täglich (1-1-1-1) für weitere 7 Tage (also ab dem 8.5.24) 

MedicationRequest die hintereinander ausgeführt werden sollen, ergeben sich durch die aufsteigende Sequenz-Nummer (dosageInstruction.sequence).

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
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
                    "value": "2",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }, {
            "sequence": 2,
            "text": "1 Tablette Amoxicillin 500 1x täglich 1 Dosis (bzw. 1-1-1-1) für weitere 7 Tage",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }
    ]
}
```
## 7. Amoxicilin 500 1-0-0-0 ab 1.5.24 für 7 Tage, danach 3 Tage auf 0 gesetzt, und danach 2-0-1-0 für weitere 10 Tage, verordnet am 25.4.24

Diese Pausierung ist von vornherein geplant in dem Dosierschema. Hier beginnt die erste Dosisintervall vom 1.5. bis zum 8.5. und dann beginnt das zweite Dosisintervall vom 11.5. für 10 Tage.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500 1x täglich (1-0-0-0) für 7 Tage ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        },{
            "sequence": 2,
            "text": "2 Tabletten Amoxicillin 500 1x täglich am Morgen für 10 Tage",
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
                    "value": "2",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        },
    ]
}
```

## 8. Amoxicilin 500 1-0-0-0 ab 1.5.24 für 21 Tage, danach 7 Tage pausiert. Wiederhole dieses Schema 6 mal.

### Variante 1 (deprecated) Medication Request (6x wiederholend) verweist auf 1 MedicationRequest m. Dosierschema
- "deprecated": unklar, ob count = 6 auf basedOn referenziert

```json

{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "basedOn": {
        "reference": "MedicationRequest/internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin"
    },
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "6 x Amoxicillin 500 täglich für 21 Tage und danach 7 Tage Pause ab 1.5.24",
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
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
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
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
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
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }]
    },
    ...
    {
    "resourceType": "MedicationRequest",
    "id" : "internal_id_of_fhir_object_of_medicationrequest_schema_amoxicillin",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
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
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "Amoxicillin 500 21 Tage 1x täglich (1-0-0-0) ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        },{
            "sequence": 2,
            "text": "Amoxicillin 500 21 Tage 1x täglich (1-0-0-0) ab 28.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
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


## (2) MedicationRequest: 1 Tablette Amoxicillin 500 4x täglich (2-1-1-1) für 7 Tage ab 1.5.24

Entspricht dem gleichen wie Beispiel (1) nur morgens die doppelte Dosis, zu allen anderen Zeiten weiterhin die einfache Dosis.

Um das Auszudrücken wird empfohlen, für alle Einzelgaben mit gleicher Dosis jeweils eine eigene dosageInstruction anzulegen, die sich nur in Verabreichungszeiten (*timing.repeat.when* oder *timing.repeat.timeOfDay*) und der Verabreichungsfrequenz (*timing.repeat.frequency*) sowie in der Dosismenge (*doseAndRate.doseQuantity.value*) unterscheiden.  

Beachte:        
* beide dosageInstruction haben die selbe sequence = 1, da sie zeitgleich ausgeführt werden

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
    },
    "status": "active",
    "intent": "order",
    "dosageInstruction": [{
            "sequence": 1,
            "text": "1 Tabl. Amoxi 500 3x täglich (bzw. 0-1-1-1) für 7 Tage ab 1.5.24",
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
                    "value": "1",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }, {
            "sequence": 1,
            "text": "2 Tabletten Amoxi 500 1x täglich (bzw. 1-0-0-0) für 7 Tage ab 1.5.24",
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
                    "value": "2",
                    "unit": "Tablet",
                    "system": "http://standardterms.edqm.eu",
                    "code": "10219000"
                }
            }
        }
    ]
}
```
## (3) MedicationRequest: Amoxicillin 1000mg 4x täglich (1-1-1-1) für 7 Tage ab 1.5.24 und 500mg 4x täglich (1-1-1-1) für weitere 7 Tage 

MedicationRequest die hintereinander ausgeführt werden sollen, ergeben sich durch die unterschiedliche Sequenz-Nummer.

```json
{
    "resourceType": "MedicationRequest",
    "medicationReference": {
        "reference": "Medication/medication-amoxi-500-tablet"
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

Hinweis: Es muss die Einheit des Arzneimittels (``Medication.ingredient.strength.denominator.unit``) mit der Einheit der Dosierung (``MedicationRequest.dosageInstruction.doseAndRate.doseQuantity.unit``) übereinstimmen 