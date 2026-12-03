---
title: "Ékritur : une graphie phonémique du français"
subtitle: "Principes, inventaire et évaluation"
description: "Ékritur, une proposition de graphie phonémique du français : principes, inventaire phonème–graphème, règle é/è et évaluation. Préprint."
date: 2026-12-03
draft: true
type: papiers
paper_type: "Préprint"
paper_version: "version 1"
authors: ["Kévin Frick", "Antoine"]
keywords: ["orthographe du français", "graphie phonémique", "réforme orthographique", "Alfonic", "biunivocité"]
tags: ["langue", "écriture"]
abstract: "Ékritur est une proposition de graphie phonémique du français : une correspondance quasi biunivoque entre phonèmes et graphèmes, l'absence de lettres muettes, des digrammes remplacés par des symboles univoques (h, ny, y, k, ù) et la nasalité notée par un tilde (ã, õ, ĩ). Ce préprint formalise les principes de la note d'origine, dresse l'inventaire complet des correspondances, fixe les règles restées implicites — notamment la distinction é/è — et évalue le système sur trois plans : régularité, homophonie, coût d'apprentissage. Il le situe dans la lignée des graphies phonologiques du français, dont l'Alfonic d'André Martinet est l'antécédent le plus proche, et discute honnêtement ses limites."
---
## 1. Introduction

L'orthographe du français est **phonémique par principe** — les lettres codent des
sons — mais l'histoire l'a largement éloignée de ce principe : consonnes finales
muettes, lettres étymologiques, plusieurs graphies pour un même son, un même graphème
pour plusieurs sons. Ce coût d'opacité (apprentissage de la lecture, dictée, traitement
automatique, francisation des emprunts) est un motif récurrent de réforme depuis
plusieurs siècles.

Ékritur prend le parti inverse des réformes « prudentes » : plutôt que de corriger
l'orthographe usuelle à la marge, il la **réécrit** sur une base phonémique. La note
d'origine énonce son programme en deux phrases :

> « Õ ékri se k'õ ãtã. Hak sõ a un sœl fasõ de s'ékrir, é hak lètr se li tùjùr parèy. »
> — « On écrit ce qu'on entend. Chaque son a une seule façon de s'écrire, et chaque
> lettre se lit toujours pareil. »

Le but : « ĩ fransé plu simpl, sã lètr muèt » — un français plus simple, sans lettres
muettes.

**Contribution de ce document.** Nous ne défendons pas le bien-fondé de cette réforme :
nous en **formalisons le cahier des charges**, nous en rendons les règles reproductibles
et discutables, et nous comblons les blancs de la note d'origine — en signalant à chaque
fois ce qui relève de la source, de la déduction ou d'un arbitrage nouveau.

**Provenance.** Ce travail part d'une note intitulée « Lé règl de mõ ékritur », datée
du 11 novembre 2026 et signée *@Hector le chien vert*.

---

## 2. Situation dans les travaux existants

Ékritur n'arrive pas dans un vide : il appartient à une famille bien identifiée de
propositions, dont on peut distinguer quatre courants.

**2.1. Réformes officielles « prudentes ».** Les **rectifications orthographiques de
1990** (rapport du Conseil supérieur de la langue française, publié au *Journal
officiel* du 6 décembre 1990) ajustent environ 2 000 à 5 000 mots — trait d'union,
accent circonflexe sur *i* et *u*, pluriel des composés, accentuation de *évènement*,
etc. Elles sont **recommandées, non impératives**, et ne touchent pas au principe
alphabétique. Les structures qui les portent : l'**AIROE** (fondée par Nina Catach en
1983), remplacée en 2009 par **RENOUVO** ; l'**EROFA** (Claude Gruaz), qui prône une
*rationalisation* plus systématique.

**2.2. Réformes radicales.** Le mouvement **Ortograf** (fondé par Mario Périard en
2005) propose une orthographe « profondément réformée », dans l'esprit d'Ékritur mais
sans notation phonétique stricte : il simplifie la graphie sans adopter un alphabet
phonémique.

**2.3. Graphies phonologiques.** L'antécédent le plus direct est l'**Alfonic** d'André
Martinet (1908-1999), conçu dans les années 1970 sous le nom de *graphie phonologique
Martinet*, testé en milieu scolaire et destiné à donner aux jeunes apprenants un outil
d'écriture « sans panique », avant un passage à l'orthographe usuelle. Un autre
système, le *fràsil* (1986), relève de la même famille.

**2.4. Réformes à l'étranger.** L'allemand (1996) et le portugais (1990) ont mené à
terme des réformes d'ampleur comparable. Leur bilan suggère que la difficulté est moins
linguistique que politique : l'orthographe est devenue un patrimoine, et toute réforme
se heurte au coût social de la transition.

### 2.5. Ékritur et l'Alfonic : convergences et divergences

Ékritur et l'Alfonic partagent une **intention** et plusieurs **symboles**, mais ils
ne sont pas identiques — et il serait inexact de dire qu'ils utilisent « les mêmes
caractères de la même façon ». Le tableau ci-dessous (établi d'après la documentation
de l'Alfonic) montre que la parenté est réelle mais partielle.

| Trait | Alfonic (Martinet) | Ékritur |
| --- | --- | --- |
| /ʃ/ (ch) | `h` | `h` |
| /ɲ/ (gn) | `ny` | `ny` |
| nasalité | tréma (ä, ë, ö), puis tilde (ã, ẽ, õ) | tilde (ã, õ, ĩ, ũ) |
| /ø, œ/ (eu) | `x`, puis `œ` | `œ` |
| /k/ | `c` | `k` |
| /u/ (ou) | `w` | `ù` |
| /j/ | `i` (souvent), `y` (consonne) | `y` |
| /ɛ̃/ | `ë` (tréma sur e) | `ĩ` |
| /ə/ (schwa) | `x` (comme /ø, œ/), puis non noté / apostrophe | `e` |
| /y/ (u) | `u` | `u` |

**Convergences :** `h` pour /ʃ/, `ny` pour /ɲ/ (dans la version de base ; l'évolution
au tilde y substitue `ñ`), `œ` pour /ø, œ/ (évolution), et l'idée de surmonter la
voyelle nasale d'un signe — tréma d'abord (ä, ë, ö), tilde ensuite. **Divergences :**
/k/ (`c` vs `k`), /u/ (`w` vs `ù`), /ɛ̃/ (`ë` vs
`ĩ`), /j/ (`i`/`y` vs `y`), et le traitement du schwa — fusionné à /ø, œ/ sous `x`
dans l'Alfonic original, non noté ou apostrophé ensuite. Ékritur est donc un **parent
proche, non un clone** : il partage la famille phonologique et plusieurs conventions,
mais fait des choix de lettres distincts. La principale différence de doctrine est
qu'Ékritur vise une **bijection stricte**, là où l'Alfonic, outil de transition vers
l'orthographe usuelle, tolère des lectures contextuelles.

---

## 3. Principes de conception

### 3.1. Le principe directeur

**P1 — Biunivocité.** Un phonème → un graphème ; un graphème → un phonème. C'est le
principe fondateur, dont découlent les autres.

### 3.2. Les règles

- **P2 — Pas de lettres muettes.** Aucune lettre n'est écrite sans être prononcée.
- **P3 — Fixité du mot.** Un mot garde toujours la même forme, indépendamment du mot
  qui précède ou suit.
- **P4 — Pas de liaison écrite.** Les enchaînements (liaisons) ne sont pas notés : le
  lecteur les restitue.
- **P5 — Apostrophes usuelles seulement.** On ne place une apostrophe que là où le
  français usuel la place (*l'ami*, *d'akõr*, *s'il te plè*), sans signe supplémentaire.
- **P6 — Distinction é/è minimale.** La différence entre /e/ et /ɛ/ n'est notée que
  lorsqu'elle est pertinente (voir §5.3).
- **P7 — Emprunts.** Les emprunts entrés dans le français courant sont transcrits
  (*wikènd*, *imèl*, *parkĩng* — la note écrivait *parkĩg*, corrigé d'après /ŋ/ →
  `ng`, §5.1) ; les noms propres et les mots vraiment étrangers gardent leur graphie
  d'origine (*Google*, *mindset*).

### 3.3. Portée : une bijection « par défaut »

P1 est énoncé comme absolu, mais le système comporte quatre **exceptions déclarées** :

1. la double notation de la nasale /œ̃/ (`ĩ` ou `ũ`) ;
2. la lecture contextuelle du `u` (`/y/` seul, `/ɥ/` devant une voyelle, §5.4) ;
3. le traitement conventionnel du tilde sur les nasales (§5.2) ;
4. la fusion de /ɲ/ et de la séquence /nj/ sous le graphème `ny` (§5.5).

Il faut donc parler d'une bijection **par défaut**, avec exceptions explicites. Cette
mise au point n'affaiblit pas le système : elle le rend **falsifiable**. Un système qui
prétendrait à une bijection parfaite sans énumérer ses exceptions serait, lui,
incohérent.

---

## 4. Inventaire phonologique de référence

### 4.1. Variété de référence et variation

Un système phonémique doit choisir une **variété de référence**. On retient ici le
**français standard** (celui des dictionnaires), en signalant les variantes
régionales (québécoises notamment), qui conservent des oppositions neutralisées
ailleurs (cf. §4.2 et §8.3).

### 4.2. Inventaire

Les sons sont notés en **API** — dont /ʁ/, le *r* du français standard, noté `r` en
Ékritur. L'inventaire est « réduit » : plusieurs oppositions phonologiques marginales
du français standard sont neutralisées (a/ɑ, o/ɔ, ø/œ — cf. *patte/pâte*,
*paume/pomme*, *jeune/jeûne* : contrastes perdus ou quasi perdus en France pour a/ɑ,
confinés pour l'essentiel à la syllabe finale fermée pour o/ɔ et ø/œ par la loi de
position ; cf. Tranel, 1987). Ces neutralisations sont des choix de graphie : la
phonologie du français standard y maintient des oppositions, fussent-elles marginales.

**Voyelles orales**

| API | Exemple | Ékritur |
| --- | --- | --- |
| /a/ (a, ɑ) | *patte, pâte* | `a` |
| /e/ | *été* | `é` |
| /ɛ/ | *mère* | `è` |
| /i/ | *lit* | `i` |
| /o/ (o, ɔ) | *mot, bonne* | `o` |
| /u/ | *tout* | `ù` |
| /y/ | *tu* | `u` |
| /ə/ (schwa) | *je, de* | `e` |
| /ø, œ/ | *veux, sœur* | `œ` |

**Voyelles nasales**

| API | Exemple | Ékritur |
| --- | --- | --- |
| /ɑ̃/ | *content* | `ã` |
| /ɛ̃/ | *pain* | `ĩ` |
| /ɔ̃/ | *mon* | `õ` |
| /œ̃/ | *brun, un* | `ĩ` (fusion) **ou** `ũ` (variante) |

**Semi-voyelles (glides)**

| API | Exemple | Ékritur |
| --- | --- | --- |
| /j/ | *fille* | `y` |
| /w/ | *oui* | `w` |
| /ɥ/ | *nuit, muet* | `u` (devant voyelle, §5.4) |

**Consonnes**

| API | Graphie usuelle | Ékritur |
| --- | --- | --- |
| /p, b, t, d/ | p, b, t, d | `p, b, t, d` |
| /k/ | c, qu, k | `k` |
| /g/ | g (dur), gu | `g` |
| /f/ | f, ph | `f` |
| /v/ | v | `v` |
| /s/ | s, ç, c | `s` |
| /z/ | s (intervocalique), z | `z` |
| /ʃ/ | ch | `h` |
| /ʒ/ | j, g (doux) | `j` |
| /m, n, l, ʁ/ | m, n, l, r | `m, n, l, r` |
| /ɲ/ | gn | `ny` |
| /ŋ/ | ng (emprunts) | `ng` |

---

## 5. Correspondances phonème → graphème

### 5.1. Tableau de synthèse

La colonne *Statut* distingue : **(S)** — explicitement dans la note d'origine ;
**(S·ex)** — attesté par un exemple de la note, mais absent de son tableau ;
**(P)** — proposé ici pour combler un blanc.

| Phonème | Ékritur | Exemple (Ékritur ← usuel) | Statut |
| --- | --- | --- | --- |
| /ɑ̃/ | `ã` | `kõtã` ← content | S |
| /ɔ̃/ | `õ` | `mõ` ← mon | S |
| /ɛ̃/ | `ĩ` | `pĩ` ← pain | S |
| /œ̃/ | `ĩ` / `ũ` | `ĩ om` ← un homme | S |
| /u/ | `ù` | `partù` ← partout | S |
| /ʃ/ | `h` | `hoz` ← chose | S |
| /j/ | `y` | `fiy` ← fille | S |
| /ɲ/ | `ny` | `kãpany` ← campagne | S |
| /e/ | `é` | `vérité` | S |
| /ɛ/ | `è` | `plè` ← plaît | S |
| /ø, œ/ | `œ` | `vœ` ← veux | S |
| /k/ | `k` | `kèlk` ← quelque | S |
| /s/ | `s` | `sa` ← ça | S |
| /g/ | `g` | `gèr` ← guerre | S |
| /ʒ/ | `j` | `mãjé` ← manger | S |
| /z/ | `z` | `hoz` ← chose | S·ex |
| /w/ | `w` | `wi` ← oui | S·ex |
| /y/ | `u` | `tu` ← tu | S·ex |
| /a, i, o/ | `a, i, o` | `sa`, `vi`, `om` | S·ex |
| /ə/ | `e` | `je` ← je | S·ex |
| /p, b, t, d, f, v, m, n, l, ʁ/ | inchangés | `partù`, `arivé` | S·ex |
| /ɥ/ | `u` (devant voyelle) | `muèt` ← muette | S·ex |
| /ŋ/ | `ng` | `parkĩng` ← parking | P |

### 5.2. La notation de la nasalité, et le cas du tilde

La règle est cohérente : la voyelle nasale est écrite avec un **tilde**, **sans
consonne nasale qui suive** (`content` → `kõtã`) ; quand le *n*/*m* est réellement
prononcé, la voyelle reste orale et la consonne s'écrit (`bonne` → `bon`, `homme` →
`om`). C'est une notation élégante, qui absorbe le *n*/*m* nasal dans le tilde.

Mais il faut être précis sur ce que le tilde « fait ». Si l'on pose que le tilde
**nasalise le son de la lettre de base** (ã = nasale de /a/, etc.), alors deux des
quatre nasales sont régulières et deux ne le sont pas :

| Graphème | Base | Nasale attendue | Nasale réelle | Régulier ? |
| --- | --- | --- | --- | --- |
| `ã` | a (/a/) | /ã/ ≈ /ɑ̃/ | /ɑ̃/ | oui |
| `õ` | o (/o, ɔ/) | /õ/ ≈ /ɔ̃/ | /ɔ̃/ | oui |
| `ĩ` | i (/i/) | /ĩ/ | /ɛ̃/ | **non** |
| `ũ` | u (/y/) | /ỹ/ | /œ̃/ | **non** |

Autrement dit, **`ĩ` pose exactement le même problème que `ũ`** : dans les deux cas, la
lettre de base ne correspond pas à la voyelle orale de la nasale. La note d'origine
choisit la base d'après l'**orthographe usuelle** (in → `ĩ`, un → `ũ`), non d'après le
son. Deux lectures sont alors possibles :

- **Option A (conventionnelle).** On assume que le tilde se pose sur la lettre de la
  graphie usuelle (`ã, õ, ĩ, ũ`). Lecture facile pour un francophone, mais `ĩ` et `ũ`
  cessent d'être compositionnels : le tilde n'y nasalise plus la voyelle de la lettre
  de base.
- **Option B (compositionnelle).** On pose le tilde sur la voyelle orale réelle :
  `ã`, `õ`, `ẽ` (nasale de /ɛ/, de la série écrite `é`/`è`) et `œ̃` (nasale de /œ/, écrite `œ`).
  Entièrement régulière, mais la base s'écarte de l'habitude (*pain* → `pẽ`, *un* →
  `œ̃`).

**Décision retenue :** on garde l'**option A** (celle de la note), en l'énonçant pour ce
qu'elle est — une **convention** fondée sur la graphie usuelle, non une règle
« nasale de la lettre ». L'option B reste la variante strictement régulière, à
considérer si la bijection parfaite prime sur la lisibilité immédiate.

### 5.3. La distinction é/è

La note dit : « on fait la différence juste quand c'est important ». Ce critère doit
être rendu opérationnel. La règle retenue est la **loi de position** du français,
complétée pour les finales :

1. **Syllabe fermée** (la voyelle est suivie d'une consonne prononcée) → `è` (/ɛ/) :
   *mère* → `mèr`, *fête* → `fèt`, *sec* → `sèk`, *quelque* → `kèlk`, *guerre* → `gèr`,
   *avec* → `avèk`.
2. **Syllabe ouverte non finale** → `é` (/e/) par défaut, conformément à la **loi de
   position** (cf. Tranel, 1987) : *vérité* → `vérité`, *délicat* → `délika`. La loi
   est une tendance très forte, non un absolu : un résidu lexical prononce /ɛ/ en
   syllabe ouverte non finale — *maison* → `mèzõ`, *aimait* → `èmè` — et l'on écrit
   alors `è`, la voyelle réelle.
3. **Syllabe finale ouverte** → on écrit la voyelle réellement prononcée : `é` si /e/
   (*manger* → `mãjé`, *arrivés* → `arivé`), `è` si /ɛ/ (*mais* → `mè`, *plaît* → `plè`,
   *français* → `fransè`, *c'est* → `sè`).

Cette règle fait de é/è une opposition **phonémique** (bijective), et non un choix
arbitraire. Elle corrige au passage deux incohérences de la note d'origine, qui
écrivait `fransé` et `vé` pour des /ɛ/ : ce sont en réalité `fransè` et `vè`. On
notera que la note (« juste quand c'est important ») pourrait aussi se lire plus
littéralement : ne noter é/è qu'en finale ouverte — position où le contraste /e/–/ɛ/
est le plus distinctif — et écrire `e` ailleurs. Cette lecture plus économique n'est
pas retenue : elle ferait de `e` une lettre triplement polysémique (/ə/, /e/, /ɛ/) et
sacrifierait la phonémicité de l'écrit (P1).

### 5.4. Les semi-voyelles et le cas /ɥ/

- /j/ → `y` (*fille* → `fiy`), /w/ → `w` (*oui* → `wi`).
- /ɥ/ → `u` **devant une voyelle** : *muet* → `muè` (et non `muèt` : le *t* n'est
  prononcé qu'au féminin, *muette* → `muèt`), *nuit* → `nuit`, *lui* → `lui`,
  *huit* → `uit`.

La lecture de `u` est donc **contextuelle** : /y/ seul, /ɥ/ devant une voyelle. C'est
la principale entorse à la bijection stricte (elle est déterministe, donc sans coût de
décodage). *Ambiguïté* ne fait pas exception : la prononciation standard est
/ɑ̃.bi.gɥi.te/, avec le glide /ɥ/ — d'où `ãbiguité`, sur le modèle de *nuit* et
*huit*. Reste le cas rare du **hiatus** où le `u` est un /y/ plein devant une voyelle
(surtout entre les mots : *tu as* → `tu a`, *lu et relu*), où la règle de lecture
suggérerait à tort un glide ; la note n'a pas de marque pour cela — un tréma (`ü`) ou
une graphie dédiée serait nécessaire (cf. §9).

### 5.5. Le cas /ɲ/ et /nj/

`ny` note le phonème /ɲ/. Le groupe /nj/ (un *n* suivi du glide /j/) s'écrirait lui
aussi `ny` : *pagne* → `pany`, *panier* → `panyé` ; *agneau* → `anyo`, *magnétique* →
`manyétik`, *manier* → `manyé`. Il y a donc **fusion** de /ɲ/ et de /nj/.

Cette fusion n'est pas un défaut : le contraste /ɲ/ ~ /nj/ est **marginal en français**
(cf. Tranel, 1987) — les paires minimales courantes opposent /ɲ/ à /n/ (*peigne*
/pɛɲ/ vs *penne* /pɛn/), non à /nj/ ; les rares rapprochements entre les deux
(*oignon* /ɔɲɔ̃/ ~ *union* /ynjɔ̃/) ne sont même pas minimaux. La fusion s'accorde avec
l'esprit des autres neutralisations du système (o/ɔ, a/ɑ), avec cette différence
qu'elle fusionne un phonème avec une séquence de deux phonèmes — c'est la quatrième
exception déclarée (§3.3). Et
les mots ne se confondent pas : ce qui les distingue, c'est la voyelle qui suit (`pany`
vs `panyé`). Le point soulevé en relecture (« pagne → pany, panier → panyé : où est le
problème ? ») est donc résolu : **il n'y a pas de problème, à condition d'énoncer la
fusion** /ɲ/ ~ /nj/ sous le graphème `ny`.

---

## 6. Règles d'écriture complémentaires

1. **Digrammes et trigrammes remplacés** : `ch`→`h` ; `gn`→`ny` ; `ill`→`y` ;
   `ou`→`ù` ; `qu`, `c` (dur)→`k` ; `g`/`gu` (dur)→`g` ; `ph`→`f` ; `ai`, `ei`→`è`
   ou `é` selon la règle §5.3 (*mais* → `mè`, *j'ai* → `jé`) ; `au`, `eau`→`o` ;
   `oi`→`wa` ; `oin`→`wĩ` ; `ui`→`ui` (le `u` y vaut /ɥ/ devant voyelle, §5.4 :
   *huit* → `uit`, *cuisseau* → `kuiso`) ; `eu`, `œu`→`œ` (sauf valeur /y/ : *il eut*
   → `il ù`). Ces correspondances sont des repères : la transcription suit la
   prononciation (§6.1), et plusieurs de ces graphies valent pour deux sons selon le
   mot.
2. **Consonnes finales muettes supprimées** : *partout*→`partù`, *arrivés*→`arivé`.
3. **Lettres étymologiques muettes supprimées** : *doigt*→`dwa`, *subtil*→`sutil`.
4. **Pas d'allomorphie graphique** : un mot ne s'élide pas selon le contexte.
5. **Apostrophes** : conservées seulement là où l'usage les met déjà.
6. **Emprunts** : transcrits s'ils sont lexicalisés, sinon graphie d'origine.

### 6.1. Esquisse d'algorithme de transcription

Pour rendre le système **reproductible** (et testable automatiquement), la
transcription *orthographe usuelle → Ékritur* s'énonce comme une suite de règles
ordonnées :

1. Transmettre la prononciation (forme phonémique) du mot.
2. Supprimer les lettres muettes et étymologiques.
3. Écrire chaque phonème selon la table du §5.1 (digrammes remplacés).
4. Appliquer la règle é/è (§5.3) sur la base des frontières syllabiques.
5. Réécrire les nasales en tilde, en absorbant le *n*/*m* muet (§5.2).
6. Traiter à part les emprunts et les noms propres (P7).

Les points 1 et 4 supposent un découpage syllabique et une connaissance de la
prononciation : la transcription automatique exige donc un lexique prononçant (du type
de *Lexique 3*). C'est la principale dépendance d'une implémentation.

---

## 7. Application

### 7.1. Exemples de la note d'origine (corrigés)

| Français usuel | Ékritur (corrigé) |
| --- | --- |
| Oui je suis comme ça, mais c'est la vie ! | `Wi je sui kom sa, mè sè la vi !` |
| Tu as besoin de quelque chose ? | `Tu a bezwĩ de kèlk hoz ?` |
| Les amis sont arrivés. | `Lé ami sõ arivé.` |
| Je vais à la campagne avec ma fille. | `Je vè a la kãpany avèk ma fiy.` |

Les corrections portent sur *c'est* (`sè`, non `sé`) et *vais* (`vè`, non `vé`),
conformément à la règle é/è du §5.3.

### 7.2. Un passage continu

> Usuel : « Le français n'est pas un désordre ; c'est un ordre ancien, gardé par
> habitude, et personne n'est pressé de le déranger. »
>
> Ékritur : `Le fransè n'è pa ĩ dezordr ; sè ĩ ordr ãsyĩ, gardé par abitud, é pèrson
> n'è prèsé de le dérãjé.`

### 7.3. Banc d'essai : la dictée de Mérimée

La *dictée de Mérimée* (1857) sert de test classique aux projets de réforme — l'Alfonic
l'a transcrite intégralement. On en donne ici la première phrase :

> Usuel : « Pour parler sans ambiguïté, ce dîner à Sainte-Adresse, près du Havre,
> malgré les effluves embaumés de la mer, malgré les vins de très bons crus, les
> cuisseaux de veau et les cuissots de chevreuil prodigués par l'amphitryon, fut un
> vrai guêpier. »
>
> Ékritur : `Pùr parlé sã ãbiguité, se diné a Sainte-Adresse, prè du Havre, malgré lé
> efluv ãbomé de la mèr, malgré lé vĩ de trè bõ kru, lé kuiso de vo é lé kuiso de
> hevrœy prodigé par l'ãfitriyõ, fu ĩ vrè gèpyé.`

*(Transcription illustrative, revue et corrigée. `Sainte-Adresse` et `Havre` restent
en graphie d'origine : toponymes, P7. *Ambiguïté*, prononcé /ɑ̃.bi.gɥi.te/, s'écrit
`ãbiguité` : le `u` y vaut /ɥ/ devant voyelle comme dans *nuit* ou *huit* (§5.4) —
la version antérieure de ce texte, `ãbigüité` avec tréma ad hoc, était fautive. La
phrase fournit au passage un homophone supplémentaire : *cuisseaux* et *cuissots*,
tous deux /kɥiso/, se confondent en `kuiso`, comme *sain/sein/cin* en `sĩ`.)*

### 7.4. Effet sur la longueur des mots

Sur un petit échantillon non représentatif (les formes ci-dessus), la réécriture
réduit sensiblement le nombre de lettres :

| Usuel | Lettres | Ékritur | Lettres |
| --- | --- | --- | --- |
| quelque | 7 | `kèlk` | 4 |
| chose | 5 | `hoz` | 3 |
| fille | 5 | `fiy` | 3 |
| guerre | 6 | `gèr` | 3 |
| content | 7 | `kõtã` | 4 |
| campagne | 8 | `kãpany` | 6 |
| arrivés | 7 | `arivé` | 5 |
| **total** | **45** | | **28** |

Soit environ **−38 %** de caractères sur cet échantillon. La mesure n'a de valeur
qu'indicative : elle doit être refaite sur un corpus étiqueté (cf. §9).

---

## 8. Évaluation et discussion

### 8.1. Régularité et bijection

Le cœur du système est **régulier** : notation nasale par tilde, suppression des
lettres muettes, digrammes remplacés par des symboles univoques. La bijection est
atteinte **par défaut**, avec quatre exceptions déclarées (§3.3). C'est un résultat
honnête : très peu de systèmes phonémiques réels sont parfaitement biunivoques, et
l'important est que les exceptions soient **énumérées** plutôt que niées.

### 8.2. Information morphologique et homophonie

Un système strictement phonémique perd l'information **morphologique** : radicaux et
familles de mots se disloquent, et de nombreux **homophones graphiques** apparaissent.

- *sain, sein, cin, seing, ceint* (/sɛ̃/) → tous `sĩ` : un homophone à cinq termes.
- *maître* et *mètre* (/mɛtʁ/) → tous `mètr`.
- Pluriels inaudibles : *ami* / *amis* → `ami` ; *chat* / *chats* → `ha`.
- Désinences verbales : *aime* / *aiment* → `èm`.

C'est le principal reproche fait aux graphies phonétiques. Ékritur ne l'élimine pas :
il l'**assume** au nom de la régularité. Une variante possible (non retenue ici)
conserverait quelques marques muettes pour désambiguïser les homophones les plus
fréquents.

### 8.3. Variation dialectale

Une notation unique ne peut convenir à toute la francophonie : la distinction /œ̃/–/ɛ̃/
(préservée au Québec, en Belgique, en Suisse), l'ouverture de /e/ en finale, le
maintien du schwa varient selon
les aires. D'où l'importance de fixer une **variété de référence** (§4.1) et d'admettre
des **variantes locales** — la note prévoit d'ailleurs explicitement `ũ` pour la
distinction québécoise *brun* / *brin*.

### 8.4. Apprenabilité et coût de transition

Le système est **facile à lire** (transparence graphème→phonème) et **facile à écrire
une fois la prononciation connue**. Les coûts se déplacent : il faut connaître la
prononciation phonémique (y compris les liaisons, non écrites, et le schwa), et
réapprendre la graphie des mots. Le coût de transition est donc **collectif** (relecture
de tout l'écrit existant), non individuel — ce qui rejoint le constat des réformes
réelles (§2.4).

### 8.5. Comparaison

| Système | Ampleur | Base | Statut |
| --- | --- | --- | --- |
| Rectifications de 1990 | marginale | orthographe usuelle | recommandée, non impérative |
| Ortograf | totale | graphie simplifiée, non phonétique | militant |
| Alfonic | totale | graphie phonologique | pédagogique (transition) |
| **Ékritur** | totale | graphie phonémique (bijection) | proposition |

Ékritur est plus **systématique** qu'Ortograf, plus **ambitieux** (bijection) qu'Alfonic,
et d'une tout autre portée que les rectifications de 1990.

---

## 9. Limites et travail futur

1. **Arbitrer les quatre exceptions** (§3.3) : nasale /œ̃/ (`ĩ`/`ũ` ou `œ̃`), lecture de
   `u`, convention du tilde (§5.2), fusion `ny` (/ɲ/~/nj/, §5.5).
2. **Traiter le hiatus** où un `u` plein rencontre une voyelle (*tu as*), non couvert.
3. **Figer l'inventaire** : table phonème→graphème fermée, sur une variété de référence
   explicite.
4. **Écrire un transcripteur de référence** (règles du §6.1), condition d'une évaluation
   reproductible.
5. **Constituer un corpus de test** (dictée de Mérimée, *Lexique 3*), et mesurer la part
   de mots dont la transcription est **déterminée sans ambiguïté**.
6. **Évaluer quantitativement** : longueur moyenne des mots, homophonie, lisibilité,
   coût d'apprentissage, par comparaison avec l'orthographe usuelle et les systèmes
   existants.

---

## 10. Conclusion

Ékritur est une proposition **claire et largement cohérente** de graphie phonémique du
français. En formalisant ses principes et en comblant ses blancs — règle é/è, traitement
des nasales, des glides, de /ɲ/ — on obtient une spécification **testable**, dont les
quatre exceptions sont explicites et les points ouverts identifiés. Son intérêt dépasse
la seule simplification graphique : il pose la question, ancienne et toujours vive, du
**lien entre l'écrit et le son**, et de ce qu'on gagne — ou perd — à vouloir qu'ils se
correspondent exactement.

---

## Références

1. Conseil supérieur de la langue française (1990). *Les rectifications de
   l'orthographe*. Journal officiel de la République française, Documents
   administratifs n° 100, 6 décembre 1990.
2. Martinet, A. (1976). « L'accès à la lecture et à l'écriture par l'alfonic »,
   *Communication et langages*, n° 30, p. 21-33. DOI 10.3406/colan.1976.4295.
3. Martinet, A. & Martinet, J. (1980). *Dictionnaire de l'orthographe alfonic*.
   SELAF, 201 p.
4. Nève, F.-X. (2019). *Alfonic. Écrire sans panique le français sans orthographe*.
   Liège : Now Future, 222 p.
5. Arrivé, M. (1993). *Réformer l'orthographe ?* Paris : PUF, 233 p.
6. Tranel, B. (1987). *The Sounds of French: An Introduction to Its Phonetics and
   Phonology*. Cambridge : Cambridge University Press.
7. AIROE (Association pour l'information et la recherche sur les orthographes et les
   systèmes d'écriture), fondée en 1983 ; RENOUVO (Réseau pour la nouvelle orthographe
   du français), 2009.
8. EROFA (Études pour une rationalisation de l'orthographe française aujourd'hui),
   Claude Gruaz.
9. Mouvement Ortograf, fondé par Mario Périard (2005).
10. *Lé règl de mõ ékritur*, note de @Hector le chien vert, 11 novembre 2026 (source).
11. Wikipédia (fr), articles « Alfonic », « Dictée de Mérimée » et « Rectifications
    orthographiques du français en 1990 » (consultés les 2-3 décembre 2026), pour la
    mise en contexte.

---

## Annexe A — texte source

> Copie intégrale et inchangée dans
> `source/2026-11-11-regl-de-mo-ekritur.md`.

Lé règl de mõ ékritur — Nov 11, 2026 · @Hector le chien vert

Le prĩsip : Õ ékri se k'õ ãtã. Hak sõ a un sœl fasõ de s'ékrir, é hak lètr se li
tùjùr parèy. Le but : ĩ fransé plu simpl, sã lètr muèt.

Lé sõ : an/en→ã (kõtã) ; on→õ (mõ) ; un→ĩ (ũ) (ĩ om) ; in/ain/ein→ĩ (pĩ) ; ou→ù
(partù) ; ch→h (hoz) ; ill→y (fiy) ; gn→ny (kãpany) ; é fermé→é (vérité) ; è ouvert→è
(plè) ; eu→œ (vœ) ; k→k (kèlk) ; s→s (sa) ; g dur→g (gèr) ; j / g doux→j (mãjé).

Õ ékri ĩ partù (ĩ om, brĩ, parfĩ). Mè ũ rèst korèkt pùr sœ ki fõ la diférãs ãtr
« brun » é « brin », kom o Kébèk.

Règl jénéral : Pa d'apostrof suplémãtèr ; pa de liézõ ékrit ; le mo rèst fiks ; pa de
siny spésyal pùr lé liézõ ; é é è : õ fé la diférãs just kã sé importã ; mo étrãjé :
õ transkri sé ki sõ ãtré dã le fransé de tù lé jùr (wikènd, imèl, parkĩg), õ gard
l'ortograf orijinal pùr lé nõ propr é lé mo vrémã étrãjé (Google, *mindset*).

Ègzãpl : « Wi je sui kom sa, mè sé la vi ! » ; « Tu a bezwĩ de kèlk hoz ? » ; « Lé ami
sõ arivé. » ; « Je vé a la kãpany avèk ma fiy. »
