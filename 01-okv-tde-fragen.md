# 01 – OKV & TDE (Kernschwerpunkt)

## F: Please describe your experience with Oracle Key Vault (OKV).
**Antwort:** Ich habe OKV-Cluster bereitgestellt und gewartet: Knotenerweiterung, Failover/Failback, Backup und Disaster Recovery. OKV verwaltet den TDE-Masterschlüssel zentral; die Datenbank verbindet sich über PKCS#11 oder KMIP als Endpoint mit OKV, der Schlüssel liegt nicht mehr lokal in der Wallet.

**Beispiel-Skizze:**
    Datenbank → (PKCS#11) → OKV-Cluster (3 Knoten)
                              ↓
                        Masterschlüssel (KEK)
                              ↓
                        umhüllt DEK (im Datenbankheader)

## F: How does TDE key rotation work? Does it impact operations?
**Antwort:** Die Rotation betrifft nur den Masterschlüssel (KEK), nicht die Neuverschlüsselung der gesamten Datenbank. Die Datenbank fordert einen neuen Masterschlüssel von OKV an, entschlüsselt den DEK mit dem alten Schlüssel und verschlüsselt ihn mit dem neuen neu. Der alte Schlüssel wird als historisch markiert und aufbewahrt. Der Vorgang läuft online, aktive Transaktionen werden nicht unterbrochen.

**Beispiel-Skizze:**
    Vor Rotation:  DB-Header[DEK umhüllt mit KEK_old]
    Rotation:      DB fordert KEK_new von OKV → entschlüsselt DEK → umhüllt mit KEK_new → schreibt Header zurück
    Nach Rotation: DB-Header[DEK umhüllt mit KEK_new], KEK_old als historisch markiert

## F: How do you manage OKV endpoint onboarding and certificate renewal?
**Antwort:** Jeder Endpoint (Datenbank) wird mit einem Zertifikat in OKV registriert. Ich überwache die Zertifikatslaufzeit, erneuere rechtzeitig und teste die Verbindung nach der Erneuerung. Abgelaufene Zertifikate führen zu Verbindungsfehlern und damit zu Problemen beim Schlüsselabruf.

**Beispiel-Skizze:**
    Endpoint-Onboarding:
    DB-Host → Zertifikat erzeugen → in OKV registrieren → Endpoint aktivieren → Verbindung testen
    Zertifikatserneuerung: Ablaufdatum überwachen → erneuern → OKV aktualisieren → Test

## F: What happens if OKV is unavailable when the database starts?
**Antwort:** Die Datenbank kann den Masterschlüssel nicht abrufen und startet nicht vollständig. Deshalb ist OKV hochverfügbar (Cluster) und wird überwacht. Für den Notfall gibt es dokumentierte Runbooks und getestete Failover-Szenarien.

**Beispiel-Skizze:**
    OKV-Ausfall → DB-Start schlägt fehl → Alarm → Failover auf OKV-Knoten 2 → Schlüsselabruf ok → DB-Start