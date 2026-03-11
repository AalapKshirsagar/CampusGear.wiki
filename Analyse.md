📊 Analyse

## 1. Conceptueel Model (ERD)
Hieronder zie je de entiteiten en hun relaties binnen de database van CampusGear.

```mermaid
erDiagram
    STUDENT }|..|{ CAMPUS : "studeert aan"
    STUDENT ||--o{ ITEM : "bezit"
    STUDENT ||--o{ RESERVATION : "maakt"
    ITEM ||--o{ RESERVATION : "wordt geboekt in"

    STUDENT {
        string student_id
    }
    ITEM {
        string item_id
    }
    RESERVATION {
        date start_date
        date end_date
    }
    CAMPUS {
        string naam
        string adres
        string city
    }