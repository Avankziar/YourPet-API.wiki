# Internes Pet-Verhalten

Dadurch dass nicht alles dynamisch sein kann, erfolgt hier eine Bechreibung der Mechaniken, die intern festgelegt sind.

## Handlungen während eines Ticks

Pro Pet laufen neben den Minecraft Standart Dingen (Bewegung, Animation, Partikel etc.) noch der Pet-Tick ab. Die Zeit wann der Pet-Tick ausgelöst wird,  wird durch den Pet-Config Wert \`_**LogicRunTick**_\` festgelegt, sodass etwas an Performanz vom Server genommen werden kann, da dies nicht jeden Tick laufen sollte. Der Ablauf chronologisch ist wie folgt:

1. Ist der Eigentümer Online? Wenn nein, brich den TickTask ab, da das Pet sehr wahrscheinlich sehr schnell despawnt wird.
2. Ist die Welt, in welchen das Pet ist die gleiche wie beim Eigentümer? Wenn nein, dann wird das Pet zum Eigentümer teleportiert. (Passiert, wenn der Spieler die Welt gewechselt hat)
3. Ist die Distanz zum Eigentümer größer als 65 Blöcke? Wenn ja, teleportiere das Pet zum Eigentümer. (Sollte nur in Ausnahmefällen passieren, da normalerweise das Pet dem Spieler natürlich folgen soll)
4. Es wird 5 Sekunden geschaut ob das Pet das jetztige [Pet-Verhalten](pet-verhalten.md) in der aktuellen WorldGuard-Region (sofern aktiv) erlaubt ist. Falls nicht, wird dieses Verhalten auf Neutral oder wenn auch Neutral nicht erlaubt ist, auf Freundlich gestellt. Sollte sich zu einem späteren Zeitpunkt wieder ALLE Pet-Verhalten erlaubt sein, switch es zurück auf den alten Wert, sofern es auf dem gleichen Server ist.
5. Die Hungermechanik greift, und es gewürfelt anhand der Wahrscheinlichkeit ob das Pet Hunger bekommt, Hunger verursacht. Sollte der Hunger den Schwellwert erreicht haben, wird dem Pet Schaden verursacht.
6. Das Automatische Essen wird alle 4s aktiviert, sofern per [Skill](../skills/#skills-mit-logikhandhabung) frei geschaltet. Das Pet bedient sich am Essensinventar und wenn es dort an Essensitems fündig wird nutzt es diese. Dies bleibt im selben Tick solange aktiv bis die Sättigung mindesten 75% erreicht.
7. Das Heilen durch Sättigung wird jede Sekunde aktiv. Wenn das Pet mindestens unter 100% Sättigung und bis Schwellwert Sättigung hat, heilt es sich. Verursacht aber Hunger.
8. Das Automatische Heilen wird alle 2 Sekunden aktiv, sofern per [Skill](../skills/#skills-mit-logikhandhabung) frei geschaltet und es unter 75% Leben hat. Das Pet sucht im Essensinventar nach Heilitems, wenn es fündig wird, nutzt es 1 Item.
9. Alle 15 Sekunden werden die Effekte in der [Effektverteilung/Beacon](effektverteilung-beacon.md) aktiviert, sofern welche durch Skills freigeschaltet wurden und es per WorldGuard(sofern aktiv) erlaubt wird. Die vergebenen Effekte halten 20 Sekunden.
10. Sofern für das Pet möglich, erhält es alle 60 Sekunden Exp durch die [Level & Exp](../skills/levels-and-exp.md) Mechanik.
11. Zuletzt wird dann noch per PetEntity Klasse separat ein Tick aufgerufen sofern vorhanden.