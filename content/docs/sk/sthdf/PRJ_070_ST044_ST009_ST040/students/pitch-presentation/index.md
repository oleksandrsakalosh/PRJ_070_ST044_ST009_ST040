---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-11-16T13:50:35.762248+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "31d10967-741b-466b-bd4b-65e9a6c3c2f4"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "pitch presentation"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "{{DESCRIPTION}}"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Roman Kazicka"

# Zoznam autorov – generuje skript
authors:
  - "Roman Kazicka"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: ""

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: ""

# Priorita (low/medium/high) – voliteľné
priority: ""

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: []


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-11-16 14:50"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-11-16 14:50"

# Stav dokumentu – default "backlog"
status: "backlog"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Roman Kazicka"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2025 Roman Kazicka"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Roman Kazicka"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---

<!-- SDLC_INSTANCE_ID: PRJ_070_ST044_ST009_ST040 -->

# 🎤 Pitch Presentation

## Osnova pitchu – návrh, 5–7 minút

1. **Problém / hypotéza:** pedagóg potrebuje jednoduchú stolovú aktivitu zameranú na pamäť a pozornosť. TODO overiť rozhovorom s pedagógom.
2. **Riešenie:** Raspberry Pi, dotykový displej a päť hier (Memory, Chimp, Whack-a-Mole, Rock-Paper-Scissors, Reaction Time) v jednom 3D kryte.
3. **Hodnota:** priama interakcia a opakovateľné herné úlohy. Rozvoj pamäti zostáva hypotézou.
4. **Stav:** model a poster sú dostupné, herný softvér s piatimi hrami funguje na Pi a bol opakovane testovaný ručne; kryt je hotový.
5. **Tím:** ST044, ST009, ST040; príspevky sú evidované v Project Summary; TODO formálne roly.
6. **Výzva:** zabezpečiť výrobu, overiť prototyp a získať spätnú väzbu.

### Vizuálny prehľad projektu

![Princíp projektu MemoBox Junior](../../assets/diagrams/projekt-koncept.png)

### Text pitchu (5 – 7 minút, hovorí ST009 za tím)

**1. Úvod a problém**

Dobrý deň, volám sa Yehor Lykhachov a hovorím v mene nášho tímu. Predstavíme vám projekt MemoBox Junior.

Pamäť a reakciu využívame každý deň, no málokto si ich vedome trénuje. Existujú online testy, napríklad Human Benchmark, kde si môžeme otestovať pamäť alebo reakčný čas. Fungujú však len na počítači alebo telefóne, potrebujú internet a nemajú žiadnu fyzickú interakciu. Naša hypotéza je, že jednoduché herné úlohy v samostatnom zariadení môžu byť prístupnejším spôsobom, ako si pamäť a reakciu hravo trénovať. Zdôrazňujeme, že ide o hypotézu: vplyv na pamäť sme zatiaľ nemerali.

**2. Riešenie**

MemoBox Junior je malé samostatné stolové zariadenie. Jeho základom je Raspberry Pi 3 Model A+ s dotykovým displejom a vlastným 3D tlačeným krytom. Na displeji beží aplikácia v Pythone s knižnicou Pygame, ktorá ponúka päť hier.

V hre Memory Test treba zopakovať čoraz dlhšiu postupnosť rozsvietených políčok. V Chimp Teste si zapamätáte rozmiestnenie čísel a po ich skrytí ich klikáte vo vzostupnom poradí. Whack-a-Mole testuje rýchlosť: kruhy sa objavujú čoraz rýchlejšie a treba ich stihnúť klepnúť. Kameň-papier-nožnice sa hrajú proti počítaču. A Reaction Time meria priemerný reakčný čas z piatich kôl.

Zariadenie sa ovláda len dotykom a na hranie nepotrebuje ani počítač, ani internet.

**3. Hodnota**

Hodnotu vidíme v priamej interakcii a v opakovateľných herných úlohách: hráč hneď vidí svoj výsledok a môže sa pokúsiť ho zlepšiť. Verím, že pravidelné opakovanie môže pomáhať pamäti a reakcii, ale znovu: je to hypotéza, nie dokázaný výsledok.

Náš poster navrhuje využitie napríklad v materských školách. Je to zatiaľ len námet. Nemáme ho overený rozhovorom s pedagógom ani s deťmi a netvrdíme, že produkt je pre konkrétny vek bezpečný alebo preukázateľne užitočný.

**4. Aktuálny stav**

Softvér je hotový a všetkých päť hier funguje na Raspberry Pi. Tím ho opakovane testoval ručne priamo na zariadení; automatické testy sme nevytvorili. Hardvér sme zostavili a funguje: Raspberry Pi, dotykový displej, karta microSD a napájanie. Kryt je hotový; na jeho výrobu sme využili 3D tlač v SmartLabe. Celý projekt sme zvládli za menej ako tri mesiace a rozpočet na všetko je približne 80 eur. Súčasne projekt modelujeme v nástroji Enterprise Architect podľa metodiky 7Ds.

**5. Tím**

Sme traja študenti. Oleksandr Sakalosh pripravil poster, kontaktoval SmartLab a spravuje tímový repozitár. Ján Mareček poskytol a otestoval displej a zdieľal modely a súbory STL pre kryt. Ja som prišiel s pôvodným nápadom, napísal väčšinu softvéru, organizoval projekt, nakúpil hardvér a pripravil časť diagramov.

**6. Výzva a ďalšie kroky**

Najväčšou výzvou bola samotná realizácia: problémy s hardvérom, ťažkosti pri vývoji softvéru a rozdelenie úloh v tíme. Ďalej nás čaká doplniť dokumentáciu a diagramy, vyskúšať zariadenie v hotovom kryte a pripraviť finálnu prezentáciu. Potom chceme získať spätnú väzbu od skutočných používateľov.

Ďakujem za pozornosť, radi odpovieme na vaše otázky.

### Vizuálny podklad

![Poster konceptu MemoBox Junior](../../assets/poster.png)

Poster používa marketingové tvrdenia o odolnosti, bezpečnosti a prínose učenia. Dokumentácia ich nepovažuje za overené vlastnosti. Zobrazené deti a zariadenie nie sú dôkazom používateľského testovania.

**TODO:** finálne slajdy, termín, ukážka funkčného zariadenia a detailné výsledky skúšok. Hovorí ST009 za celý tím. Cenový a obchodný model nie je dohodnutý.

## Navigácia

- [↩️ Späť](../index.md)

Podklady a rozlíšenie stavov: [evidencia zdrojov](../../projects/7ds/01.D1-Management/05.WorkActivitiesEvidence/index.md).
