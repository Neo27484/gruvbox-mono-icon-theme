# Gruvbox Mono

Eine monochrome Variante von **Gruvbox Plus Dark**: warme Grau-Kacheln,
Creme-Glyphen und keine bunten Akzente mehr.

Abgeleitet aus den vier Referenz-Icons `chromium-dark`, `steam-dark`,
`thunderbird-dark` und `lollypop-inverted` des Originalprojekts.

![Vorschau bekannter Apps](preview.png)

![Zufällige Stichprobe](preview-random.png)

## Design

- **Hintergrund-Kacheln:** warme Grautöne (`#3c3836` bis `#504945`) statt
  bunter Gruvbox-Akzente.
- **Glyphen:** Creme (`#ebdbb2` / `#fbf1c7`). Bei ursprünglich hellen Kacheln
  bleiben diese hell und die Glyphe wird dunkel, damit der Kontrast erhalten
  bleibt.
- **Helligkeit:** Die relative Helligkeit der Originalfarben bleibt weitgehend
  erhalten, damit Schattierungen und Details nicht verloren gehen.
- **Unverändert:** Icons ohne Farbakzente sowie alle symbolischen Icons
  (`*/symbolic`) bleiben unangetastet.

## Umfang

Bearbeitet wurden ausschließlich die App-Icons:

- `apps/scalable` (deckt auch `32`, `48`, `scalable@2x` ab)
- `apps/16` (deckt auch `22`, `24`, `16@2x` … ab)

Nicht bearbeitet: `actions`, `animations`, `categories`, `devices`, `emblems`,
`emotes`, `mimetypes`, `panel`, `places`, `status` sowie `symbolic`.

Bearbeitet wurden **5.557 echte SVG-Dateien**; **11.132 Symlinks/Aliase**
bleiben unverändert und verweisen weiterhin auf die bearbeiteten Dateien.

## Installation

```sh
cp -r Gruvbox-Mono ~/.local/share/icons/
gtk-update-icon-cache -f -t ~/.local/share/icons/Gruvbox-Mono
```

Danach das Icon-Theme über die Desktop-Einstellungen auswählen
(z. B. KDE: *Systemeinstellungen → Farben & Designs → Symbole*).

## Lizenz

Dieses Theme ist eine bearbeitete Fassung von **Gruvbox Plus** von Sylwia
Ptasinska und steht daher – wie das Original – unter der
**GNU General Public License, Version 3 (GPL-3.0)**.

- Vollständiger Lizenztext: [`LICENSE`](LICENSE)
- Herkunft und Lizenzen der zugrunde liegenden Icon-Sets: [`Licenses`](Licenses)
- Hinweise zu Marken, Änderungen und Weitergabe: [`NOTICE.md`](NOTICE.md)

Copyright (C) 2026 **[DEIN NAME]** – Änderungen für Gruvbox Mono.

Kurz zusammengefasst: Du darfst das Theme nutzen, verändern und weitergeben,
auch kommerziell, solange du den Lizenztext beilegst, die Urheberangaben
erhältst, Änderungen kennzeichnest und die Quellen mitlieferst.

## Credits

Dieses Theme wäre ohne die Arbeit anderer nicht möglich:

- **Gruvbox Plus** – Sylwia Ptasinska
  ([SylEleuth/gruvbox-plus-icon-pack](https://github.com/SylEleuth/gruvbox-plus-icon-pack), GPL-3.0)
- **Suru Icons** – Sam Hewitt (CC BY-SA / GPL-3.0)
- **Suru++ / Suru++ Ubuntu** – Andrea Bonanni, Gustavo Costa (GPL-3.0)
- **Papirus** – Alexey Varfolomeev und Team (GPL-3.0)
- **Numix** – Numix Team (GPL-3.0)
- **La Capitaine** – Keefer Rourke (GPL-3.0 / MIT)
- **Tela** – Vince Liuice (GPL-3.0)
- **One Dark Icons** – Adhe (GPL-3.0)
- **Breeze** – KDE Contributors (GPL-3.0)
- **Gruvbox Farbpalette** – Pavel Pertsev
  ([morhetz/gruvbox](https://github.com/morhetz/gruvbox), MIT)

Die vollständigen Angaben stehen zusätzlich im Kopf von `index.theme`.

## Änderungen gegenüber dem Original

- Sämtliche bunten Akzentfarben der App-Icons wurden durch neutrale warme
  Grautöne bzw. Creme ersetzt.
- Helle Kacheln behalten ihre Helligkeit und erhalten dunkle Glyphen.
- Änderungsdatum: 2026.
- Das Originalprojekt ist für diese Variante nicht verantwortlich.

## Marken-Hinweis

Die Icons zeigen teilweise Logos von Drittanwendungen. Diese Logos sind Marken
ihrer jeweiligen Inhaber. Die GPL-Lizenz dieses Repositories gewährt keine
Rechte an Marken, Namen oder Logos, und es besteht keine Verbindung zu den
jeweiligen Herstellern.

## Erstellung

Die Umfärbung wurde mit einem eigens dafür geschriebenen Skript durchgeführt
(OpenCode / DeepSeek 4.1 Flash) und anschließend visuell geprüft. Die
ursprünglichen Icon-Zeichnungen stammen von den oben genannten menschlichen
Designern; es wurden keine neuen Icons generiert.

Dies ist ein inoffizielles Community-Projekt.

## Keine Gewährleistung

Das Theme wird ohne jegliche Gewährleistung bereitgestellt, wie in der GPL-3.0
beschrieben.

## License (English summary)

Gruvbox Mono is a modified version of
[Gruvbox Plus](https://github.com/SylEleuth/gruvbox-plus-icon-pack) and is
distributed under the **GNU General Public License v3.0**. See
[`LICENSE`](LICENSE) for the full text, [`Licenses`](Licenses) for third-party
attribution, and [`NOTICE.md`](NOTICE.md) for modification and trademark
notices.

You may use, modify and redistribute this theme, including commercially,
provided you keep the license, the copyright/attribution notices, mark your
changes, and ship the source. Third-party application logos remain trademarks
of their respective owners; this license grants no trademark rights.
