# Clavier Corne 36 touches — ZMK

Configuration ZMK pour une Corne split 3 x 5 + 3 touches par moitié, avec :

- un portage du layout **BÉPO** ;
- une variante **français canadien CSA** ;
- des couches pour les symboles, la navigation, les chiffres, les fonctions et le Bluetooth ;
- des modificateurs sur la rangée centrale ;
- des combinaisons pour changer rapidement de mode ;
- des écrans Nice!View.

## Matériel

- Corne avec 36 positions de touches ;
- contrôleur `nice_nano_v2` ;
- shields `nice_view_adapter` et `nice_view_battery`.

La matrice de compilation se trouve dans [build.yaml](build.yaml).

## Installation

1. Ajouter ce dépôt comme dépôt ZMK dans GitHub Actions.
2. Modifier [corne.keymap](config/corne.keymap) pour adapter le layout.
3. Pousser les modifications sur GitHub.
4. Télécharger les deux fichiers `.uf2` produits par le workflow.
5. Flasher un fichier sur chaque moitié du clavier.

Le firmware est compilé pour :

- `corne_left` ;
- `corne_right`.

## Couche de position

Cette couche virtuelle n’est pas une couche activable. Elle indique l’index ZMK de chaque position ; les index sont les mêmes dans toutes les couches.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│  0 │  1 │  2 │  3 │  4 │  5 │   │  6 │  7 │  8 │  9 │ 10 │ 11 │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│ 12 │ 13 │ 14 │ 15 │ 16 │ 17 │   │ 18 │ 19 │ 20 │ 21 │ 22 │ 23 │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│ 24 │ 25 │ 26 │ 27 │ 28 │ 29 │   │ 30 │ 31 │ 32 │ 33 │ 34 │ 35 │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ 36     │ 37     │ 38     │   │ 39     │ 40     │ 41     │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche BÉPO

La couche principale est BÉPO. Les moitiés gauche et droite sont symétriques autour des pouces.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │ B  │ É  │ P  │ O  │ È  │   │ ^  │ V  │ D  │ L  │ J  │    │
├────┼────┼────┼────┼────┼────┼   ├────┼────┼────┼────┼────┼────┤
│    │ A  │ U  │ I  │ E  │ ,  │   │ C  │ T  │ S  │ R  │ N  │    │
├────┼────┼────┼────┼────┼────┼   ├────┼────┼────┼────┼────┼────┤
│    │ À  │ Y  │ X  │ .  │ K  │   │ ’  │ Q  │ G  │ H  │ F  │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ ESC    │ BSPC   │ ENT    │   │ ALTGR  │ SPC    │ TAB    │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 1 — SPECIAL

Accessible en maintenant le pouce gauche extérieur ou droit extérieur.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │ =  │ °  │ ≠  │ ′  │    │   │    │    │    │    │ Z  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ $  │ #  │ –  │ ¶  │    │   │ Ç  │    │    │    │ M  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ %  │ `  │ ‰  │ ″  │    │   │    │    │    │    │ W  │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ 36     │ 37     │ 38     │   │ 39     │ 40     │ 41     │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

Les touches du côté gauche conservent les modificateurs `WIN`, `ALT`, `CTRL` et `SHIFT` sur `$`, `#`, `–` et `¶`.

## Couche 2 — SYMBOLES

Maintenir le pouce gauche ou droit central pour afficher les symboles.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │ „  │ “  │ ”  │ ⩽  │ ⩾ │   │    │ ¼  │ ½  │ ¾  │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ "  │ «  │ »  │ (  │ )  │   │ @  │ +  │ -  │ /  │ *  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ —  │ <  │ >  │ [  │ ]  │   │ ^  │ ±  │ −  │ ÷  │ ×  │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 3 — GAME

Disposition BÉPO directe sans modulateurs home-row ni couches sur les pouces.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │ B  │ É  │ P  │ O  │ È  │   │ ^  │ V  │ D  │ L  │ J  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ A  │ U  │ I  │ E  │ ,  │   │ C  │ T  │ S  │ R  │ N  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ À  │ Y  │ X  │ .  │ K  │   │ ’  │ Q  │ G  │ H  │ F  │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ ALT    │ SFT    │ ENT    │   │ TAB    │ SPC    │ ESC    │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

Le pouce gauche intérieur donne `ENTRÉE` en tap et `FCTN` en hold.

## Couche 4 — FR-CA

Disposition principale du français canadien CSA.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │B   │ É  │ P  │ O  │ È  │   │^/! │ V  │ D  │ L  │ J  │    │
│    │BLTH│    │    │    │    │   │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ A  │ U  │ I  │ E  │, ; │   │ C  │ T  │ S  │ R  │ N  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │À   │ Y  │ X  │. : │ K  │   │' ? │ Q  │ G  │ H  │F   │    │
│    │FCTN│    │    │    │    │   │    │    │    │    │FCTN│    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ ESC    │ BSPC   │ ENT    │   │ RALT   │ SPC    │ TAB    │
   │ SPEC   │ SYM    │ NAV    │   │        │ SYM    │ SPEC   │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

Cette couche utilise les modificateurs home-row, les couches `FR_CA_SPC`, `FR_CA_SYM`, `FR_CA_FCTN`, `NAV` et `ALTDR`, ainsi que les macros Cédille, È, À et autres caractères CSA.

## Couche 5 — FR-CA SPECIAL

Accessible en maintenant un pouce extérieur depuis `FR_CA`.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │ =  │ °  │    │    │    │   │    │    │    │    │ Z  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ $  │ #  │    │ ¶  │    │   │ Ç  │    │    │    │ M  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ %  │ `  │    │    │    │   │    │    │    │    │ W  │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 6 — FR-CA SYMBOLES

Accessible depuis les pouces centraux en variante CSA.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │    │    │    │    │    │   │    │    │¼  │½  │¾  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ "  │ «  │ »  │ (  │ )  │   │ @  │ +  │ -  │ /  │ *  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │ <  │ >  │ [  │ ]  │   │ ^  │ ±  │    │    │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 7 — NUMPAD

Activée/désactivée par la combinaison des positions 1 à 4.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │    │    │    │    │    │   │ 7  │ 8  │ 9  │ /  │ *  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │ 4  │ 5  │ 6  │ -  │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │ 1  │ 2  │ 3  │ +  │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │ 0      │ .      │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 8 — BLTH

Accessible en maintenant la touche `B` sur BÉPO ou FR-CA.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │    │    │    │    │    │   │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │BT0 │BT1 │BT2 │BT3 │BT4 │   │CLR │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

- `BT0` sélectionne le profil Windows et retourne à BÉPO.
- `BT1` sélectionne le profil macOS et active `MACOS`.
- `BT2`, `BT3`, `BT4` sélectionnent les profils supplémentaires.
- `CLR` efface le profil actuel.

## Couche 9 — MACOS

Couche intermédiaire activée par le profil Bluetooth 1.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │    │    │    │    │    │   │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │ ENT    │   │        │        │        │
   │        │        │ NAV_MAC│   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

Le pouce gauche intérieur donne accès à `NAV_MAC` en maintenant `ENTRÉE`.

## Couche 10 — NAV_MAC

Navigation adaptée à macOS, activée depuis `MACOS`.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │    │    │PS  │    │    │   │PGUP│HOME│UP  │END │SCR↑│    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │ALT │    │    │   │PGDN│LEFT│DOWN│RGHT│SCR↓│    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ SOFT   │        │        │   │ CAPS   │        │ APP    │
   │ OFF    │        │        │   │ WORD   │        │ SWITCH │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

La touche extérieure droite utilise la macro de changement d’application macOS avec `Ctrl+Tab`.

## Couche français canadien CSA

La couche `FR-CA` reprend la disposition principale avec les caractères propres au canadien français. Elle utilise les couches `FR_CA_SPC`, `FR_CA_SYM`, `FR_CA_FCTN` et `ALTDR`.

Accès :

- appuyer sur les quatre touches situées aux positions 25 à 28 pour passer en `FR-CA` ;
- appuyer sur les quatre touches situées aux positions 31 à 34 pour revenir en BÉPO.

Les touches de base de cette variante comprennent `É`, `È`, `À`, `Ç`, `ù`, ainsi que les accents et ponctuations canadiennes.

## Couche 11 — FCTN

Accessible en maintenant `À` ou `F` sur BÉPO, ou via la combinaison des positions 7 à 10.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │F1  │F2  │F3  │F4  │F5  │   │F6  │F7  │F8  │F9  │F10 │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ 1  │ 2  │ 3  │ 4  │ 5  │   │ 6  │ 7  │ 8  │ 9  │ 0  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │VOL↓│MUTE│VOL↑│F11 │   │F12 │PRÉC│STOP│LECT│SUIV│    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

Les touches multimédia conservent des modificateurs tactiles : `ALT` sur Volume -, `CTRL` sur Muet, `SHIFT` sur Volume + et leurs équivalents à droite.

## Couche 12 — NAV

Accessible en maintenant le pouce gauche intérieur depuis BÉPO ou FR-CA.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │    │    │PS  │    │    │   │PGUP│HOME│UP  │END │SCR↑│    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │PGDN│LEFT│DOWN│RGHT│SCR↓│    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │   │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │ SOFT   │        │        │   │ CAPS   │        │ APP    │
   │ OFF    │        │        │   │ WORD   │        │ SWITCH │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 13 — ALTDR

Couche de caractères complémentaires CSA activée par la touche Alt Gr sticky depuis `FR_CA`.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │ |  │ ´  │ &  │    │ `  │   │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │ ù  │ ¨  │    │ '  │   │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ \  │ {  │ }  │ …  │ ~  │   │    │    │ µ  │    │    │    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Couche 14 — FR-CA FCTN

Accessible en maintenant `À` ou `F` dans `FR_CA`.

```text
Gauche                                                     Droite
┌────┬────┬────┬────┬────┬────┐   ┌────┬────┬────┬────┬────┬────┐
│    │F1  │F2  │F3  │F4  │F5  │   │F6  │F7  │F8  │F9  │F10 │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │ 1  │ 2  │ 3  │ 4  │ 5  │   │ 6  │ 7  │ 8  │ 9  │ 0  │    │
├────┼────┼────┼────┼────┼────┤   ├────┼────┼────┼────┼────┼────┤
│    │    │VOL↓│MUTE│VOL↑│F11 │   │F12 │PRÉC│STOP│LECT│SUIV│    │
└────┴────┴────┴────┴────┴────┘   └────┴────┴────┴────┴────┴────┘
   ┌────────┬────────┬────────┐   ┌────────┬────────┬────────┐
   │        │        │        │   │        │        │        │
   └────────┴────────┴────────┘   └────────┴────────┴────────┘
```

## Liste des couches

| ID | Nom | Usage |
|---|---|---|
| 0 | `BEPO` | Couche principale BÉPO |
| 1 | `SPECIAL` | Caractères spéciaux BÉPO |
| 2 | `SYM` | Guillemets, parenthèses, opérateurs et symboles |
| 3 | `GAME` | Disposition directe pour les jeux |
| 4 | `FR_CA` | Disposition principale français canadien CSA |
| 5 | `FR_CA_SPC` | Caractères spéciaux français canadien |
| 6 | `FR_CA_SYM` | Symboles français canadien |
| 7 | `NUMPAD` | Pavé numérique et opérations |
| 8 | `BLTH` | Sélection Bluetooth |
| 9 | `MACOS` | Pont vers la navigation macOS |
| 10 | `NAV_MAC` | Navigation, défilement et app switch macOS |
| 11 | `FCTN` | Touches F1–F12, chiffres, volume et multimédia |
| 12 | `NAV` | Navigation, défilement, capture d'écran et caps word |
| 13 | `ALTDR` | Accents et caractères complémentaires français canadien |
| 14 | `FR_CA_FCTN` | Fonctions et multimédia pour la variante français canadien |

## Accès aux couches

### Tap-hold

Les touches principales utilisent des comportements `tap-hold` :

| Touche | Tap | Hold |
|---|---|---|
| Pouce gauche extérieur | `ESC` | `SPECIAL` |
| Pouce gauche central | Retour arrière | `SYM` |
| Pouce gauche intérieur | `ENTRÉE` | `NAV` |
| BÉPO, touche extérieure gauche | `À` | `FCTN` |
| BÉPO, touche extérieure droite | `F` | `FCTN` |
| Touche `B` gauche | `B` | `BLTH` |
| Alt Gr droit | Alt Gr sticky | Aucun hold |
| Pouce droit central | `ESPACE` | `SYM` |
| Pouce droit extérieur | `TAB` | `SPECIAL` |

Dans la couche française canadienne, les touches correspondantes accèdent à `FR_CA_SPC`, `FR_CA_SYM`, `FR_CA_FCTN`, `NAV` et `ALTDR`.

### Modulateurs sur la rangée centrale

En appui court, les touches donnent les lettres habituelles BÉPO.

En appui maintenu :

| Côté | Touches | Modificateurs |
|---|---|---|
| Gauche | `A`, `U`, `I`, `E`, `,` | `WIN`, `ALT`, `CTRL`, `SHIFT`, aucun |
| Droite | `C`, `T`, `S`, `R`, `N` | aucun, `SHIFT`, `CTRL`, `ALT`, `WIN` |

Les modificateurs sont configurés avec des déclenchements croisés pour éviter les activations accidentelles lors de la frappe normale.

## Combinaisons

Les combinaisons utilisent un délai de 50 ms :

| Touches | Action |
|---|---|
| Positions 1–4 | Active/désactive `NUMPAD` |
| Positions 1, 13 et 25 | Active/désactive `GAME` |
| Positions 7–10 | Active/désactive `FCTN` |
| Positions 25–28 | Passe en `FR_CA` |
| Positions 31–34 | Passe en `BEPO` |

## Couches utiles

### Symboles

La couche `SYM` contient notamment :

- guillemets, chevrons et fractions ;
- parenthèses, crochets et accolades ;
- tiret cadratin, tirets Unicode, `<`, `>`, `@`, `+`, `-`, `/`, `*` ;
- caret, ±, minus, division, multiplication.

### Navigation

La couche `NAV` fournit :

- haut, bas, gauche, droite ;
- début, fin ;
- page précédente/suivante ;
- défilement vertical ;
- impression écran ;
- extinction logicielle ;
- changer d'application ;
- activation/désactivation de `Caps Word`.

### Numérique

La couche `NUMPAD` place les chiffres 7–9, 4–6, 1–3 sur la main droite, avec les opérations `+`, `-`, `*`, `/`, `0` et `.`.

### Bluetooth

Maintenir `B` sur la couche principale pour ouvrir `BLTH`.

- profils Bluetooth 0 à 4 ;
- effacement du profil actif ;
- profil 0 : revient en BÉPO ;
- profil 1 : passe en MacOS.

### Fonctions et multimédia

`FCTN` contient `F1` à `F12`, les chiffres `1` à `0`, le volume, la sourdine, les médias précédent, suivant, lecture/pause et arrêt.

## Comportements spéciaux

### Retour arrière / Suppression

Sur la touche centrale gauche :

- tap : `Backspace` ;
- tap avec Shift : `Delete`.

### Caps Word

La touche `Caps Word` active une saisie majuscule jusqu'à la fin du mot. Elle continue à majusculer les lettres BÉPO et accepte `_`, `-`, retour arrière et suppression comme caractères du mot.

### Macros françaises canadiennes

La variante CSA comprend des comportements adaptés aux caractères morts et aux macros :

- è, à, ù ;
- c cédille ;
- accent grave seul ;
- caret seul ;
- points de suspension ;
- virgule/point-virgule ;
- point/deux-points ;
- apostrophe/point d'interrogation ;
- caret/point d'exclamation.

## Configuration système

[corne.conf](config/corne.conf) configure :

- Bluetooth split ;
- affichage Nice!View ;
- extinction automatique après inactivité ;
- sommeil après une heure ;
- reconstruction en soft off ;
- bouton de souris/pointage ;
- nom Bluetooth `Corne - Yan`.

Les paramètres de rebond sont réglés pour des switchs Choc rapides :

- 1 ms à la pression ;
- 5 ms à la relâche.

## Fichiers principaux

| Fichier | Rôle |
|---|---|
| [corne.keymap](config/corne.keymap) | Définition des 15 couches |
| [behaviors.dtsi](config/behaviors.dtsi) | Tap-hold, mod-morph et modificateurs home-row |
| [combos.dtsi](config/combos.dtsi) | Combinaisons de changement de layout/couche |
| [macros.dtsi](config/macros.dtsi) | Macros macOS, Bluetooth et caractères français |
| [keys_fr_csa.h](config/keys_fr_csa.h) | Définitions des touches canadiennes françaises |
| [corne.conf](config/corne.conf) | Options Bluetooth, affichage, énergie et split |
| [build.yaml](build.yaml) | Matrice de compilation GitHub Actions |
