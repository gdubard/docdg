# Guide de démarrage de DocDG 4.3

Ce guide accompagne l'application distribuée. La documentation détaillée se trouve dans
le [manuel](README.md) et dans les manuels [École](Ecole.md), [Collège](College.md),
[Lycée](Lycee.md), [Licence](Licence.md) et [Master et agrégation](MasterAgregation.md) ;
l'interface est décrite dans [L'interface](docs/INTERFACE.md). La
licence de l'application figure dans le [contrat de licence](CLUF.md).

## Ouvrir un exemple

1. Lancer l'application pour son système (exécutable Windows, application macOS ou paquet Linux).
2. Dans le ruban **Fichier**, choisir **Ouvrir** puis un fichier `.txt` du dossier `exemples/`.
3. Modifier le texte dans le volet **Source** : le **Rendu** se recompose à chaque frappe et suit la ligne en cours.
4. Dans le ruban **Fichier**, choisir **Exporter** : le PDF reprend le document composé ; pour un tableau interactif, il contient toute la sélection retenue et non la seule tranche affichée.
   Le même ruban liste, sous **Tables**, les tables du document : un clic sur l'une d'elles l'écrit en `.parquet` ou en `.arrow`, pour Polars, pandas ou un autre document, ou en `.xlsx`, pour un tableur.
5. Pour montrer le document, **Étendu** (F11, ou ⌃⌘F sous macOS) affiche le Rendu seul, en plein écran ; **Diaporama** (F5) le projette page par page. Échap ramène à la saisie.

Les exemples publics comptent **29 fichiers `.txt`**, dont les recueils thématiques (algèbre, algorithmique, analyse, analyse de
données, bases, chimie,
démonstrations, géométrie, histoire, tableau de bord, physique-chimie, physique, sciences de
l'ingénieur, statistiques, probabilités et simulations). Les ressources des documents sont
rangées dans `exemples/IMAGES/`, `exemples/FIGURES/`, `exemples/DONNEES/` et
`exemples/histoire/`.

Gardez ces dossiers avec leurs fichiers `.txt` lorsque vous déplacez un exemple. Dans `histoire.txt`, le nom de la vignette est une chaîne entre guillemets et les mots qui suivent la balise sont du texte libre. Dans `donnees.txt`, le nuage des températures de l’Alpage compte un point par jour où la minimale et la maximale ont toutes deux été mesurées.

## Réouvrir et corriger un document

Le volet Source colore sobrement ce qui n'est pas du texte à imprimer : les **verbes d'action** entre chevrons en bleu (`<Calculer>`, `<Lire>`, `<Mettre à jour>`, `<Soit>`), les **instructions de programmation** en vert (`soit`, `tel que`, `pour`, `tant que`, `si`, `sinon`, `répéter`, `faire`, `selon la valeur de`, `renvoyer`, `←`, les affichages `#n` et `#{…}`, l'entête `document`), les **balises de style** en gris (`<gras>`, `<bleu marine>`, `<section num>`, les styles définis par l'auteur). Un verbe commence toujours par une majuscule, une balise de style par une minuscule. La prose, les formules entre `$` et les blocs SQL gardent la couleur du texte. La recherche passe devant la coloration.

Dans le volet Source, ⌘F (macOS) ou Ctrl+F (Windows/Linux) donne le focus à « Rechercher… ». Pendant la frappe, les occurrences littérales sont colorées en jaune vif (#FFFF00), l'occurrence courante en orange vif (#FFAB00). La première occurrence à partir de la sélection est rejointe sans quitter le champ. Entrée passe à la suivante en conservant le focus du champ. Les flèches du champ, F3 et Maj+F3 déplacent la sélection dans la Source, avec le fond de sélection natif visible. Le bouton × efface la recherche. La recherche respecte la casse et ne modifie ni la source ni le PDF ; elle ne concerne pas le texte calculé du Rendu.

La réouverture d'un document déjà enregistré et composé est immédiate : docdg
garde sa mise en page dans votre dossier de données et la reprend tant que le
document n'a pas changé. Rien n'est écrit à côté du `.txt`, qui reste votre
document de travail.

Fermer la fenêtre par la croix demande confirmation : « Quitter » ou Entrée
ferme, « Annuler » ou Échap revient au document. Si le document n'a jamais été
enregistré, la confirmation prévient que son texte serait perdu.

Une ligne qui ressemble à une instruction algorithmique mais n'en respecte
pas la syntaxe est composée comme du texte ordinaire, sans avertissement et
sans déclarer de variable. Un mot-clé en minuscule ne suffit pas à déclencher
l'exécution. Si une variable est ensuite utilisée sans déclaration valide,
le diagnostic apparaît à cet endroit dans le rendu. Les autres éléments restent composés. Deux écritures sont
signalées à leur place : une déclaration complète terminée par un point
(`soit n ∈ ℕ tel que n = 7.`), avec l'invitation à retirer le point, et un bloc
dont l'accolade fermante manque, à sa ligne d'ouverture ; le contenu de ce bloc
reste lisible comme source pour permettre sa correction. Aucun
bandeau rouge d'erreurs documentaires n'est ajouté au-dessus des pages. Les
rendus contenant des diagnostics restent provisoires : la réouverture reprend
la dernière mise en page sans erreur. Un PDF exporté reproduit le rendu, diagnostics compris, sauf la pagination de consultation des tableaux interactifs qui est remplacée par la pagination physique du PDF.

## Une notion, une écriture canonique

Chaque notion a **une écriture canonique**, et une seule. C'est celle que docdg
écrit partout où il écrit : le bandeau, les exemples, les manuels, les messages,
les lignes corrigées et le rendu. Le lecteur admet en plus, **sans aucun
message**, les variantes d'usage courantes au tableau, quand quatre conditions
sont réunies.

| Condition | Ce qu'elle demande | Une écriture qui échoue |
|---|---|---|
| C1 — usage attesté | la variante s'écrit couramment au tableau, dans les polycopiés ou les sujets de concours du supérieur | `A(i)(j)` pour un coefficient |
| C2 — aucune ambiguïté | la position et le type déclaré ne laissent qu'une lecture | « x est supérieur à 3 » : ⩾ pour un mathématicien, > pour un programme |
| C3 — pas de conflit avec une notation française | la variante ne détourne pas un signe qui a déjà un sens | `[12, 15, 9]` pour une liste : les crochets désignent un intervalle |
| C4 — pas une graphie de programmeur | la variante n'est pas née d'un langage de programmation | `==`, `!=`, `**`, `2 * k`, `17 mod 5` |

Les variantes admises sont lues comme la forme canonique :

| Canonique | Variantes lues sans message |
|---|---|
| `si c {`, `pour k ∈ ⟦1, n⟧ {`, `tant que c {` | `si c alors {`, `pour k ∈ ⟦1, n⟧ faire {`, `tant que c faire {` |
| `renvoyer x` | `retourner x` |
| `cardinal de E` | `card(E)` |
| `a ≡ b [n]` | `a ≡ b (mod n)`, `a congru à b modulo n` |
| `A = ((1, 2), (3, 4))` | `A = [[1, 2], [3, 4]]`, le bloc `A = [` … `]` |
| `A[i, j]` | `A[i][j]`, l'élément j de la ligne `A[i]` |
| `soit x, y ∈ ℝ tels que (x, y) = u` | `soit (x, y) ∈ ℝ² tel que (x, y) = u` |

Une écriture qui manque l'une des quatre conditions est **refusée** : elle est
signalée à sa ligne, la ligne n'est pas exécutée, et le message énonce la règle
puis donne la **forme attendue**. Avertir sans bloquer reviendrait à exécuter
une ligne qu'on sait mal formée, et le document pourrait afficher une valeur
fausse : il n'y a pas d'entre-deux. Les règles normalisées — la ponctuation et
le groupement des nombres — n'ont **aucune variante**.

Pour remettre d'un coup un dossier de documents dans l'écriture canonique, les
sources de docdg fournissent une commande, qui ne touche ni aux variantes
admises ni aux cas ambigus :

    cargo run -p xtask -- corriger mon-dossier/ --ponctuation

## Les trois couches d'un document

Un document docdg mêle trois couches, qui ne se confondent pas :

| Couche | Ce qu'elle fait | Exemple |
|---|---|---|
| la **prose** | elle commande une action et la rédige | `<Calculer>la moyenne de la série (12, 15, 9)` |
| la **formule**, entre `$…$` | elle s'affiche, sans rien calculer | `$somme(k=1, n) k^2$` |
| le **calcul** : `soit`, `si`, `pour`, `#{…}` | il s'évalue, exactement | `#{∑(k = 1, n) k²}` |

**Une écriture calculable est celle de la formule** : on n'apprend pas une
écriture pour afficher et une autre pour calculer. Ce qui s'écrit dans une
formule se calcule avec la même notation dans `#{…}`, dans une condition et dans
la valeur d'une déclaration.

| Notion | Formule | Calcul |
|---|---|---|
| somme indexée | `$somme(k=1, n) k^2$` | `#{∑(k = 1, n) k²}`, `#{somme(k = 1, n) k²}` |
| quantificateurs | `$pour tout x appartenant à RR, …$` | `#{∀ x ∈ E, x > 0}`, sur un domaine fini |
| congruence | `$a congru à b modulo n$` | `#{a ≡ b [n]}`, `si a congru à b modulo n {` |
| probabilité, espérance | `$PP(X = k)$`, `$EE(X)$` | `#{P(X = 3)}`, `#{E(X)}`, pour une variable déclarée |
| limite, intégrale | `$lim(x->0) sin(x)/x$`, `$intégrale(x=a, b) f(x)$` | par la prose : `<Calculer>la limite de f en 0` |

Le calcul formel — limites, intégrales, primitives, équations — reste une action
en prose : il rédige ses étapes, quand le calcul de `#{…}` ne rend qu'une valeur.

## Le typage est obligatoire

**Règle sans dérogation :** toute variable déclare son type à sa naissance, dans la notation du supérieur — l'ensemble pour un nombre, le nom de l'objet avec son article pour les autres types, la signature pour une fonction. Cette règle s'applique aux nombres, textes, listes, dictionnaires, vecteurs, matrices, styles, résultats de saisie, fonctions et indices de boucle (`pour k ∈ ⟦1, 10⟧`).

```docdg
soit n ∈ ℕ tel que n = 12
soit q ∈ ℚ tel que q = 1/3
soit z ∈ ℂ tel que z = 1 + 2i
soit titre un style défini par <bleu gras au centre>
soit notes une liste de décimaux telle que notes = (12,5 ; 15 ; 9,5)
soit affiche : ℕ → ℕ, n ↦ n
n ← 13
```

**Ces lignes ne déclarent rien :** `soit n = 12` (type absent), `soit n: un entier naturel = 12` (écriture à deux-points de la 3.9), `soit titre = <bleu gras>` (style non déclaré). Elles restent affichées comme du texte, sans alerte. L'utilisation ultérieure de `#n` sans déclaration valide déclenche le diagnostic ; écrire `$n$` dans une formule reste une simple notation mathématique. **Une réaffectation** s'écrit avec la flèche des manuels d'algorithmique, `n ← 13` : elle ne recrée pas la variable et ne répète pas son type. La graphie `<-` n'existe pas, car `x <- 5` se confondrait avec la comparaison `x < -5`.

Les constructions `<Soit>A(1, 2) un point` (énoncé mathématique) et `soit n ∈ ℕ tel que n = 12` (déclaration algorithmique) sont différentes. Les deux ne se mélangent pas : chaque notion s'écrit sous la forme que montrent les exemples de ce guide, même quand une autre graphie passerait par endroits.

**Prose et algorithme.** `soit $x = 2$ ou $x = -2$.`, `pour cette raison, le résultat est vrai.` et `selon la valeur de $x$, le signe change.` sont des phrases affichées sans avertissement. `Soit` avec une majuscule reste également du texte. Une instruction complète et conforme, comme `soit n ∈ ℕ tel que n = 12`, est exécutée. Les erreurs de calcul et de valeur d'une instruction reconnue restent signalées à leur emplacement.

Référence normative : [`docs/TYPAGE_OBLIGATOIRE.md`](docs/TYPAGE_OBLIGATOIRE.md).

## Ce que disent les délimiteurs

Le langage de docdg prend la notation mathématique pour base : c'est elle que
l'enseignant de mathématiques et l'enseignant d'informatique partagent, quand
les langages de programmation divergent. Le délimiteur dit l'objet, le type
déclaré dit sa lecture algorithmique.

| Délimiteur | Objet | Exemple |
|---|---|---|
| `( … )` | une famille finie : liste, p-uplet, vecteur, selon le type | `(12, 15, 9)` |
| `{ … }` | un ensemble, ou un dictionnaire quand chaque élément porte sa clé | `{2, 4, 6}`, `{"Bus": 3}` |
| `∅`, `()` | l'ensemble vide, la liste vide | `soit E ⊂ ℤ tel que E = ∅` |
| `[ … ]` | un intervalle, ou le rang d'un élément, compté à partir de 1 | `[0, 1]`, `notes[1]` |
| `⟦ … ⟧` | un intervalle d'entiers | `pour k ∈ ⟦1, 10⟧` |

La virgule sépare des valeurs comme des noms ; le point-virgule ne sert qu'entre
des nombres décimaux, `(1 ; 2,5 ; 3)`. Une déclaration délie une famille en ses
membres : `soit q, r ∈ ℤ tels que (q, r) = (quotient(17, 5), 17 % 5)`.

## La ponctuation des nombres

docdg adopte la virgule décimale et le groupement des chiffres par trois des
conventions typographiques scientifiques. Pour désambiguïser les listes, les
arguments et les intervalles, il impose ensuite les séparateurs qui suivent :
c'est une convention propre au langage, que le moteur applique **sans
tolérance** — docdg n'exécute pas seulement, il apprend à écrire, et une
écriture tolérée serait une écriture enseignée. D'autres écritures restent
correctes en français, comme le point-virgule des intervalles `[0 ; 5]` :
docdg ne les retient pas, et propose sa forme.

**La virgule sépare** : valeurs, noms, arguments, indices, bornes, coordonnées,
paramètres d'une loi, entrées d'un dictionnaire. Elle n'a pas d'espace avant et
une espace après : `(1, 5, 2)`, `f(3, 5)`, `A[i, j]`, `[0, 5]`, `⟦1, n⟧`.

**Le point-virgule ne sépare que des nombres décimaux.** Dès qu'une écriture
contient un nombre à virgule décimale, le point-virgule en sépare tous les
éléments, avec une espace avant et une après : `(12 ; 15,5 ; 9)`, `[0 ; 2,5]`,
`ℬ(20 ; 0,3)`. C'est l'écriture du nombre qui compte, pas sa valeur : `(1/2, 3)`
et `ℬ(20, p)` gardent la virgule — 1/2 est décimal au sens mathématique, mais
ne porte pas de virgule décimale.

| Écrit | Lu |
|---|---|
| `2,5` — une virgule entre deux chiffres, sans espace | la virgule décimale : le nombre 2,5 |
| `2, 5` — une virgule suivie d'une espace | un séparateur : 2, puis 5 |
| `12 ; 15,5` — un point-virgule entre deux espaces | un séparateur, dans une écriture qui contient un décimal |

```docdg
soit notes une liste de décimaux telle que notes = (12 ; 15,5 ; 9)
soit points une liste d'entiers telle que points = (12, 15, 9)
soit X ∼ ℬ(20 ; 0,3)
Les deux premiers totaux valent #{notes[1] + points[1]} et #{notes[2] + points[2]} ; E(X) = #{E(X)}.
```

**Les chiffres se groupent par trois à partir de la virgule**, selon la
recommandation du Bureau international des poids et mesures (BIPM) : de droite à
gauche pour la partie entière, de gauche à droite pour la partie décimale. Chaque
partie s'écrit ainsi groupée ou d'un bloc : `12 345` et `12345` sont deux
écritures du même nombre, `3,141 59` et `3,14159` aussi, et le rendu compose
toujours `12 345` et `3,141 59`. Le BIPM laisse d'ordinaire d'un bloc une partie
de quatre chiffres ; docdg choisit de grouper chaque partie dès quatre chiffres,
pour une règle unique :
`7654` se compose `7 654` et `0,1234` se compose `0,123 4`, sauf une date — une
variable, une colonne ou un intitulé qui nomme une année ou une date (`année`,
`an`, `millésime`, `date`) rend `2026`. La règle vaut pour la prose et les cases
d'un tableau écrit à la main comme pour les valeurs calculées : `1234567,8901`
se compose `1 234 567,890 1`. Restent tels qu'ils sont écrits une année annoncée
par `année`, `an`, `en` ou un mois (`en 2026`, `14 décembre 2026`), une date
(`14/12/2026`, `2026-12-14`), une heure (`12:30`), un numéro collé à des lettres
(`A1234`) et une version (`1.2345`). Une espace seule ne sépare jamais deux nombres : une suite de chiffres
coupée par des espaces est toujours un seul nombre, dont docdg vérifie les
groupes. Au rendu, les valeurs calculées se groupent de même, avec une espace
fine insécable.

**Toute autre écriture est refusée**, avec la forme attendue :

| Écrit | Forme attendue | Raison |
|---|---|---|
| `(1 ; 5 ; 2)`, `A[i ; j]` | `(1, 5, 2)`, `A[i, j]` | aucun nombre décimal : rien ne justifie le point-virgule |
| `[0 ; 5]`, `⟦1 ; n⟧`, `A(2 ; 3)` | `[0, 5]`, `⟦1, n⟧`, `A(2, 3)` | variante intelligible, non retenue par docdg : le point-virgule n'y sépare que des décimaux |
| `(1, 2,5, 3)` | `(1 ; 2,5 ; 3)` | 2,5 est décimal |
| `la moyenne de 12, 15,5 et 9` | `la moyenne de 12 ; 15,5 et 9` | dans une énumération en toutes lettres aussi, un décimal appelle le point-virgule ; « et » relie les deux derniers termes |
| `(1 , 5)`, `(12;15,5)` | `(1, 5)`, `(12 ; 15,5)` | l'espacement fait partie de la règle |
| `2.5` | `2,5` | la virgule est le séparateur décimal |
| `3,14 159` | `3,141 59` | la partie décimale se groupe par trois à partir de la virgule, de gauche à droite (BIPM) |
| `la série 12, 15, 9` | `la série (12, 15, 9)` | une famille s'écrit entre ses délimiteurs |

Deux écritures restent refusées **sans correction proposée**, parce qu'elles se
lisent de deux façons : `(1,5,2)`, qui peut être `(1, 5, 2)` ou `(1,5 ; 2)`, et
`12 34`, qui peut être `1234` ou `(12, 34)`. Le message donne les deux lectures ;
docdg ne devine pas, car une correction devinée pourrait afficher une valeur
fausse.

> **Le seul piège.** Une liste de décimaux écrite `(2,5)` est une liste d'**un
> seul** élément, le décimal 2,5 — et non la liste de 2 et de 5, qui s'écrit
> `(2, 5)`. Partout ailleurs, la règle attrape la faute : `(2,5, 3)` est refusé,
> puisqu'un décimal impose le point-virgule, et une liste d'entiers ou un
> couple d'entiers écrits `(2,5)` sont refusés, puisque 2,5 n'est pas entier.
> Seule la famille de décimaux réduite à un élément, écrite sans espace, passe ;
> le rendu affiche alors « (2,5) » là où l'on attendait « (2, 5) ». De même,
> `f(12 345)` est l'appel de f au nombre 12 345, et non à 12 et 345 : un
> groupement légitime ne peut pas se distinguer d'une virgule oubliée.

La règle vaut dans toutes les couches : le calcul, les formules
(`$somme(k=1, n) k^2$`, mais `$intégrale(x=0 ; 2,5) f(x)$`), les paramètres des
balises (`valeurs : (1, 2, 3)`, `probabilités : (0,25 ; 0,5 ; 0,25)`) et le SQL
français. Dans la prose, les nombres prennent la virgule décimale, mais leur
groupement n'est pas contrôlé : la prose contient aussi des années, des numéros
et des codes. Dans l'entête, le point-virgule termine chaque réglage, comme en
CSS : `marges: 15;`.

## Les positions commencent à 1

Listes, vecteurs, matrices, chaînes, p-uplets et lignes d'une table comptent
leurs positions à partir de 1, comme au tableau, comme SQL et comme Scilab ou
Julia : `v[1]` est le premier élément, `v[longueur(v)]` le dernier, `A[i, j]`
le coefficient de la ligne i et de la colonne j, `v[1 à 3]` une tranche.
`indice de(x, v)` vaut 0 quand x est absent. Les suites ne sont pas concernées :
`u₀` reste le terme de rang 0.

```docdg
soit v une liste d'entiers telle que v = (4, 5, 6)
Le premier élément est #{v[1]}, le dernier #{v[longueur(v)]} ; 9 est au rang #{indice de(9, v)}.
```

Un cours d'informatique qui suit l'usage de Python le déclare une fois, dans
l'entête : `document { indice: 0; }`. Toutes les positions du document partent
alors de 0, et `indice de` rend −1 pour un absent. Ce n'est pas un mode selon le
contexte : l'écriture ne change pas, seule l'origine change, et elle se lit en
tête du document.

## Une seule écriture par notion

Chaque notion s'écrit d'une seule façon, celle du tableau, à côté de son
symbole. Une ancienne écriture n'est jamais lue de travers : le rendu donne,
à sa ligne, la forme attendue.

| Notion | Écriture |
|---|---|
| valeur absolue | `|x|` ou `valeur absolue(x)` |
| cardinal | `cardinal de E` ou `cardinal(E)` dans une formule ; `card(E)` n'y est pas lu (seul le langage algorithmique l'admet) |
| loi normale | `normale(μ, σ²)` dans une formule, `X ∼ 𝒩(μ, σ²)` dans le calcul, `la loi normale(μ, σ²)` dans une action : le second paramètre est toujours la variance |
| fonctions hyperboliques | `sh(x)`, `ch(x)`, `th(x)` (notation française, écrite par défaut) ou `sinh(x)`, `cosh(x)`, `tanh(x)` (norme ISO 80000-2) ; un calcul répond dans la notation de la fonction calculée |
| réciproques hyperboliques | `argsh(x)`, `argch(x)`, `argth(x)` ou `arsinh(x)`, `arcosh(x)`, `artanh(x)` — jamais les noms informatiques `asinh`, `acosh`, `atanh` |
| négation, conjonction, disjonction | `non P`, `P et Q`, `P ou Q` (ou `¬P`, `P ∧ Q`, `P ∨ Q`) |
| produit | `2k`, `a b` ; `×` entre deux nombres (`3 × 4`) ou deux noms (`prix × quantité`) — jamais `2 × k` ni `*` |
| puissance | `n²`, `2^10` — jamais `**` |
| signe moins | `-` ou `−`, au choix ; docdg imprime `−` partout, graduations des figures comprises |
| reste, quotient | `reste de a par b` (ou `a % b`), `quotient de a par b` (ou `quotient(a, b)`) — jamais `mod` |
| ajout d'un élément | `ajouter(S, x)` ; `S + (x)` se lirait S + x |
| ensemble | `soit E un ensemble d'entiers tel que E = {1, 2}` (ou `E ⊂ ℤ`), `E ∪ F`, `E ∩ F`, `E ∖ F` |
| structure vide | `v est vide`, `v n'est pas vide` |
| comparaison | `x > 3`, `x ⩾ 3`, ou `x est strictement supérieur à 3`, `x est supérieur ou égal à 3` — « est supérieur à » seul est refusé : selon les conventions, il se lit ⩾ ou >, et le message donne les deux lectures |
| primitive d'un conteneur | `insérer(v, i, x)`, `indice de(x, v)`, `x ∈ v` — ni `dans v insérer(…)`, ni `v contient(x)`, ni `est vide(v)` |
| boucle `tant que` | `tant que c {` ; `répéter`, jamais `répète` |
| congruence | `a ≡ b [n]`, dans une condition comme dans un calcul |
| pgcd, ppcm | `pgcd(a, b)`, `pgcd de a et b` — jamais `a ∧ b`, qui est le « et » |
| opération en toutes lettres | sans article, comme une fonction : `reste de a par b`, `cardinal de E` — « le reste de a par b » est refusé |
| partie entière | `⌊x⌋`, `la partie entière de x` — jamais `E(x)`, qui est l'espérance |
| loi finie | `valeurs : (1, 2, 3)`, `probabilités : (1/6, 1/3, 1/2)` — les crochets désignent un intervalle |
| boucle à test final | `répéter { … } jusqu'à ce que c` (ou `faire { … } tant que non c`) |
| appartenance | `x appartient à E`, `pour tout x appartenant à E`, `x ∈ E`, `x ∉ E` |
| non parallèle, différent | `(AB) non parallèle (CD)`, `a différent de b` (ou `a ≠ b`) |
| exposant composé | `10^(-3)`, `u_(n+1)` |
| colonnes | `<Composer>sur 2 colonnes { … }` |
| constante, test, primitive | `<Donner>la constante de Planck`, `<Effectuer>le test de Student …`, `<Calculer>une primitive de f` |
| tolérances | `avec une tolérance relative de 10^(-8) et une tolérance absolue de 10^(-10)` |
| homogénéité | `<Vérifier>l'homogénéité de E = m c^2 avec E énergie, m masse, c célérité` |

Les variantes admises sont décrites plus haut, dans « Une notion, une écriture
canonique ».

## Le calcul reprend l'écriture des formules

`∑(k = 1, n) k²`, `∏(k ∈ E) k`, `∀ x ∈ E, P(x)`, `∃ x ∈ E, P(x)`, `P ⇒ Q`,
`3 ∣ n`, `⌊x⌋`, `{x ∈ E | x > 1}` se calculent dans `#{…}`, dans une condition
et dans une déclaration, exactement et sur un domaine fini. Une suite récurrente
se déclare avec ses indices, et ses termes se lisent dans le calcul ; une
variable aléatoire se déclare par sa loi, et P, E, V et σ se calculent.

```docdg
soit E ⊂ ℤ tel que E = {−3, −1, 2, 5}
<Soit>(uₙ) une suite définie par u₀ = 1 et uₙ₊₁ = 2uₙ + 1
<Soit>X ∼ ℬ(20 ; 0,3)
#{∑(k = 1, 10) k²} ; #{∀ x ∈ E, x² ≥ 1} ; #{u₁₀} ; #{P(X = 3)} ; #{E(X)}
```

Dans une classe, les membres se déclarent comme partout : `abscisse ∈ ℝ`,
`titulaire une chaîne de caractères`, et une méthode comme une fonction
(`soit norme une fonction à valeurs dans ℝ définie par norme() = …`).

## Ce que docdg écrit autrement

docdg prend la notation mathématique française pour base, là où les langages de
programmation divergent entre eux. Quelques écritures surprennent donc qui vient
d'un langage de programmation, ou même du lycée.

- **𝔻, les décimaux.** La lettre 𝔻 est une notation de l'enseignement
  français, que docdg définit ainsi : les nombres d'écriture décimale finie —
  sans rapport avec le disque unité, que d'autres traditions notent 𝔻. Un nombre écrit avec une virgule est un décimal exact,
  pas un flottant binaire : `0,1 + 0,2` vaut exactement 0,3, et `1/3` reste
  `1/3`. On le déclare dans 𝔻, `soit x ∈ 𝔻 tel que x = 0,1`, comme un entier
  dans ℤ.
- **`renvoyer`**, à l'infinitif comme toutes les instructions, pour la valeur
  d'une fonction ; `retourner` est lu, `retourne` est refusé.
- **`%`** pour le reste, seule écriture d'informaticien conservée, à côté de
  `reste de a par b` ; `mod` ne vit que dans la congruence, `a ≡ b [n]`.
- **La liste entre parenthèses**, `(12, 15, 9)` : les crochets désignent un
  intervalle, `[0, 1]`, et l'intervalle d'entiers s'écrit `⟦1, n⟧`.
- **La ponctuation des nombres** : la virgule décimale, le point-virgule entre
  décimaux seulement, les chiffres groupés par trois.
- **Les positions à partir de 1**, sauf `indice: 0;` dans l'entête.
- **L'affectation `←` et l'égalité `=`** : `=` compare, comme en mathématiques,
  et `n ← n + 1` modifie ; `==`, `!=`, `*`, `**` sont refusés, au profit de `=`,
  `≠`, la juxtaposition `2k`, et `^` ; un coefficient se juxtapose aussi
  quand il est écrit avec `×` : `2 × k` est refusé au profit de `2k`.

| Notion | docdg | Python | OCaml | C | Scilab | Julia |
|---|---|---|---|---|---|---|
| première position | `v[1]` | `v[0]` | `List.nth v 0`, `a.(0)` | `v[0]` | `v(1)` | `v[1]` |
| liste | `(1, 2, 3)` | `[1, 2, 3]` | `[1; 2; 3]` | `{1, 2, 3}` | `[1, 2, 3]` | `[1, 2, 3]` |
| tranche | `v[1 à 3]` | `v[0:3]` | — | — | `v(1:3)` | `v[1:3]` |
| longueur | `longueur(v)` | `len(v)` | `List.length v` | — | `length(v)` | `length(v)` |
| boucle bornée | `pour k ∈ ⟦1, n⟧ {` | `for k in range(1, n + 1):` | `for k = 1 to n do` | `for (k = 1; k <= n; k++)` | `for k = 1:n` | `for k in 1:n` |
| affectation | `n ← n + 1` | `n = n + 1` | `n := !n + 1` | `n = n + 1` | `n = n + 1` | `n = n + 1` |
| égalité, différence | `=`, `≠` | `==`, `!=` | `=`, &lt;&gt; | `==`, `!=` | `==`, `~=` | `==`, `!=` ou `≠` |
| puissance | `2^10`, `n²` | `2 ** 10` | `**` (flottants) | `pow(2, 10)` | `2^10` | `2^10` |
| division | `17/5`, exacte | `17 / 5`, flottante | `17 / 5`, entière | `17 / 5`, entière | `17 / 5`, flottante | `17 / 5`, flottante ; `17 // 5`, rationnelle |
| quotient, reste | `quotient(17, 5)`, `17 % 5` | `17 // 5`, `17 % 5` | `17 / 5`, `17 mod 5` | `17 / 5`, `17 % 5` | `floor(17 / 5)`, `modulo(17, 5)` | `17 ÷ 5`, `17 % 5` |
| décimaux | exacts : `0,1 + 0,2 = 0,3` | flottants : `0.1 + 0.2 != 0.3` | flottants | flottants | flottants | flottants, rationnels `1//10` |
| booléens | `vrai`, `faux`, `et`, `ou`, `non` | `True`, `False`, `and`, `or`, `not` | `true`, `false`, `&&`, `\|\|`, `not` | `1`, `0`, `&&`, `\|\|`, `!` | `%t`, `%f`, `&`, `\|`, `~` | `true`, `false`, `&&`, `\|\|`, `!` |
| ensemble | `{1, 2}`, `∪`, `∩`, `∈` | `{1, 2}`, `\|`, `&`, `in` | module `Set` | — | `union`, `intersect` | `Set([1, 2])`, `∪`, `∩`, `∈` |
| dictionnaire | `{"Bus": 3}` | `{"Bus": 3}` | module `Hashtbl` | — | `struct` | `Dict("Bus" => 3)` |
| fonction | `soit f : ℕ → ℕ, n ↦ n + 1` | `def f(n): return n + 1` | `let f n = n + 1` | `int f(int n) { return n + 1; }` | `function y = f(n)` | `f(n) = n + 1` |
| valeur d'une fonction | `renvoyer x` | `return x` | la dernière expression | `return x;` | la variable de sortie | `return x` |

Les indices à partir de 1 rapprochent docdg de Scilab et de Julia, les logiciels
des mathématiciens, comme de MATLAB, R, Maple et Fortran ; Julia partage même
avec docdg les signes `∈`, `≠`, `≤` et `÷`. Python, OCaml et C comptent à partir
de 0 : c'est l'écart que l'entête `indice: 0;` sert à combler pour un cours
d'informatique.

## Les parenthèses, les crochets et les accolades

L'éditeur referme ce qu'il ouvre : taper `(`, `[` ou `{` pose le signe fermant
et laisse le curseur entre les deux. Taper le fermant déjà présent passe
par-dessus ; le retour arrière entre une paire vide efface les deux signes ;
Entrée entre `{` et `}` ouvre le bloc sur une ligne indentée ; un passage
sélectionné est entouré par la paire. Les intervalles ouverts se saisissent
comme d'habitude : `]a, b[`, `[a, b[`.

## Insérer depuis les rubans

Dans **Actions**, **Mathématiques** ou **Programmation**, choisissez un modèle pour l’insérer au curseur. Si un passage est sélectionné, le modèle le remplace. Un modèle d’action qui demande par exemple deux points ajoute avant lui les déclarations qui manquent. **Annuler** restaure le passage avec sa sélection. **Rétablir** retrouve le texte inséré et sa position d’édition.

Dans une formule, le bouton `^{}` de **Puissance** ou `_{}` d’**Indice** insère une paire d’accolades et place le curseur entre elles. On peut ainsi compléter `$u_{n+1}$`. Les boutons **x²** (exposant) et **x₂** (indice) du ruban **Styles** entourent le texte sélectionné. Dans **Alphabet**, choisissez un groupe puis une lettre, par exemple `𝔸`.

Les guillemets délimitent une valeur textuelle. Dans l’exemple suivant, la première ligne déclare la valeur et la seconde affiche la phrase **Le nom de cet élève est Inès.**

```docdg
soit nom une chaîne de caractères telle que nom = "Inès"
Le nom de cet élève est #nom.
```

## Saisir un tableau

La ligne de pistes est facultative. Sans placement explicite, un entête de colonne est centré (`mc`), un entête de ligne est aligné à gauche (`mg`) ; les textes se placent à gauche, les entiers à droite, les décimaux simples sur la virgule et les booléens au centre. Une piste explicite l'emporte sur le placement automatique, y compris pour les entêtes. `<auto>` indique une piste automatique et `<35 mm>` fixe seulement sa largeur. Les données restent entre crochets, les entêtes de lignes se terminent par deux-points et les cellules se séparent par des tabulations.

Une table est un objet de données ; un tableau en est la présentation. Ce qui transforme la table — nommer ses axes, la transposer — se dit dans une déclaration ; `<Dresser>` ne fait que présenter.

```docdg
soit A ∈ ℳ₂,₃(ℤ) telle que A = (
	1, 2, 3
	4, 5, 6
)
soit T une table telle que T = table(A) avec les colonnes ("x", "y", "z") et les lignes ("$vecteur(u)$", "$vecteur(v)$")
<Dresser>un tableau de T
soit V la table transposée de T
<Dresser>un tableau de V
```

Les noms entre parenthèses, chacun entre guillemets, nomment l'axe concerné : ils forment une famille, comme `(12, 15, 9)` ; leur nombre est celui des colonnes ou des lignes. Sans eux, les noms sont gardés, et la transposée les échange. Les noms de lignes ne sont pas une colonne de données. La transposée garde le type des colonnes, déjà fixé par la déclaration : rien n'est à préciser de nouveau. Quand les colonnes ont un type commun, la transposée le garde ; des entiers et des décimaux deviennent des décimaux exacts, sans arrondi. Quand elles n'en ont pas, comme des textes et des nombres, chaque colonne de la transposée réunit des valeurs de natures différentes : ses cellules s'écrivent telles qu'on les lit dans la table, et la colonne s'aligne à gauche.

```docdg
soit villes une liste de chaînes de caractères telle que villes = ("Lyon", "Paris")
soit effectifs une liste d'entiers telle que effectifs = (12, 35)
soit T une table telle que T = table(villes, effectifs) avec les colonnes ("Ville", "Effectif") et les lignes ("a", "b")
soit U la table transposée de T
<Dresser>un tableau de U
```

Les colonnes de U mêlent un nom et un effectif : on les trie et on les filtre comme des textes, et les calculs se font sur T.

Un tableau dressé sur une table suit toujours le même ordre : la sélection, la table, puis les options après `avec`. `de` s'élide devant une voyelle ou un h muet (`un tableau d'indicateurs`, `un tableau d'hiver`, mais `un tableau de hauteurs`) ; `insécable` se place après `un tableau`, comme pour un tableau écrit à la main.

```docdg
soit releves une table telle que releves = <Lire>le fichier "DONNEES/releves.csv"
<Dresser>un tableau de releves avec 20 lignes par page
<Dresser>un tableau des 20 premières lignes de releves
<Dresser>un tableau des 20 dernières lignes de releves
<Dresser>un tableau des lignes 11 à 30 de releves
<Dresser>un tableau des lignes 5 à 5 de releves
<Dresser>un tableau des 100 dernières lignes de releves avec 20 lignes par page, tri et filtre
```

La sélection se fait d'abord, puis le filtre, le tri et la pagination. Les rangs commencent à 1 ; une seule ligne se désigne par une plage dont les bornes sont égales ; une sélection plus longue que la table s'arrête à sa dernière ligne, une plage qui la dépasse est refusée. Ces quatre sélections et ces trois options sont les seules écritures d'un tableau dressé sur une table.

Dans le Rendu, le survol d'un tableau fait paraître dans chaque entête une flèche de tri et une loupe, et, s'il y a plusieurs pages, leurs numéros sous le tableau. Un clic sur la flèche trie la colonne : croissant, décroissant, puis l'ordre initial ; Maj + clic ajoute une colonne au tri sans toucher aux autres, et le rang de chaque colonne s'affiche à côté de sa flèche. Un clic sur la loupe ouvre un champ à la place de l'intitulé : `≥ 51`, `Lyon`, `vrai`, `vide` ou `non vide` filtrent la colonne dès qu'on cesse de taper ; une comparaison inachevée garde le dernier résultat, et la croix efface le filtre. Entrée, Échap ou un clic ailleurs referment le champ en gardant le filtre. La source ne change jamais. Le PDF exporté reprend toutes les lignes sélectionnées, triées et filtrées comme à l'écran, quelle que soit la page consultée, sans flèches ni loupes. Un tableau placé dans une grille ou trop étroit pour ses commandes se consulte dans le panneau des tables.

Le ruban **Actions** insère un tableau complet, déjà aligné : sa ligne de pistes, une ligne d'entêtes avec une fusion horizontale (`entête1  -  -`) et deux entêtes de ligne à fusion verticale (`entête7:`). Il suffit d'en remplacer les mots. En frappe directe, la **tabulation** passe à la cellule suivante et le **retour à la ligne** commence une nouvelle ligne : à chacun de ces gestes, l'éditeur réaligne toutes les colonnes du tableau, et le curseur attend sous la colonne suivante. Le retrait se reprend tout seul d'une ligne à l'autre, augmente après une accolade ouvrante et diminue quand on tape l'accolade fermante.

## Créer un premier document

Créer un fichier texte contenant :

```docdg
document {
    orientation: portrait;
    marges: 15;
    taille: 12;
}

<gras au centre>Mon premier document

<Calculer>2 + 3
```

Les balises règlent la présentation et les consignes mathématiques. Le fichier
source demeure un texte ordinaire ; les calculs avancés peuvent requérir le
moteur Python embarqué et son initialisation. Les fichiers du dossier
`exemples/` constituent les références pratiques les plus complètes.

## Ce qui est garanti

Les conventions de notation et de typage sont fixées par les
[contrats de notation](docs/NOTATIONS_SUPERIEUR.md) et le
[typage obligatoire](docs/TYPAGE_OBLIGATOIRE.md). Les tournures garanties sont
celles des exemples du dossier `exemples/`, des blocs de code des manuels et des
choix des rubans : chacune se compose telle quelle et donne le résultat décrit.

Pour signaler un défaut, joindre la version de docdg, le système d'exploitation,
le fichier `.txt` minimal qui reproduit l'erreur et, si nécessaire, le PDF produit.

## Statistiques et probabilités, deux parcours

Les fichiers `exemples/statistiques.txt` et `exemples/probabilites.txt` peuvent être ouverts séparément. Le premier réunit les indicateurs, les graphiques et l’inférence ; le second présente les lois conjointes, le conditionnement et les simulations. Le recueil plus ancien `statistiques-probabilites.txt` reste disponible.

## Estimation et tests statistiques

Le domaine Probabilités et statistique du ruban **Mathématiques** propose désormais six modèles d’estimation et d’inférence pour le supérieur. Ouvrez `exemples/statistiques.txt` pour comparer les résultats ; le texte rédigé est libre, les valeurs littérales dans le code restent entre guillemets. Référence : [inférence statistique](docs/STATISTIQUES_INFERENCE_S2.md).

### Statistiques multivariées

DocDG propose la régression linéaire multiple avec diagnostics des résidus et des points influents, l'ACP centrée-réduite par SVD et l'analyse de variance (ANOVA) à un facteur. Les commandes en français, les hypothèses d'application, les limites numériques et les exemples sont décrits dans le guide [régression, ACP, ANOVA](docs/STATISTIQUES_MULTIVARIEES_S3.md). Les démonstrations correspondantes figurent dans `exemples/statistiques.txt`.

### Probabilités et statistiques avancées

Ouvrir `exemples/probabilites.txt` pour les classes et les lois stationnaires d’une chaîne de Markov. Dans `exemples/statistiques.txt`, deux chapitres traitent de l’estimation par maximum de vraisemblance et d’une activité trimestrielle. Les modèles se trouvent sous **Étudier** et **Calculer**. Voir le guide [chaînes de Markov, vraisemblance et séries chronologiques](docs/STATISTIQUES_PROBABILITES_S4.md).

### Lois et description des séries

Dans le ruban **Mathématiques** du niveau **Supérieur**, ouvrir le domaine **Probabilités et statistique**. Les verbes **Calculer**, **Déterminer**, **Tracer**, **Étudier** et **Représenter** donnent accès à ces modèles. Les pages « Lois discrètes et plans de tirage » et « Rangs, dispersion relative et forme » dans les deux recueils en montrent l’usage. [Guide de syntaxe et de calcul](docs/LOIS_ET_DESCRIPTION_S5.md).

### Inférence et prévision

Dans Mathématiques au niveau Supérieur, les verbes Effectuer, Calculer, Déterminer et Étudier donnent accès aux tests et aux modèles de prévision. Le chapitre « Étude économique sur douze magasins » reprend le cycle complet, depuis la lecture du CSV jusqu’à la prévision des ventes. [Commandes, hypothèses et exemples](docs/TESTS_ET_MODELES_S6.md).

### Couples, Markov et estimation

Les cas « Deux produits dans un panier » et « De la réflexion à l’achat » se trouvent dans le recueil de probabilités. Les calculs d’estimation et de risque se trouvent dans le recueil de statistiques. [Commandes, conventions et exemples](docs/PROBABILITES_ESTIMATION_S7.md).

Dans le ruban **Actions**, choisir la matière et le niveau avant le verbe et le domaine. Si le choix comporte plus de 17 objets, les boutons Précédente et Suivante donnent accès aux autres pages. Changer de domaine ou de filtre ramène à la première page.

## Insérer un résultat de statistiques ou de probabilités

Écrivez par exemple `<Énoncer>Courbe de Lorenz et indice de Gini` pour insérer la fiche dans le document. Pour obtenir une preuve, écrivez `<Démontrer>Variance corrigée d’un échantillon, au niveau licence 2`. Les recueils `statistiques.txt` et `probabilites.txt` se terminent chacun par un chapitre consacré à ces appels. [Titres disponibles et niveaux des démonstrations](Redaction.md).

Pour passer d’un résultat numérique à son interprétation, essayez `<Énoncer>Intervalle de prévision en régression linéaire` dans un exercice de prévision, ou `<Énoncer>Intervalle de Wilson` après une estimation de proportion.

### Limites de calcul

Une récurrence est d'ordre 256 au plus, et un terme se calcule jusqu'au rang un million. Les quantificateurs, sommes, produits et ensembles en compréhension d'une même formule partagent un million d'itérations, même imbriqués : au-delà, le document le dit à la ligne de la formule au lieu de se figer.
