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

![Konzept](https://user-images.githubusercontent.com/115979479/237020866-a92e5a12-05e5-4cd0-8fe6-52f1982df6fa.png)


### Ressourcen
**Hardware:**  
- Waage
- ESP32 Mini-Controller
- LED-Ring
- USB-Kabel?
- Batterie?

### Zeitplanung
- Gantt-Diagramm -
[Gantt-Diagramm drinking alarm.xlsx](https://w-hs.sciebo.de/apps/onlyoffice/290715152?filePath=%2FStudentsLab%2FGantt-Diagramm.drinking.alarm.xlsx)

### Logo
![image](https://user-images.githubusercontent.com/114980414/237034583-b49fc685-8d67-42ff-881f-d4986aed181c.png)

### Ausbaustufen
- Variante für ältere Leute
