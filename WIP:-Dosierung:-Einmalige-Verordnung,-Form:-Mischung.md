```json

{
"resourceType": "Medication",
    "meta": {
        "profile": [
            "https://www.medizininformatik-initiative.de/fhir/core/modul-medikation/StructureDefinition/Medication"
        ]
    },
    "code": {
        "coding": [
            {
                "code": "102184",
                "system": "http://fhir.de/CodeSystem/meona/mid",
                "display": "Vitamin B1-ratiopharm 50mg/ml Injektionslösung"
            },
            {
                "code": "A11DA01",
                "system": "http://fhir.de/CodeSystem/bfarm/atc",
                "display": "Thiamin (Vitamin B1)"
            }
        ]
    },
    "form": {
        "coding": [
            {
                "system": "http://standardterms.edqm.eu/",
                "code": "10219000",
                "display": "Tablet"
            }
        ]
    },
    "ingredient": [
        {
            "itemCodeableConcept": {
                "coding": [
                    {
                        "code": "A11DA01",
                        "system": "http://fhir.de/CodeSystem/bfarm/atc",
                        "display": "Thiamin (Vitamin B1)"
                    }
                ]
            },
            "strength": {
                "numerator": {
                    "value": 100,
                    "code": "mg",
                    "system": "http://unitsofmeasure.org/",
                    "unit": "milligram"
                },
                "denominator": {
                    "value": 2,
                    "code": "ml",
                    "system": "http://unitsofmeasure.org/",
                    "unit": "milliliter"
                }
            }
        }
    ]
}
```
