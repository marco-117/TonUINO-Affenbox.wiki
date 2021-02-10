## Feature: Lautsprecherschalter

Mit einer antiseriellen verschaltung zweier MOSFET, kann man über den Arduino gesteuert,den Lautsprecher Ein- und Ausschalten.
In meinem Fork setzte ich das ein um zu Beginn den Lautsprecher auszuschalten. 
Denkbar wäre auch den Lautsprecher für die Verwendung eines Kopfhörers.


Bei der Wahl der MOSFET muss man auf einen möglichst geringen Widerstand achten.


Über das **#define SPEAKER_SWITCH** wird der Lautsprecherschalter im Programm ergänzt.
Über die folgenden #defines wird die Hardware konfiguriert:


- *#define SpeakerOnPin 8* //digital IO Pin
