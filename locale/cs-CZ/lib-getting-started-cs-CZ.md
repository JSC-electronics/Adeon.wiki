# Začínáme

## Podporovaný HW

### Vývojové kity

Knihovna je primárně určena pro vývojové kity Arduino, Uno, Mega a Due, pro které jsou spuštěny unit testy. S drobnými změnami je však možné ji využít i s jinými vývojovými kity (nejen Arduino).

### GSM moduly

Knihovna není závislá na použitém GSM modulu, protože příjem SMS zprávy, zjištění tel. čísla a získání obsahu zprávy musí v programu zajistit uživatel ([více zde](https://github.com/JSC-electronics/Adeon/wiki/lib-processing-incoming-message-cs-CZ)). Nicméně v případě použití GSM modulů značky SIMCom jsou v knihovně příslušné funkce dostupné.

## Instalace knihovny

### Arduino IDE  

1. Spusťte vývojové prostředí Arduino IDE
2. Otevřete *Manažér knihoven* (klávesová zkratka *CTRL+SHIFT+I* nebo cesta *Projekt → Přidat knihovnu → Spravovat knihovny*)
3. Do pole vyhledávání napište *Adeon*
4. Klikněte na *Instalace*

### PlatformIO

1. Spusťe vývojové prostředí PlatformIO IDE
2. Klikněte na "Libraries"
3. Do pole vyhledávání (*Search libraries...*) napište *Adeon*
4. Otevřete vyhledanou knihovnu a klikněte na *Install*

## Zdroje informací

Při práci s knihovnou můžete využít následující zdroje:

* Tato [Wiki dokumentace](https://github.com/JSC-electronics/adeon/wiki)
* Rozšířená dokumentace [Doxygen](https://jsc-electronics.github.io/Adeon)
* [Příklady](https://github.com/JSC-electronics/Adeon/tree/master/examples)
* Články na Arduino návodech – [díl I.](https://navody.arduino-shop.cz/technikuv-blog/automatizace-pomoci-sms-zprav-dil-1.-aplikace-adeon.html), díl II. (již brzy), díl III. (již brzy)

[//]: # (Poslední bod pouze v cs-CZ a sk-SK)

V případě problémů, návrhů či připomínek můžete vývojáře kontaktovat na emailové adrese [adeon@jsc-electronics.cz](adeon@jsc-electronics.cz).
