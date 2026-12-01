# PM² Vault v1.3.0

PM² Vault to aplikacja desktopowa *local-first* dla systemu Windows,
wspierająca zarządzanie projektami zgodnie z metodyką PM². Dane projektu
przechowywane są lokalnie.

## Główne funkcjonalności

- Zarządzanie fazami projektu z poziomu Dashboardu.
- Business Case i Project Charter (Karta Projektu) z historią wersji linii
  bazowej oraz konfigurowalną walutą projektu.
- Project Governance z eksportem schematu do PDF w formacie A3 poziomo
  (QuestPDF).
- Budget Plan i Budget Execution z obsługą wybranej waluty projektu.
- Rejestry Decision, Action i Risk Logs oraz raporty Progress i End Reports.
- Lokalna baza SQLite i pieczęcie integralności audytowanych dokumentów
  oparte na SHA-256. Pieczęć wykrywa zmianę treści względem zapisanego skrótu,
  ale nie jest podpisem cyfrowym: osoba mająca dostęp do bazy może zmienić
  dane i ponownie obliczyć skrót.
- Interfejs PL/EN, kompaktowy pasek nawigacji z ikonami i etykietami po
  najechaniu, skalowanie interfejsu od 85% do 110% oraz start w trybie
  zmaksymalizowanym.

## Instalacja i bezpieczeństwo

Wymagany jest Windows 10 lub 11 w wersji x64.

1. Pobierz `PM2Vault_Setup_v1.3.0.exe` z wydania.
2. Przed uruchomieniem porównaj sumę SHA-256 pliku z sumą publikowaną przy
   wydaniu. W PowerShell można obliczyć ją poleceniem:

   ```powershell
   Get-FileHash .\PM2Vault_Setup_v1.3.0.exe -Algorithm SHA256
   ```

3. Uruchom instalator, zaakceptuj licencję i postępuj zgodnie z instrukcjami.
   Instalacja domyślnie nie wymaga uprawnień administratora. Wybierz lokalny
   folder danych poza synchronizacją w chmurze; domyślnie jest to
   `%LocalAppData%\PM2Vault`.

Aplikacja nie posiada obecnie komercyjnego certyfikatu Code Signing, dlatego
Windows SmartScreen może wyświetlić ostrzeżenie. Po sprawdzeniu źródła i sumy
kontrolnej wybierz **Więcej informacji → Uruchom mimo to** (*More info → Run
anyway*).

Przy uruchomieniu aplikacja tworzy kopię istniejącej bazy w podfolderze
`Backups` wybranego folderu danych, zachowując maksymalnie siedem kopii.
Baza nie jest usuwana przy odinstalowaniu. Regularnie wykonuj własne kopie
zapasowe; zmiana folderu danych nie przenosi istniejącej bazy.

## Licencja i zastrzeżenia

PM² Vault jest udostępniany jako **Freeware (EULA)**: bezpłatnie do użytku
prywatnego, edukacyjnego i komercyjnego, bez prawa do odsprzedaży lub
modyfikacji plików binarnych. Szczegółowe warunki, w tym zasady bezpłatnej
redystrybucji, zawiera [LICENSE.txt](LICENSE.txt). Informacje o licencjach
składników zewnętrznych znajdują się w
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

PM² Vault jest niezależnym narzędziem wspierającym metodykę PM² i nie jest
oficjalnie powiązany z Komisją Europejską ani przez nią zatwierdzony.
Oprogramowanie jest dostarczane bez gwarancji, zgodnie z warunkami EULA.

© 2026 Michał Dębek

## Kontakt

Błędy i pytania można zgłaszać pod adresem
[pm2vault@outlook.com](mailto:pm2vault@outlook.com).

## Informacje techniczne i budowanie

Stack: .NET 8, WPF, Entity Framework Core, SQLite, QuestPDF i Inno Setup 6.
Do budowania i uruchamiania testów wymagane są Windows oraz .NET SDK 8.
W katalogu głównym repozytorium wykonaj:

```powershell
dotnet build .\scr\PM2Vault.sln
dotnet test .\scr\PM2Vault.Tests\PM2Vault.Tests.csproj
```

Do zbudowania instalatora wymagany jest dodatkowo Inno Setup 6 z kompilatorem
`ISCC.exe`. Uruchom:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-installer.ps1
```

Skrypt publikuje samodzielną aplikację Windows x64 i tworzy instalator
`installer_output\PM2Vault_Setup_v1.3.0.exe`.
