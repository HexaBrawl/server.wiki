# 🏰 HexaBrawl – Spielübersicht

HexaBrawl ist ein rundenbasiertes Strategiespiel auf einem Sechseckgitter. Zwei Spieler kämpfen um die Vorherrschaft, indem sie ihre Truppen geschickt einsetzen, Territorien erobern und ihre Wirtschaft aufbauen. Jedes Feld deiner Farbe generiert Gold, das du in neue Einheiten und Farmen investieren kannst.

---

## ⚔️ Die Einheiten

### Spieler-Farben
Jeder Spieler wählt eine Farbe: **Gelb**, **Rot**, **Blau** oder **Grün**.  
Ein **Grabstein** entsteht wenn eine Einheit stirbt – er blockiert das Feld und kann nicht kämpfen.

| Gelb | Rot | Blau | Grün |
|---|---|---|---|
| <img width="120" src="https://github.com/user-attachments/assets/5506d59e-6d40-41a4-b00c-617d2c96dc6c" /> | <img width="120" src="https://github.com/user-attachments/assets/5bbb5b45-337a-41cf-bf7c-4490771595d1" /> | <img width="120" src="https://github.com/user-attachments/assets/3df81b7f-68a3-48bc-9984-a0328c4911c9" /> | <img width="120" src="https://github.com/user-attachments/assets/4678220b-7aa6-462a-8863-1cbbc8e0303c" /> |

### Einheitentypen

| Einheit | Beschreibung | Schlägt |
|---|---|---|
| 🏹 **Bogenschütze**<br><img width="90" src="https://github.com/user-attachments/assets/3df81b7f-68a3-48bc-9984-a0328c4911c9" /> | Fernkämpfer mit hoher Reichweite | Infanterie |
| 🐴 **Kavallerie**<br><img width="90" src="https://github.com/user-attachments/assets/3d821b82-2471-4cc0-af5b-5da5ff3e8045" /> | Schnelle Reitereinheit | Bogenschütze |
| 🛡️ **Infanterie**<br><img width="90" src="https://github.com/user-attachments/assets/30fbd52d-e4b8-49cc-ac33-b0f7d3c4e221" /> | Standfeste Fußtruppe mit Schild | Kavallerie |
| 💀 **Grabstein**<br><img width="90" src="https://github.com/user-attachments/assets/e00e93f0-cedd-4625-aed9-57f11e8a32f7" /> | Inaktiv – blockiert das Feld | – |

---

## ⚔️ Das Kampfsystem

Das Kampfsystem funktioniert nach dem **Schere-Stein-Papier** Prinzip:

```
Bogenschütze  →  schlägt  →  Infanterie
Infanterie    →  schlägt  →  Kavallerie
Kavallerie    →  schlägt  →  Bogenschütze
```

| Angreifer | Besiegt | Ergebnis |
|---|---|---|
| Infanterie | Kavallerie | Angreifer rückt vor |
| Kavallerie | Bogenschütze | Angreifer rückt vor |
| Bogenschütze | Infanterie | Angreifer rückt vor |
| Gleicher Typ | – | Beide werden entfernt |

 ⚠️ Bei Gleichstand (gleicher Einheitentyp) sterben beide Einheiten sofort.

---

# 💰 Wirtschaft & Unterhalt

## 🏰 Territorium & Gold  
Jedes Feld deiner Farbe generiert **+1 Gold** pro Runde.  
Alle Einnahmen fließen in eine gemeinsame Schatzkammer.

---

 ## ⚔️ Unterhalt der Armee  
Eine Einheit zu kaufen kostet **5 Gold**,
Jede Einheit kostet pro Runde auch Unterhalt.  
Die erste Einheit kostet **3 Gold**, jede weitere immer ein Gold mehr.  
Beispiel:  
**3 Einheiten = 3 + 4 + 5 = 12 Gold pro Runde**

---

## 🏚️ Farmen  
Farmen erhöhen dein Einkommen permanent um **+3 Gold** pro Runde.  
Jede weitere Farm kostet mehr:  
**1. Farm 10G · 2. Farm 11G · 3. Farm 12G · …**

---

## 💀 Insolvenz  
Kannst du den Unterhalt nicht bezahlen, bist du insolvent.  
Dein Gold wird auf **0** gesetzt und **alle Einheiten verwandeln sich in Grabsteine**.

---

## ⛔ Inaktive Gebiete  
Wird ein Gebietsteil vom Hauptzentrum abgeschnitten, wird es **inaktiv**.  
Inaktive Felder bringen **0 Gold** und **alle Truppen sterben sofort**.

---

## 🔗 Verbindung erneuern  
Wird die Verbindung wiederhergestellt, wird das Gebiet **reaktiviert**  
und generiert wieder **+1 Gold pro Feld**.

---

## 🗺️ Die Schlachtfelder

| Karte | Beschreibung | Spieler | Bild |
|---|---|---|---|
| **Duel Valley** | Enges Tal mit zwei symmetrischen Seiten – perfekt für 1v1 Duelle | 2 | <img width="200" src="https://github.com/user-attachments/assets/644e76eb-d0ee-4f80-a1ed-9e6284bcfd30" /> |
| **Triad Outpost** | Außenposten mit drei strategischen Kontrollpunkten | 2–3 | <img width="200" src="https://github.com/user-attachments/assets/8d6b72c7-c0ce-4d44-b598-e5980bf88f2e" /> |
| **Battlefield Peaks** | Zerklüftetes Gebirge mit engen Pässen | 2–4 | <img width="200" src="https://github.com/user-attachments/assets/6952d987-c9cf-464e-897b-dd35451e400a" /> |

---

## 📜 Spielregeln

### Bewegung & Eroberung
- Einheiten können sich pro Runde bis zu **2 Felder** weit bewegen
- Nur Randfelder des eigenen Gebiets können eingenommen werden

### Zugwechsel
- Nach jedem gültigen Zug wechselt die Kontrolle automatisch zum anderen Spieler
- Es gibt keine separate „Zug beenden"-Aktion

### Bäume
- Bäume breiten sich von selbst aus
- Baumfelder generieren **kein Gold**
- Ziehe eine Einheit darauf, um den Baum zu fällen

### Grabsteine
Grabsteine entstehen wenn eine Einheit stirbt – durch:
- Kampf  
- Abschneiden vom Hauptzentrum  
- Insolvenz

### Hauptzentrum
- Jeder Spieler startet mit einem **Haus** als Basis
- Das Hauptzentrum ist der Ankerpunkt aller aktiven Gebiete

### Schummelfunktion
- Klickst du auf das Geschenk-Symbol, kannst du zufällig zwischen **+10 und -10 Gold** gewinnen oder verlieren
- ⚠️ Vorsicht: Dein Gegner sieht deine Aktion!
