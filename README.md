# WebErgotherapie

Webauftritt für die Ergotherapie-Praxis **YouDecide**.

## Über das Projekt

Statische Single-Page-Website für eine Ergotherapie-Praxis. Die Website informiert Patientinnen und Patienten über das Leistungsangebot, das Team sowie Kontakt- und Terminmöglichkeiten.

## Technologie

- HTML5, CSS3 (Grid, Flexbox, Custom Properties)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter, Playfair Display)
- Keine Build-Tools oder Frameworks erforderlich

## Geplante Funktionen

- Vorstellung der Praxis und des Teams
- Übersicht der Therapieangebote (Handtherapie, Neurologie, Orthopädie, Geriatrie, Schmerztherapie)
- Kontaktformular mit E-Mail-Versand
- Responsive Design für alle Endgeräte

## Erste Schritte

### Voraussetzungen

- Ein moderner Webbrowser
- Ein Webserver (z. B. VS Code Live Server, Python `http.server`, oder Apache/Nginx)

### Lokale Entwicklung

```bash
git clone https://github.com/sebolber/WebErgotherapie.git
cd WebErgotherapie
```

Dann `index.html` direkt im Browser öffnen oder einen lokalen Webserver starten:

```bash
# Mit Python
python3 -m http.server 8000

# Oder mit VS Code Live Server Extension
```

## Projektstruktur

```
WebErgotherapie/
├── index.html          # Hauptseite (Single-Page)
├── style.css           # Styling (CSS3)
├── script.js           # JavaScript-Logik
├── images/             # Bilder und Grafiken
└── README.md           # Dokumentation
```

## Deployment

Die Website besteht aus statischen Dateien und kann auf jedem Webserver gehostet werden:

- **GitHub Pages**: Repository-Settings > Pages > Main Branch
- **Traditionelles Hosting**: Dateien per FTP/SFTP hochladen
- **Netlify/Vercel**: Repository verbinden, kein Build-Schritt nötig

## Mitwirken

Beiträge sind willkommen! Bitte erstelle einen Fork des Repositories und öffne einen Pull Request mit deinen Änderungen.

## Lizenz

Dieses Projekt ist urheberrechtlich geschützt. Alle Rechte vorbehalten.
