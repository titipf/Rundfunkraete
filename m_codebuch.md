# Datensatz Rundfunkräte
Codebuch Stand 06.12.2026

## Ursprung und Datenerhebung
Die Daten bilden die aggregierten Entsendungsstrukturen von Mitgliedern der Rundfunkräte nach Organisationskategorien ab. 

Das Netzwerk ist ein *ungerichtetes, two-mode Netzwerk* (Verknüpfung zwischen Kategorien von Entsendeorganisationen und den jeweiligen Rundfunkräten).

**Umgang mit fehlenden Werten**
Fehlende Werte werden nicht erfasst. Nicht "NA", stattdessen wird kein Wert eingetragen.

## Inhalt
- `m_edgelist.csv` (Edgelist)
- `m_nodelist.csv` (Nodelist)

---

## Vertex-Attribute (Nodelist)

**id**  
Eindeutige Identifikation jedes einzelnen Knotens (Vertex), der erfasst wird. Keine Sonderzeichen, Kleinschreibung, nur ein Wort (z. B. Rundfunkrat-ID oder Kategorie der Entsendeorganisation wie `gewerkschaften`).

**oberkategorie**  
Übergeordnete Einordnung des Knotens in Abhängigkeit vom Knotentyp (`type`):
- Für `type = 1` gilt: `rundfunkrat`
- Für `type = 2` gilt: `gesellschaftlich` oder `staatsnah`

**auspraegungen**  
Entsendeorganisationsbeispiele, die pro Kategorie (`id`) zusammengefasst wurden.

**type**  
Knotentyp zur Unterscheidung der Akteursebenen im multimode Netzwerk:
- `1` = Rundfunkrat
- `2` = Kategorie für Entsendeorganisationen

---

## Edge-Attribute (Edgelist)

**from**  
ID des Ausgangsknotens (Sender in gerichteten Netzwerken). Entspricht exakt einer `id` aus der Nodelist.

**to**  
ID des Zielknotens (Empfänger). Entspricht exakt einer `id` aus der Nodelist.

**weight**  
Anzahl der Rundfunkratmitglieder, die von einer Organisationskategorie (z. B. „Gewerkschaften“) in einen Rundfunkrat entsandt wurden.
