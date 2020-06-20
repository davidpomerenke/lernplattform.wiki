## Technologie

Die Daten werden in einer [PostgreSQL](https://www.postgresql.org/docs/12/index.html)-Datenbank [bei Heroku](https://dashboard.heroku.com/apps/lernplattform-api) gespeichert. Die Website (Ordner `public`) wird [bei Zeit Now](https://zeit.co/davidpomerenke/lernplattform) gehostet.

## Lokale Entwicklung

- `vercel dev` startet einen lokalen Server für Website und API.
- `yarn pg` verbindet dann mit der Datenbank zur Eingabe von SQL-Abfragen.
- `yarn pg:dump` lädt verschiedene Kopien der Datenbank im SQL-Format herunter und speichert im Ordner `datenbank` das Schema, sowie im Ordner `datenbank/backups` vollständige Backups (gitignored).

## Datenbank

Die Datenbank steht Dritten per Schnittstelle zur Verfügung. Siehe Schnittstelle (API).

![Entity-Relationship Diagramm.](https://github.com/davidpomerenke/lernplattform/blob/master/datenbank/er-diagramm-dbeaver.png)