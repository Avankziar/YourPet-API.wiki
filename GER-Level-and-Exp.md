# Levels & Exp

Pet haben wie Spieler Level und Erfahrungspunkte (Exp).

Jedes Pet startet normalerweise mit Level 1. In den Pet-ConfigDatein wird dann die Level dadurch definiert, dass ein '_**MaxLevel**_' definiert. Dabei kann das globale MaxLevel genommen kann, welche in der Config von YourPet steht. Jedes Pet kann aber auch einen "lokalen" MaxLevel festlegen. Damit können verschiedenen Pets unterschiedlich "stark" werden.

Um nun herauszufinden wieviel Exp man für Level x braucht muss man sich die Struckturen anschauen, wie es kalkuliert wird.

Bedeutet, am Anfang steht immer pro PetDatei eine "Globale Level Formel". Diese definiert die Levelexp bis eine Neue Formel beim jeweiligen Level eingetrage wird. D.h. das dies ermöglich, spätere Level schwerer oder leichter zu erreichen sind, wenn man die Anzahl an Exp hoch oder runter schraubt.

## Exp Formel

Wie solch eine Formel nun aus?

> level \* 100.0

Bespielsweise, wenn man auf Level 49 ist, braucht man 50 \* 100 = 5000 Exp zum erreichen von Level 50.

Solch eine Formel kann "level" als Replacer für das zu erwartende Level nutzten. Auch sich folgende Konstanten erlaubt:

* pi (PI) = 3.141592653589793
* e (Eulersche Zahl) = 2.718281828459045
* phi (Goldener Schnitt) = 1.61803398874989
* gamma (Euler-Mascheroni-Konstante) = 0.57721566490153
* rzetaIII (Apéry-Konstante) = 1.20205690315959
* eb (Erdős-Borwein-Konstante) = 1.60669515241529
* µ (Ramanujan-Soldner-Konstante) = 1.451369234883
* varpi (Lemniskatische Konstante) = 2.62205755429211

## Exp Verdienst

Pet können Exp auf unterschiedliche Weise verdienen. Jedoch ist jeder dieser Möglichkeiten darauf angewiesen was in deren PetDateien steht.

Mögliche Wege um Exp zu verdienen:

* Entitys töten. Dabei spielt es eine Rolle, welches Entity, da dies dort unterschieden wird.
* Entitys verletzten. Welches spielt keine Rolle.
* Das geben von vanilla Items. Dabei spielt es eine Rolle, welches Item.
* Zeit. Jede 60 Sekunden, erhalt das Pet die angegeben Exp.
* Vote. Jedoch kann es sein, dass durch externe Plugin und Servereinstellungen das Vote nicht beim YourPet Plugin ankommt, es schon anderes wo bearbeitet wird etc.
* AdminBefehl. Standartmäßig /petaddexp, kann Exp an das Pet vergeben, ist auch Konsolenfähig.