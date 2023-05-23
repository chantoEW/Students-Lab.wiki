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
- [Wägezelle](https://www.amazon.de/Elektronische-K%C3%BCchenwaage-Waagezelle-Wiegemodul-Geekstory/dp/B079FQNJJH/ref=asc_df_B079FQNJJH/?tag=googshopde-21&linkCode=df0&hvadid=579468770839&hvpos=&hvnetw=g&hvrand=9194098315798212270&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9043936&hvtargid=pla-421323923408&psc=1&th=1&psc=1)
- [ESP32 Mini-Controller](https://www.amazon.de/Hailege-Display-Bluetooth-Internet-Development/dp/B07XHH3YRZ/ref=sr_1_2_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1ZBO4B9IMKXND&keywords=esp32+display+usb&qid=1683615407&sprefix=esp32+display+usb%2Caps%2C92&sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)
- [LED-Ring](https://www.amazon.de/dp/B01CDTEJBG?tag=pyropixelde-21&linkCode=ogi&th=1&psc=1)
- USB-C Kabel

### Zeitplanung
- Gantt-Diagramm -
[Gantt-Diagramm drinking alarm.xlsx](https://w-hs.sciebo.de/apps/onlyoffice/290715152?filePath=%2FStudentsLab%2FGantt-Diagramm.drinking.alarm.xlsx)

### Logo
![image](https://user-images.githubusercontent.com/114980414/237034583-b49fc685-8d67-42ff-881f-d4986aed181c.png)

### Ausbaustufen
- Variante für ältere Leute
