---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-11-16T13:50:35.761738+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "65ca8b51-2432-443a-9fdf-d3601d241c9e"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "knowledge contribution"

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

# 📚 Knowledge Contribution

## Individuálne doplnenie

- **ST044 – Sakalosh Oleksandr, Bc.:** TODO osobný obsah / vlastný príspevok.
- **ST009 – Lykhachov Yehor, Bc.:** téma „Ako nahrať Raspberry Pi OS na microSD a spustiť vlastný Python skript“ (celý príspevok je v sekcii nižšie).
- **ST040 – Mareček Ján, Bc.:** TODO osobný obsah / vlastný príspevok.

Nasledujúce body sú pôvodné pokyny šablóny. Životopis, osobná reflexia ani publikovaný KNIFE sa z komunikácie nedopĺňajú automaticky.


Toto deliverable je v systéme reprezentované ako **KNIFE** — samostatný
príspevok so štandardnou KNIFE štruktúrou (účel, princíp, aplikácia,
detailný článok, tipy, hodnota).

## 🔖 Názov a stručný popis
- Téma, ktorou prispievam
- Prečo je dôležitá

## 🎯 Čo rieši (účel, cieľ)

## 🧩 Ako to rieši (princíp)

## 🧪 Ako to použiť (aplikácia)

---

## ⚡ Rýchly návod (Top)

## 📜 Detailný článok

## 💡 Tipy a poznámky

## ✅ Hodnota / Zhrnutie

## 🗂️ Taxonómia KNIFE
- **Kategória:** (napr. IT, Startup, Teamwork)
- **Typ:** (návod, prípadová štúdia, reflexia)
- **Tagy:** (kľúčové slová)

## 🌍 Referencie
- Linky na zdroje, ktoré som použil

## ST009 – Lykhachov Yehor, Bc.: Ako nahrať Raspberry Pi OS na microSD a spustiť vlastný Python skript

### 🔖 Názov a stručný popis

Praktický návod, ako pripraviť Raspberry Pi od nuly: nahrať operačný systém na kartu microSD, preniesť na ňu vlastný Python skript a spustiť ho na zariadení. Postup je základ pre ďalší vývoj, pretože takto na Raspberry Pi nasadíme akýkoľvek vlastný program. V projekte MemoBox Junior ním spúšťame hry na dotykovom displeji.

Cieľová skupina: študent kurzu, ktorý pracuje s Raspberry Pi prvýkrát.

### 🎯 Čo rieši (účel, cieľ)

Raspberry Pi 3 Model A+ nemá vstavané úložisko, takže bez pripravenej karty microSD sa nespustí. Návod rieši prípravu karty, prvé spustenie a nasadenie vlastného skriptu bez nutnosti pripájať klávesnicu.

### 🧩 Ako to rieši (princíp)

Operačný systém sa zapíše na kartu v počítači pomocou programu Raspberry Pi Imager. Karta potom slúži ako disk Raspberry Pi: obsahuje systém aj naše súbory. Nastavenia, ako sú názov zariadenia, používateľ a Wi-Fi, sa zadajú už pri zápise, vďaka čomu sa dá Pi pripojiť aj z notebooku.

### 🧪 Ako to použiť (aplikácia)

Potrebuješ: Raspberry Pi, kartu microSD, napájací adaptér (5,1 V / 2,5 A), displej a počítač so slotom na kartu alebo s čítačkou kariet.

### ⚡ Rýchly návod (Top)

1. **Stiahni Raspberry Pi Imager** zo stránky raspberrypi.com/software a nainštaluj ho.
2. **Vlož kartu microSD** do počítača (cez slot alebo čítačku kariet).
3. **V Imageri vyber** model Raspberry Pi, operačný systém Raspberry Pi OS (32-bit) s pracovnou plochou a svoju kartu ako úložisko.
4. **Vyplň nastavenia:** názov zariadenia (hostname), meno používateľa a heslo, Wi-Fi. Raspberry Pi Connect nie je potrebný.
5. **Spusti zápis** a počkaj na dokončenie. Ak Windows po zápise ponúkne formátovanie disku, vždy ho **zruš**. Ide o časť s Linuxom, ktorú Windows nevie čítať.
6. **Skopíruj skript** na oddiel `bootfs` (je to jediný oddiel, ktorý Windows zobrazí) do jeho koreňa. Ak sa disk nezobrazí, prideľ mu písmeno v Správe diskov.
7. **Vlož kartu do Raspberry Pi** (slot je na spodnej strane, kontaktmi k doske), pripoj displej a **napájanie pripoj ako posledné**. Prvé spustenie trvá 1 až 2 minúty.
8. **Skopíruj skript do domovského priečinka** a spusti ho v termináli:

   ```bash
   cp /boot/firmware/memory_device.py ~/
   python3 ~/memory_device.py
   ```

   Ak knižnica Pygame chýba, nainštaluj ju príkazom `sudo apt install python3-pygame`.

### 📜 Detailný článok

**Príprava karty.** Imager zapíše na kartu dva oddiely: malý `bootfs` (súborový systém FAT32, čitateľný vo Windows) a veľký systémový oddiel (Linux). Preto Windows po zápise hlási, že disk treba naformátovať. Formátovanie by systém zničilo.

**Prenos skriptu.** Súbor sa skopíruje na `bootfs`, na Raspberry Pi je tento oddiel dostupný v ceste `/boot/firmware`. Tento priečinok je určený len na čítanie pre bežného používateľa, preto sa skript oplatí hneď skopírovať do domovského priečinka (`~`), kde ho možno upravovať.

**Spustenie na displeji.** Hry v Pygame sa na dotykovom displeji ovládajú rovnako ako myšou, takže kód nemusí dotyk riešiť zvlášť. Aby aplikácia nebola prekrytá panelom úloh, otvorí sa v režime celej obrazovky (`pygame.FULLSCREEN | pygame.SCALED`) a ukončí sa klávesom Esc.

**Automatické spustenie (voliteľné).** Skript sa dá spúšťať pri zapnutí pomocou súboru `~/.config/autostart/smvit.desktop` s riadkom `Exec=python3 $HOME/memory_device.py`. Na niektorých verziách systému treba namiesto toho riadok pridať do `~/.config/labwc/autostart`. Použi vždy len jeden spôsob, inak sa aplikácia spustí dvakrát.

### 💡 Tipy a poznámky

- Windows po zápise karty hlási formátovanie: **zruš ho**.
- Na dotykovom displeji sa nemusí zobraziť klávesnica. Príkazy vtedy zadávaj z notebooku cez SSH: `ssh meno@hostname.local` (notebook musí byť v tej istej Wi-Fi sieti).
- Súbor v `/boot/firmware` sa pri úprave z desktopu neuloží a editor môže hlásiť, že súbor mohol zostať prázdny alebo skrátený. Pracovnú kópiu preto drž v domovskom priečinku.
- Napájanie pripájaj až po zapojení displeja a karty.
- Najprv si overuj skript na notebooku, až potom na Raspberry Pi. Tým sa chyby v kóde oddelia od chýb v nastavení zariadenia.

### ✅ Hodnota / Zhrnutie

Po tomto postupe vieš pripraviť funkčné Raspberry Pi a nasadiť naň vlastný Python program. To je základ pre každý ďalší projekt na tomto zariadení, od hier až po meracie a ovládacie aplikácie.

### 🗂️ Taxonómia KNIFE

- **Kategória:** IT
- **Typ:** návod
- **Tagy:** raspberry-pi, microsd, python, pygame, raspberry-pi-os

### 🌍 Referencie

- Raspberry Pi Imager a stiahnutie: [raspberrypi.com/software](https://www.raspberrypi.com/software/)
- Dokumentácia Raspberry Pi: [raspberrypi.com/documentation](https://www.raspberrypi.com/documentation/)
- Human Benchmark (inšpirácia pre hry): [humanbenchmark.com](https://humanbenchmark.com/)
- YouTube: videonávody k Raspberry Pi Imageru. **TODO:** doplniť konkrétny odkaz na video, ktoré sa použilo.
- Claude (AI asistent): pomoc pri príprave postupu a kódu aplikácie.

## Navigácia
- [↩️ Späť](../index.md)
