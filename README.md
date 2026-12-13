# SCP-1056 | "NEW SIZE!"

Plugin C# dla LabAPI 1.1.7. Dodaje oznaczoną monetę SCP-1056 na bazie zwykłej monety SCP:SL.

## Sterowanie

- Po podniesieniu monety zobaczysz nazwę i instrukcję.
- Pierwszy klik monetą wybiera kolejną wysokość w zakresie `MinHeight`–`MaxHeight`; następny klik stosuje ją. Sekwencja lewy klik, potem prawy klik działa jako wybór i zastosowanie.
- Wysokość jest ustawiana przez skalę gracza (`Player.Scale`, odpowiednik serwerowego `changescale`); plugin zmienia tylko oś Y, pozostawiając szerokość i głębokość bez zmian.
- LabAPI udostępnia dla monety jedno zdarzenie `FlippingCoin`, bez informacji, który przycisk myszy je wywołał. Działa to więc jako wybór na pierwszym kliknięciu i zastosowanie na drugim.
- Komenda Remote Admin `scp1056` daje monetę administratorowi, który ją wpisał (`sizecoin` jest aliasem).

## Budowanie w Riderze

Projekt celuje w .NET Framework 4.8 i używa DLL-i z folderu `SCPSL_Data\Managed` serwera SCP:SL.

Ustaw zmienną środowiskową `SCPSL_MANAGED_PATH` na folder `SCPSL_Data\Managed` serwera gry, aby Rider odnalazł referencje do bibliotek gry. Otwórz `SCP1056.csproj` w Riderze i zbuduj projekt. Wynik `SCP1056.dll` skopiuj do `AppData\Roaming\SCP Secret Laboratory\LabAPI\plugins\7777` (lub folderu portu używanego przez serwer).

