Velkominn á robolord wiki-ið!
Búið til af Sigurði Galdri Loftssyni og Thomas Ara Bech.

Þetta eru tvö vélmenni sem ferðast um eins og blind skordýr.
Vélmenni 1 keyrir kóða sem segir til um hvert það fer og sendir svo skipanir á vélmenni 2 þannig að það hreyfist alveg eins og vélmenni 1.

Hægt er að sjá vélmennin í notkun á facebook:
[Vélmenni tækniskólans](https://www.facebook.com/pg/V%C3%A9lmenni-T%C3%A6knisk%C3%B3lans-147435795724228/posts/)

Hérna er flæðirit fyrir kóðan á vélmönnunum:
![](https://raw.githubusercontent.com/Galdur/robolord/master/robolords%20flowchart.png)

Fyrir hvert vélmenni þarf:
* Tvo VEX 2-wire motor 269.
* Tvö VEX dekk og eitt VEX omni-dekk.
* Tvo VEX motor controller 29.
* Vex byggingar efni.
* Fjölmargar skrúfur og festingar.
* Tape.
* Eitt VEX 7.2V 3000mVh NiMH POWER PACK.
* Einn 9V rafhlaða.
* Eitt breadboard.
* Eitt Arduino UNO.
* Eitt Arduino Wireless Proto Shield.
* Einn Ardunio XBee PRO S1.
* Nokkrar snúrur.

Þegar það er búið að sitja vélmennið saman lítur það svona út:
![Front sides](https://raw.githubusercontent.com/Galdur/robolord/master/RoboFront.jpg)
![Back sides](https://raw.githubusercontent.com/Galdur/robolord/master/RoboBack.jpg)
![Under side](https://raw.githubusercontent.com/Galdur/robolord/master/RoboBottom.jpg)

Stillingarnar á XBee-inu eru gerðar í gegnum forrit eins og XCTU
en þar þurfa bæði CH og ID að vera það sama.
Eitt XBee-ið skal hafa MY sem 1 og DL sem 0.
Hitt XBee-ið skal hafa MY sem 0 og DL sem 0.
Hérna er dæmi um hvernig það getur litið út:
![](https://raw.githubusercontent.com/Galdur/robolord/master/Robot1XBee.PNG)
![](https://raw.githubusercontent.com/Galdur/robolord/master/Robot2XBee.PNG)

Fyrir framtíðar útfærslur á þessu mætti bæta við sensorum þannig að vélmennin myndu sýður keyra á veggi og slíkt.
Það væri líka fínt að gera fleiri vélmenni þannig að "swarm"-ið væri stærra og skemmtilegra.
Það væri líka mögulegt að skipta út mótorunum fyrir nákvæmari mótor þannig að vélmennin myndu beygja jafn mikið.
Við gætum líka bætt við einhvarskonar tengi við tölvu þannig að það væri hægt að stjórna vélmönnunum og slökkva á þeim ef þörf er.