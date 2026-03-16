```mermaid
erDiagram
    STUDENT ||--o{ ITEM : "bezit"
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