# 04 – Performance-Diagnose

## F: How do you diagnose a sudden increase in database processes from 100 to 300?
**Antwort:** Prüfen Sie zunächst V$SESSION auf die Verteilung der Program modules und Benutzer, dann V$SQL auf hochfrequente SQL, prüfen Sie V$RESOURCE_LIMIT auf Engpässe bei Processes/Sessions. Häufig liegt es an unerwartetem Connection Pool-Wachstum oder fehlendem Index, der zu einer Flut von Full Table Scans führt.

**Beispiel-Skizze:**
    V$SESSION → nach Program/User gruppieren → Ausnahmequelle finden
    V$SQL → ORDER BY executions DESC → Spitzen-SQL finden
    V$RESOURCE_LIMIT → prüfen ob processes/sessions am Limit

## F: What is Smart Scan on Exadata?
**Antwort:** Smart Scan verlagert die Prädikatfilterung und Spaltenprojektion der Query auf die Storage Cells, sodass nur die benötigten Spalten und übereinstimmenden Zeilen an die Datenbankknoten zurückgegeben werden, wodurch die Datenübertragung erheblich reduziert wird.

**Beispiel-Skizze:**
    Traditionell: Storage sendet alle Blöcke → DB-Knoten filtert
    Smart Scan:   Storage filtert zuerst → sendet nur übereinstimmende Spalten/Zeilchen → DB-Knoten