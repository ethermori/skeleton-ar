# Skeleton AR

Hra v prohlížeči telefonu: aréna s kostlivci kolem vytištěné černobílé značky, souboj dvou a více hráčů na jedné Wi-Fi.

**Hrát:** otevři https://ethermori.github.io/skeleton-ar/ v telefonu (Safari / Chrome) → *Sdílet → Přidat na plochu*.

1. Vytiskni značku arény (v menu hry *tisk značky arény*, černý čtverec 19 × 19 cm, 100 %) a polož ji na stůl.
2. Jeden hráč **HOST**, ostatní **PŘIPOJIT** – vymění si kód přes displej a kameru. Všichni na stejné Wi-Fi.
3. Namiřte kamery na značku (shora i z boku od 15°, 0,5–2 m; nejdřív chvíli zvrchu); aréna (~70 cm) se postaví kolem ní. Joystick = pohyb, **ÚDER** = úder.

**Souboj v aréně:** každý kostlivec má 3 životy (♥♥♥). Po třetím úderu se rozpadne na kosti a do konce kola je venku. Kdo zůstane poslední, tomu se ukáže **VÍTĚZ** a zahraje fanfára. Po pár sekundách začne nové kolo.

**Katakomby:** na úvodní obrazovce přepni na *Katakomby* a rozlož listy chodeb a místnosti s truhlou (6 listů) ve mřížce ~30 cm. Hra z nich poskládá bludiště s loučemi; nepřátelští kostlivci tě budou chtít zabít, truhlu otevřeš úderem.

**Závody:** na úvodní obrazovce přepni na *Závody*. Jeden hráč dá **HOST** (může jet i sám), ostatní **PŘIPOJIT** a vymění si kód přes kameru (*+ HRÁČ*). Hostitel pod tlačítkem **START** vybere počet kol (1 / 3 / 5 / 10) a odstartuje (🏁 = nový závod). Kdo první projede cíl po posledním kole, tomu se ukáže **VÍTĚZ** a zahraje fanfára; ostatní vidí své místo a výsledkovou listinu s časy, po cíli auto dojede kolo na autopilota. Každý řídí svou formuli z pohledu zezadu, auta do sebe narážejí, nahoře je pozice v závodě, na mini-mapě tečky soupeřů. Levým palcem zatáčíš, pravým posuvníkem dávkuješ plyn (nahoru) a brzdu (dolů); 📱 zapne řízení náklonem, 🎥 přepíná kameru. Na počítači šipky nebo WASD, bonus klávesou E.

**Bonusy v závodě:** projetím barevného krystalu získáš náhodný bonus (jeden naráz, hned k použití), použiješ ho kulatým tlačítkem vedle plynu. 🍒 *Třešně* vystřelí pecku, která letí po trati k nejbližšímu soupeři před tebou; 🍌 *Banán* nechá za tebou slupku; ⭐ *Hvězdička* = 5 s nezničitelnosti (nic tě nezastaví, kdo do tebe narazí, dostane smyk); 🍎 *Jablko* = 5 s obří a těžké auto, které soupeře odráží. 🫛 *Lusk hrášku* se po sebrání rozloupne na 5 kuliček; každým klepnutím vystřelíš jednu, zásah soupeře přibrzdí a cukne jím (bez smyku). Zásah peckou nebo slupkou znamená smyk a ztrátu rychlosti. Vedoucí jezdec dostává spíš banány, poslední spíš hvězdičky a jablka.

Celá hra je jeden soubor `index.html` (three.js, jsQR, kostlivec ze Unity Asset Store „Stylized Free Skeleton“,
animace úderů z „FREE – 32 RPG Animations“). Zdrojový projekt není součástí tohoto repozitáře.
