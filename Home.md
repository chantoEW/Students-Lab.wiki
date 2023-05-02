# Dokumentation
## Problembeschreibung
Generell ist es wichtig genug zu trinken. Während der Arbeit wird dies jedoch oft vernachlässigt, da man durch konzentriertes und fokussiertes arbeiten nicht daran denkt. Die Folge sind Kopfschmerzen und die Leistungsfähigkeit lässt nach.
## Projektplanung
### Soll-Zustand / Ziel
Ziel ist es einen Untersetzer zu erstellen, der den Flüssigkeitsverlust in einem beliebigen Behältnis messen kann.  
Je nach gemessenem Gewichtsverlust im Behältnis, soll festgestellt werden, ob die Person über einen bestimmten Zeitraum genug getrunken hat.  
Falls dies nicht der Fall sein sollte, wird die Person durch einen blinkenden LED-Ring am Untersetzer darauf aufmerksam gemacht,
dass es Zeit ist, etwas zu trinken.  
Aus technischer Sicht, soll der Mikrocontroller mit einer Internetverbindung ausgestattet werden, sodass er die aktuelle Zeit abgreifen kann.  
Dadurch kann der Gewichtsverlust vom Behältnis ins Verhältnis zu einem festgelegten Zeitraum gesetzt werden.  
Die programmierte Logik im Mini-Controller errechnet dann, ob eine Warnung an die Person erfolgen muss und lässt in diesem Fall den LED-Ring leuchte.

### Ressourcen
**Hardware:**  
- Waage
- ESP32 Mini-Controller
- LED-Ring
- USB-Kabel?
- Batterie?

### Zeitplanung
- Gantt-Diagramm -
[Gantt-Diagramm drinking alarm.xlsx](https://studmailwhsde-my.sharepoint.com/:x:/r/personal/chantal_ewig_studmail_w-hs_de/_layouts/15/Doc.aspx?sourcedoc=%7B1F5FD619-4469-422E-9012-65D2F999DF8A%7D&file=Gantt-Diagramm.drinking.alarm%202.xlsx&action=default&mobileredirect=true&login_hint=chantal.ewig%40studmail.w-hs.de&ct=1683010381859&wdOrigin=OFFICECOM-WEB.MAIN.UPLOAD&cid=6f83d93f-cb70-4bdd-b613-304c058b6137&wdPreviousSessionSrc=HarmonyWeb&wdPreviousSession=8e65a4bf-0f0d-4ec7-a060-4b7afcda1ce8)

### Ausbaustufen
- Variante für ältere Leute
