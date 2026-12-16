# 03 – RAC, Data Guard, GoldenGate

## F: How do you detect and fix Data Guard lag?
**Antwort:** Prüfen Sie V$DATAGUARD_STATS auf apply lag und transport lag. Häufige Ursachen sind: Netzwerkbandbreite unzureichend, Standby-Apply-Prozess langsam, fehlende Archive-Logs. Lösung: Erhöhen Sie DB_RECOVERY_FILE_DEST_SIZE, optimieren Sie die Netzwerk- oder Parallelitätsparameter für Apply.

**Beispiel-Skizze:**
    Primary → (Redo Transport) → Standby
                                  ↓
                        MRP0-Prozess wendet an
                        ↓
                  V$MANAGED_STANDBY prüfen

## F: What is your procedure for a Data Guard switchover?
**Antwort:** Zuerst prüfen, ob der Standby synchron ist (V$DATAGUARD_STATS), dann Switchover auf dem Primary initiieren, warten bis der Standby die neue Primary-Rolle übernimmt, Anwendungen auf die neue Primary umstellen, alte Primary als neuen Standby konfigurieren.

**Beispiel-Skizze:**
    Switchover:
    Primary (synchron?) → Switchover-Befehl → Standby wird Primary → App-Verbindungen umstellen → alter Primary wird Standby