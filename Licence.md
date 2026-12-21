# docdg — La licence et les classes préparatoires

La licence 1 à la licence 3, PCSI, PC, MPSI et MP : les outils du supérieur et le corpus scientifique de licence.

> Ce document rassemble ce que docdg apporte à ce niveau.
> Les fonctionnalités communes à tous les niveaux — la syntaxe, les objets,
> les styles, le langage algorithmique, les graphiques — sont décrites dans le
> [README](README.md), qui reste le manuel de référence.

---

## **🎓 Le supérieur (CPGE)**

> Le registre des classes préparatoires s'écrit tel quel. Les résultats sont exacts ; un cas que le calcul ne tranche pas est signalé comme tel et renvoie au raisonnement à rédiger.

```docdg
<Soit>f, g et s 3 fonctions définies par f(x) = x², g(x) = 1/x² et s(x) = sin(x)
<Calculer>l'intégrale de f entre 0 et 1
<Déterminer>la nature de l'intégrale de g entre 1 et +infini
<Calculer>un équivalent de s en 0
<Déterminer>la nature de la série de terme général 1/n^2
```

Intégrales en forme close, impropres avec nature et valeur, équivalents en un point ou en $\pm\infty$ (notation $\sim$), séries avec convergence prouvée et somme quand elle existe ($\pi^2/6$…). Sans somme ni primitive en forme close, docdg conclut par comparaison à une série ou à une intégrale de Riemann ; quand le calcul n'établit ni la convergence ni la divergence, il le dit au lieu de conclure.

```docdg
<Soit>M une matrice définie par (
	2, 1
	1, 1
)
<Soit>u(1, 0, 1), v(0, 1, 1), a(1, 2, 0) et b(1, 0, 0) 4 vecteurs
<Calculer>le rang de M
<Déterminer>le noyau de M
<Déterminer>l'image de M
<Calculer>le polynôme caractéristique de M
<Calculer>le polynôme minimal de M
<Trigonaliser>M
<Orthonormaliser>la famille u et v
<Calculer>le projeté orthogonal de a sur b
```

$\mathrm{Ker}$ et $\mathrm{Im}$ en $\mathrm{Vect}(\dots)$, $\chi_M$ factorisé, $\pi_M$ vérifié par annulation, trigonalisation $M = PTP^{-1}$ (avec signalement quand $T$ est en fait diagonale), Gram-Schmidt exact en dimension quelconque. Pour une matrice, `la norme de A` est la norme de Frobenius, calculée sur tous les coefficients ; les normes subordonnées 1 et ∞ sont définies dans [Notations du supérieur](docs/NOTATIONS_SUPERIEUR.md).

```docdg
<Effectuer>la division euclidienne de X^3 + 2X - 1 par X^2 + 1
<Calculer>le PGCD de X^3 - 1 et X^2 - 1
<Factoriser>X^4 - 1 dans R[X]
<Factoriser>X^4 - 1 dans C[X]
```

Les polynômes s'écrivent dans la langue du cours : quotient et reste, PGCD unitaire, facteurs irréductibles sur le corps choisi. Les mêmes phrases acceptent les entiers ($47 = 5 \times 9 + 2$).

```docdg
<Soit>psi une fonction définie par psi(x, y) = x³ − 3x + y²

<Calculer>le gradient de psi
<Calculer>la matrice hessienne de psi
<Calculer>la dérivée partielle de psi par rapport à y
<Déterminer>les points critiques de psi
```

Les fonctions de plusieurs variables se posent naturellement ; les points critiques viennent avec leur nature par la hessienne (minimum, maximum, point col), en toute dimension ; une famille de points critiques est donnée avec son paramètre, et docdg dit quand la hessienne ne permet pas de conclure.

```docdg
<Soit>f, g et F 3 fonctions définies par f(x) = x², g(x) = x et F(p) = 1/(p² + 1)
<Calculer>la série de Fourier de f sur [-pi, pi] à l'ordre 4
<Calculer>la transformée de Laplace de f
<Calculer>la transformée de Laplace inverse de F
<Calculer>le wronskien de f et g
```

Le pont vers la physique : séries de Fourier tronquées à l'ordre voulu, transformées de Laplace en variable $p$ (convention des physiciens) avec la définition intégrale affichée, wronskien avec conclusion rigoureuse (non nul $\Rightarrow$ famille libre ; nul : « ce qui, en général, ne suffit pas à conclure »).

---

<a id="la-physique-chimie"></a>

## **➰ Les courbes et les coniques**

Dans le prolongement du traceur de fonctions : les courbes paramétrées, les courbes polaires et les coniques, dont la réduction est rédigée avant le tracé.

### Paramétrées et polaires

Une courbe paramétrée se donne par ses deux coordonnées, une polaire par son rayon — l'intervalle de \\(t\\) accepte `pi` (`[0, 2pi]`), et se tait pour valoir \\([0, 2\\pi]\\) :

```docdg
<Tracer>la courbe paramétrée x = cos(t)^3 et y = sin(t)^3 pour t dans [0, 2pi]
<Tracer>la courbe polaire r = 1 + cos(t) pour t dans [0, 2pi], en rouge
<Tracer>la rosace à 4 pétales, en violet
<Tracer>la courbe polaire r = cos(3t), en vert
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `<Tracer>la rosace à 4 pétales, en violet` | le moteur choisit le coefficient : cos(2t) |


Le repère est isotrope (un cercle reste un cercle), les couleurs sont celles du traceur, et les expressions interpolent les `#` — une rosace peut donc dépendre d'une saisie du lecteur : `<Tracer>la rosace à #n pétales`. Écrire `r = cos(#n t)` à la place donnerait deux fois trop de pétales dès que la saisie est paire — c'est le moteur qui doit choisir le coefficient.

### Les coniques, rédigées

`<Étudier>` prend l'équation générale du second degré — terme croisé compris — et rédige la réduction pas à pas avant de tracer la courbe, ses foyers et son centre :

```docdg
<Étudier>la conique d'équation x^2/9 + y^2/4 = 1
<Étudier>la conique d'équation x^2/4 - y^2 = 1
<Étudier>la conique d'équation y^2 = 4x
<Étudier>la conique d'équation x^2 + xy + y^2 = 3
```

La rédaction suit la méthode : discriminant \\(AC - B^2/4\\), rotation d'angle \\(\\theta\\) et valeurs propres si le terme croisé est présent, centre \\(\\Omega\\), équation réduite, puis les éléments caractéristiques — demi-axes, \\(c\\), excentricité et foyers pour l'ellipse et l'hyperbole (asymptotes comprises), sommet, paramètre \\(p\\), foyer et directrice pour la parabole. Les cas dégénérés (point, droites, ensemble vide) sont reconnus et nommés. Le cercle est reconnu comme tel.

---

## **🗻 Les fonctions de deux variables**

Pour la deuxième année du supérieur : les nappes, les lignes de niveau, les extremums libres et sous contrainte, les intégrales multiples.

### Les surfaces et les lignes de niveau

Une nappe \\(z = f(x, y)\\) se dessine en perspective cavalière, maillée et ombrée selon l'orientation des facettes ; les lignes de niveau tracent \\(f(x, y) = c\\), étiquetées par leurs valeurs :

```docdg
<Tracer>la surface z = x^2 - y^2 pour x dans [-2, 2] et y dans [-2, 2]
<Tracer>la surface z = cos(x) cos(y) pour x dans [-3, 3] et y dans [-3, 3], avec 32 mailles
<Tracer>les lignes de niveau de z = x^2 + y^2 pour x dans [-2, 2] et y dans [-2, 2], aux niveaux {1, 2, 3}
```

Sans liste, neuf niveaux se répartissent d'eux-mêmes entre le minimum et le maximum. Les couleurs sont celles du traceur, et les expressions interpolent les `#` — la nappe peut dépendre d'une saisie du lecteur.

### Les extremums, libres et sous contrainte

Les extremums libres passent par les points critiques et la hessienne — `<Déterminer>les points critiques de g` conclut minimum, maximum ou point col. Sous contrainte, docdg introduit le lagrangien, résout \\(\\nabla f = \\lambda\\,\\nabla g\\) avec \\(g = 0\\), et classe les candidats :

```docdg
<Soit>f une fonction définie par f(x, y) = x y
<Déterminer>les extremums de f sous la contrainte x^2 + y^2 = 2
```

### Les intégrales multiples

Doubles et triples sur un pavé (Fubini, variable par variable), doubles sur un disque avec le passage en polaires et son jacobien rédigés :

```docdg
<Calculer>l'intégrale double de xy sur [0, 1] × [0, 2]
<Calculer>l'intégrale double de x^2 + y^2 sur le disque de rayon 2
<Calculer>l'intégrale triple de xyz sur [0, 1] × [0, 1] × [0, 2]
```

---

## **🌀 Le plan complexe et les résidus**

Un évaluateur complexe intégré calcule les opérations, les puissances, `i`, `exp`, `ln`, `log`, `sin`, `cos` et `racine` :

```docdg
<Tracer>l'image du carré [-1, 1] × [-1, 1] par w = z^2
<Tracer>l'image du cercle unité par w = z + 1/z
<Calculer>les résidus de 1/(z^2 + 1)
```

L'image d'un quadrillage montre la géométrie de la transformation — les deux familles de lignes, bleues et rouges, restent orthogonales là où \\(f\\) est holomorphe de dérivée non nulle ; les courbes s'interrompent aux singularités. Les résidus sont rédigés : pôles, ordres, et \\(\\mathrm{Res}(f, z_0)\\) pour chacun.

---

<a id="les-groupes"></a>

## **🎲 Les lois à densité**

```docdg
<Étudier>la loi de densité f(x) = 3x^2 sur [0, 1]
<Étudier>la loi de densité f(x) = exp(-x) sur [0, +infini]
<Calculer>la probabilité que −1 ⩽ X ⩽ 1 pour la loi normale d'espérance 0 et d'écart-type 1
<Tracer>la densité de la loi normale d'espérance 0 et d'écart-type 1
<Tracer>l'illustration du théorème central limite avec la somme de 8 dés
```

`<Étudier>` vérifie que l'intégrale vaut 1 (bornes infinies comprises) puis rédige l'espérance et la variance — ou signale que \\(f\\) n'est pas une densité. La loi normale donne ses probabilités exactes (en \\(\\mathrm{erf}\\)) et approchées, et sa cloche se trace. L'illustration du théorème central limite superpose la loi exacte de la somme de \\(n\\) dés (calculée par convolution) et sa densité normale limite — et \\(n\\) peut être une saisie du lecteur.

---


## La physique-chimie en licence

Le corpus couvre la licence 1 à la licence 3 sur dix-sept domaines, avec les
ancrages de classe préparatoire correspondants : 313 énoncés et 98
démonstrations. La suite — master 1, master 2 et agrégation — est
décrite dans [Master et agrégation](MasterAgregation.md).

**Physique** — mécanique du point, du solide et analytique jusqu'à Lagrange et
Hamilton ; électromagnétisme de l'électrostatique aux équations de Maxwell,
aux ondes et à l'effet de peau ; thermodynamique, machines, transferts ;
ondes, acoustique, dispersion ; optique géométrique et ondulatoire,
interférences, diffraction, polarisation ; mécanique quantique des postulats à
l'atome d'hydrogène ; physique statistique ; mécanique des fluides ;
relativité restreinte.

**Chimie** — atomistique et orbitales moléculaires ; cinétique et mécanismes ;
solutions aqueuses, complexation et précipitation ; électrochimie et diagrammes
potentiel-pH ; chimie organique, stéréochimie et mécanismes ; chimie du solide
et théorie des bandes ; thermodynamique chimique et diagrammes binaires ;
chimie de coordination ; chimie analytique instrumentale.

**L'analyse dimensionnelle** vérifie l'homogénéité de 233 relations, opérateurs
différentiels compris : `div(E) = rho / epsilon_0`,
`lap(E) - d2_dt2(E) / c^2 = 0`, `hbar * d_dt(psi) = hbar^2 * lap(psi) / m + V * psi`.

**Les exemples** `physique.txt` et `chimie.txt` montrent un cours rédigé à ce
niveau.

### Les systèmes dynamiques, intégrés numériquement

Pendule pesant aux grandes amplitudes, oscillateurs amorti et de Van der Pol,
Lotka-Volterra, Lorenz, réactions successives, cinétique raide de Robertson :
docdg confie toute équation ou tout système à `scipy.integrate.solve_ivp`,
embarqué — RK45 par défaut, `par la méthode de Radau`, `BDF` ou `LSODA` pour
les problèmes raides, tolérances réglables dans la phrase.

```docdg
<Résoudre>numériquement l'équation différentielle x'' - μ(1 - x^2)x' + x = 0, avec μ = 2, x(0) = 0,1 et x'(0) = 0, sur [0, 30], le portrait de phase
```

Un système s'écrit dans un bloc, une équation `x' = …` par ligne ; les
tracés donnent l'évolution temporelle avec légende, une trajectoire
(`en traçant z en fonction de x`) ou le portrait de phase. Les exemples
`physique.txt`, `chimie.txt` et `analyse.txt` rédigent ces problèmes dans
leur dernier chapitre ; la syntaxe complète est dans le
[manuel général](README.md).

Des conditions aux deux bouts de l'intervalle font un problème aux limites,
résolu par `scipy.integrate.solve_bvp` : ailette de refroidissement
(`physique.txt`), chaînette (`analyse.txt`). `jusqu'à ce que …` arrête
l'intégration sur un événement — temps de vol, apogée (`physique.txt`).

### Signaux et spectres

`<Tracer>le spectre du signal …` calcule la transformée de Fourier rapide par
`scipy.fft` et relève les raies : harmoniques d'un signal carré, bandes
latérales d'une modulation d'amplitude, effet d'une fenêtre de Hann ou de
Blackman sur les fuites spectrales.

```docdg
<Tracer>le spectre du signal s(t) = 4/π (sin(2π f t) + sin(6π f t)/3 + sin(10π f t)/5), échantillonné à 2 kHz sur [0, 1], avec f = 50, jusqu'à 300 Hz
```

### Géométrie algorithmique et classification

Enveloppe convexe, paire la plus proche, triangulation de Delaunay et
diagramme de Voronoï pour l'informatique des classes préparatoires
(`algo.txt`) ; k-moyennes et classification hiérarchique avec son
dendrogramme pour l'analyse de données (`statistiques-probabilites.txt`).

```docdg
<Tracer>le dendrogramme des points {(0 ; 0) ; (1 ; 0,2) ; (0,3 ; 1) ; (5 ; 5) ; (5,5 ; 4,8) ; (4,9 ; 5,6) ; (9 ; 0) ; (9,5 ; 0,4)} en 3 groupes
```

### Constantes physiques et fonctions spéciales

Les constantes CODATA 2022, exactes ou mesurées avec leur incertitude
(`physique.txt`) ; les fonctions de Bessel et leurs zéros pour les modes
d'une membrane (`si.txt`) ; les polynômes orthogonaux, Γ, ζ, Airy et les
intégrales elliptiques (`analyse.txt`) ; la période exacte du pendule aux
grandes amplitudes, confrontée à l'intégration numérique (`physique.txt`).

```docdg
<Calculer>la période du pendule simple d'amplitude 2,5 rad, avec L = 1 et g = 9,81
```

### Algèbre linéaire numérique

Décompositions LU (avec pivot), QR et de Cholesky, valeurs singulières,
conditionnement, exponentielle de matrice, valeurs propres numériques :
`scipy.linalg` complète le calcul exact (`algebre.txt`). La matrice de
Hilbert d'ordre 4 y montre ce que coûte un mauvais conditionnement.

```docdg
<Soit>J une matrice définie par (
	0, -1
	1, 0
)
<Calculer>l'exponentielle de J
```

### Intégrales multiples numériques

À côté du calcul exact, `numériquement` confie une intégrale double ou triple
à `scipy.integrate` ; une borne peut dépendre des variables précédentes, ce
qui décrit tout domaine élémentaire (`analyse.txt`).

```docdg
<Calculer>numériquement l'intégrale double de exp(-(x^2 + y^2)) sur [0, 1] × [0, 1]
```

### Statistique inférentielle

Intervalles de confiance, tests de Student (un échantillon, Welch, séries
appariées), du \(\chi^2\) d'adéquation et d'indépendance, de normalité de
Shapiro-Wilk : `scipy.stats` rédige les hypothèses, la p-valeur et la
décision, et trace la zone de rejet (`statistiques-probabilites.txt`).

```docdg
<Effectuer>le test du khi-deux d'indépendance du tableau (20, 30, 25 | 15, 25, 35)
```

### Interpolation : Lagrange et les splines

Polynôme de Lagrange, splines cubique et naturelle, interpolations monotone
(PCHIP) et d'Akima, spline de lissage : `scipy.interpolate` au service du
cours d'analyse numérique. Le phénomène de Runge se montre en une phrase, et
la spline cubique sur les mêmes points en une autre (`analyse.txt`).

```docdg
<Tracer>l'interpolation des données ((-1 ; 0,0385) ; (-0,6 ; 0,1) ; (-0,2 ; 0,5) ; (0 ; 1) ; (0,2 ; 0,5) ; (0,6 ; 0,1) ; (1 ; 0,0385)) par le polynôme de Lagrange
```

### Sciences de l'ingénieur

Réponses indicielle et impulsionnelle avec leurs caractéristiques (dépassement,
temps de montée, temps de réponse à 5 %), diagrammes de Bode, de Nyquist et de
Black avec les marges de stabilité : l'automatique des classes PTSI et PT se
traite en phrases, comme la mécanique vibratoire et le filtrage (`si.txt`) ;
`si.txt` pousse jusqu'aux modes propres et à la flèche d'une poutre.

```docdg
<Tracer>le diagramme de Nyquist de T(p) = K/(p(1 + 0,1p)(1 + 0,01p)), avec K = 20, entre 0,1 et 1000 rad/s
```

### Optimisation et ajustement

La programmation linéaire se résout par `scipy.optimize.linprog`, avec le
polygone des contraintes à deux variables ; l'ajustement d'un modèle à des
mesures, par `scipy.optimize.curve_fit`, donne chaque paramètre avec son
incertitude-type — la présentation attendue en travaux pratiques.

```docdg
<Résoudre>le programme linéaire : minimiser C = 2a + 3b sous les contraintes a + b ≥ 5, a - b ≤ 1, b ≤ 4, a ≥ 0 et b ≥ 0
```

### Filtrage et asservissements

Le diagramme de Bode d'une fonction de transfert — gain statique, coupure à
−3 dB, résonance, marge de phase d'une boucle ouverte — et le filtrage
numérique d'un signal (Butterworth ou Tchebychev, passe-bas, passe-haut,
passe-bande, coupe-bande, sans déphasage ou en temps réel) sortent de
`scipy.signal`. C'est le cœur des sciences de l'ingénieur et de
l'électronique en classes préparatoires.

```docdg
<Tracer>le diagramme de Bode de T(p) = 10/(p(1 + p)(1 + 0,1p)), entre 0,01 et 1000 rad/s
```

La marge de phase de cette boucle ouverte, à peine plus d'un degré,
annonce un système bouclé tout juste stable.


## Lois conjointes et expériences aléatoires reproductibles

La loi d'un couple de variables aléatoires discrètes se décrit par une matrice de probabilités. Les sommes par lignes et colonnes donnent les lois marginales. La loi conditionnelle n'est définie que lorsque la probabilité de l'événement conditionnant est strictement positive.

```docdg
<Dresser>la loi conjointe de X et Y {
    valeurs de X : (0, 1)
    valeurs de Y : (0, 1)
    probabilités : [0,1 ; 0,2 | 0,3 ; 0,4]
}
```

Pour illustrer la loi des grands nombres, la commande suivante affiche l'évolution de la moyenne empirique et la comparaison des fréquences et de la loi théorique. La graine explicite garantit la répétabilité des figures.

```docdg
<Étudier>la simulation de 10 000 tirages de la loi binomiale de paramètres 20 et 0,3 avec la graine 42
<Étudier>l'estimation de π par Monte-Carlo avec 10 000 points et la graine 42
```

La documentation détaillée, les cinq lois simulables et l’estimation de π figurent dans [`docs/STATISTIQUES_PROBABILITES_S1.md`](docs/STATISTIQUES_PROBABILITES_S1.md) et le recueil `exemples/probabilites.txt`. Une simulation est un outil d'exploration, non une démonstration de convergence.

## Inférence statistique

Les estimateurs, l’intervalle de Wilson, le bootstrap percentile de la médiane, les tests exacts de proportion, de Fisher, de Mann–Whitney et de Wilcoxon se trouvent dans `exemples/statistiques.txt`. Les hypothèses et limites sont détaillées dans `docs/STATISTIQUES_INFERENCE_S2.md`.

### Statistiques multivariées

DocDG propose la régression linéaire multiple avec diagnostics des résidus et des points influents, l'ACP centrée-réduite par SVD et l'analyse de variance (ANOVA) à un facteur. Les commandes en français, les hypothèses d'application, les limites numériques et les exemples sont décrits dans [`docs/STATISTIQUES_MULTIVARIEES_S3.md`](docs/STATISTIQUES_MULTIVARIEES_S3.md). Les démonstrations correspondantes figurent dans `exemples/statistiques.txt`.

### Probabilités et statistiques avancées · S4

Le [guide S4](docs/STATISTIQUES_PROBABILITES_S4.md) propose de distinguer loi stationnaire et convergence, de comparer les estimateurs de variance et de prévoir deux trimestres après ajustement d’une tendance saisonnière.

### Lois et description des séries · S5

Pour un TD de L1–L2, faire comparer deux plans de tirage, avec et sans remise, dans `probabilites.txt`. Dans `statistiques.txt`, relier le 90e centile au rang d’une observation, puis reconstruire la courbe de Lorenz et son indice de Gini à partir de quatre montants. [Guide de syntaxe et de calcul S5](docs/LOIS_ET_DESCRIPTION_S5.md).

### Inférence et prévision · S6

Pour un TD, estimer les ventes à prix et promotion fixés, puis expliquer pourquoi prévoir un nouveau magasin donne une fourchette plus large qu’estimer une moyenne. Un second exercice porte sur le nombre de magasins à inclure dans une future étude de marge. [Commandes, hypothèses et exemples S6](docs/TESTS_ET_MODELES_S6.md).

### Couples, Markov et estimation · S7

Un TD met en regard la somme de deux achats dépendants et la convolution sous indépendance avec les mêmes lois marginales. [Commandes, conventions et exemples](docs/PROBABILITES_ESTIMATION_S7.md).

## Informatique : bases de données et analyse de données

À ce niveau, les données se traitent de bout en bout dans le document : on lit
un fichier, un classeur ou une base de données, on l'interroge — en algèbre
relationnelle ou en SQL —, on décrit, on croise, on ajuste un modèle, on teste.
Chaque question s'écrit au choix **en français**, avec le vocabulaire du cours de
bases de données, ou **en SQL**, avec les mots-clés de la norme : la table
obtenue est la même. `donnees.txt` déroule le parcours sur des relevés
météorologiques, `sql.txt` sur une papeterie et une université,
`tableau-de-bord.txt` le réunit sur une page.

### Lire les sources

Un fichier CSV, un classeur Excel (par sa plage) et une table d'une base de
données DuckDB ou SQLite se chargent dans une table du document. Une cellule vide
ou « NA » est une valeur manquante : les agrégats l'ignorent, et chaque réponse
dit combien de valeurs elle a écartées.

```docdg
soit releves une table telle que releves = <Lire>le fichier "DONNEES/releves.csv"
soit stations une table telle que stations = <Lire>la table "stations" de la base de données "DONNEES/meteo.duckdb"
soit entretien une table telle que entretien = <Lire>la plage "B3:E9" de la feuille "Entretien" du classeur "DONNEES/observatoire.xlsx"
<Dresser>un tableau des 8 premières lignes de releves
```

### L'algèbre relationnelle, en français

La projection, la sélection, la jointure et le regroupement s'écrivent dans
l'ordre des clauses de SQL : les colonnes après « avec », puis « joindre … sur »,
« où », « regrouper par », « dont », « trier par », « limiter à ». Les variables
du document entrent dans la requête par leur dièse.

```docdg
soit station une chaîne de caractères telle que station = "ALP"
soit seuil ∈ 𝔻 tel que seuil = 22
soit chauds une table telle que chauds = <Interroger>releves {
	avec Jour, Minimale et Maximale
	où Station = #station et Maximale ⩾ #seuil
	trier par Maximale décroissant
	limiter à 5 lignes
}
<Dresser>un tableau de chauds
```

La table des stations, lue dans la base de données, se joint aux relevés du
fichier ; deux sélections se combinent comme des ensembles, par `∪`, `∩` et `∖`.

```docdg
soit bilan une table telle que bilan = <Interroger>releves {
	avec nom, altitude, moyenne = arrondi(moyenne((Minimale + Maximale) ÷ 2), 2)
		et pluie_totale = arrondi(somme(Pluie))
	joindre stations sur Station = code
	regrouper par code, nom et altitude
	trier par altitude
}
<Dresser>un tableau de bilan

soit gel une table telle que gel = <Interroger>releves {
	avec Station et Jour
	où Minimale < 0
}
soit neige une table telle que neige = <Interroger>releves {
	avec Station et Jour
	où Neige
}
soit gel_et_neige une table telle que gel_et_neige = gel ∩ neige
soit gel_sans_neige une table telle que gel_sans_neige = gel ∖ neige
```

Un calcul par fenêtre reste dans la ligne : `rang(Maximale décroissant) par Station`
numérote les journées de chaque station sans regrouper les lignes, et
`cumul(Pluie, Jour) par Station` en donne le cumul.

### Interroger en SQL

La même base de données s'interroge en SQL, avec la jointure externe, la
condition sur les groupes, les résultats intermédiaires et les fenêtres. Une
variable du document y entre sous son nom précédé de deux points.

```docdg
soit fidelite une table telle que fidelite = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT clients.nom, COUNT(commandes.id) AS achats
	FROM clients
	LEFT JOIN commandes ON commandes.client = clients.id
	GROUP BY clients.nom
	ORDER BY achats DESC, clients.nom
}
<Dresser>un tableau de fidelite

soit bons_clients une table telle que bons_clients = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT clients.nom, ROUND(SUM(quantite * prix), 2) AS total
	FROM commandes
	JOIN clients ON clients.id = commandes.client
	JOIN produits ON produits.id = commandes.produit
	GROUP BY clients.nom
	HAVING SUM(quantite * prix) >= 30
	ORDER BY total DESC
}
<Dresser>un tableau de bons_clients

soit paniers une table telle que paniers = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	WITH depenses AS (
		SELECT client, SUM(quantite * prix) AS total
		FROM commandes
		JOIN produits ON produits.id = commandes.produit
		GROUP BY client
	)
	SELECT clients.ville, ROUND(AVG(depenses.total), 2) AS panier_moyen
	FROM depenses
	JOIN clients ON clients.id = depenses.client
	GROUP BY clients.ville
	ORDER BY panier_moyen DESC
}
<Dresser>un tableau de paniers

soit cumul_mensuel une table telle que cumul_mensuel = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT month(jour) AS mois, ROUND(SUM(quantite * prix), 2) AS total,
		ROUND(SUM(SUM(quantite * prix)) OVER (ORDER BY month(jour)), 2) AS cumul
	FROM commandes
	JOIN produits ON produits.id = commandes.produit
	GROUP BY month(jour)
	ORDER BY mois
}
<Dresser>un tableau de cumul_mensuel
```

Les sous-requêtes (`NOT EXISTS`, une division par deux `NOT EXISTS` emboîtés), les
vues, la jointure d'une table avec elle-même et les valeurs manquantes
(`IS NULL`, `COUNT(colonne)`) ont leur exemple dans `sql.txt`.

### Définir et modifier les données

Un script de travaux pratiques, écrit pour DuckDB, MySQL, MariaDB, PostgreSQL,
SQL Server, Oracle ou SQLite, se recopie entre les accolades de la déclaration :
DocDG le traduit et l'exécute sans serveur, à chaque composition. `<Exécuter>`
y écrit ; sur un fichier ou sur un serveur, DocDG ne fait que lire.

```docdg
soit club une base de données telle que club = <Connecter>la base de données DuckDB {
	CREATE TABLE adherent (id INTEGER PRIMARY KEY, prenom VARCHAR, ville VARCHAR);
	INSERT INTO adherent VALUES (1, 'Zoé', 'Lyon'), (2, 'Noël', 'Bron'), (3, 'Léa', 'Lyon');
}
<Exécuter>sur la base de données club {
	UPDATE adherent SET ville = 'Lyon' WHERE prenom = 'Noël';
	DELETE FROM adherent WHERE id = 3;
}
soit lyonnais une table telle que lyonnais = <Interroger>club {
	SELECT prenom FROM adherent WHERE ville = 'Lyon' ORDER BY prenom
}
<Dresser>un tableau de lyonnais
```

Une table du document se définit aussi par ses colonnes, avec leur type et leurs
contraintes, puis s'insère, se met à jour et se vide en français ; une vue est une
interrogation que DocDG recalcule chaque fois que ses tables changent
(`donnees.txt`).

### Décrire, croiser, ajuster

Le verbe « Décrire » dresse le profil d'une table, colonne par colonne : type,
valeurs manquantes et distinctes, extrêmes, valeur la plus fréquente. « Croiser »
en tire un tableau croisé, avec ses totaux. « Ajuster » donne les coefficients
d'une régression linéaire ou logistique avec leurs erreurs-types, p-valeurs et
intervalles de confiance, la qualité de l'ajustement, les résidus, le levier et
la distance de Cook.

```docdg
soit profil une table telle que profil = <Décrire>la table releves
<Dresser>un tableau de profil

soit enneigement une table telle que enneigement = <Croiser>les colonnes "Station" et "Neige" de la table releves avec les totaux
<Dresser>un tableau d'enneigement

soit journees une table telle que journees = <Interroger>releves {
	avec Maximale, centaines = altitude ÷ 100
		et saison = selon la valeur de mois(Jour) { [3, 5] { "printemps" } [6, 8] { "été" } [9, 11] { "automne" } sinon { "hiver" } }
	joindre stations sur Station = code
	où Maximale n'est pas manquante
}
soit modele une table telle que modele = <Ajuster>la régression linéaire de "Maximale" sur "centaines" et "saison" dans la table journees
<Dresser>un tableau de modele {
	toutes les colonnes avec 4 chiffres significatifs
}
```

Le résultat d'une requête SQL est une table comme une autre : ses colonnes sont des
séries, qui se résument, se tracent et se testent (`sql.txt`, dernier chapitre).

```docdg
soit notes une table telle que notes = <Interroger>la base de données "DONNEES/scolarite.sqlite" {
	SELECT note
	FROM evaluation
	WHERE session_examen = 1 AND note IS NOT NULL
}
<Calculer>la moyenne de la série notes["note"]

<Calculer>l'intervalle de confiance à 95 % de la moyenne de la série notes["note"]

<Représenter>graphiquement une statistique en histogramme avec les données notes["note"]
```

Les tests (Student, du \(\chi^2\), de normalité), les intervalles de confiance et les
statistiques multivariées sont décrits plus haut, sous « Inférence statistique ».
La syntaxe complète est dans le [manuel général](README.md), section « Tables de
données ».
