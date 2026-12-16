# 05 – Compliance & Audit

## F: How do you ensure audit and regulatory compliance for encryption?
**Antwort:** Alle sensiblen Tablespaces aktivieren TDE, Masterschlüssel werden zentral in OKV verwaltet, der Schlüsselrotationsprozess ist dokumentiert und nachvollziehbar. OKV speichert historische Schlüssel für die Entschlüsselung alter Backups. Die Berechtigungsverwaltung ist minimiert, OKV-Endpoint-Zertifikate werden regelmäßig überprüft und rotiert.

**Beispiel-Skizze:**
    Compliance-Nachweiskette:
    TDE aktiviert → OKV-Schlüsselprotokoll → Rotationsnachweis → Backup-Entschlüsselungstest → Audit-Bericht