# MedicationRequest

Requirements:
- Wir gehen davon aus, dass mindestens ein Zeitstempel in ``authoredOn``, ``timing.event`` oder ``boundsPeriod.start`` hinterlegt ist.
- ``timing.event`` gilt als einmaliger Zeitpunkt bei einmaliger Medikamentengabe oder als Startzeitpunkt der medikamentösen Therapie und sollte immer angegeben werden (falls nicht vorhanden, sollte authoredOn als Startzeitpunkt angenommen werden). Ist dies nicht angegeben, ist diese Resource nicht auswertbar.

DosageInstruction-orientiert:

1) Amoxicilin einmalig, verordnet am 25.4.24 (impliziert, sofortige Gabe)
{
"dosageInstruction":  [
        {
            "sequence": 1,
            "text": "Amoxicilin - 1 tablet - once a day",
            "timing": {
                "event": "2024-04-25T15:00:00Z"
                },
            "doseAndRate":  [
                {
                    "doseQuantity": {
                        "value": 1,
                        "unit": "tablet",
                        "system": "http://unitsofmeasure.org",
                        "code": ""
                    }
                }
            ]
       }
]
}

{
 "self": "http://martin-nally.name#",
 "bornOn": {
    "_value": "1957-01-05",
    "_datatype": "https://tools.ietf.org/html/rfc3339"
    }
}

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