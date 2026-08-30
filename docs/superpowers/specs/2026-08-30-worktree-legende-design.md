# Worktree lisible et légende déployable

Date : 2026-08-30
État : proposé
Amende : `docs/superpowers/specs/2026-08-01-vibe-map-observabilite-web-design.md` (§2 décision 4 : le worktree ne passe plus par la trame)

## 1. Problème

Un worktree ouvert est une copie de travail du **repo entier**. Le plan peint donc aujourd'hui **chaque** parcelle d'une hachure verte diagonale, plus un contour pointillé. Les labels (nom, poids, dates) deviennent illisibles. Le bandeau des branches dit déjà quelles copies sont ouvertes.

La légende sous le plan nomme cinq états (`inactif`, `lu`, `écrit`, `conflit`, `worktree`) sans dire ce qu'ils signifient. Qui découvre la carte n'a aucun moyen d'apprendre, court, ce que chaque pastille veut dire.

## 2. Décisions actées

| # | Décision | Motif |
|---|---|---|
| 1 | Cadre du plan, plus de hachure | Un worktree concerne tout le repo : le marquer cellule par cellule est redondant et c'est ce qui noie le texte. |
| 2 | Le bandeau des branches reste | C'est lui qui **nomme** les copies ouvertes. Le cadre ne fait que confirmer. |
| 3 | Pastilles sans trame | Légende et badges du bandeau parlent le même langage que le cadre : trait pointillé vide, pas de hachure. |
| 4 | « En savoir plus > » déplie les cinq textes | Un seul contrôle, tout d'un coup. Fermé par défaut. |
| 5 | Ouvert, le bouton devient « Replier < » | Le même contrôle ferme. Pas de second bouton. |
| 6 | État local, non mémorisé | Session de dix secondes : rouvrir la carte = légende refermée. |
| 7 | Textes figés ci-dessous | Vocabulaire métier, une phrase par pastille, pas de pédagogie de la couleur (la pastille la montre déjà). |
| 8 | Aucun changement de données | Ni daemon, ni RPC `worktrees_ouverts`, ni Realtime, ni `annoncerParcelle`. |

## 3. Signal worktree

Canal inchangé dans le principe produit : le remplissage des parcelles porte l'activité (`lu` / `écrit` / `conflit` / inactif). L'état git (worktree) reste un canal à part. Ce qui change, c'est **où** ce canal se pose.

### 3.1 Plan

Dès qu'il existe au moins un worktree ouvert (`worktrees.length > 0`), la classe `sous-worktree` reste sur `.plan`. Elle ne sert plus à une trame interne : elle porte **un cadre pointillé** autour du plan entier.

- Couleur : `var(--wt)` (déjà définie, identifiable hors couleur par le pointillé).
- Technique : `outline` + `outline-offset` sur `.plan.sous-worktree`, pour ne pas manger la surface des parcelles et ne pas écraser leur `border` d'état.
- Si un parent `overflow: hidden` rogne le cadre : quelques pixels de marge sur `.plan`, pas un retour de la trame sur les parcelles.

Les parcelles **ne portent plus** la classe `worktree`. Plus de `outline` pointillé par cellule, plus de `::after` en `repeating-linear-gradient`.

### 3.2 Bandeau

Inchangé dans sa structure : une pastille par branche distincte, au-dessus du plan. La vignette `.worktree-vignette` perd la hachure : bordure pointillée `var(--wt)`, fond transparent.

### 3.3 Témoin de légende

`.temoin.worktree` : même langage (bordure pointillée, pas de trame).

### 3.4 Accessibilité des parcelles

`annoncerParcelle` continue d'ajouter `, worktree feat/x, feat/y` au nom accessible. Le cadre est visuel ; le lecteur d'écran entend toujours les branches, parcelle par parcelle. Aucun test de `parcelle.ts` ne change pour ce motif.

## 4. Légende

### 4.1 Fermé (défaut)

Ligne actuelle, plus le bouton à droite de la rangée :

`Légende` · inactif · lu · écrit · conflit · worktree · **En savoir plus >**

Les définitions ne sont pas dans le DOM visible (`hidden` ou équivalent, pas un `display` qui les laisse lisibles aux lecteurs d'écran tout en les masquant à l'œil : si elles sont dans le DOM, elles suivent `hidden` / `aria-hidden` alignés avec `aria-expanded="false"`).

### 4.2 Ouvert

Le bouton devient **Replier <**. Sous un filet, les cinq définitions, dans cet ordre, textes exacts :

| Pastille | Définition |
|---|---|
| inactif | Aucun agent n'a lu ni écrit cette zone dans la fenêtre d'activité en cours. |
| lu | Un agent a ouvert des fichiers de cette zone, sans y écrire. |
| écrit | Un agent a modifié des fichiers de cette zone. |
| conflit | Au moins deux agents écrivent dans cette zone en même temps. |
| worktree | Une copie de travail du repo est ouverte, sur une autre branche. Le cadre pointillé autour du plan le marque ; le bandeau nomme la branche. |

### 4.3 Comportement

- Contrôle unique : un `button type="button"`.
- `aria-expanded` reflète l'état. `aria-controls` pointe l'id du bloc de définitions.
- Clic, Entrée, Espace : bascule. Rien d'autre à coder.
- Pas d'animation d'ouverture (principe produit : rien ne bouge sans raison).
- Le cartouche **perd** `aria-hidden="true"`. Ce masque était juste tant que la légende ne faisait que répéter des pastilles déjà dites par les parcelles. Le bouton et les définitions doivent entrer dans le parcours clavier et le lecteur d'écran.
- Les pastilles `.temoin` restent décoratives (`aria-hidden` sur chaque témoin, pas sur le cartouche entier).

### 4.4 Copie comme donnée

Les cinq définitions et les deux libellés du bouton vivent dans `web/lib/legende.ts`, pas collés dans le JSX. C'est ce qui permet de piner les textes par un test Vitest, le seul harnais UI du dossier `web/` (pas de Testing Library).

## 5. Fichiers

| Fichier | Rôle |
|---|---|
| `web/lib/legende.ts` | **Nouveau.** Ordre, définitions, `libelleLegende(ouvert: boolean)`. |
| `web/lib/legende.test.ts` | **Nouveau.** Pine les cinq textes et les deux libellés. |
| `web/app/repo/[id]/plan.tsx` | Retire `worktree` des parcelles. Cartouche : bouton, état local, définitions. Commentaire « hachure » mis à jour. |
| `web/app/globals.css` | Cadre sur `.plan.sous-worktree`. Suppression de `.parcelle.worktree` et de sa trame. Témoin et vignette sans hachure. Commentaires d'en-tête (`--wt`) mis à jour. |
| `web/app/repo/[id]/direct.tsx` | Commentaire du type `Worktree` : plus de « hachure verte ». |

Pas d'autre fichier. `parcelle.ts` et ses tests restent.

## 6. Hors scope

- Changer quand un worktree est détecté, ni sa cadence, ni `git worktree list`.
- Mémoriser l'ouverture de la légende (`localStorage` ou URL).
- Définition par pastille (accordion une à une) : écarté.
- Encoche d'angle ou contour pointillé par parcelle : écartés.
- Mode daltonien dédié : le pointillé du cadre double déjà la teinte, comme la hachure le faisait.
- Documentation produit hors ce fichier et les commentaires CSS/TS touchés.

## 7. Critère de réussite

Avec un worktree ouvert, les labels des parcelles se lisent comme sans worktree. Le cadre et le bandeau suffisent à dire qu'on est sur une copie. Un clic sur **En savoir plus >** rend les cinq définitions ; un second clic les retire.
