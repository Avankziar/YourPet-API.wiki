# Pet-Inventare

Für Pets gibt es 2 Inventartypen:

* "Esseninventar"
* Lagerinventar.

## Essensinventar

Auch wenn es "Esseninventar" genannt wird, werden/sollten hier die Items eingelagert werden, welche das Pet aktiv nutzten kann.

Darunter fallen alle Pet-Essen-, Heil- und Wiederbelebungsitems. Tränke sind geplant.

Je nach Skill, können Pets diese Items selbstständig und automatisch benutzten wenn diese es brauchen. Mehr dazu bei den [Logikskills](skills/#skills-mit-logikhandhabung).

Die Größe des Essensinventar ist auf 54 Slots oder 1 Doppelkisten begrenzt, damit Logikabfragen vom Plugin begrenzt sind.

## Lagerinventare

Lagerinventare, also Mehrzahl, sind die Inventare wo Spieler oder das Pet selbst Items lagern können. Hier werden aber keine Logikabfragen, wie beim Esseninventar gemacht. Bedeutet das Pet bedient sich **nicht** an den Items in den Lagerinventaren.

Je nach dem wie der Skill in der Config hinterlegt wird, werden pro Skilllevel unterschiedlich viele Lagerinventarreihen dem Pet hinzugegeben. Pro Lagerinventarreihe, werden 9 Slots freigegeben. Sollte die Anzahl der Lagerinventarreihe mehr als ein Vielfaches von 6 überschreiten, wird ein neues "GuiInventar" angebrochen.&#x20;

Maximal sind 52 Doppelkisteninventare möglich. Das sind 6 \* 52 = 312 Lagerinventarreihen oder 2808 Slots. Euch hindert keiner daran, dass mit Shulkernkisten vollzupacken ;) .

## Was passiert beim Reskillen?

Wenn man ein Pet reskillt, werden alle Skills die man gekauft hat, gelöscht und dessen Skillpunktkosten zurückgesetzt. Nun, was ist aber mit den Items in den Pet-Inventare?

Ganz einfach, alle droppen nun bei der Spielerposition. Aber keine sorge, für 2 min gehört alleine euch diese Items und keine kann diese Aufnehmen. Danach ist _Wild Wild West_.