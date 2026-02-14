📊 Analyse

## 1. Conceptueel Model (ERD)
Hieronder zie je de entiteiten en hun relaties binnen de database van CampusGear.

```mermaid
erDiagram
    USER ||--o{ ITEM : "bezit"
    USER ||--o{ RESERVATION : "plaatst"
    ITEM ||--o{ RESERVATION : "heeft"

    USER {
        string email
        string password
        string naam
        string campus
    }
    ITEM {
        string titel
        string omschrijving
        string categorie
        string status
        string image_url
    }
    RESERVATION {
        date startDatum
        date eindDatum
        string status
    }