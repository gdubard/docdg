# docdg — Le lycée

La seconde à la terminale : tronc commun, spécialité et enseignement scientifique, en mathématiques comme en physique-chimie.

> Ce document rassemble ce que docdg apporte à ce niveau.
> Les fonctionnalités communes à tous les niveaux — la syntaxe, les objets,
> les styles, le langage algorithmique, les graphiques — sont décrites dans le
> [README](README.md), qui reste le manuel de référence.

---

## **🎓 Le lycée, couvert**

> De la seconde aux maths expertes : chaque chapitre a sa phrase, en registre de la classe.

```docdg
<Soit>f une fonction définie par f(x) = x³ − 3x² + 2

<Étudier>la convexité de f
<Déterminer>les asymptotes de f
<Résoudre>l'équation trigonométrique cos(x) = 1/2
```

La convexité donne $f''$, son tableau de signes en intervalles, les points d'inflexion ; les asymptotes horizontales, obliques et verticales sont énoncées avec leurs équations ; les équations trigonométriques résolues sur $\mathbb{R}$ par les valeurs remarquables.

```docdg
<Soit>u et v 2 vecteurs de coordonnées respectives (3, -2) et (4, 6)
<Soit>P un plan d'équation 2x + y - z = 3

<Calculer>le produit scalaire de u et v
<Calculer>la norme de u
<Calculer>l'angle entre u et v
<Étudier>la colinéarité de u et v
<Donner>un vecteur normal de P
<Calculer>la distance du point (1, 2, 0) au plan P
```

Produit scalaire détaillé (orthogonalité signalée quand il est nul), normes exactes en $k\sqrt{m}$, angles remarquables exacts, colinéarité par déterminant (plan) ou produit vectoriel (espace).

```docdg
<Construire>le graphe G{
	A -> B
	B -> C
	C -> A
}
<Dresser>la matrice d'adjacence de G
<Dénombrer>les chemins de longueur 3 de A à B dans G

<Soit>M une matrice définie par (
	0,5 ; 0,5
	0,2 ; 0,8
)
<Calculer>la puissance 3 de M
<Calculer>l'état stable de M
<Résoudre>l'équation diophantienne 12x + 20y = 8
<Calculer>les racines cinquièmes de l'unité
<Calculer>l'intervalle de fluctuation pour n = 100 et p = 0,3
<Appliquer>l'inégalité de Bienaymé-Tchebychev pour une espérance de 5, une variance de 2 et un écart de 3
```

Les graphes se donnent une arête par ligne (`--` non orienté, `->` orienté) et se tracent seuls ; les chaînes de Markov trouvent leur état stable (l'unique $\pi$ tel que $\pi = \pi M$, matrice stochastique vérifiée) ; les diophantiennes passent par Bézout jusqu'à la solution générale — ou démontrent l'absence de solution.

---


## La physique-chimie au lycée

Le corpus couvre la seconde, la première et la terminale, en tronc commun, en
spécialité et en enseignement scientifique : 206 énoncés, dont 21 démontrés.

**Seconde** — vecteur vitesse, interactions fondamentales, gravitation
universelle, loi de Coulomb, principe d'inertie ; signal sonore, niveau
d'intensité, lentilles, grandissement, réfraction, dispersion, spectres ;
entités chimiques, mole et constante d'Avogadro, masses molaires,
concentrations, structure de l'atome, classification périodique, liaison
covalente, transformations et tableau d'avancement.

**Première spécialité** — champs de gravitation, électrostatique et magnétique,
statique des fluides, Boyle-Mariotte, travail et énergies, théorème de
l'énergie cinétique, premier principe, transferts thermiques, ondes et
photons ; dosages et Beer-Lambert, avancement et titrages, polarité, cristaux,
cohésion et dissolution, chimie organique, oxydoréduction, énergie chimique.

**Terminale spécialité** — lois de Newton, mouvements dans un champ, satellites
et Kepler, Bernoulli, oscillateurs, ondes, interférences, diffraction, effet
Doppler, circuit RC, radioactivité ; spectroscopies infrarouge et par résonance
magnétique nucléaire, cinétique, acides et bases, équilibres, électrochimie,
synthèse organique.

**Enseignement scientifique** — nucléosynthèse, rayonnement solaire,
Stefan-Boltzmann, Wien, albédo, bilan radiatif, effet de serre, Ératosthène,
saisons, son et musique, numérisation ; forçage radiatif, rétroactions,
modèles climatiques, empreinte carbone, induction, transport de l'électricité,
chaînes énergétiques.

### Les équations différentielles, intégrées pas à pas

Décroissance radioactive, charge d'un condensateur, chute avec frottement,
cinétique : docdg intègre toute équation différentielle du programme par la
méthode de `scipy.integrate.solve_ivp` — celle des TP Python —, trace la
solution et donne sa valeur au bout de l'intervalle. L'équation s'écrit
comme elle sort du cours, sans isoler la dérivée :

```docdg
<Résoudre>numériquement l'équation différentielle m v' = m g - k v^2, avec m = 80, g = 9,81, k = 0,25 et v(0) = 0, sur [0, 30]
```

Les paramètres se posent dans la phrase (`avec R = 1000, C = 10^(-6)`) et
peuvent se calculer les uns des autres (`T = 5730, λ = ln(2)/T`). Les exemples
`physique.txt` et `chimie.txt` rédigent ces situations dans leurs
chapitres consacrés au lycée ; le premier trace aussi le spectre d'une note de musique — un fondamental et ses harmoniques, comme en
enseignement scientifique (« son et musique ») :

```docdg
<Tracer>le spectre du signal s(t) = sin(2π·440t) + 0,5sin(2π·880t) + 0,25sin(2π·1320t), échantillonné à 8000 Hz sur [0 ; 0,5], jusqu'à 2000 Hz
```

Le titrage pH-métrique s'exploite de même : docdg interpole les mesures par
une spline, la dérive et repère le volume équivalent au pic de la dérivée
(`chimie.txt`, dernier chapitre) :

```docdg
<Tracer>l'interpolation de pH en fonction de V des données ((0 ; 3) ; (4 ; 3,8) ; (8 ; 4,7) ; (9,5 ; 5,5) ; (10 ; 7) ; (10,5 ; 10,4) ; (12 ; 11,3) ; (16 ; 11,9)) par une spline cubique, avec sa dérivée
```

L'intervalle de confiance d'une proportion s'obtient en une phrase, avec
l'approximation normale et l'intervalle exact
(`statistiques-probabilites.txt`) :

```docdg
<Calculer>l'intervalle de confiance à 95 % de la proportion pour 42 succès sur 100
```

En sciences de l'ingénieur (`si.txt`), la réponse indicielle d'un moteur ou
d'une suspension se trace avec ses temps caractéristiques :

```docdg
<Tracer>la réponse indicielle de H(p) = K/(1 + τp), avec K = 2 et τ = 0,05
```

La syntaxe complète est dans le [manuel général](README.md), sections « Les
équations différentielles, numériquement », « Le spectre d'un signal »,
« L'interpolation et le lissage » et « Les intervalles de confiance et les
tests statistiques ».

**Les exemples** `physique.txt` et `chimie.txt` montrent un cours rédigé à ce
niveau.

## L'informatique au lycée : NSI

En NSI, les données se lisent d'abord dans un fichier de tableur, se trient et
se croisent ; puis une base de données relationnelle s'interroge en SQL. docdg
suit ce parcours, et chaque question s'écrit au choix **en français**, avec le
vocabulaire du cours, ou **en SQL**, avec les mots-clés du programme : la table
obtenue est la même (`donnees.txt`, `sql.txt` et `statistiques-probabilites.txt`).

### Les données en tables, en Première

Un fichier CSV exporté d'un tableur se charge dans une table. La virgule
décimale et les dates à la française sont comprises ; une cellule vide est une
valeur manquante, que les moyennes écartent, et la réponse dit combien. Une
colonne est une série.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
<Dresser>un tableau de classe

<Calculer>la moyenne de la série classe["Note"]
```

La sélection garde des lignes, la projection garde des colonnes : sans écrire
une ligne de SQL, une table s'interroge dans l'ordre du cours. Une variable du
document entre dans la requête par son dièse ; changer le seuil d'une ligne
suffit, et le résultat suit.

```docdg
soit seuil ∈ 𝔻 tel que seuil = 12
soit admis une table telle que admis = <Interroger>classe {
	avec Élève, Classe et Note
	où Note ⩾ #seuil
	trier par Note décroissant
}
<Dresser>un tableau d'admis
```

Le regroupement résume chaque groupe de lignes. `effectif()` compte les lignes
d'un groupe, `effectif(Note)` ses valeurs présentes : la 6A compte trois élèves,
mais deux notes.

```docdg
soit bilan une table telle que bilan = <Interroger>classe {
	avec Classe, élèves = effectif(), notés = effectif(Note) et moyenne = arrondi(moyenne(Note), 2)
	regrouper par Classe
	trier par Classe
}
<Dresser>un tableau de bilan
```

### Les bases de données et SQL, en Terminale

Les mêmes tables s'interrogent en SQL. Leur nom est celui de leur variable, et
le résultat d'une requête est une table du document, que l'on dresse en tableau
ou que l'on trace.

```docdg
soit bilan_sql une table telle que bilan_sql = <Interroger>les tables {
	SELECT Classe, COUNT(*) AS effectif, AVG(Note) AS moyenne
	FROM classe
	GROUP BY Classe
}
<Dresser>un tableau de bilan_sql
```

| En SQL | En français |
| --- | --- |
| `SELECT a, b` | `avec a et b` |
| `WHERE c` | `où c` |
| `ORDER BY a DESC` | `trier par a décroissant` |
| `GROUP BY a` | `regrouper par a` |
| `JOIN t ON a = b` | `joindre t sur a = b` |
| `LIMIT 5` | `limiter à 5 lignes` |
| `COUNT(*)`, `AVG(a)`, `SUM(a)` | `effectif()`, `moyenne(a)`, `somme(a)` |

Un énoncé de travaux pratiques donne souvent la base de données par son script :
les tables, puis leurs lignes. Ce script s'écrit dans le document, entre les
accolades de la déclaration ; la base de données est bâtie à chaque composition,
sans fichier ni serveur. `<Interroger>` lit, `<Exécuter>` écrit : un bloc
d'instructions s'y enchaîne, et la suite du document lit la base de données
ainsi changée.

```docdg
soit club une base de données telle que club = <Connecter>la base de données SQLite {
	CREATE TABLE adherent (id INTEGER PRIMARY KEY, prenom TEXT, ville TEXT);
	CREATE TABLE seance (id INTEGER PRIMARY KEY, adherent INTEGER REFERENCES adherent(id), minutes INTEGER);
	INSERT INTO adherent VALUES (1, 'Zoé', 'Lyon'), (2, 'Noël', 'Bron'), (3, 'Léa', 'Lyon');
	INSERT INTO seance VALUES (1, 1, 60), (2, 1, 45), (3, 2, 90), (4, 3, 30);
}
soit assiduite une table telle que assiduite = <Interroger>club {
	SELECT a.prenom, COUNT(*) AS seances, SUM(s.minutes) AS minutes
	FROM adherent a JOIN seance s ON s.adherent = a.id
	GROUP BY a.prenom
	ORDER BY minutes DESC
}
<Dresser>un tableau d'assiduite

<Exécuter>sur la base de données club {
	UPDATE adherent SET ville = 'Lyon' WHERE prenom = 'Noël';
	DELETE FROM seance WHERE minutes < 45;
}
```

Une base de données DuckDB ou SQLite enregistrée dans un fichier se déclare une
seule fois, par `<Connecter>la base de données SQLite "DONNEES/scolarite.sqlite"`,
et ne fait que se lire (`sql.txt`).

Sans SQL, une table se définit par ses colonnes, avec leur type et leurs
contraintes comme `CREATE TABLE`, puis s'insère, se met à jour et se vide en
français (`donnees.txt`) :

```docdg
soit visites une table définie par {
	numero un entier, clé primaire
	station une chaîne de caractères, obligatoire
	jour une date, obligatoire
	note un entier, à valeurs dans [1, 5]
	remarque une chaîne de caractères, par défaut "RAS"
}

<Insérer>dans visites {
	numero = 1, station = "PLA", jour = 03/02/2025, note = 4
	numero = 2, station = "ALP", jour = 10/02/2025, note = 2, remarque = "capteur givré"
}

<Mettre à jour>visites où station = "ALP" {
	note ← 4
	remarque ← "capteur réparé"
}

<Dresser>un tableau de visites
```

### Les algorithmes du programme

En NSI, l'algorithme des k plus proches voisins classe un point par le vote
de ses voisins (`algo.txt`) :

```docdg
<Tracer>la classe du point (3, 3) par les 3 plus proches voisins parmi {(1, 1) A, (2, 1) A, (1, 2) A, (6, 6) B, (7, 6) B, (6, 7) B, (4, 2) A}
```

La syntaxe complète est dans le [manuel général](README.md), section « Tables de
données ». `donnees.txt` et `sql.txt` montrent un cours rédigé sur ces données.
