# SkoleSmart for iPhone og iPad

Denne mappen bygger SkoleSmart-appen for App Store uten at du trenger en Mac. GitHub bygger appen på en Mac i skyen og sender den til App Store Connect, der den dukker opp i TestFlight.

- `src.zip` er Xcode-prosjektet (laget med PWABuilder), pakket i én fil. Byggejobben pakker det ut selv. Appen åpner `https://skolesmart.no/app/?ios=1`.
- `.github/workflows/ios.yml` er byggejobben. Den startes for hånd under **Actions → iOS – bygg og send til TestFlight → Run workflow**.

## Hemmeligheter byggejobben trenger

Legges inn under **Settings → Secrets and variables → Actions → New repository secret**:

| Navn | Hva | Hvor du finner det |
|---|---|---|
| `APPLE_TEAM_ID` | Team-ID (10 tegn) | developer.apple.com → Account → Membership details |
| `ASC_KEY_ID` | Nøkkel-ID | App Store Connect → Users and Access → Integrations → App Store Connect API |
| `ASC_ISSUER_ID` | Issuer ID | Samme side, øverst |
| `ASC_KEY_P8` | Hele innholdet i .p8-filen | Lastes ned én gang når nøkkelen lages |

Nøkkelen må ha rollen **Admin**, ellers får ikke byggejobben lov til å lage sertifikater.

Hver kjøring får et nytt byggnummer automatisk. Versjonsnummeret (1.0) står i `src/SkoleSmart.xcodeproj/project.pbxproj` inne i src.zip (`MARKETING_VERSION`).
