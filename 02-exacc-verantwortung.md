# 02 – ExaCC vs. On-Premises Exadata

## F: What is the difference between ExaCC and on-premises Exadata? Who is responsible for what?
**Antwort:** ExaCC ist eine von Oracle verwaltete Cloud-Plattform, die in Ihrem Rechenzentrum bereitgestellt wird. Unterhalb des Hypervisors (Dom0, Storage Cells, RoCE-Netzwerk) ist Oracle verantwortlich; DomU und darüber (OS, Grid, Oracle Homes, Datenbanken) sind Sie verantwortlich. Lebenszyklusoperationen müssen über dbaascli erfolgen, nicht direkt mit OPatch/DBCA.

**Beispiel-Skizze:**
    ┌─ Oracle verantwortlich ─┐
    │ Storage Cells / Dom0 / RoCE / Control Plane │
    ├─ Sie verantwortlich ────┤
    │ DomU OS / Grid / Oracle Home / DB / Backup │
    └─────────────────────────┘