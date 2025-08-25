# Skills

Skills sind Fähigkeiten die das Pet durch das Ausgeben von Skillpunkten erwerben kann. Die Skillpunkte erhählt man durch den Levelaufstieg des Pets.

Skills können kann man für die Ingamebenennung komplett ändern. Die meisten Skills können in ihrere Skalierungen auch geändert werden, bspw. mehr Attributesmodifikator etc. Dies passiert alles in den Skilldateien, welche komplett kommentiert sind! Deshalb hier nur eine Übersicht dieser.

Skill sind in mehrere Kategorien einteilbar.&#x20;

_**ACHTUNG!** Die auftretenden Namen der Skills sind die der Dateinamen, nicht die Ingamenamen!_

## Skills mit KI-Zielen

|     Skill    |               KI-Ziel               |                                                           Beschreibung                                                          | Vorraussetztende Skills |
| :----------: | :---------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------: | :---------------------: |
|   Defender   |           DefendOwnerGoal           |                                  Zielt Angreifer an, welcher den Eigentümer angegriffen haben.                                  |            /            |
|    Sniffer   | SearchAndPickUpItemsOnTheGroundGoal |                             Such, findet und läuft zu den fallengelassen Items um diese aufzuheben.                             |           Mule          |
|   Duellant   |        DuelWithOtherPetsGoal        |             Zielt auf anderen Pet in einem bestimmten Bereich um den Eigentümer. Erlaubt das Pet-Verhalten Duellant.            |            /            |
|   Gladiator  |            GladiatorGoal            |      Zielt auf andere Pets und Spieler in einem bestimmten Bereich um den Eigentümer. Erlaubt das Pet-Verhalten Gladiator.      |            /            |
| AreaDefender |            DefendAreaGoal           |    Zielt auf alle feindlichen Mobs in einem bestimmten Bereich um den Eigentümer. Erlaubt das Pet-Verhalten ArealVerteidiger.   |            /            |
|   Aggressor  |            AggressorGoal            | Zielt auf alle Entiyts außer dem Eigentümer in einem bestimmten Bereich um den Eigentümer. Erlaubt das Pet-Verhalten Aggressiv. |            /            |

## Skills mit Inventaren

<table data-full-width="true"><thead><tr><th align="center">Skill</th><th align="center">Beschreibung</th></tr></thead><tbody><tr><td align="center">FoodHoarders</td><td align="center">Erlaubt die <a href="../pet-inventare.md#essensinventar">Essensinventare</a>.</td></tr><tr><td align="center">Mule</td><td align="center">Erlaubt die <a href="../pet-inventare.md#lagerinventare">Lagerinventare</a>.</td></tr></tbody></table>

## Skills mit Effekten

Skills mit Effekten werden durch den Configpfad '_**AdditionalPotionEffect**_' bestimmt. Dieser erlaubt mehrere Effekte und kann auf unterschiedliche Arten gebaut werden. Standartgemäß sind diese Effekte aber immer einzeln drin. Und immer kumulativ, bedeutet umsohöher das Skilllevel umsohöher der Effekt. Jedoch kann man auch "feste" Effektstufen bauen, dafür nutzt man hinter dem Effektnamen ein Semikolon ';' und dann die Zahl. Achtung! Die Zahl muss um eins nach unten korregiert werden, da ein Effekt der Stufe 1 eine 0 in der Config verlangt.

[Effekte können hier nachgeschaut werden.](https://de.minecraft.wiki/w/Statuseffekt)

[Hier könnt ihr nachschlagen warum die anderen 16 nicht als Standard mit eingebaut wurden.](../ki-der-pets/effektverteilung-beacon.md#warum)

|      Skill     |       Effekt       |
| :------------: | :----------------: |
|   Absorption   |     Absorption     |
|    Blindness   |      Blindheit     |
|  ConduitPower  |     Meereskraft    |
|  DolphinsGrace | Gunst des Delphins |
| FireResistance |   Feuerresistenz   |
|      Haste     |        Eile        |
|   HealthBoost  |     Extra Leben    |
|     Hunger     |       Hunger       |
|    JumpBoost   |     Sprungkraft    |
|      Luck      |        Glück       |
|   NightVision  |     Nachtsicht     |
|     Poison     |     Vergiftung     |
|  Regeneration  |    Regeneration    |
|   Resistance   |      Resistenz     |
|   SlowFalling  |    Sanfter Fall    |
|    Slowness    |     Langsamkeit    |
|      Speed     |    Schnelligkeit   |
|    Strenght    |       Stärke       |
| WaterBreathing |    Wasseratmung    |
|    Weakness    |      Schwäche.     |

## Skills mit Logikhandhabung

|      Skill      |                                        Beschreibung                                       | Skillvorraussetztung |
| :-------------: | :---------------------------------------------------------------------------------------: | :------------------: |
|     Mounting    |            Erlaubt das Aufsteigen/Besteigen eines Pets. Jedoch keine Steuerung.           |           /          |
| HorsebackRiding |                         Erlaubt das Reiten des Pets wie ein Pferd.                        |       Mounting       |
|    SwimRiding   |                            Erlaubt das Pet im Wasser zu reiten.                           |       Mounting       |
|   GlideRiding   |                          Erlaubt das Pet im Gleitflug zu reiten.                          |       Mounting       |
|  HoverflyRiding |                          Erlaubt das Pet im Hoverflug zu reiten.                          |       Mounting       |
|    DinnerTime   |   Erlaubt dem Pet sich Essen aus dem Essensinventar zu nehmen um den Hunger zu stillen.   |     FoodHoarders     |
|    SelfHealer   | Erlaubt dem Pet sich Heilitems aus dem Essensinventar zu nehmen um sich selbst zu heilen. |     FoodHoarders     |

## Skills mit "MartialArts"

|   Skill   |                                  Beschreibung                                 |
| :-------: | :---------------------------------------------------------------------------: |
| Multishot | Erlaubt pro Skilllevel ein Projektil mehr abzuschießen bei einem Fernangriff. |

## Skills mit Attributsmodifikatoren

|         Skill         |                              Beschreibung                             |
| :-------------------: | :-------------------------------------------------------------------: |
|    HealthMultiplier   |            Ermöglicht pro Skilllevel 10% mehr Lebenspunkte.           |
| MeleeDamageMultiplier |  Ermöglicht pro Skilllevel 10% mehr Schaden in einem Nahkampfangriff. |
| RangeDamageMultiplier | Ermöglicht pro Skilllevel 10% mehr Schaden in einem Fernkampfangriff. |