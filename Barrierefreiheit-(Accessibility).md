HexaBrawl orientiert sich an den
[Game Accessibility Guidelines (GAG)](https://gameaccessibilityguidelines.com/)
auf **Basic**-Level. Diese Seite dokumentiert, welche Richtlinien umgesetzt
sind und wo im Code das verankert ist.

## Übersicht

| GAG-Richtlinie | Status | Umsetzung |
|---|---|---|
| Avoid flickering images and repetitive patterns | ✅ | Statisches Pergament-UI, sanfte Übergänge (Countdown, Einheiten-Bewegung), kein Blinken |
| Use simple clear language | ✅ | Kurze, eindeutige Texte; vollständig in DE und EN lokalisiert |
| Use simple clear text formatting | ✅ | Fette Überschriften, Aufzählungen, klare Hierarchie |
| Use an easily readable default font size | ✅ | Fließtext 14–16 sp, Überschriften 18–28 sp |
| Provide high contrast between text/UI and background | ✅ | Tinten-Schwarz (#2B1D0E) auf hellem Pergament (#F5E6C4) |
| Ensure interactive elements are large and well spaced | ✅ | Haupt-Schaltflächen 48–54 dp (Material-Mindestmaß: 48 dp) |
| Ensure no essential information is conveyed by sounds alone | ✅ | Vollständig ohne Ton spielbar; alle Zustände visuell im HUD |
| Ensure that all settings are saved/remembered | ✅ | Persistente Speicherung via Jetpack DataStore |

## Details

### Kontrast & Lesbarkeit
Die zentrale Farbpalette (`ui/theme/Color.kt`) setzt durchgehend dunkle
Tinten-Töne auf hellem Pergament-Hintergrund ein. Das ergibt einen hohen
Kontrast, der auch bei Sonnenlicht und für Nutzer mit eingeschränktem
Sehvermögen gut lesbar bleibt.

### Touch-Bedienung
Interaktive Elemente (Buttons, Coins, Ready-Button) sind mit 48–54 dp
umgesetzt und mit Abständen versehen, sodass sie auch auf kleinen
Touch-Displays sicher treffbar sind – im Einklang mit dem
Material-Mindestmaß von 48 dp.

### Kein "Sound-only"
Soundeffekte (Kampf, Klicks) sind rein ergänzend. Jede spielrelevante
Information – Gold, Einkommen, Zugreihenfolge, Verbindungsstatus, Sieg –
ist visuell im HUD dargestellt. Das Spiel ist mit komplett stummgeschaltetem
Ton voll spielbar.

### Persistente Einstellungen
Sprache (DE/EN), Musik an/aus, Musiklautstärke und Soundeffekte werden über
`SettingsRepository` in einem Jetpack-DataStore gespeichert
(`data/SettingsDataStoreProvider.kt`, `data/SettingsKeys.kt`) und beim
nächsten Start automatisch wiederhergestellt.