# Typy príkazov

Adeon využíva dva rôzne typy príkazov - **textový** (pre použitie s komerčnými GSM zariadeniami) a **parametrický** (pre vývojárov, pre použitie so vstavanými programovateľnými kitmi).

## Textový príkaz

Tento typ je určený na použitie s komerčnými GSM zariadeniami, ktoré majú definovaný zoznam SMS príkazov. Pomocou nich je možné zariadenie ovládať či zisťovať jeho stav. Niektoré GSM moduly umožňujú skombinovať i viac príkazov a následne ich odoslať v jednej SMS správe. Takéto (samostatné či kombinované) príkazy je možné do aplikácie Adeon uložiť, pomenovať a následne ich opakovane používať. Tieto preddefinované správy môžu mať dĺžku najviac 160 znakov.

### Príklad použitia textového príkazu pre GSM relé RTU5024

V ukážke je cieľom zapnúť GSM relé na 30 sekúnd. Podľa dokumentácie RTU5024 je príkaz definovaný následovne:

```text
Všeobecný príkaz:                  <heslo>GOT<čas>#
Konkrétny príkaz s heslom "1234":  1234GOT30#
```

V aplikácii Adeon používateľ môže definovať príkaz napríklad takto:

```text
Popis príkazu: Zapni relé na 30 sekúnd
Text:          1234GOT30#
```

## Parametrický príkaz

Tento typ je určený pre vývojárov pre použitie so vstavanými systémami (napr. Arduino, Raspberry Pi, Nucleo). Na rozdiel od textového príkazu, kde je formát správy ľubovoľný (iba obmedzený dĺžkou 160 znakov), je parametrický príkaz definovaný menom a číselnou hodnotou s týmito obmedzeniami:

- Maximálna dĺžka názvu parametra je 16 znakov
- Názov parametra môže obsahovať iba písmená (veľké i malé) a čísla bez medzier
- Hodnota čísla môže byť v rozsahu 0-65535 (uint16_t)

### Formát SMS správy

Pokiaľ je vybraný parametrický typ príkazu, aplikácia Adeon využíva špecifické formátovanie SMS správy:

| Časť | 1 |  | 2 |  | 3 |  | 4 |  | 5 |  | 6 |  | 7 |  |
|:-----------:|:--------:|:--:|:-----------------:|:---:|:---------:|:-:|:-----------------:|:---:|:---------:|:-:|:-----------------:|:---:|:---------:|---|
| Všeobecný tvar | hash md5 | :_ | názov parametra 1 | \_=_ | hodnota 1 | ; | názov parametra 2 | \_=_ | hodnota 2 | ; | názov parametra N | \_=_ | hodnota N | ; |
| Príklad 1 | 503b2 | :_ | param1 | \_=_ | 125 | ; | param2 | \_=_ | 42 | ; | param176 | \_=_ | 65131 | ; |
| Príklad 2 | 9e8df | :_ | nazov1 | \_=_ | 68 | ; | nazov2 | \_=_ | 7452 | ; |  |  |  | |

![icon-info](https://raw.githubusercontent.com/wiki/JSC-electronics/Adeon/images/icon_info.png) **Poznámka:** Symbol „\_" v tabuľke znamená medzeru.

- Prvá časť obsahuje posledných 5 znakov z hashu md5. Hash sa vypočíta z formátovaného textu od časti #2 do časti #N (vrátane medzier, bodkočiarok a dvojbodiek), kde časť #N obsahuje poslednú hodnotu posledného parametra vygenerovaného textu (SMS správy). Nasleduje dvojbodka a medzera.
- Druhá časť obsahuje názov prvého parametra. Nasleduje medzera, symbol „=" a medzera.
- Tretia časť obsahuje hodnotu prvého parametra. Nasleduje bodkočiarka.
- Štvrtá časť (pokiaľ sa odosiela viac príkazov v jednej SMS správe) obsahuje názov druhého parametra. Nasleduje medzera, symbol „=" a medzera.
- Piata časť obsahuje hodnotu druhého parametra. Nasleduje bodkočiarka.
- (N–1)-tá časť (pokiaľ sa odosiela N príkazov v jednej SMS správe) obsahuje názov Ntého parametra. Nasleduje medzera, symbol „=" a medzera.
- N-tá časť obsahuje hodnotu N-tého parametra. Nasleduje bodkočiarka.
