ADRIAN OSER – V16 für GitHub Pages (Testbetrieb)

Alle Dateien und Ordner aus diesem ZIP direkt in das Hauptverzeichnis des GitHub-Repositories hochladen. ZIP vorher entpacken.

Technische Änderungen gegenüber V15:
- Interne Links und Assets auf relative Pfade umgestellt, damit auch die GitHub-Projektadresse funktioniert.
- noindex,nofollow als Meta-Robots-Tag in allen HTML-Seiten ergänzt; robots.txt bleibt bestehen.
- Cloudflare-spezifische _headers-Datei entfernt; GitHub Pages ignoriert sie.
- .nojekyll ergänzt.
- Datenschutzerklärung Abschnitt 2/3 für GitHub Pages angepasst. Vor öffentlichem Start rechtlich prüfen lassen.
- Noch KEINE CNAME-Datei: Domain wird erst nach erfolgreichem Test verknüpft.

ACHTUNG: robots.txt und Meta-Robots verhindern keine öffentliche Erreichbarkeit; GitHub Pages ist öffentlich.
Bestehende README-V12 bis V15 sind historische Dateien und müssen nicht mit hochgeladen werden.
STRATO-Nameserver, MX-, SPF-, DKIM- und DMARC-Einträge unverändert lassen.
