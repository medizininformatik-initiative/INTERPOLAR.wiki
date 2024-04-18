# MedicationRequest

Requirements:
- Wir gehen davon aus, dass mindestens ein Zeitstempel in ``authoredOn``, ``timing.event`` oder ``boundsPeriod.start`` hinterlegt ist.
- ``timing.event`` gilt als einmaliger Zeitpunkt bei einmaliger Medikamentengabe oder als Startzeitpunkt der medikamentösen Therapie und sollte immer angegeben werden (falls nicht vorhanden, sollte authoredOn als Startzeitpunkt angenommen werden). Ist dies nicht angegeben, ist diese Resource nicht auswertbar.

DosageInstruction-orientiert:

1) Amoxicilin einmalig, verordnet am 25.4.24 (impliziert, sofortige Gabe)
2) Amoxicilin einmalige Einnahme am 1.5., morgens, verordnet am 25.4.24 (impliziert, sofortige Gabe)
3) Amoxicilin einmalig 2 Tabletten, verordnet am 25.4.24 (impliziert, sofortige Gabe)
4) Amoxicilin täglich 2 Tabletten bzw. 20mg für 7 Tage, verordnet am 25.4.24 (impliziert, sofortige Gabe)
5) Amoxicilin 2-2-2-2 ab 1.5.24 für 7 Tage, verordnet am 25.4.24
6) Amoxicilin 1-0-2-0 beginnend am 1.5.24 morgens bis zum 7.5.24 abends, verordnet am 25.4.24
7) Amoxicilin 1-0-0-0 ab 1.5.24 für 7 Tage, danach 3 Tage pausiert, und 2-0-1-0 für 10 Tage, verordnet am 25.4.24
8) Amoxicilin 1-0-0-0 ab 1.5.24 für mindestens 7 Tage und maximal 10 Tage, verordnet am 25.4.24
9) Amoxicilin 1-0-0-0 ab 1.5.24 für 7 Tage, danach 3 Tage auf 0 gesetzt, und 2-0-1-0 für 10 Tage, verordnet am 25.4.24

Status-orientiert:

10) Amoxicilin 1-0-0-0 ab 1.5.24 als Dauermedikation wird am 10.5.24 ausgesetzt / gestoppt.


## Element: Status
### status: active | on-hold | cancelled | completed | entered-in-error | stopped | draft | unknown

## Element: Dosage
### sequence
### timing: event
### timing.repeat: duration, bounds and count
### timing.repeat: when, offset, dayOfWeek, timeOfDay and code
### timing.repeat: frequency and period
### asNeeded
### method
### doseAndRate
### maxDosePer


````json
{
    "resourceType": "MedicationRequest",
    "id": "43955772-3136-49be-829e-ac04b56894d5",
    "meta": {
        "profile":  [
            "https://fhir.hl7.org.uk/StructureDefinition/UKCore-MedicationRequest"
        ]
    },
    "status": "active",
    "intent": "order",
    "category":  [
        {
            "coding":  [
                {
                    "system": "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
                    "code": "inpatient",
                    "display": "inpatient"
                }
            ]
        }
    ],
    "priority": "routine",
    "medicationCodeableConcept": {
        "coding":  [
            {
                "system": "https://dmd.nhs.uk",
                "code": "52388000",
                "display": "Prednisolone"
            }
        ]
    },
    "subject": {
        "identifier": {
            "system": "https://fhir.nhs.uk/Id/nhs-number",
            "value": "9999999999"
        }
    },
    "authoredOn": "2020-05-15T15:00:00Z",
    "requester": {
        "reference": "urn:staff-1112",
        "display": "Dr Maikeu Well"
    },
    "recorder": {
        "reference": "urn:staff-1112",
        "display": "Dr Maikeu Well"
    },
    "dosageInstruction":  [
        {
            "sequence": 1,
            "text": "60 milligram - once a day - for 4 days",
            "timing": {
                "repeat": {
                    "boundsDuration": {
                        "value": 4,
                        "unit": "day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d"
                }
            },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 60,
                        "unit": "milligram",
                        "system": "http://unitsofmeasure.org",
                        "code": "mg"
                    }
                }
            ]
        },
        {
            "sequence": 2,
            "text": "50 milligram - once a day - for 1 day",
            "timing": {
                "repeat": {
                    "boundsDuration": {
                        "value": 1,
                        "unit": "day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d"
                }
            },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 50,
                        "unit": "milligram",
                        "system": "http://unitsofmeasure.org",
                        "code": "mg"
                    }
                }
            ]
        },
        {
            "sequence": 3,
            "text": "40 milligram - once a day - for 1 day",
            "timing": {
                "repeat": {
                    "boundsDuration": {
                        "value": 1,
                        "unit": "day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d"
                }
            },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 40,
                        "unit": "milligram",
                        "system": "http://unitsofmeasure.org",
                        "code": "mg"
                    }
                }
            ]
        },
        {
            "sequence": 4,
            "text": "30 milligram - once a day - for 1 day",
            "timing": {
                "repeat": {
                    "boundsDuration": {
                        "value": 1,
                        "unit": "day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d"
                }
            },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 30,
                        "unit": "milligram",
                        "system": "http://unitsofmeasure.org",
                        "code": "mg"
                    }
                }
            ]
        },
        {
            "sequence": 5,
            "text": "20 milligram - once a day - for 1 day",
            "timing": {
                "repeat": {
                    "boundsDuration": {
                        "value": 1,
                        "unit": "day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d"
                }
            },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 20,
                        "unit": "milligram",
                        "system": "http://unitsofmeasure.org",
                        "code": "mg"
                    }
                }
            ]
        },
        {
            "sequence": 6,
            "text": "10 milligram - once a day - for 1 day - Then stop",
            "additionalInstruction":  [
                {
                    "coding":  [
                        {
                            "system": "http://snomed.info/sct",
                            "code": "422327006",
                            "display": "Then stop"
                        }
                    ]
                }
            ],
            "timing": {
                "repeat": {
                    "boundsDuration": {
                        "value": 1,
                        "unit": "day",
                        "system": "http://unitsofmeasure.org",
                        "code": "d"
                    },
                    "frequency": 1,
                    "period": 1,
                    "periodUnit": "d"
                }
            },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 10,
                        "unit": "milligram",
                        "system": "http://unitsofmeasure.org",
                        "code": "mg"
                    }
                }
            ]
        }
    ],
    "substitution": {
        "allowedBoolean": false
    }
}
```