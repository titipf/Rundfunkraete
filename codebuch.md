# Datensatz Rundfunkräte
Codebuch Stand 17.11.2026

## Ursprung und Datenerhebung
Die Daten bilden die institutionellen Verflechtungen von Mitgliedern der Rundfunkräte ab. 

Das Netzwerk ist ein *ungerichtetes, multimode Akteursnetzwerk* (Verknüpfung von Personen mit Rundfunkräten, Parteien, Arbeitgebern, Verbänden und weiteren Institutionen).

**Umgang mit fehlenden Werten**
Fehlende Werte werden nicht erfasst. Nicht "NA", stattdessen wird kein Wert eingetragen.

## Inhalt
- `edgelist.csv` (Edgelist – 1.817 Kanten)
- `nodelist.csv` (Nodelist – 1.510 Knoten)

---

## Vertex-Attribute (Nodelist)

**id**  
Eindeutige Identifikation jedes einzelnen Knotens (Vertex), der erfasst wird. Keine Sonderzeichen, Kleinschreibung, nur ein Wort (z. B. Jens Spahn = `jespahn`, SPD = `spd`, ver.di = `verdi`).

**name**  
Vollständiger Name der Person oder offizielle Bezeichnung der Organisation/Institution (z. B. `Dennis Hohloch`).

**sex**  
Geschlecht des Rundfunkratmitglieds (numerische Ausprägung; bei Organisationen leer):
- `1` = weiblich (female)
- `2` = männlich (male)

**age**  
Geburtsjahr des Rundfunkratmitglieds (vierstellig, z. B. `1989`; bei Organisationen oder unbekanntem Geburtsjahr leer).

**type**  
Knotentyp zur Unterscheidung der Akteursebenen im two-mode Netzwerk:
- `1` = Rundfunkratmitglied (Person)
- `2` = Rundfunkanstalt
- `3` = Partei
- `4` = Verein, Gewerkschaft, Unternehmen, Institution, Arbeitgeber, Verband

**Arbeitgeber**  
ID oder Kurzbezeichnung des Arbeitgebers der Person (ohne Sonderzeichen/Umlaute, kleingeschrieben, z. B. `landtagbrandenburg`, `selbststaendig`; bei Organisationen leer).

**job (Berufsbezeichnung)**  
Amtsbezeichnung, aktuelle oder letzte ausgeübte berufliche Position (kleingeschrieben, ohne Umlaute, z. B. `mdl`, `geschaeftsfuehrer`, `leiter`, `jurist`; bei Organisationen leer).

**sector**  
Branche bzw. Sektor, in dem die Person tätig ist, oder Fachbereich, den der Akteur bzw. die Organisation vertritt (kleingeschrieben, ohne Umlaute):  
`agrar`, `bau`, `bildung`, `energie`, `finanzen`, `freizeit`, `gastro`, `gesundheit`, `handwerk`, `immobilien`, `industrie`, `it`, `kultur`, `medien`, `mobilitaet`, `politik`, `recht`, `religion`, `sicherheit`, `sozial`, `sport`, `staat`, `tourismus`, `umwelt`, `versicherung`, `werbung`, `wirtschaft`

**party**  
Parteizugehörigkeit der Person (kleingeschrieben, ohne Umlaute; falls parteilos oder Organisation leer):  
- `afd` = AfD
- `cdu` = CDU
- `csu` = CSU
- `fdp` = FDP
- `fw` = Freie Wähler
- `gruene` = Bündnis 90/Die Grünen
- `linke` = Die Linke
- `lsap` = LSAP (Luxemburgische Sozialistische Arbeiterpartei)
- `spd` = SPD

---

## Edge-Attribute (Edgelist)

**from**  
ID des Ausgangsknotens (Sender in gerichteten Netzwerken). Entspricht exakt einer `id` aus der Nodelist.

**to**  
ID des Zielknotens (Empfänger). Entspricht exakt einer `id` aus der Nodelist (z. B. Rundfunkrat, Partei, Arbeitgeber oder Verband).

**relationship**  
Definiert die Art der Beziehung im multiplexen Netzwerk (numerisch codiert):
- `1` = Person (`type = 1`) zu Rundfunkrat (`type = 2`)
- `2` = Person (`type = 1`) zu Verein, Gewerkschaft, Unternehmen, Arbeitgeber, Institution, Verband (`type = 4`)
- `3` = Person (`type = 1`) zu Partei (`type = 3`)
- `4` = entsendende Organisation (Organisation/Institution, über die das Mitglied in den Rundfunkrat entsendet wurde)