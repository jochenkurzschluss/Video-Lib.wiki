# $GLOBALS[*] Werte Setzen


***

## * $GLOBALS['header'] 

Hier gibst du Die Überschrift ein die du haben möchtest!
z.B. $GLOBALS['header'] = 'Deine Videothek'

### Wichtig
die '' einfachen anführungsstriche nicht löschen! Du setzt einen wert einer Variabel.

<img width="1168" height="384" alt="Name" src="https://github.com/user-attachments/assets/f357f60d-eb79-412e-95aa-2d4789e70627" />


***

## * $GLOBALS['main_server']

Hier die Haupt URL wenn von außen erreichbar, wenn nicht und nur im Heimnetzwerk den Rechner namen oder besser die IP !

Hier die URL also z.B:

$GLOBALS['main_server'] = '192.168.172.233' oder
$GLOBALS['main_server'] = 'Mein-COMPUTER' oder
$GLOBALS['main_server'] = 'https://MeineDomain.ORG'


### Wichtig
die '' einfachen anführungsstriche nicht löschen! Du setzt einen wert einer Variabel.


<img width="1168" height="384" alt="URL" src="https://github.com/user-attachments/assets/6e24a43c-4e3d-47c0-bb91-bf48e8efa411" />


***

## * $GLOBALS['main_video_dir'] $GLOBALS['main_serien_dir'] $GLOBALS['info']

Hier die Pfade zu den entsprechenden Ordnern. Das Beste ist alles in separate Ordner mit entsprechenden Ordnern zu Organisieren.
Im einzelnen heißt das das der Serien Ordner und der Filme Ordner sowie der NFO Ordner angelegt werden muss um eine Korrekte und
Fehlerfreie Erkennung der einzelnen Serien und Spielfilme zu gewährleisten. Die NFO daten werden auf einer der weiteren Seiten genauer bearbeitet und nach Dateinamen wie Film oder Serie angelegt und auch ausgelesen.

Beispiele für die Werte der Variabel(n):<br>

Spielfilme:<br>
$GLOBALS['main_video_dir']='./filme/Spielfilme'

Serien:<br>
$GLOBALS['main_serien_dir']='./filme/Serien'

NFO Informations-Daten:<br>
$GLOBALS['info']='_nfo/'
<br>
<img width="1168" height="384" alt="pfad" src="https://github.com/user-attachments/assets/74f6fdb5-8913-4c21-9e90-18e6438489d7" />


***

## * $GLOBALS['v_preload']

Der VideoPlayer in html bietet die Auswahl 'None', 'metadata' und 'auto' diese Option kann hier gewählt werden, sofern möglich
lädt der Videoplayer also daten oder nicht.

das Beispiel dazu:<br>
$GLOBALS['v_preload']='none'

<img width="1168" height="384" alt="meta" src="https://github.com/user-attachments/assets/68f59dfd-c33e-4957-91d0-51370ec1d151" />


***

## * $GLOBALS['autoplay']

Sol der Videoplayer den film pder die Serie Automatisch wiedergeben ?

$GLOBALS['autoplay'] = 'YES' oder für nein $GLOBALS['autoplay'] = 'No'

<img width="1168" height="384" alt="autoplay" src="https://github.com/user-attachments/assets/596e002c-db36-421e-b4a8-7fa55ee78601" />
