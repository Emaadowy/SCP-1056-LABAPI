# SCP-1056 | "NEW SIZE!"
Autor: Emadowy

Plugin C# dla LabAPI 1.1.7. Dodaje oznaczoną monetę SCP-1056 na bazie zwykłej monety SCP:SL.

## Sterowanie
- Po podniesieniu monety zobaczysz nazwę i instrukcję.
- Pierwszy klik monetą wybiera kolejną wysokość w zakresie `MinHeight`–`MaxHeight`; następny klik stosuje ją. Sekwencja lewy klik, potem prawy klik działa jako wybór i zastosowanie.
- Wysokość jest ustawiana przez skalę gracza (`Player.Scale`, odpowiednik serwerowego `changescale`); plugin zmienia tylko oś Y, pozostawiając szerokość i głębokość bez zmian.
