# Nouveautés de DocDG 4.3

DocDG 4.3 fait du document un support que l'on montre et que l'on manipule :
un rendu étendu, un diaporama, un format diapositive, des questions réglées au
curseur ou dans une liste déroulante. Elle aligne aussi le langage sur
l'écriture du tableau : une notion, une écriture, celle que partagent
l'enseignant de mathématiques et l'enseignant d'informatique.

**Un document de la 4.2 est à relire** : les écritures retirées sont refusées
à leur ligne, et le refus donne chaque fois la ligne corrigée. La liste est en
fin de page.

## Lire sa source

- **Une graine fixe tient vraiment** — avec `graine` réglée dans le bloc
  `document`, un tirage garde ses valeurs quand on modifie le texte qui
  l'entoure ; seule une modification du tirage lui-même les change.

- **La coloration de la source** — dans le volet Source, les verbes d'action
  sont en bleu, les instructions de programmation (`soit`, `pour`, `si`, `←`,
  `#n`…) en vert, les balises de style en gris ; la prose et les formules
  gardent la couleur du texte.

## Montrer un document

- **Le rendu étendu** — F11, ⌃⌘F sous macOS ou le bouton **Étendu** — montre
  le Rendu seul, en plein écran, ajusté à la largeur de l'écran.
- **Le diaporama** — F5, Maj+F5 ou le bouton **Diaporama** — projette le
  document à partir de la page en cours, page par page sur fond noir. Les
  flèches ↓ et ↑, Espace et un numéro suivi d'Entrée permettent de
  naviguer. B commande l'écran noir. Échap permet de revenir. Un clic sur la page sert aux
  valeurs et aux contrôles. En rendu étendu, ↓ et ↑ défilent à l'intérieur
  de la page lue sans en sortir. Seules → et ← passent d'une page à l'autre.
  Tant qu'un champ reçoit la saisie, ses commandes ont priorité sur les
  raccourcis de présentation.
- **Le format diapositive** — `format: diapositive;` dans le bloc
  `document { }` — compose des pages 16:9 ; un titre ouvre une diapositive, et
  une diapositive trop pleine est signalée hors page, à sa ligne.
  [`publication6.txt`](exemples/publication6.txt) en donne une soutenance.

La mise en page ne dépend jamais de l'affichage : le PDF est identique au rendu.

## Un document qui répond

- **Le domaine d'une saisie** : `soit a ∈ [−3, 3] par pas de 0,5 tel que a = <Saisir>{Coefficient a ?}`.
  Une réponse hors du domaine est refusée par un message précis.
- **Le contrôle se dit en prose** : un champ par défaut, `avec un curseur`,
  `avec une liste déroulante`, `avec des boutons d'option`.
- **Aucune saisie ne bloque** : un champ part d'une valeur provisoire, écrite
  en gris, qui n'engendre pas d'erreur dans la suite — docdg l'éprouve avec le
  moteur lui-même, au plus huit recompositions, de façon déterministe ; une
  liste déroulante, des boutons d'option ou un curseur partent de la première
  valeur de leur domaine. Le document s'affiche en entier dès l'ouverture,
  comme un tableau de bord, et le PDF reprend le gris et le bleu de l'écran.
- **Les champs de saisie simple se remplissent l'un après l'autre**, en
  affichage normal, en rendu étendu et en diaporama. Changer d'affichage
  conserve la page, le champ actif et la réponse en cours de frappe.
  À l'ouverture, le premier champ sans réponse validée reçoit le focus,
  même s'il se trouve sur une page ultérieure. Le champ s'ouvre vide lors
  d'une première saisie. Entrée valide la réponse et passe au prochain
  champ sans réponse, éventuellement sur une autre page. Si rien n'est
  tapé, le message « Une réponse est attendue. » s'affiche. Échap ne
  valide jamais la valeur provisoire et ne permet pas de sauter un champ.
  Écrire dans la source rend la main à l'auteur. Après la dernière
  validation, le document reste à la page de cette dernière saisie.
- **Les réponses se retrouvent d'une session à l'autre**. DocDG conserve
  les réponses validées et les choix des contrôles dans un fichier JSON
  local associé au chemin du document enregistré. La source reste
  inchangée. À la réouverture, les réponses compatibles sont restaurées et
  le premier champ sans réponse reçoit le focus. Si tous les champs sont
  renseignés, le document s'ouvre au début, sans champ actif. Un brouillon
  non validé, une valeur provisoire ou une réponse refusée ne remplace
  jamais une réponse validée.
- **Le rendu se retrouve aussi d'une session à l'autre, grâce au cache
  persistant**. Chaque archive possède un identifiant à quatre chiffres,
  constitué du numéro de version et du numéro d'archive. Pour la DCL14 de
  la version 4.3, cet identifiant est `4314`, intégré à l'exécutable et
  visible dans le titre de la fenêtre. Sur macOS, dans
  `~/Library/Application Support/DocDG/`, le dossier `reponses/` contient
  les JSON des réponses. Le dossier `cache-typst/` contient, pour chaque
  document mis en cache, la source Typst `document.typ`, les ressources
  et le fichier `manifeste.json` qui enregistre notamment l'identifiant
  d'archive, la signature du moteur, les empreintes de contrôle et les
  informations nécessaires à la reprise des interactions. Les dossiers
  sont distincts pour deux documents de même nom situés à des chemins
  différents.
- **À chaud ou à froid**. Lorsque l'identifiant de l'archive, la
  signature du moteur, la source, les dépendances, les réponses et le
  contenu du cache concordent, DocDG réutilise la source Typst générée,
  même après fermeture complète de l'application ou redémarrage de
  l'ordinateur. Typst compose encore les pages. Pour les tableaux
  interactifs, DocDG reconstruit les données nécessaires aux interactions
  et à l'export. Si le cache manque, est invalide ou provient d'une
  autre archive, le moteur régénère le rendu en conservant les réponses
  compatibles. Les règles de focus restent les mêmes dans les deux cas.
  Le nouveau rendu, lorsqu'il est admissible au cache, est enregistré en
  arrière-plan après une composition réussie, en regroupant les écritures
  rapprochées.
- **Effacer les réponses**. La commande **Fichier → Effacer les réponses
  → Confirmer l'effacement** remet à zéro les réponses du document ouvert
  et invalide le rendu en cache qui les contient. DocDG reprend au premier
  champ en attente, s'il en existe. Les fichiers de réponses et les rendus
  en cache sont locaux et non chiffrés. Un déplacement, un renommage ou
  une modification des déclarations de saisie peut interrompre la reprise.
  Les [règles détaillées](docs/regles.html) décrivent ces comportements.
- **Un refus s'écrit dans la page** : sous le champ, en rouge, sur sa propre
  ligne — le texte qui suit se décale au lieu d'être recouvert. Une réponse qui
  ferait naître une erreur plus loin (`x = 2` devant `1/(x − 2)`) est refusée
  de la même façon, avec la raison.
- **Le domaine d'une variable réelle** : `soit x ∈ ℝ ∖ {1} tel que x = 2`,
  `soit y ∈ ]−∞, −5[ tel que y = −6`, `soit z ∈ ]−3, −2[ ∪ ]2, 3[ tel que z = 2,5`,
  bornes exactes comprises (`]0, π[`, `[0, 1/3]`, `]0, √2[`), en déclaration
  comme en saisie simple ; le domaine suit la variable jusqu'à ses
  réaffectations, et `x ← 1` est refusé à sa ligne.
- **Une déclaration calculée choisit parmi plusieurs cas** :
  `soit début ∈ ℕ tel que début = selon la valeur de période { … }`, ou
  `si … sinon si … sinon …` imbriqués à toute profondeur.
- **La réponse se reprend sur place**. Un clic sur une valeur en bleu
  rouvre son champ ou son contrôle. Pour une saisie simple, Entrée valide
  la nouvelle réponse et Échap annule la modification en conservant
  l'ancienne valeur validée. Les listes déroulantes, boutons d'option et
  curseurs mettent à jour les éléments qui en dépendent sans bouton
  Valider ni modification de la source. Le curseur suit le glissement,
  puis se referme au relâchement.
- **Les tirages**. Une nouvelle ouverture à froid peut produire de
  nouveaux tirages. Une réouverture à chaud peut reprendre ceux du rendu
  déjà composé. Le bouton **Nouveau tirage** permet de les renouveler et
  le réglage `graine:` dans le bloc `document` permet de reproduire les
  mêmes tirages à partir des mêmes expressions.


[`basique.txt`](exemples/basique.txt) et [`analyse.txt`](exemples/analyse.txt)
montrent le champ ; [`tableau-de-bord.txt`](exemples/tableau-de-bord.txt) filtre un
rapport de ventes par huit contrôles, sans aucune question bloquante. Le ruban **Programmation** les propose sous **Saisies → domaines et
contrôles**.

## Une notion, une écriture

Une notion qui existe en mathématiques s'écrit sous sa forme mathématique, et
le type déclaré en donne la lecture algorithmique ; une notion propre à
l'algorithmique garde sa forme algorithmique ; chaque notion garde sa version
en toutes lettres.

- **Les familles entre parenthèses** — `(12, 15, 9)`, `()` — et les
  **ensembles entre accolades** — `{2, 4, 6}`, `∅`, `∪`, `∩`, `∖`,
  `cardinal de E`. Les valeurs d'une loi et leurs probabilités sont des
  familles : `valeurs : (1, 2, 3)`, `probabilités : (1/6, 1/3, 1/2)`.
- **Déclarer par l'ensemble** : `soit v ∈ ℝ⁴`, `soit A ∈ ℳ₂,₃(ℚ)`,
  `soit c ∈ ℤ × ℚ`, `soit E ⊂ ℤ`.
- **Les parties usuelles** : `ℕ*`, `ℤ*`, `ℚ*`, `ℝ*`, `ℝ₊`, `ℝ₋`, `ℝ*₊`,
  `ℝ*₋`, dans une déclaration comme dans une signature, contrôlées comme le
  type : « 0 n'appartient pas à ℕ* : il faut un nombre non nul ».
- **Nommer les dimensions** : `ℳₙ(ℝ)`, `ℳₙ,ₚ(ℝ)`, `ℝⁿ`, au clavier
  `M_n(RR)`, `M_(n, p)(RR)`, `RR^n`. Un nom non déclaré est lié par la valeur
  — `soit trace : ℳₙ(ℝ) → ℝ, A ↦ …` lit `n` dans le corps —, un nom déclaré
  est contrôlé, un nom répété impose l'égalité ; une dimension liée se lit et
  ne se modifie pas.
- **Le produit par juxtaposition** : `2k`, `n(n + 1)`, `A B` ; `×` reste le
  produit de deux nombres ou de deux noms (`3 × 4`, `prix × quantité`).
- **Les comparaisons** : `=`, `≠`, `<`, `⩽`, `>`, `⩾`, ou en toutes lettres.
  « Supérieur à » seul se lit ⩾ ou > selon les conventions : docdg demande
  `est strictement supérieur à` ou `est supérieur ou égal à`.
- **L'appartenance comme au tableau** : `x ∈ v`, `x ∉ v`, `x appartient à v`,
  dans une condition comme dans `#{…}`.
- **`renvoyer`**, **`répéter … jusqu'à ce que`**, et `tant que c {` qui ouvre
  son bloc par l'accolade seule, comme `si` et `pour`.

## La ponctuation des nombres

docdg adopte la virgule décimale et le groupement des chiffres des
conventions typographiques scientifiques ; pour désambiguïser les listes, les
arguments et les intervalles, il impose des séparateurs, convention propre au
langage qu'il apprend à ceux qui l'emploient.

- **La virgule décimale**, collée aux chiffres : `2,5`.
- **La virgule sépare**, suivie d'une espace : `(12, 15, 9)`, `A(2, 3)`,
  `[0, 5]`, `⟦1, n⟧`, `A[i, j]`, `pgcd(84, 60)`, `{"Marche": 5, "Bus": 3}`.
- **Le point-virgule ne sépare que des nombres décimaux**, entouré d'espaces,
  et dès qu'un élément est décimal il sépare toute l'écriture :
  `(12 ; 15,5 ; 9)`, `[0 ; 2,5]`, une matrice dont une ligne est décimale.
- **Une famille s'écrit entre ses délimiteurs**, jusque dans une phrase :
  `la moyenne de la série (12, 15, 9)`,
  `de valeurs (8, 12, 15) et d'effectifs (2, 5, 3)`.
- **Les chiffres se groupent par trois à partir de la virgule** (BIPM) : de
  droite à gauche pour la partie entière, de gauche à droite pour la partie
  décimale. Chaque partie s'écrit ainsi groupée ou d'un bloc : `12345` et
  `12 345`, `3,14159` et `3,141 59`, que le rendu compose `12 345` et
  `3,141 59` ; chaque partie se groupe dès quatre chiffres, `7 654` et
  `0,123 4`, sauf une année (`#année` rend `2026`). La prose et les cases d'un
  tableau écrit à la main suivent la même règle au rendu : `1234567,8901` se
  compose `1 234 567,890 1`, tandis qu'une année annoncée (`en 2026`, `année
  2026`, `14 décembre 2026`), une date (`14/12/2026`), une heure ou un numéro
  collé à des lettres restent tels qu'ils sont écrits.
- **Une énumération en toutes lettres suit la même règle** : `de côtés 3, 4
  et 5`, mais `la moyenne de 12 ; 15,5 et 9`.
- **Dans l'entête du document**, le point-virgule termine chaque réglage,
  comme en CSS : `marges: {25, 20, 25, 20};`.

La règle vaut partout : calculs, formules, balises, tables, requêtes en
français, messages et rendu. Le chapitre « Bases : la ponctuation des nombres »
de [`basique.txt`](exemples/basique.txt) la montre en situation. Le mode **Corriger** récrit un document de la 4.2 en
une passe ; les cas ambigus restent signalés, avec leurs lectures possibles.

## Les positions commencent à 1

Comme au tableau, `v[1]` est le premier élément et `v[longueur(v)]` le
dernier ; une boucle sur les positions s'écrit `pour i ∈ ⟦1, longueur(v)⟧`.
La règle vaut pour les listes, les vecteurs, les chaînes, les p-uplets, les
matrices — `A[i, j]`, `A[i]` pour la ligne `i`, `A[i][j]`, la sous-matrice
`A[1 à 2, 2 à 3]` —, les cellules d'une table, `insérer`, `supprimer`,
`indice de`, la prose des matrices (`la ligne 1 de M`) et les positions du
SQL français (`s[1 à 3]`). `indice de` donne 0 pour un élément absent, qui
n'est jamais une position.

Un cours d'informatique qui compte comme Python le déclare une fois, dans
l'entête : `document { indice: 0; }`. Toutes les positions du document
suivent, et `indice de` donne alors −1 pour un élément absent ;
[`algo.txt`](exemples/algo.txt), qui illustre l'algorithmique, est écrit ainsi.
Les suites mathématiques, `u_0` ou `uₙ`, gardent le premier rang qu'on leur
déclare.

**Un document écrit pour la 4.2 change de sens.** `v[0]` y est refusé à sa
ligne, comme `pour i ∈ ⟦0, longueur(v) − 1⟧`, avec la ligne corrigée ; un
indice qui ne vaut pas 0 ne peut pas être repéré : relisez les positions
écrites en chiffres, ou ajoutez `indice: 0;` à l'entête.
Une position fautive est dite là où elle s'écrit, même dans l'argument
d'une fonction : `ajouter(r, a[0])` rend « a[0] — les indices commencent
à 1 ».

## Les écritures refusées

| Écriture de la 4.2 | Écriture de la 4.3 |
|---|---|
| `notes = {12 ; 15 ; 9}` (liste) | `notes = (12, 15, 9)` |
| `de la série 12 ; 15 ; 9`, `de la série {12 ; 15 ; 9}` | `de la série (12, 15, 9)` |
| `valeurs : [1 ; 2 ; 3]` | `valeurs : (1, 2, 3)` |
| `[0 ; 5]`, `A(2 ; 3)`, `A[i ; j]`, `⟦1 ; n⟧` | `[0, 5]`, `A(2, 3)`, `A[i, j]`, `⟦1, n⟧` |
| `(1, 2,5)`, `[0, 2,5]` | `(1 ; 2,5)`, `[0 ; 2,5]` |
| `(O ; i, j)` | `(O, i, j)` |
| `3,14 159`, `1_234_567` | `3,141 59`, `1 234 567` |
| `marges: {25;20;25;20};` | `marges: {25, 20, 25, 20};` |
| `v[0]`, `v[−1]` | `v[1]`, `v[longueur(v)]` |
| `pour i ∈ ⟦0, longueur(v) − 1⟧` | `pour i ∈ ⟦1, longueur(v)⟧` |
| `v[2:4]`, `A[:, j]` | `v[2 à 4]`, `la colonne j de A` |
| `a == b`, `a != b` | `a = b`, `a ≠ b` |
| `2 * k`, `2 × k`, `2 ** 3`, `a mod b` | `2k`, `2^3`, `a % b` |
| `un tableau d'entiers`, `une chaîne`, `un texte`, `un entier relatif` | `une liste d'entiers`, `une chaîne de caractères`, `un entier` |
| `longueur(E)` pour un ensemble | `cardinal de E` |
| `si x est supérieur à 3` | `si x est strictement supérieur à 3` ou `si x est supérieur ou égal à 3`, selon la comparaison voulue |
| `notes contient(15)`, `contient(15, notes)` | `15 ∈ notes` |
| `dans notes insérer(1, 20)` | `insérer(notes, 1, 20)` |
| `est vide(p)` | `p est vide` |
| `répète 3 fois {`, `retourne x` | `répéter 3 fois {`, `renvoyer x` |
| `<Saisir>… par défaut 5` | un champ attend toujours une réponse ; un contrôle part du premier élément de son domaine, que l'on place en tête |
| `soit d un paramètre …` | `soit d ∈ … tel que d = <Saisir>avec un curseur {…}` |
| `<Dresser>un tableau de achats`, `<Dresser>un tableau de hiver` | `<Dresser>un tableau d'achats`, `<Dresser>un tableau d'hiver` (mais `un tableau de hauteurs`, h aspiré) |
| `asinh(x)`, `acosh(x)`, `atanh(x)` | `argsh(x)`, `argch(x)`, `argth(x)` ou, selon la norme ISO 80000-2, `arsinh(x)`, `arcosh(x)`, `artanh(x)` |
| `table(A) avec les colonnes ["x", "y"]` | `table(A) avec les colonnes ("x", "y")` |
| `<Lire>le fichier "f.csv" avec les entêtes "a" et "b"` | `<Lire>le fichier "f.csv" avec les colonnes ("a", "b")` |
| `écart type(Note)` dans une requête | `écart-type(Note)` |

## Les variantes admises

Chaque notion garde une écriture canonique, la seule que docdg écrit — dans
le bandeau, les exemples, les messages et les lignes corrigées. Le lecteur
admet aussi, sans message, les variantes d'usage du tableau et du pseudo-code
français :

| Variante admise | Écriture canonique |
|---|---|
| `si x > 2 alors {` | `si x > 2 {` |
| `pour k ∈ ⟦1, n⟧ faire {`, `tant que n < 3 faire {` | `pour k ∈ ⟦1, n⟧ {`, `tant que n < 3 {` |
| `retourner x` | `renvoyer x` |
| `card(E)` | `cardinal de E`, `cardinal(E)` |
| `-x`, `x - 1` (trait d'union) | `−x`, `x − 1` ; le signe moins s'imprime toujours `−` |
| `A = [[1, 2], [3, 4]]`, ou le bloc `A = [` … `]` | `A = ((1, 2), (3, 4))` ; le délimiteur écrit se garde au rendu |
| `soit (x, y) ∈ ℝ² tel que (x, y) = u` | `soit x, y ∈ ℝ tels que (x, y) = u` |
| `a ≡ b (mod n)`, `a congru à b modulo n` | `a ≡ b [n]` |

La congruence se lit dans toute condition et dans un calcul :
`si a ≡ 2 [5] {`, `#{a ≡ 2 [5]}` rend vrai ou faux. La ponctuation des
nombres n'a pas de variante : `A[i ; j]`, `[0 ; 5]` restent refusés.

## Le calcul reprend l'écriture des formules

Ce qui s'écrit dans une formule se calcule avec la même écriture, dans
`#{…}`, dans une condition et dans la valeur d'une déclaration ou d'une
fonction. Le calcul est exact et ses domaines sont finis — un ensemble, une
liste ou ⟦a, b⟧ ; sur ℝ, il est refusé avec son motif.

| Notion | Calcul | En toutes lettres |
|---|---|---|
| somme, produit | `∑(k = 1, n) k²`, `∏(k ∈ E) k` | `la somme des k² pour k de 1 à n` |
| quantificateurs | `∀ x ∈ E, x > 0`, `∃ x ∈ E, x = 4`, `∃!` | `pour tout x ∈ E, …`, `il existe x ∈ E tel que …` |
| implication, équivalence | `P ⇒ Q`, `P ⇔ Q` | `P implique Q`, `P équivaut à Q` |
| divisibilité | `3 ∣ n`, `3 ∤ n` | `3 divise n` |
| partie entière | `⌊x⌋`, `⌈x⌉` | `la partie entière de x` |
| compréhension | `{x ∈ E \| x > 1}`, `{x² \| x ∈ E}` | `{x ∈ E tel que x > 1}`, `{x² pour x ∈ E}` |

Le test de primalité tient en une ligne :
`soit est_premier : ℕ → 𝔹, n ↦ n ≥ 2 et ∀ d ∈ ⟦2, n − 1⟧, d ∤ n`, et le
crible en une autre : `soit P ⊂ ℕ tel que P = {p ∈ ⟦2, 60⟧ | est_premier(p)}`.
Une saisie se restreint à une partie usuelle :
`soit h ∈ ℝ*₊ tel que h = <Saisir>{Une hauteur ?}` refuse une réponse nulle
ou négative.

## Suites et variables aléatoires

Une suite récurrente se déclare comme au tableau, et ses termes se lisent
dans le calcul :
`<Soit>(uₙ) une suite définie par u₀ = 1 et uₙ₊₁ = 2uₙ + 1`, puis
`#{u₁₀}` ou `#{u(10)}`. Le rang commence où le premier terme le fixe ; une
récurrence d'ordre 2 donne ses deux premiers termes.

Une variable aléatoire se déclare par sa loi, et P, E, V et σ se calculent :

| Loi | Écriture | En toutes lettres |
|---|---|---|
| binomiale | `soit X ∼ ℬ(20 ; 0,3)` | `soit X une variable aléatoire qui suit la loi binomiale de paramètres 20 et 0,3` |
| Bernoulli, géométrique, Poisson | `ℬ(p)`, `𝒢(p)`, `𝒫(λ)` | `la loi géométrique de paramètre 1/6` |
| uniforme | `𝒰(⟦1, 6⟧)`, `𝒰([0, 2])` | `la loi uniforme sur ⟦1, 6⟧` |
| normale, exponentielle | `𝒩(μ, σ²)`, `ℰ(λ)` | `la loi normale centrée réduite` |

`#{P(X = 3)}`, `#{P(2 < X ≤ 4)}`, `#{E(X)}`, `#{V(X)}`, `#{σ(X)}` ; une loi
discrète à paramètres rationnels reste exacte, une loi à densité est
approchée à la précision du document.

Le second paramètre de la loi normale est **toujours la variance**, comme en
France : `X ∼ 𝒩(0, 4)`, `la loi normale(0, 4)` dans une action et
`$normale(0, 4)$` dans une formule désignent la même loi, d'écart-type 2.
`d'espérance 0 et d'écart-type 2` nomme l'écart-type en toutes lettres.
Un document antérieur où `la loi normale(0, 2)` désignait un écart-type de 2 s'écrit désormais `la loi normale(0, 4)`, ou `la loi normale d'espérance 0 et d'écart-type 2`.

## Des tableaux que l'on consulte

Un tableau dressé sur une table se dit dans un seul ordre — la sélection, la
table, les options :
`<Dresser>un tableau des 100 dernières lignes de releves avec 20 lignes par page, tri et filtre`.
La sélection prend les premières ou les dernières lignes, ou une plage
(`des lignes 11 à 30 de releves`), dont les bornes sont égales pour une seule
ligne (`des lignes 5 à 5 de releves`). Ces quatre sélections et les trois
options — `20 lignes par page`, `tri`, `filtre` — sont les seules écritures. Au survol, chaque entête du Rendu porte
une flèche de tri et une loupe de filtre, les numéros de page se placent sous
le tableau ; la source ne change pas, et le PDF exporté reprend toutes les
lignes retenues, triées et filtrées comme à l'écran, sans les commandes.

Ce qui transforme une table se dit dans une déclaration : ses axes se nomment
à sa naissance, `table(A) avec les colonnes ("x", "y", "z") et les lignes ("u", "v")`,
et sa transposée est une nouvelle table, `soit U la table transposée de T`,
dont les types viennent de la déclaration : des colonnes sans type commun
donnent des colonnes de valeurs écrites telles quelles, alignées à gauche.
Les nombres d'une colonne s'alignent sur la virgule, sans zéro ajouté ; une
moyenne, un total ou une médiane de décimaux se calculent exactement, sans
passer par des nombres à virgule flottante.

## Un tableau de bord

[`tableau-de-bord.txt`](exemples/tableau-de-bord.txt) compose, depuis trois
fichiers CSV, un rapport d'analyste en deux pages paysage : indicateurs en
tuiles, ventes mensuelles, canaux, objectifs par région, palmarès, tableaux
croisés, nuage avec ajustement. Un tableau dressé sur une table renomme ses
entêtes sans toucher à la table — `"ca_k" intitulée "Chiffre (k€)"` — et la
règle s'enchaîne aux autres : `"taux" intitulée "Marge" et en pourcentage`.
L'accord est libre, comme pour le tri : `intitulé` ou `intitulée`.
Une colonne ne reçoit qu'un intitulé : un second est refusé et signalé.

## Des calculs qui ne se figent pas

Une récurrence est d'ordre 256 au plus. Les quantificateurs, sommes, produits et ensembles en compréhension d'une même formule partagent un million d'itérations, même imbriqués ; au-delà, le document le dit au lieu de se figer.

## Une documentation qui suit le moteur

Le [guide](GUIDE_UTILISATEUR.md) explique désormais le principe du langage —
une écriture canonique par notion, des variantes d'usage admises en silence,
aucune variante de norme —, les trois couches d'un document, la ponctuation des
nombres et son seul piège, et ce que docdg écrit autrement que Python, OCaml,
C, Scilab ou Julia. Un essai vérifie que les exemples, les manuels et les
modèles des rubans ne contiennent aucune écriture refusée, et que chaque forme
corrigée proposée par le moteur est elle-même acceptée.

Les retours d'usage sont les bienvenus : docdg69@gmail.com.
