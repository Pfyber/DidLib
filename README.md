# Knjižnica učil MAKE&LEARN

Spletna knjižnica učil projekta Erasmus+ MAKE&LEARN. Slovensko, srbsko, angleško. Narejena s [Hugo](https://gohugo.io), brez teme in brez dodatkov.

## Dodajanje učila

1. Kopiraj mapo `predloga-ucila/` v `content/ucila/` in jo preimenuj, npr. `content/ucila/novak-ohmov-zakon/`.
2. Izpolni `index.sl.md`. Za `index.sr.md` in `index.en.md` prevedi besedilo, oznake na vrhu (`title:`, `predmet:` …) pa pusti enake.
3. V `slike/` daj `naslovna.jpg` in fotografije korakov (`korak-1.jpg`, `korak-2.jpg` …). Slike so skupne vsem trem jezikom.
4. V `datoteke/` daj STL, SVG ali druge datoteke za izdelavo. Na strani se pokažejo same, kot seznam za prenos.
5. Shrani v GitHub. Stran se posodobi v 1 do 2 minutah.

```
content/ucila/novak-ohmov-zakon/
   index.sl.md
   index.sr.md
   index.en.md
   slike/
      naslovna.jpg
      korak-1.jpg
   datoteke/
      model.stl
      rezanje.svg
```

Če prevoda še ni, ga izpusti. Učilo se pokaže samo v jezikih, za katere obstaja datoteka.

Vrstica o sofinanciranju Erasmus+ je v nogi vsake strani, v besedilo učila je ni treba pisati.

## Polja na vrhu datoteke

| Polje          | Pomen                                         |
| -------------- | --------------------------------------------- |
| `title`        | ime učila                                     |
| `opis`         | en stavek za kartico na prvi strani           |
| `avtorji`      | seznam imen                                   |
| `sola`         | šola                                          |
| `predmet`      | predmet; iz njega so gumbi za filter          |
| `letnik`       | letnik ali razred                             |
| `cas_izdelave` | npr. 4 šolske ure                             |
| `tezavnost`    | lahko, srednje, zahtevno                      |
| `materiali`    | seznam                                        |
| `reciklirano`  | `true` ali `false`                            |
| `orodja`       | seznam                                        |
| `naslovna`     | pot do naslovne slike, `slike/naslovna.jpg`   |
| `aplikacija`   | povezava do spletne aplikacije, lahko prazno  |
| `zvezek`       | povezava do delovnega zvezka, lahko prazno    |
| `licenca`      | CC BY-SA 4.0                                  |
| `draft: true`  | učilo ni objavljeno, vidi se samo pri predogledu |

## Predogled na računalniku

```
hugo server -D
```

Odpri `http://localhost:1313`. Zastavica `-D` pokaže tudi osnutke, na primer `content/ucila/primer-ohmov-zakon/`.

## Objava

Ob vsaki spremembi v veji `main` GitHub Actions stran zgradi in objavi na GitHub Pages. Enkrat nastavi: **Settings → Pages → Source: GitHub Actions**.

Logotip EU: če v `static/img/eu.png` daš uradni znak »Sofinancira Evropska unija«, se pokaže v nogi.

## Zgradba

```
hugo.toml            jeziki in nastavitve
i18n/                besedila vmesnika v treh jezikih
layouts/             predloge strani
static/style.css     videz
content/             vsebina: prva stran, O projektu, učila
predloga-ucila/      prazna predloga za novo učilo
```
