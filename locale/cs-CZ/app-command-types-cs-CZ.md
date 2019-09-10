# Typy příkazů

Mobilní aplikace využívá dva různé typy příkazů - standardní text nebo příkaz v podobě parametru/hodnoty.

## Typ příkazu - standardní text

Tento typ je určen pro použití s komerčními/obchodními GSM bránami či zařízeními. Každý výrobce využívá rozdílný SMS formát příkazů/zpráv, tudíž typ příkazu ve formě standardního textu dává uživateli svobodu při definování konkrétní zprávy (dle dokumentace GSM zařízení) bez omezení, kromě délky textu omezené maximálně na 160 znaků.
Uživatel také může pro každý příkaz definovat specifický název.

### Příklad definování typu příkazu - standardní text pro RTU5024 GSM relé

Naším cílem je zapnout GSM relé na 30 sekund. Dle dokumentace RTU5024, příkaz bude vypadat nějak takto:

```text
Obecný příkaz:                        <heslo>GOT<čas>#
Konkrétní příkaz s heslem "1234":  1234GOT30#
```

V aplikaci Adeon uživatel může definovat příkaz například takto: 

```text
Popis příkazu: Zapni relé na 30 sekund
Text:                1234GOT30#
```

## Typ příkazu - parametr/hoodnota

Tento typ je určen pro vývojáře pro použití s vestavěnými systémy. Uživatel může určit název parametru a jeho hodnotu s danými omezeními:

- Maximální délka názvu parametru je 16 znaků
- Název parametru může obsahovat pouze písmena (velká i malá) a čísla bez mezer
- Hodnota čísla může být v rozmezí 0-65535 (unsigned int)

Aplikace Adeon využívá specifické formátování SMS zprávy pokud je vybrán typ příkazu - parametr/hodnota: 

- První část obsahuje posledních 5 znaků z md5 hashe, dvojtečku a mezeru: "xxxxx". Hash se počítá z formátovaného textu z části #2 do části #N, kde část #N obsahuje poslední hodnotu posledního parametru dané SMS zprávy
- Druhá část obsahuje název #1 parametru, mezeru, rovnítko a mezeru: "název1parametru = "
- Třetí část obsahuje hodnotu #1 parametru a středník: "hodnota1;"
- Čtvrtá část (pokud je zaslán více jak jeden příkaz) obsahuje název #2 parametru, mezeru, rovnítko a mezeru: "název2parametru = "
- Pátá část obsahuje hodnotu #2 parametru a středník: "hodnota2;"
- N-tá část obsahuje název #N parametru, mezeru, rovnítko a mezeru: "názevNparametru = "
- N-tá část obsahuje hodnotu #N parametru a středník: "hodnotaN;"

```text
Posledních 5 znaků md5 hashe: název1parametru = hodnota1;název2parametru = hodnota2;názevNparametru = hodnotaN;
```

### Příklad vytvoření SMS zprávy se dvěma příkazy parametr/hodnota

Pro název1parametru = 125 a název176parametru = 65000 bude SMS zpráva vypadat takto:

```text
e8938: název1parametru = 125;název176parametru = 65000;
```
