# *DocDG 4.3*

**DCL14 · 4314** — [Installation et vérification](LIRE-DCL10.md) · [Règles de saisie et de réouverture](docs/regles.html)

**docdg** est une application de composition documentaire, écrite pour les
enseignants et les chercheurs du secondaire et du supérieur, autour d'un
langage de balises en français. Vous écrivez un fichier texte ordinaire ;
docdg en compose le document, affiché à côté de la source pendant la frappe et
exporté en PDF, identique page pour page. Elle couvre notamment cadres,
grilles, tableaux, images, notations mathématiques, tracés de fonctions,
géométrie plane et spatiale, statistiques et analyse de données,
physique-chimie et rédaction longue (chapitres, renvois croisés,
bibliographie).

**Nouveau dans la 4.3 : montrer un document et l'écrire comme au tableau.** Un rendu étendu, un diaporama et un format diapositive pour la classe ; un langage aligné sur l'écriture du tableau — une écriture canonique par notion, la ponctuation des nombres, les positions à partir de 1, les formules, les suites et les variables aléatoires qui se calculent : [les nouveautés de la 4.3](NOUVEAUTES.md) · [le guide](GUIDE_UTILISATEUR.md).

**Depuis la 4.2 : les données venues d'ailleurs.** Un document lit un
classeur Excel, déclare une base de données, la définit par le script d'un TP
ou joint un serveur PostgreSQL, MySQL ou MariaDB ; il décrit et croise ses
tables, les met en forme, leur ajuste une régression linéaire ou logistique,
et dit d'où viennent ses données. Depuis la 4.1, il lit un fichier CSV, Arrow
ou Parquet, ou une base de données DuckDB ou SQLite, puis l'interroge en
français ou en SQL : [les requêtes en français](docs/SQL_FRANCAIS.md) ·
[interroger des données](docs/DONNEES_DUCKDB_D2.md) ·
[feuilleter et exporter une table](docs/DONNEES_ARROW_D3.md) ·
[personnaliser le corpus](docs/CORPUS_DUCKDB_D1.md).

> L’interface de DocDG 4.3 : [rubans, volets, saisies et export](docs/INTERFACE.md).

**Auteur et mainteneur :** Gérard Dubard — docdg69@gmail.com
**Licence :** gratuiciel propriétaire — voir [CLUF.md](CLUF.md)
**Dépôt :** https://github.com/gdubard/docdg

---

**Des fiches d'exercices prêtes à imprimer, sans écrire de code.**

> *Un petit langage de balises, cohérent, pour les documents qu'un enseignant fabrique réellement.*

[![Version](https://img.shields.io/badge/version-4.3-2980b9?style=flat-square)](NOUVEAUTES.md)
[![Standalone](https://img.shields.io/badge/distribution-autonome-27ae60?style=flat-square)](https://github.com/gdubard/docdg)
[![Licence](https://img.shields.io/badge/licence-propriétaire_freeware-8e44ad?style=flat-square)](CLUF.md)

**[Nouveautés de la 4.3](NOUVEAUTES.md)**

> **Règle normative depuis la version 3.9 : typage explicite obligatoire.** Toute nouvelle variable, tout style, conteneur, paramètre de fonction, type de retour, résultat de saisie et indice de boucle doit porter un **type déclaré explicitement** : l'ensemble pour un nombre ou un booléen (`∈ ℕ`, `∈ 𝔹`), ou le type en toutes lettres **avec son article français** (`un entier`, `une liste d'entiers`, `un style`). Une inférence possible ne dispense jamais de la déclaration. Par exemple `soit n ∈ ℕ tel que n = 5` et `soit h1 un style défini par <bleu gras>` ; `soit n = 5` et `soit n: entier naturel = 5` ne déclarent aucune variable et restent du texte sans avertissement. Une utilisation ultérieure d'un nom sans déclaration valide est signalée à son emplacement. Une réaffectation n'est **pas** une déclaration : `n ← 6`. Le contrat détaillé figure dans [Typage obligatoire](docs/TYPAGE_OBLIGATOIRE.md).

---

## Corriger et retrouver ses réponses

Si une valeur est refusée, DocDG la sélectionne. Vous pouvez aussitôt la remplacer et valider avec **Entrée**, même pendant la composition du message. Dans la fiche de l’enseignant de `basique.txt`, essayez `&` pour l’âge, puis `21`. Après validation, le focus passe à la taille.

Pour un document enregistré, DocDG conserve la dernière réponse validée de chaque champ et les choix des contrôles. À la réouverture, le parcours reprend au premier champ sans réponse. Si tous les champs sont renseignés, vous pouvez parcourir le document librement. Cliquez sur une réponse pour la modifier. Les textes en cours de frappe, les valeurs provisoires et les réponses refusées ne remplacent pas les réponses validées.

Les réponses restent dans un fichier JSON local non chiffré du compte utilisateur. Sur Mac, le dossier est `~/Library/Application Support/DocDG/reponses/`. Le fichier source reste intact. Le PDF exporté contient les valeurs affichées. Sur un compte partagé, choisissez **Fichier → Effacer les réponses**, puis **Confirmer l’effacement** avant de laisser la place à un autre utilisateur. Cette commande remet à zéro le document ouvert.

La restauration dépend du chemin du fichier et de ses déclarations de saisie. Une copie déplacée ou renommée ne reprend pas automatiquement les réponses. Si les déclarations changent, le parcours recommence. Pour les déclarations sur plusieurs lignes, une modification de la source peut également empêcher la reprise.

## Parcours des saisies dans les trois modes

Dans les trois modes, le premier champ de saisie simple sans réponse reçoit le focus à l’ouverture. **Entrée** valide la réponse et ouvre le champ suivant dans l’ordre du document, même plusieurs pages plus loin. Une réponse vide ou refusée garde le champ ouvert. Une valeur provisoire ne compte jamais comme réponse.

Un changement de mode conserve la page, le champ actif et le texte en cours. **Échap** quitte le mode de présentation sans valider le champ. En mode normal, Échap laisse le champ en attente ouvert. Après la dernière réponse valide, le parcours s’arrête. On peut alors cliquer sur une réponse pour la modifier. Les listes, curseurs et boutons d’option possèdent déjà une valeur et restent en dehors du parcours automatique.

## Avant de commencer : installation

**docdg est une application autonome** : l'exécutable est la seule chose à installer. Il embarque son propre moteur de calcul — Python 3.13 avec SymPy et mpmath pour le calcul formel, NumPy et SciPy pour le calcul numérique, dans des versions figées et propres à chaque système — qui prend en charge les calculs avancés (tableau de variations, dérivées, primitives, zéros de fonctions, lois de probabilité, équations différentielles). Aucune distribution TeX, aucun éditeur spécialisé, aucun Python à installer : un Python éventuellement présent sur la machine n'est ni utilisé ni modifié.

**Télécharger docdg.** Récupérer le binaire correspondant à votre système sur la page des versions du dépôt :

```
https://github.com/gdubard/docdg/releases
```

Sous Windows, télécharger l'exécutable `.exe` et le lancer. Sous macOS, glisser l'application `docdg.app` dans le dossier Applications. Sous Linux, télécharger l'**AppImage**, l'autoriser à s'exécuter dans les propriétés du fichier (ou par `chmod +x`), puis la lancer d'un double-clic.

**Ouvrir docdg pour la première fois sous macOS.** L'application porte une signature ad hoc, et non une signature Developer ID, et n'est pas notariée par Apple : au premier double-clic, Gatekeeper refuse de l'ouvrir. Il suffit de l'autoriser une fois :

1. double-cliquer sur `docdg.app` et fermer le message qui s'affiche ;
2. ouvrir le menu Pomme, puis Réglages Système, puis Confidentialité et sécurité ;
3. descendre jusqu'à la rubrique Sécurité et cliquer sur « Ouvrir quand même » (le bouton reste proposé environ une heure après la tentative) ;
4. confirmer, puis saisir le mot de passe de la session.

Les ouvertures suivantes se font normalement. Depuis macOS 15, le clic droit suivi de « Ouvrir » ne suffit plus. Sur un parc géré, l'administrateur peut aussi retirer la quarantaine dans le Terminal : `xattr -dr com.apple.quarantine /Applications/docdg.app`.

**Premier lancement.** Au tout premier démarrage, docdg installe son moteur de calcul dans le dossier de données de l'utilisateur (`%LOCALAPPDATA%\docdg\runtime` sous Windows, `~/Library/Application Support/docdg/runtime` sous macOS, `~/.local/share/docdg/runtime` sous Linux), une fois pour toutes : l'opération prend quelques secondes et se fait en arrière-plan. Une nouvelle version de docdg remplace ce dossier et efface l'ancien.

**Les témoins du moteur.** En haut à droite de la fenêtre, une pastille
**Document** puis une pastille par bibliothèque — SymPy, mpmath, NumPy et
SciPy — portent chacune leur voyant. Celui du document est orange pendant le
chargement ou une recomposition, vert dès que le rendu est à jour, et le temps
global de chargement s'affiche à côté. Ceux des bibliothèques sont orange
pendant leur chargement, qui se fait en arrière-plan dès l'ouverture, verts
dès qu'elles sont disponibles — quelques secondes d'ordinaire, davantage au
tout premier lancement — et rouges si l'une d'elles manque. On peut écrire pendant le chargement : les calculs qui
en dépendent s'affichent dès que le moteur est prêt.

## **📚 Sommaire détaillé**

### Les guides par niveau

| document | contenu |
|---|---|
| [Ecole.md](Ecole.md) | lignes Seyès, écriture cursive, premiers calculs |
| [College.md](College.md) | cycles 3 et 4, corpus de mathématiques et de physique-chimie |
| [Lycee.md](Lycee.md) | seconde à terminale, spécialité et enseignement scientifique |
| [Licence.md](Licence.md) | licence 1 à 3, classes préparatoires, outils du supérieur |
| [MasterAgregation.md](MasterAgregation.md) | master, agrégation, rédaction longue et publication |

### Le catalogue

| document | contenu |
|---|---|
| [Redaction.md](Redaction.md) | les 1 674 énoncés et les 608 démonstrations du corpus, par matière et par niveau, avec la phrase qui les appelle — plus les 101 démonstrations classiques servies par `<Montrer>` |

### La référence

Chaque bloc de code de ces manuels, comme chaque exemple du dossier `exemples/`, est composé tel quel par docdg et donne le résultat décrit ; le contrat du typage est dans [Typage obligatoire](docs/TYPAGE_OBLIGATOIRE.md).

**Conventions du supérieur :** [contrats de notation, de typage et d'hypothèses mathématiques](docs/NOTATIONS_SUPERIEUR.md). Cette référence distingue la syntaxe écrite par l'utilisateur de la notation mathématique et documente les limites actuelles du moteur.

1. [Qu'est-ce que docdg ?](#-quest-ce-que-docdg-)
2. [Fonctionnalités clés](#-fonctionnalités-clés)
3. [Pourquoi docdg ?](#-pourquoi-docdg-)
4. [Ce dont vous avez besoin](#%EF%B8%8F-ce-dont-vous-avez-besoin)
5. [Premiers documents](#-premiers-documents)
6. [Le classeur de saisie](#%EF%B8%8F-le-classeur-de-saisie) — les sept rubans, l'insertion directe, l'enregistrement automatique
7. [La syntaxe](#-la-syntaxe)
8. [Les objets](#-les-objets) — cadres, tableaux, images, listes, grilles, sections
9. [La mise en colonnes](#-la-mise-en-colonnes) — un passage sur une à cinq colonnes, le reste en pleine largeur
10. [Les actions](#%EF%B8%8F-les-actions) — `Soit`, `Tracer` : figures, repère, solides, mode analytique
11. [Les démonstrations](#-les-démonstrations) — les dix raisonnements, la preuve automatique, la bibliothèque
12. [Les saisies interactives](#%EF%B8%8F-les-saisies-interactives) — `<Saisir>`, saisies non bloquantes et valeurs provisoires, domaines réels, alternative `si … sinon`, le domaine d'une saisie et son contrôle (champ, curseur, liste déroulante, boutons d'option), les tirages, le document vivant
13. [Les styles et la mise en forme](#-les-styles-et-la-mise-en-forme)
14. [Le langage algorithmique](#-le-langage-algorithmique) — types, conteneurs, primitives, chaînes, fonctions, p-uplets
15. [Les graphiques de fonctions](#-les-graphiques-de-fonctions)
16. [Les mathématiques](#-les-mathématiques)
17. [La géométrie](#-la-géométrie)
18. [La géométrie dans l'espace](#-la-géométrie-dans-lespace) — solides, patrons, repère de l'espace, droites et plans, positions relatives
19. [Les statistiques](#-les-statistiques) — indicateurs d'une série, diagrammes, tables de données, arbres de probabilités, droite graduée
20. [L'écriture en réglure](#%EF%B8%8F-lécriture-en-réglure) — la réglure Seyès, la cursive, les styles et les mathématiques sur les lignes
21. [La physique-chimie](#%EF%B8%8F-la-physique-chimie) — équations, masses molaires, avancement, unités, constantes, incertitudes
22. [La frise chronologique](#%EF%B8%8F-la-frise-chronologique) — l'histoire entre en scène : dates, titres, détails
23. [Le corpus : le personnaliser, l'emprunter](#%EF%B8%8F-le-corpus--le-personnaliser-lemprunter) — l'onglet Édition, le journal, le corpus d'un établissement
24. [Les exemples, par niveau](#%EF%B8%8F-les-exemples-par-niveau)
25. [Les documents complexes](#-les-documents-complexes)
26. [Comprendre les erreurs et les cas particuliers](#-comprendre-les-erreurs-et-les-cas-particuliers)
27. [Référence complète](#-référence-complète) — couleurs et options de classe
28. [Bonnes pratiques](#-bonnes-pratiques)
29. [Le calcul scientifique étendu](#-le-calcul-scientifique-étendu) — SymPy : ce que débloque le second moteur
30. [Les tournures et le placement](#%EF%B8%8F-les-tournures-et-le-placement) — synonymes, bornes naturelles, placement en langage naturel
31. [Statistiques et probabilités du supérieur](#-statistiques-et-probabilités-du-supérieur) — les six guides : inférence, multivarié, Markov, lois, tests et modèles, estimation

---

## **📖 Qu'est-ce que docdg ?**

**docdg est un langage de composition documentaire.**  
Il permet de **créer simplement des documents de grande qualité** grâce à un **moteur de composition** qui produit directement le PDF.

**docdg prend en charge toute la composition** : vous décrivez le document en français, il produit le PDF — sans intermédiaire, sans passer par un autre système.

### **🎯 L'objectif double de docdg**

- ✅ **Produire rapidement de beaux documents** ;
- ✅ **Comprendre progressivement la composition documentaire**.

### **👥 À qui s'adresse docdg ?**

docdg s'adresse **à tous** : Collégiens, Lycéens, Étudiants, Enseignants, Chercheurs, Ingénieurs, Auteurs de documentation, et plus généralement à toute personne souhaitant produire des documents scientifiques, techniques ou pédagogiques.

### **📖 Comment lire ce manuel**

Ce manuel suit une **progression logique** :

1. Les premiers chapitres posent les fondations (le premier document, la syntaxe, les quatre familles de commandes).
2. Les chapitres suivants explorent chaque domaine (styles, tableaux, images, dessins, mathématiques, géométrie, statistiques).
3. Les derniers chapitres forment un **appareil de référence** : les couleurs, les options de classe et les bonnes pratiques.

**Chaque construction est présentée de la même façon :**

1. **L'écriture docdg** (ce que **vous écrivez**) ;
2. **Le rendu et le PDF générés** (ce que docdg **produit pour vous**) ;
3. **Une explication** de ce que fait ce code.

> 💡 **Vous pouvez lire ce manuel dans l'ordre**, ou **sauter directement au chapitre qui vous intéresse** et revenir aux fondations en cas de besoin.

### **📜 Une convention de lecture**

Dans tout ce manuel, un bloc marqué **`docdg`** est ce que **vous écrivez**. C'est la seule syntaxe à connaître : docdg compose le rendu et le PDF pour vous, en coulisse.

---

## **✨ Fonctionnalités clés**


| **Fonctionnalité**                  | **Description**                                                                                                           | **Exemples**                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **🏷️ Une seule syntaxe de balise** | `<attributs>{contenu}` couvre texte, tableaux, images, maths, cadres, listes et mises en page pleine page                 | `<Afficher>un cadre avec une bordure bleue{Texte}`, `<Dresser>un tableau {<mc>...}` |
| **🎨 148 couleurs nommées**         | Une palette en **français**, une couleur par nom, accordée selon l'orthographe | `rouge`, `bleu nuit`, `vert forêt` |
| **📐 Un mini-langage mathématique** | Fractions, racines, sommes, produits, intégrales, dérivées, trigonométrie, matrices et systèmes, **le tout dans `$...$`** | `$somme(k=1, n) k^2$`, `$intégrale(x=a, b) f(x)$`    |
| **📦 Cadres et grilles**            | Panneaux `<Afficher>un cadre` colorés et mises en page à zones nommées et fusionnées                                                  | `<Afficher>une grille`, `<Afficher>un cadre avec des coins arrondis de 5 mm`       |
| **📊 Des tableaux sans douleur**    | Placement de cellule en **deux lettres**, fusions, entêtes, bordures, **aucun `&` à compter**                            | `<Dresser>un tableau {<mc>...}`                        |
| **♻️ Alias et macros**              | Factorisez un style **une fois**, nommez-le partout ; **une seule retouche restyle tout le document**                     | `soit titre un style défini par <gras 18 pt>`, `soit exercice{n} = ...` |
| **🔁 Structures de contrôle**       | Boucles, conditionnelles et interpolation **`#{...}`** dans le corps du document                                          | `pour n ∈ ⟦1, 5⟧`, `si note >= 10`                 |


---

## **🎯 Pourquoi docdg ?**

De nombreux utilisateurs rédigent aujourd'hui leurs documents à l'aide de **traitements de texte**, de logiciels de présentation ou de publication assistée par ordinateur. Ces outils permettent **d'obtenir rapidement un résultat**. **En revanche**, lorsque les documents deviennent **plus longs ou plus complexes**, leur mise en page demande **beaucoup de manipulation manuelle** (réglages de marges, alignements, numérotations...).

### **💡 docdg adopte une approche radicalement différente**

> **L'utilisateur ne construit pas son document en déplaçant des objets ou en ajustant visuellement la mise en page.** **Il décrit simplement le document qu'il souhaite obtenir.** **La composition est ensuite entièrement prise en charge par docdg.**

### **✅ Les avantages de cette approche**


| **Avantage**                                     | **Bénéfice concret**                              |
| ------------------------------------------------ | ------------------------------------------------- |
| ✅ **Mise en page homogène**                      | Cohérence parfaite sur tout le document           |
| ✅ **Numérotation automatique**                   | Sections, figures, tableaux numérotés sans effort |
| ✅ **Références croisées fiables**                | Liens internes toujours synchronisés              |
| ✅ **Table des matières générée automatiquement** | Mise à jour instantanée                           |
| ✅ **Typographie de qualité professionnelle**     | Rendu PDF soigné pour tous vos documents          |
| ✅ **Maintenance facilitée**                      | Même pour des documents volumineux                |


---

<a id="ce-dont-vous-avez-besoin"></a>

## **🛠️ Ce dont vous avez besoin**

### **Installation**

docdg est une application autonome : rien d'autre à installer, ni Python, ni
distribution TeX — le moteur de calcul est embarqué. Le téléchargement et le
premier lancement sont décrits au début de ce manuel, dans
[Avant de commencer : installation](#avant-de-commencer--installation). Il
suffit ensuite d'un fichier texte : docdg l'ouvre, le compose et l'enregistre
au fil de la frappe.

## **🚀 Premiers documents**

### **📄 Le document minimal**

**docdg**

```docdg
Bonjour le monde !
```

> C'est tout : saisissez ce texte dans docdg, enregistrez votre document, puis utilisez l'export PDF.
### **⚙️ Le bloc document**

Tout ce qui décrit le **corps physique** du document — son format, ses polices, sa conduite — s'écrit dans un bloc `document { }` en tête du fichier. Il est entièrement facultatif : sans lui, des valeurs par défaut raisonnables s'appliquent.

> **📌 L'identité n'est pas un réglage.** Le titre, l'auteur, l'institution, l'emblème, la nature du document : tout cela **se compose** sur la première page, avec les mêmes outils que le reste — des styles (`au centre`, une taille), `<Insérer l'image "…">` pour l'emblème, et `<page suivante>` pour refermer la couverture. Le bloc `document { }` ne décrit que le papier. Une clé d'identité qui s'y glisse est refusée, et le refus nomme le chemin.

**docdg**

```docdg
document {
  marges: 20;

  espacements: 2;

  script: Georgia;
  seyès: Marelle;

  taille: 11;
  interligne: 1,3;
  tabulation: 8;
  hauteur: 8;
  décalage: 100;

  césure: oui;
  orphelines: 2;
  veuves: 2;

  précision: 3;
}
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| Rubrique | **Marges externes** |
| `marges: 20;` | 20 mm sur les quatre côtés — le défaut est 4;5;5;5 |
| Rubrique | **Espacements internes** |
| `espacements: 2;` | 2 mm entre le contenu et le bord des cadres — le défaut est 0 |
| Rubrique | **Polices** |
| `script: Georgia;` | Police du texte imprimé — les lettres scriptes |
| `seyès: Marelle;` | Cursive des lignes réglées — seule la Marelle est embarquée ; un fichier .ttf voisin est lu et joint au document |
| Rubrique | **Taille et espacement** |
| `taille: 11;` | Corps de base (pt) |
| `interligne: 1,3;` | Coefficient d'interligne |
| `tabulation: 8;` | Largeur tabulation (mm) — le carreau de la Seyès |
| `hauteur: 8;` | Hauteur saut de ligne (mm) — l'interligne de la Seyès |
| `décalage: 100;` | Décalage exposants/indices (%) |
| Rubrique | **Typographie** |
| `césure: oui;` | Coupure des mots en fin de ligne |
| `orphelines: 2;` | Lignes minimales en bas de page |
| `veuves: 2;` | Lignes minimales en haut de page |
| Rubrique | **Calculs** |
| `précision: 3;` | Décimales pour arrondi (-1 = pas d'arrondi) |


> **💡 Virgule décimale.** Dans le bloc, la virgule est la virgule décimale (`interligne: 1,2`), **et elle seule** : `interligne: 1.2` est refusé, et le refus nomme la forme attendue. Tolérer les deux écritures, ce serait les enseigner toutes les deux. Le point-virgule termine chaque réglage, comme en CSS ; à l'intérieur d'une valeur, les quatre composantes se séparent comme partout dans docdg : par la virgule suivie d'une espace (`marges: {25, 20, 25, 20};`), par le point-virgule entouré d'espaces dès qu'une composante est décimale (`marges: {12,5 ; 10 ; 12,5 ; 10};`). La virgule décimale colle aux chiffres ; c'est l'espace qui la suit qui fait d'une virgule un séparateur.

> **⚠️ Une valeur mal écrite se dit.** Un réglage numérique illisible — un point décimal, un mot à la place d'un nombre, deux mesures là où il en faut une ou quatre — ne tombe plus en silence : la clé serait restée à son défaut sans que rien ne le signale, et l'auteur aurait cherché longtemps. La valeur est refusée et nommée, séparément des clés inconnues : ce ne sont pas les mêmes reproches.

> **📌 Un bloc, un nom.** Le bloc s'appelle `document { }`, et c'est le seul. L'ancien `page { }` est refusé, et le refus nomme le remplacement — comme toute clé retirée : une clé sans accent (`cesure`), un ancien alias anglais (`margin`, `padding`) ou une clé d'identité reçoivent la phrase qui remet le document au propre. Rien ne casse en silence.

**Tableau récapitulatif :**

| **Option**   | **Type**           | **Défaut**  | **Description**                |
| ------------ | ------------------ | ----------- | ------------------------------ |
| `format`     | `A4`/`diapositive` | `A4`        | Format de la page — `diapositive` : page 16:9 de 297 mm sur 167 mm, une page par diapositive |
| `orientation`| `portrait`/`paysage` | `portrait` | Orientation de la page       |
| `marges`     | nombre ou 4 valeurs | `{4, 5, 5, 5}`  | Marges externes (mm) — `20` ou `{25, 20, 25, 20}` (haut, droite, bas, gauche) |
| `espacements`| nombre ou 4 valeurs | `0`        | Espacements internes des cadres, tableaux et zones (mm) |
| `script`     | texte              | `Georgia`   | Police du texte imprimé — les lettres scriptes ; Georgia, Times New Roman et Arial voyagent avec le document, tout autre nom est cherché sur la machine |
| `seyès`      | texte              | `Marelle`   | Cursive des lignes réglées — seule la `Marelle` est embarquée ; un fichier `.ttf` voisin est lu et joint au document |
| `taille`     | nombre             | `11`        | Taille de base (pt)            |
| `interligne` | nombre             | `1,3`       | Coefficient d'interligne       |
| `tabulation` | nombre             | `8`         | Largeur tabulation (mm) — le carreau de la Seyès |
| `hauteur`    | nombre             | `8`         | Hauteur saut de ligne (mm) — l'interligne de la Seyès |
| `décalage`   | nombre             | `100`       | Décalage exposants/indices (%) |
| `césure`     | `oui`/`non`/nombre | `oui`       | Coupure des mots en fin de ligne, selon les motifs français — un nombre relève le seuil : `césure: 8;` épargne tout mot de moins de huit lettres |
| `orphelines` | nombre             | `2`         | Lignes minimales laissées en bas de page |
| `numérotation` | `composée`, `simple` ou `sans` | `composée` | Numéros de page : `1 / 3`, `1` seul, ou aucun |
| `veuves`     | nombre             | `2`         | Lignes minimales reportées en haut de page |
| `précision`  | nombre             | `-1`        | Décimales pour arrondi (`-1` = pas d'arrondi) |
| `graine`     | entier positif     | *absente*   | Fixe les tirages d'une ouverture à l'autre : le document devient reproductible. Absente, les tirages changent à chaque ouverture et restent les mêmes tant que le document est ouvert ; le bouton **Nouveau tirage** en tire d'autres |
| `indice`     | `0` ou `1`         | `1`         | Position du premier élément d'une liste, d'une chaîne, d'un p-uplet, d'une matrice ou d'une table. `indice: 0;` sert le cours d'informatique qui compte comme Python ; toutes les positions du document suivent, les suites mathématiques non |
| `récursion`  | entier de 10 à 100 000 | `500`   | Profondeur maximale des appels imbriqués d'une fonction. Au-delà, le calcul s'arrête avec un message, sans jamais faire planter l'application ; relevez la limite pour une récursion profonde mais légitime |
| `niveau`     | texte              | *absent*    | Le niveau scolaire du document, en toutes lettres — de `CP` à `master 2`. Il décide de ce que le corpus admet et de ce qu'il démontre |
| `corpus`     | chemin             | *embarqué*  | Désigne un corpus personnel (`.docdgc`) à la place du corpus embarqué — celui d'un enseignant ou d'un établissement |

> **🖥️ Le format diapositive.** `format: diapositive;` compose le document en pages 16:9 — 297 mm sur 167 mm, la largeur d'une page A4 couchée —, une page par diapositive, pour une soutenance ou un rapport présenté. Les mesures, les figures et les tableaux gardent leur échelle ; seuls trois défauts changent, pour la lecture à distance : `taille` passe à `20`, `marges` à `12`, `interligne` à `1,2`, et toute clé écrite l'emporte. `orientation` est sans objet — une diapositive est en paysage — et son emploi est refusé. **Un titre ouvre une diapositive** : tout titre de niveau (section, chapitre…) commence une nouvelle page, sauf s'il suit un autre titre, qui partage alors la même ; `<page suivante>` ouvre une diapositive à la demande. Une diapositive trop pleine continue sur la suivante, sans rien perdre ni rien réduire, et le débordement est signalé **hors page** : au-dessus de la Source, « Une diapositive déborde : ligne 42 » — un clic y mène —, par une marque rouge dans la marge de cette ligne, et par un liseré rouge autour de la diapositive de suite dans le Rendu. Le PDF n'en porte aucune trace : il est identique au rendu, en pages 16:9. `exemples/publication6.txt` en donne une soutenance complète.

> **🖱️ Sans écrire le bloc.** L'intercalaire **Document** du classeur affiche toutes ces options. Chaque changement met à jour le bloc `document { }` en tête du fichier, sans bouton à presser, en n'inscrivant que les réglages qui diffèrent du défaut.

> **↦ L'alinéa partout.** Une tabulation en tête de ligne creuse un alinéa de la largeur réglée par `tabulation`, **au fil du texte comme à l'intérieur d'un cadre, d'une grille ou d'un bloc**. La règle est la même partout : une tabulation, un alinéa ; deux tabulations, deux alinéas. Dans un tableau en revanche, la tabulation reste le séparateur de colonnes — elle y garde son rôle de structure.

> **✂️ La césure et les lignes isolées.** Trois réglages, actifs par défaut, tiennent la qualité du gris typographique. La **césure** coupe les mots longs en fin de ligne selon les motifs français de TeX (deux lettres au moins avant la coupure, trois après) : les blancs interlettres d'un texte justifié s'en trouvent régularisés. Elle épargne déjà, par défaut, tout mot de moins de six lettres, les mots composés, les sigles, les noms propres, les titres et tout ce qui relève des mathématiques. Si six lettres restent trop court à votre goût, un nombre à la place de `oui`/`non` relève ce seuil : `césure: 10;` n'autorise plus la coupure qu'à partir de dix lettres, sans rien changer aux autres exceptions. Les **orphelines** sont les lignes esseulées en bas de page, les **veuves** celles qui échouent seules en haut de la suivante : docdg coupe désormais un paragraphe à une frontière de ligne plutôt que de le reporter en bloc, en garantissant le nombre de lignes demandé de chaque côté. Le réglage `césure: non` rend le texte tel quel, sans coupure.

> **␣ Les blancs de la ponctuation française.** docdg pose lui-même, au rendu, les espaces que la typographie française exige et que le clavier ne donne pas : une **espace fine insécable** devant `;`, `!` et `?`, une **espace insécable** devant `:` et `»` et après `«`. Rien à écrire ni à régler — on tape une espace ordinaire, docdg la remplace par la bonne, et la ligne ne se coupe plus devant un signe double, à l'écran comme dans le PDF. Les mathématiques, le code et les éléments de classe `donnee` sont épargnés : là, un point-virgule sépare des données et n'est pas une ponctuation.

> **📄 Les blocs qui se coupent.** Un cadre et un tableau sont **insécables par défaut** : un théorème, un énoncé bref, un petit tableau doivent rester d'un seul tenant, et passent entiers à la page suivante s'ils n'y tiennent pas. L'adjectif `sécable` les autorise à se poursuivre d'une page à l'autre — indispensable dès qu'un cadre de démonstration ou un tableau de données dépasse la page. Le filet du cadre devient tireté au point de rupture et son titre ne se répète pas ; la **ligne d'entête du tableau, elle, reparaît en tête de chaque fragment**, sans qu'il y ait rien à écrire pour l'exiger. Un tableau se coupe dès qu'une de ses lignes tient dans la place restante : les règles de veuve et d'orpheline valent pour la prose, non pour les lignes d'un tableau, et continuent de s'appliquer à l'intérieur d'un cadre scindé. L'exemple `publication3.txt` met les cinq réglages à l'épreuve sur un même document.

### **📝 Écrire plusieurs paragraphes**

Un simple passage à la ligne sépare deux paragraphes.

**docdg**

```docdg
Premier paragraphe.
Deuxième paragraphe.
```

### **🏷️ Le titre du document**

**docdg**

```docdg
soit titre un style défini par <rouge gras 18 pt au centre>

<titre>Ma feuille d'exercices
```
---

## **🗂️ Le classeur de saisie**

L'onglet **Saisie** de l'application porte sept rubans, décrits en détail dans
[docs/INTERFACE.md](docs/INTERFACE.md).

| ruban | ce qu'on y trouve |
|---|---|
| **Fichier** | Nouveau, Ouvrir, Enregistrer sous et Exporter ; le chemin de la source et celui du dernier PDF exporté ; les tables du document, à exporter en Parquet, en Arrow ou en classeur Excel |
| **Document** | tous les réglages du bloc `document { }` — page, texte, marges, espacements, conduite, numérotation, niveau, corpus |
| **Styles** | tout ce qui se met entre chevrons sans verbe : caractère, alignement, couleur et fond, police, taille, niveau de titre et forme de numérotation |
| **Actions** | les trente-sept verbes, rangés par catégorie, et leurs objets, filtrés par matière et par niveau |
| **Corpus** | les énoncés et les démonstrations du corpus, filtrés par matière, niveau, domaine et type |
| **Mathématiques** | les formules prêtes à l'emploi, en cinq domaines puis en catégories |
| **Programmation** | déclarations, saisies, calcul matriciel, structures et instructions du langage algorithmique, puis les données : tables, bases de données, requêtes et analyse |

Actions, Mathématiques et Programmation se déplient en cascade : chaque étage
s'ouvre dans un cadre titré, chaque choix est une pastille, et les rangées
passent à la ligne au lieu de défiler. Les volets Source et Rendu gardent leur
place.

**Trois affichages.** À droite du zoom, **Étendu** (F11, ou ⌃⌘F sous macOS)
montre le Rendu seul, en plein écran, ajusté à la largeur de l'écran ;
**Diaporama** (F5 ou Maj+F5, depuis la page en cours) projette le document
page par page sur fond noir. Échap ramène à la saisie. La mise en page et le
PDF ne changent pas : seule l'échelle varie. Les gestes de chaque affichage
sont dans [docs/INTERFACE.md](docs/INTERFACE.md).

L'enregistrement est automatique dès que le document a un fichier : il est
réécrit 150 ms après la dernière frappe. Il n'y a donc ni bouton
« Enregistrer » ni raccourci d'enregistrement ; un nouveau document reçoit son
fichier par **Enregistrer sous**. **Ouvrir** remplace le texte affiché au lieu
de l'ajouter à la suite.

**Fermer la fenêtre demande confirmation.** La croix ouvre « Quitter DocDG ? » :
**Quitter** (ou Entrée) ferme, **Annuler** (ou Échap, ou un clic à côté) revient
au document. Un document qui n'a jamais reçu de fichier y est signalé : son
texte serait perdu.

**La réouverture est immédiate.** Après enregistrement du texte et composition
valide, docdg garde une copie de la mise en page du document dans son dossier
de données — et là seulement : il n'écrit rien à côté de `cours.txt`. À la
prochaine ouverture, il vérifie que le texte, les images et le moteur n'ont pas
changé, puis reprend cette mise en page sans refaire les calculs. Pour un
document volumineux, la première page est montrée d'abord, puis le document
entier. Ces copies concernent les 256 documents les plus récemment ouverts et
se refont d'elles-mêmes ; le `.txt` reste le seul document à modifier.

**La prose reste de la prose.** Une ligne dont la syntaxe algorithmique n'est
pas reconnue reste affichée sans avertissement et n'est pas exécutée. Une
utilisation de variable sans déclaration valide, une erreur de calcul ou une
erreur documentaire est signalée à son emplacement ; le rendu continue à
composer les éléments valides. Les
messages ne sont plus regroupés en rouge au-dessus du document. Deux écritures
sont signalées à leur place, parce que l'intention y est sans équivoque : une
déclaration complète terminée par un point (`soit n ∈ ℕ tel que n = 7.`), que
le message invite à retirer, et un bloc dont l'accolade fermante manque,
signalé à sa ligne d'ouverture. Le contenu d'un bloc non fermé reste lisible
comme source ; docdg n'invente pas une fermeture d'accolade. Si le moteur de composition ne peut plus composer
le document, un rendu de secours conserve la source lisible et les diagnostics
dont l'origine est connue ; il disparaît dès que le document se compose de
nouveau.

**Tout s'insère en direct.** Il n'y a ni bouton « Insérer » ni bouton
« Appliquer ». Choisir « gras » écrit `<gras>{}` dans la source, le curseur
entre les accolades ; tapez votre texte, puis choisissez « bleu marine » et la
balise devient `<bleu marine gras>{votre texte}` sans que rien de ce que vous
avez tapé ne bouge, et le curseur reste où il était. Les réglages du document
se réappliquent de même, en réécrivant le bloc `document { }` en place.

**L'éditeur tient le retrait pour vous.** Un retour à la ligne reprend le
retrait de la ligne précédente, et l'augmente d'une tabulation après une
accolade ouvrante ; une accolade fermante tapée sur une ligne encore vide
retire cette tabulation. Dans un tableau, la tabulation et le retour à la
ligne **réalignent les colonnes** de tout le tableau (détails au chapitre des
tableaux).

**Les accolades suivent l'usage.** En début de ligne, la balise encadre un
bloc : l'accolade fermante passe à la ligne suivante et le curseur se place sur
la ligne intercalaire, de sorte que ce qu'on voit à l'écran ait la forme de ce
qui sera composé. Au milieu d'une phrase, il s'agit d'une chaîne dont on change
le style, et les accolades restent sur la ligne. Elles disparaissent d'
elles-mêmes quand la balise porte un niveau de titre, qui prend le texte qui le
suit.

**Rendez la main à la source pour continuer.** Une liste déroulante garde le
clavier tant qu'on n'en est pas sorti : après une insertion, **cliquez dans la
source** avant de taper. C'est aussi ce clic qui clôt l'élément inséré — tant
qu'il reste ouvert, un nouveau choix dans le classeur le réécrit au lieu d'en
ajouter un second, ce qui est justement ce qu'on veut pour composer une balise
en plusieurs touches. Un témoin lumineux montre où le curseur reprendra, et le
bandeau en rappelle la ligne et la colonne.

**Chaque objet s'insère avec un exemple qui marche.** Plutôt qu'une amorce vide
où la syntaxe reste à deviner, le classeur écrit un modèle complet et renseigné
que vous modifiez : un tableau vient avec sa ligne de pistes, ses entêtes
fusionnées et ses cellules de données ; une grille avec son plan de largeurs,
ses zones nommées et leurs blocs de placement ; matrice avec ses
coefficients, un système avec ses équations, un graphe avec ses arcs, une frise
avec ses bornes et ses événements. Les tableaux se règlent au passage —
colonnes, groupes, lignes — et les grilles par leur couleur de bordure et leur
écart.

**Les actions écrivent ce qu'elles supposent.** Un tableau de signes se dresse
pour une fonction, encore faut-il que cette fonction existe. Le classeur écrit
donc les deux lignes d'un coup, et seulement si la déclaration manque :

```docdg
<Soit>f une fonction définie par f(x) = x² − 5x + 6
<Dresser>le tableau de signes de f
```

Il en va de même pour les variations, les statistiques, les matrices : la
déclaration précède toujours ce qui l'emploie.

**Enregistrez ou ouvrez une fois, docdg s'occupe du reste.** Vous pouvez taper
directement dans la source sans rien ouvrir — mais tant qu'aucun fichier n'est
désigné, docdg n'a nulle part où écrire, et le ruban Fichier vous le signale.
Dès le premier **Ouvrir** ou le premier **Enregistrer sous**, l'enregistrement
automatique s'active : le document est réécrit tout seul une fraction de seconde après
votre dernière frappe. C'est le seul geste d'administration à retenir, et il ne
se fait qu'une fois par document.

## **📝 La syntaxe**

> **La règle d'or, une fois pour toutes.** Une action s'écrit **`<Action>`complément** : le verbe seul dans la balise, le complément à l'extérieur, en français complet — articles compris et nom de l'objet rappelé.
>
> ```docdg
> <Résoudre>l'équation 3x + 5 = 17
> <Tracer>la fonction f
> <Calculer>l'aire du disque de rayon 3
> ```
>
> Quand l'action porte sur un contenu de plusieurs lignes, celui-ci suit entre accolades : `<Action>complément {` … `}`. Les attributs se disent avec leurs articles (« avec **des** bordures », « **un** écart de 3 mm »), et un objet déclaré se rappelle par sa catégorie (« le système S », « la fonction f » — jamais le nom seul). Les options éventuelles d'une action restent dans la balise, après le verbe. Et parce que l'objectif est d'écrire moins : **la rédaction pas à pas est le comportement, pas une option**. `<Résoudre>le système s` déroule le pivot, `<Calculer>1/2 + 1/3` détaille la mise au même dénominateur — il n'y a rien à demander. L'écriture au chevron englobant, `<Action complément>`, se compile de façon identique, mais toute la documentation et tous les exemples suivent la règle ci-dessus : une seule forme à apprendre, une seule forme à relire.


La syntaxe de docdg repose sur **quatre familles de commandes** :


| **Famille**    | **Rôle**             | **Exemples**                      |
| -------------- | -------------------- | --------------------------------- |
| **Actions**    | Opérations           | `<Tracer>`, `<Soit>`, `<Afficher>`, `<Dresser>`  |
| **Objets**     | Éléments du document | `un cadre`, `un tableau`, `une image`      |
| **Propriétés** | Personnalisation     | `rouge`, `gras`, `14 pt`, `au centre` |
| **Valeurs**    | Paramètres           | `oui`, `non`, `30`, `bleu foncé`  |

**Une seule façon de parler à docdg : la phrase.** Une balise se lit dans l'ordre où elle s'écrit — l'**action** d'abord (le verbe, entre chevrons), puis l'**objet** qu'elle concerne, avec son article et ses attributs en prose, puis enfin le **contenu**, entre accolades : `<Action>objet avec propriétés{contenu}`. Le chevron se referme tout de suite après le verbe ; l'objet, son nom et ses attributs suivent en toutes lettres, sur la même ligne : `<Afficher>un cadre avec ... {...}`, `<Soit>M une matrice définie par {...}` (voir la section **Matrices et systèmes**). Une balise dont l'objet et les attributs restent à l'intérieur des chevrons n'est pas exécutée : elle s'imprime telle quelle. Toute balise d'action commence par un **verbe à l'infinitif** — l'usage du secondaire comme du supérieur — jamais par l'objet nu (règle n°12) ; seules font exception la déclaration `<Soit>` et les balises de style (`<gras>`, un style nommé), qui ne commandent aucune action. Les attributs se disent **en prose**, introduits par `avec`, avec le nom et son article (`avec une bordure rouge, un fond jaune clair et des coins arrondis de 5 mm`) — l'ancienne écriture en couples `attribut:valeur` n'existe plus, hors des rares réglages techniques signalés comme tels (`x:{...}` des tableaux de signes, par exemple). Convention du manuel : quand un chapitre étudie un objet en particulier, la tête de balise s'écrit soit avec un verbe (`<Dresser>un tableau ...`), soit avec trois points qui tiennent la place de n'importe quel verbe d'action : `<... un tableau ...>`.

### **📌 Les règles de base**

1. **Les balises** sont entre **chevrons** et commencent par un **verbe** : `<Afficher>un cadre`, `<Dresser>un tableau`, `<Insérer>l'image "IMAGES/photo.png" avec une largeur de 30 mm`  (règle n°12)
2. **Le contenu** est entre **accolades** : `<Afficher>un cadre{Du texte ici}`. Quand il s'étend sur plusieurs lignes, il **commence à la ligne qui suit l'accolade**, jamais à sa droite — comme le corps d'un bloc dans tout langage, et pour que la source garde la forme du rendu. Ce qui est écrit à droite d'une accolade ouvrante est signalé ; seuls des espaces ne comptent pas pour du contenu, et une construction qui tient sur une seule ligne n'est pas concernée. docdg n'a pas de syntaxe de commentaire : `%` désigne l'opérateur modulo dans les calculs.
3. **Les noms composés** utilisent des **espaces** : `<table des matières>`
4. **Les propriétés** s'écrivent **en français** : `<bleu foncé au centre 14 pt>{Titre}`
5. **Les couleurs** : `rouge`, `bleu foncé` (français)
6. **Les polices** : en **MAJUSCULES** : `<ARIAL>`
7. **Échappement** : doublez les caractères spéciaux pour les afficher littéralement : `<<` → `<`, `>>` → `>`, `{{` → `{`, `}}` → `}`, `##` → `#`, `$$` → `$`.
8. **Les séparateurs** : la **virgule**, collée au mot qui la précède et suivie d'une espace, sépare les éléments d'une donnée — coordonnées (`A(2, 3)`), bornes d'intervalles (`[-5, 5]`, `⟦1, n⟧`), indices (`A[i, j]`), séries de nombres (`(12, 15, 9)`), de textes (`("lundi", "mardi")`), ensembles (`{1, 3, 5}`), arguments d'une fonction (`arrondi(5/3, 2)`), paires d'un dictionnaire (`{"Marche": 5, "Bus": 3}`). Le **point-virgule**, entouré d'espaces, ne sert qu'à **séparer des nombres décimaux**, là où la virgule serait ambiguë : dès qu'un élément d'une famille est décimal, le point-virgule sépare tous ses éléments (`(12 ; 15,5 ; 9)`, `[0 ; 2,5]`, `((1 ; 2) ; (3 ; 4,5))`, `{1: 0,4 ; 2: 0,6}`). La virgule collée entre deux chiffres est la virgule décimale (`3,5`) ; une famille s'écrit toujours entre ses délimiteurs (`la série (12, 15, 9)`, et non `la série 12 ; 15 ; 9`). **Les chiffres se groupent par trois à partir de la virgule**, selon le principe de groupement du BIPM (Brochure sur le SI, § 5.4.4) : de droite à gauche pour la partie entière, de gauche à droite pour la partie décimale. Le BIPM laisse d'ordinaire d'un bloc une partie de quatre chiffres ; docdg choisit de grouper dès quatre chiffres, pour une règle unique. Chaque partie s'écrit ainsi groupée ou d'un bloc : `12 345` et `12345` désignent le même nombre, `3,141 59` et `3,14159` aussi, que le rendu compose `12 345` et `3,141 59` ; dès quatre chiffres, chaque partie se groupe — `7 654`, `0,123 4` —, sauf une année : `#année` rend `2026`. Le rendu applique la même règle à la prose et aux cases d'un tableau écrit à la main : `1234567,8901` se compose `1 234 567,890 1` ; une année annoncée par `année`, `an`, `en` ou un mois (`en 2026`, `14 décembre 2026`), une date (`14/12/2026`, `2026-12-14`), une heure (`12:30`), un numéro collé à des lettres (`A1234`) et une version (`1.2345`) restent tels qu'ils sont écrits. Dans une énumération en toutes lettres, la règle est la même : `de côtés 3, 4 et 5`, mais `de côtés 1,5 ; 2 et 2,5`. Toute autre écriture est refusée avec la ligne corrigée : `[0 ; 5]` devient `[0, 5]` ; `2.5` devient `2,5` ; `3,14 159` devient `3,141 59` ; `la moyenne de 12, 15,5 et 9` devient `la moyenne de 12 ; 15,5 et 9`. Deux écritures, qui se lisent de deux façons, sont refusées avec leurs deux lectures et jamais corrigées d'office : `(1,5,2)` et `12 34`. La virgule sépare aussi les fragments de prose (règle n°10), les **noms** — paramètres d'une signature (`(a, b) ↦ a − b`), variables déclarées ensemble (`soit q, r ∈ ℤ`), motif d'une déliaison (`(q, r) = divise(17, 5)`) — et la barre `|` sépare les colonnes des lignes saisies, et elle seule. Un dictionnaire lie chaque clé à sa valeur par deux-points.

9. **Majuscule de phrase** : **Seules** les actions dont l'écriture se lit comme une phrase française (`<Soit>`, `<Tracer>`, etc.) commencent par une majuscule. Les **mots-clés techniques** (`soit`, `pour`, `si`, `tant que`) restent en minuscules.
10. **Article + prose** : toute action-phrase (`<Soit>`, `<Tracer>`) désigne ses objets avec un article et décrit leurs attributs en prose. En détail :

   - **L'article porte l'intention.** `<Soit>` introduit du nouveau : le type vient **après** le nom, avec l'article **indéfini** (`A(2, 7) un point`). Au pluriel, la balise `<Soit>` reste invariable dans la source et la phrase imprimée s'accorde d'elle-même (« Soient A et B deux points… ») ; l'article **cède la place au nombre**, en chiffres : `<Soit>A(-1,5 ; 3), B(2, 5) et C(0 ; -4,3) 3 points` — une seule phrase pour trois points, et docdg vérifie que le compte annoncé correspond au nombre de noms. Le nombre ne se met jamais avant les noms : `<Soit>3 points A, B et C …` est refusé, avec la forme corrigée. Enfin, la **distribution respective** — l'idiome des énoncés du secondaire et du supérieur (« de coordonnées respectives », « d'unités respectives ») — sépare les noms des valeurs et les apparie dans l'ordre : `<Soit>A, B et C 3 points de coordonnées respectives (1, 2), (-1, 2) et (-1, -2)`. `<Tracer>` prend l'article **défini** pour un objet déjà posé (`le point A`) et l'**indéfini** quand il crée la figure au moment du tracé (`un triangle ABC équilatéral, de côté 5 cm`). Les deux formes produisent le même tracé. L'article se met devant chaque nom — objets compris : `<Afficher>un cadre avec une bordure rouge…`, `<Afficher>une grille…`.
   - **Les qualificatifs** restent accolés au nom sans « de » : `équilatéral`, `rectangle en A`.
   - **Les propriétés à antonyme court** se disent en prose : `avec les marques` / `sans marques`, `avec les valeurs` / `sans valeurs`. `avec` prend l'article, `sans` ne le prend pas — comme en français (`avec du sucre` / `sans sucre`). `avec` sert aussi à introduire un groupe d'attributs : `avec un fond jaune clair, des coins arrondis de 5 mm et un titre {Attention}`.
   - **La couleur** se dit avec `en` : `en bleu`, `en rouge foncé`.
   - **L'épaisseur du trait** se dit `de trait N mm` (`de trait 0,5 mm`) — c'est une mesure : son unité est obligatoire, comme toutes les unités de longueur.

11. **Les attributs d'un objet s'ouvrent par « avec »**, se séparent par une virgule, et les deux derniers se relient par « et ». C'est la seule forme admise ; écrire les attributs sans `avec` est refusé avec un message qui rappelle la règle. Chaque attribut porte de préférence son **nom précédé d'un article** — plus proche du langage naturel que l'adjectif seul :

    ```docdg
    <Afficher>un cadre avec un fond vert menthe, une bordure bleu canard, des coins arrondis de 3 mm et un titre {Théorème} {
    	...
    }
    ```

    L'adjectif `bordé de` n'existe plus : la couleur de bordure se dit `une bordure bleu canard`, comme le fond se dit `un fond vert menthe` — le nom précédé de son article (`une bordure`, `un fond`) se lit mieux que l'adjectif, et docdg ne garde qu'une forme canonique par concept. Les qualificatifs qui font corps avec l'objet restent des adjectifs (`un triangle rectangle`, `un triangle équilatéral`). Un objet **sans** attribut s'écrit nu (`<Afficher>un cadre{...}`, `<Dresser>un tableau{...}`).
   - **Le connecteur est obligatoire** entre deux attributs de prose : une virgule entre fragments, ou `et` au sein d'un fragment — `en rouge et de trait 0,5 mm`, jamais la juxtaposition nue. Seule la charnière vers un réglage `clé:valeur` s'accroche sans connecteur.
   - **Les unités de longueur** (`cm`, `mm`) sont **obligatoires** : `de côté 5,3 cm`, jamais `de côté 5,3`. Une longueur sans unité est une erreur, dite en français. *Seule exception :* dans un repère, les longueurs se comptent en **graduations** et s'écrivent sans unité.
   - **Le clé:valeur** ne garde que les réglages purement techniques sans tournure française courante. Chaque fois qu'un nom français existe, la prose gagne : `avec 200 échantillons` plutôt qu'un réglage abstrait, `un pas de $pi/6$` plutôt qu'un `step:`.

12. **Une balise d'action commence par un verbe à l'infinitif** — `<Dresser>un tableau ...`, `<Afficher>un cadre ...`, `<Insérer>l'image "..."`, `<Construire>un arbre ...`, `<Tracer>...` — **jamais par l'objet nu**. L'objet porte toujours son article, et l'article suit un verbe : `<Afficher>un cadre` et non `<cadre>`. Écrire l'objet nu est refusé avec un message qui rappelle la règle. Quatre familles seulement échappent à l'infinitif : la **déclaration** `<Soit>`, formule consacrée du discours mathématique, et trois familles qui ne posent aucun objet dans le document : les **styles** (`<gras rouge 14 pt>`), les **commandes structurelles** (`<section>`, `<sous-section>`, `<table des matières>`) et les **définitions d'alias** (`soit exo{n} = <Afficher>un cadre avec ...`, où le membre droit décrit un objet sans encore l'afficher — le verbe y est le bienvenu mais la définition seule ne produit rien). Les verbes d'objet interchangeables sont `Afficher`, `Dresser`, `Construire` et `Insérer` ; le manuel écrit `<... un tableau ...>` quand le verbe importe peu.


### **🔹 Structure d'une balise**

```
<Action>objet avec propriétés {
  CONTENU
}
```

**Exemple :**

```docdg
<Afficher>un cadre avec une bordure rouge, un fond jaune clair, des coins arrondis de 5 mm et un titre {Attention} {
  <gras 14 pt>{Exercice important !}
}
```

---

## **📦 Les objets**

### **1️⃣ `<Afficher>un cadre` — Mettre en valeur du contenu**

**Syntaxe :** `<Afficher>un cadre PROSE{CONTENU}`

**Propriétés complètes :**


| **Propriété**            | **S'écrit**                          | **Défaut**       | **Description**                          |
| ------------------------ | ------------------------------------- | ------------------ | ----------------------------------------- |
| Couleur de la bordure     | `une bordure <couleur>`              | `gris`              | Couleur de la bordure                     |
| Couleur du texte / fond   | `texte <couleur>`, `fond <couleur>`  | `texte noir, fond blanc` | Couleur du texte et du fond du cadre |
| Coins arrondis            | `coins arrondis de <N>mm`            | pas d'arrondi       | Rayon des coins                           |
| Largeur                   | `large de <N>mm` / `large de N%`     | auto                | Largeur du cadre                          |
| Épaisseur de la bordure   | `bordure épaisse de <N>mm`           | `0,4 mm`             | Épaisseur du trait                        |
| Marge intérieure          | `marge de <N>mm`                     | `3 mm`               | Marge intérieure                          |
| Titre                     | `avec un titre {...}`                        | pas de titre        | Titre affiché en haut du cadre            |
| Couleur du titre          | `titre en <couleur texte> sur fond <couleur fond>` | -      | Couleur du texte et du fond du titre      |
| Coupure entre pages       | `sécable` / `insécable`              | `insécable`         | Autorise le cadre à se poursuivre d'une page à l'autre |


`texte <couleur>` et `fond <couleur>` sont deux fragments indépendants de la même prose, séparés par une virgule (règle n°8) : on peut n'écrire que l'un des deux, l'autre garde sa valeur par défaut. Même principe pour `titre en ... sur fond ...`.

**Un cadre recto/verso.** Une ligne ne contenant que `---` coupe le cadre en deux parties, l'énoncé au-dessus, la solution en dessous — pratique pour une fiche de révision ou une carte question/réponse :

```docdg
<Afficher>un cadre avec une bordure bleu marine et un titre {Question}{
  Quelle est la dérivée de $x \mapsto x^2$ ?
  ---
  $2x$
}
```

**Exemples :**

```docdg
<Afficher>un cadre avec une bordure bleue, un fond bleu Alice et des coins arrondis de 4 mm{
  <gras 14 pt au centre>{Exercice 1}
  Résoudre $x^2 - 5x + 6 = 0$.
}

<Afficher>un cadre avec une bordure rouge foncé, un fond blanc, des coins arrondis de 6 mm, un titre {Théorème de Pythagore} et un titre en blanc sur fond rouge foncé {
  Dans un triangle rectangle...
}
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| Précision | Cadre simple |
| Précision | Cadre avec titre |


### **2️⃣ `<Dresser>un tableau` — Tableaux simplifiés**

**Le tableau commence toujours par sa ligne de pistes** : une piste par colonne, entre chevrons, séparées par des tabulations. Une piste porte un code de placement à deux lettres (obligatoire), et peut y ajouter une largeur avec `en` :

```docdg
<Dresser>un tableau {
	<35 mm en mg>	<mg>
	Champ	Saisie
	Nom :	[Nom :]
	[Prénom :]
	Adresse :	[Rue et numéro :]
	[Ville et code postal :]
}
```

- `<35 mm en mg>` : largeur fixée à 35 mm, aligné au milieu à gauche.
- `<mg>` : pas de largeur déclarée — cette colonne, comme toute colonne sans largeur, reçoit une part égale de ce qu'il reste, jusqu'à occuper toute la largeur disponible (celle de la page si le tableau n'a pas de largeur propre).
- Il n'y a pas de hauteur de cellule : une cellule prend la hauteur qu'exige son contenu.

**Trois règles suffisent, après la ligne de pistes :**

1. **Hors des crochets, tout est entête** — la ligne du haut comme la colonne de gauche.
2. **Chaque donnée est entre crochets**, une paire par cellule, séparées par une ou plusieurs tabulations : `[Nom]	[15]`, jamais de point-virgule à l'intérieur.
3. **Les fusions se lisent dans l'entête** : un tiret en fin de mot fusionne horizontalement, un deux-points fusionne verticalement — voir plus bas.

> **⇥ Les colonnes s'alignent d'elles-mêmes.** Dans le volet Source, la tabulation et le retour à la ligne réalignent tout le tableau : chaque colonne démarre au même endroit sur toutes les lignes, les données d'une ligne de continuation se rangent sous leur colonne, et une tabulation en fin de ligne place le curseur sous la colonne suivante. Un tableau collé ou inséré depuis le bandeau arrive déjà aligné. Seules les tabulations bougent — la grammaire en admet une ou plusieurs —, si bien que le document lu ne change pas d'un iota ; une ligne en cours de frappe (crochet encore ouvert) est laissée telle quelle, et un seul Cmd-Z (Ctrl-Z) annule la frappe et l'alignement ensemble.

```docdg
<Dresser>un tableau {
	<mc>	<mg>	<md>
	Jour	Matière	Note
	[Lundi]	[Maths]	[15]
	[Mardi]	[EPS]	[16]
}
```

La première ligne, hors crochets, est l'entête, en gras, sans que le mot `entête` figure nulle part.

**Fusion verticale : le deux-points.** Une entête suivie d'un deux-points porte les lignes de données qui la suivent, dès la sienne — un seul deux-points suffit, quel que soit le nombre de lignes couvertes ; sa portée se lit à ce qui la suit, pas à un décompte :

```docdg
<Dresser>un tableau {
	<mc>	<mc>	<mg>
	Semaine	Jour	Matière
	S1 :	Lundi :	[Maths]
	[Français]
	Mardi :	[EPS]
	S2 :	Lundi :	[Maths]
}
```

« S1 » couvre trois lignes, « Lundi » deux : chacun couvre ce qu'il porte. Le deux-points est consommé, jamais imprimé — mais un deux-points **à l'intérieur d'une donnée** (`[Nom :]`) n'est que du texte : la grammaire ne regarde le deux-points qu'en dehors des crochets.

**Fusion horizontale : le tiret après l'entête.** Un ou plusieurs tirets après un entête le font couvrir une colonne de plus par tiret. L'espacement ne compte pas — `Identité-`, `Identité -` et un tiret seul dans sa colonne disent la même chose, les tabulations ne servant qu'à aligner la source à l'œil — alignement que l'éditeur fait lui-même. Sans risque pour un mot composé : le tiret de fusion n'est jamais suivi d'une lettre, si bien que « Sous-total » reste un seul mot :

```docdg
<Dresser>un tableau {
	<mc>	<mc>	<mc>	<mc>
	Identité -	Coordonnées
	Nom	Prénom	Ville	Téléphone
	[Dupont]	[Iris]	[Lyon]	[06 12 34 56 78]
}
```

« Identité - » couvre 2 colonnes ; « Coordonnées », dernier mot de la ligne, s'étend jusqu'au bord par la règle qui suit — inutile d'y ajouter un tiret. Le tiret peut aussi s'écrire seul dans la colonne qu'il couvre, pour que la source ait la forme du tableau :

```docdg
<Dresser>un tableau {
	<mc>	<mc>	<mc>	<mc>
	Sous-total	-	-	Reste
	Janvier	Février	Mars	Avril
	[12]	[15]	[9]	[14]
}
```

**Fusion horizontale implicite : la ligne courte.** Une ligne d'entête plus courte que le tableau, et qui ne se termine ni par un tiret ni par un deux-points, étend sa dernière cellule jusqu'au bord droit — un titre seul couvre toute la largeur :

```docdg
<Dresser>un tableau {
	<mc>	<mg>	<md>
	Bulletin du premier trimestre
	Jour	Matière	Note
	Lundi :	[Maths]	[15]
	Moyenne :	[13,7]
}
```

**Codes de placement (2 lettres, ou la prose en toutes lettres) :**

- Vertical : `h` (en haut), `m` (au milieu), `b` (en bas)
- Horizontal : `g` (à gauche), `c` (au centre), `d` (à droite)

| Code | En toutes lettres |
| ---- | ----------------- |
| `hg` | `en haut à gauche`  |
| `hc` | `en haut au centre` |
| `hd` | `en haut à droite`  |
| `mg` | `au milieu à gauche` |
| `mc` | `au milieu au centre` |
| `md` | `au milieu à droite` |
| `bg` | `en bas à gauche`   |
| `bc` | `en bas au centre`  |
| `bd` | `en bas à droite`   |

Employé seul, sans piste vertical/horizontal explicite, `au centre` vaut `mc`, `à gauche` vaut `mg`, `à droite` vaut `md` — la forme en toutes lettres n'est jamais moins correcte que le code à deux lettres, c'est un raccourci, pas une syntaxe distincte : `<au milieu à gauche>` et `<mg>` sont la même piste.

**Options, dans la description de la balise :**

| **Option**              | **S'écrit**                          | **Défaut**    | **Description**                              |
| ----------------------- | --------------------------------------- | ------------- | ---------------------------------------------- |
| Couleur de la bordure    | `une bordure <couleur>`               | `noir`        | Couleur des filets, tracés d'office             |
| Couleur des cellules     | `texte <couleur>`, `fond <couleur>`   | -             | Couleur du texte et du fond des cellules        |
| Couleur des entêtes      | `des entêtes en <couleur texte> sur fond <couleur fond>` | -   | Couleur de toutes les cellules d'entête         |
| Écart entre cellules     | `écart de <N> mm`                     | `0 mm`        | Espacement entre cellules                       |
| Coupure entre pages      | `sécable` / `insécable`               | `insécable`   | Autorise le tableau à se poursuivre d'une page à l'autre ; la ligne d'entête se répète en tête de chaque fragment |

Mêmes conventions que pour `<Afficher>un cadre` : `texte <couleur>` / `fond <couleur>`, chaque partie facultative.

**Exemple complet :**

```docdg
<Dresser>un tableau avec un écart de 3 mm, une bordure bleu marine, un fond bleu Alice et un entête en blanc, sur fond bleu marine {
	<mc>	<mg>	<mc>
	Jour	Matière	Note
	Lundi :	[Mathématiques]	[15]
	Mardi :	[Français]	[12]
}
```

**Boucles et variables dans une cellule.** Une cellule accepte tout ce qu'accepte le corps du document, `#variable` et boucle `pour` comprises — un tableau peut donc se construire depuis un conteneur :

```docdg
<Dresser>un tableau {
	<mg>	<md>
	Jour	Note
	pour j ∈ {"Lundi", "Mardi", "Mercredi"} {
		[#j]	[#{aléatoire(0, 20)}]
	}
}
```

Pour écrire des crochets littéraux dans une cellule, les protéger par des dollars : `$[AB]$`.


### **3️⃣ Dénombrement, arithmétique, complexes**

```docdg
<Dénombrer>les combinaisons de 3 éléments parmi 10
<Dénombrer>les arrangements de 3 éléments parmi 10
<Dénombrer>les permutations de 5 éléments
<Dresser>le triangle de Pascal jusqu'à la ligne 5
```

Le calcul est posé avant d'être fait : la formule s'affiche, puis le résultat.

```docdg
<Dresser>la décomposition en facteurs premiers de 360
<Appliquer>l'algorithme d'Euclide à 84 et 60
```

La décomposition donne aussi le nombre de diviseurs ; Euclide déroule ses divisions, conclut sur le PGCD et le PPCM, et fournit une relation de Bézout.

### **3️⃣ Le programme de calcul**

Le collège pose un programme de calcul, le fait tourner sur un nombre, puis le met en formule. Les deux verbes lisent le **même corps**, une étape par ligne :

```docdg
<Appliquer>le programme de calcul à 5 {
	choisir un nombre
	ajouter 3
	multiplier par 2
	soustraire 4
}

<Exprimer>le programme de calcul en fonction de x {
	choisir un nombre
	ajouter 3
	multiplier par 2
	soustraire 4
}
```

`<Appliquer>` déroule les étapes une à une, en montrant chaque passage ; `<Exprimer>` compose l'expression littérale et la réduit.

| Étape | Effet |
|---|---|
| `choisir un nombre` | l'entête ; sans effet sur le calcul |
| `ajouter N` | ajoute `N` |
| `soustraire N` | retranche `N` |
| `multiplier par N` | multiplie par `N` |
| `diviser par N` | divise par `N` — la division par zéro est dite, non calculée |
| `élever au carré` | met au carré |
| `élever au cube` | met au cube |

`N` s'écrit en entier, en décimal à virgule ou en fraction. **Une ligne que la table ne reconnaît pas interrompt le programme entier** : le verbe ne rend rien plutôt que de sauter une étape en silence.

### **3️⃣ Périmètres, aires et volumes**

Les mesures usuelles se demandent en toutes lettres, avec leurs dimensions :

```docdg
<Calculer>le périmètre du rectangle de longueur 7 cm et de largeur 4 cm
<Calculer>le périmètre du triangle de côtés 3, 4 et 5
<Calculer>le périmètre du cercle de rayon 5
<Calculer>l'aire du carré de côté 6
<Calculer>l'aire du triangle de base 6 et de hauteur 4
<Calculer>l'aire du disque de rayon 3
<Calculer>le volume du pavé droit de longueur 5, de largeur 3 et de hauteur 2
<Calculer>le volume du cylindre de rayon 2 et de hauteur 5
<Calculer>le volume du cône de rayon 3 et de hauteur 4
```

La formule est posée, puis appliquée. L'unité est facultative ; lorsqu'elle est
donnée, elle suit la dimension — `cm` pour un périmètre, `cm²` pour une aire,
`cm³` pour un volume.

### **3️⃣ Les anneaux de factorisation**

`<Factoriser>` travaille par défaut dans $\mathbb{R}$. Trois compléments l'en font sortir :

```docdg
<Factoriser>x^4 - 1 dans les complexes
<Factoriser>x^4 - 1 dans C[X]
<Factoriser>x^2 + 1 dans Q[X]
```

`dans les complexes` et `dans C[X]` sont la même demande. Dans $\mathbb{R}$ et dans $\mathbb{C}$, la factorisation va jusqu'aux facteurs irréductibles lorsque les coefficients sont des nombres et que les racines gardent une écriture courte (`x^2 - 2`, `x^2 - pi`, `x^4 + 1`) ; sinon docdg rend la factorisation rationnelle et dit que le facteur restant n'a pas été décomposé — c'est une limite du moteur, non un résultat sur le polynôme. `<Résoudre>` reçoit les mêmes compléments, plus `dans les entiers` (ou `dans ZZ`) pour une équation diophantienne.

```docdg
<Écrire>le complexe z = 1 + i sous ses trois formes
```

Formes algébrique, trigonométrique et exponentielle, avec module exact (`√2` reste `√2`) et argument en fraction de π quand il tombe juste.

### **3️⃣ `<Dresser>la table de Cayley du groupe ...`**

```docdg
<Dresser>la table de Cayley du groupe Z/4Z
<Dresser>la table de Cayley du groupe (Z/8Z)*
```

Addition modulo *n* pour `Z/nZ`, multiplication des inversibles pour `(Z/nZ)*` : la table est calculée, pas saisie.

### **3️⃣ Lycée : vecteurs, lois, suites**

```docdg
<Écrire>le vecteur u de coordonnées (3, -2)
```

Notation colonne, deux ou trois coordonnées, fractions acceptées. Le nom est facultatif.

```docdg
<Dresser>la loi de probabilité de X{
	valeurs : (1, 2, 3)
	probabilités : (1/6, 1/3, 1/2)
}
```

Le tableau se dresse tout seul. La somme des probabilités est vérifiée : une loi qui ne totalise pas 1 est refusée, avec le total fautif dans le message.

```docdg
<Soit>u une suite définie par u(0) = 1 et u(n+1) = 2u(n) + 1

<Calculer>les 6 premiers termes de u
```

La définition s'affiche en notation indicielle, puis les termes se calculent à la demande. Elle s'écrit aussi avec ses indices, comme au tableau : `<Soit>u une suite définie par u_0 = 1 et u_(n+1) = 2u_n + 1`.

### **3️⃣ `<Étudier>le second degré` — Trinômes**

Le trinôme se donne tel qu'il s'écrit, un par ligne. L'étude sort complète : discriminant, racines, forme factorisée, forme canonique.

```docdg
<Étudier>le second degré{
	2x^2 - 3x + 1
	x^2 - 4x + 4
	x^2 + x + 1
}
```

Les fractions restent exactes tant que le discriminant est un carré parfait ; sinon le radical est conservé et une valeur approchée l'accompagne. La variable se précise si besoin : `<Étudier>le second degré en t`.

### **3️⃣ `<Insérer>une image` — Insertion d'images**

**Syntaxe :** `<Insérer>l'image "CHEMIN" avec ATTRIBUTS` — et, au milieu d'une ligne (dans une phrase, une cellule ou un groupe `<au centre>{…}`), la balise englobante `<Insérer l'image "CHEMIN" avec ATTRIBUTS>`. Le chemin s'écrit **en entier, entre guillemets**, relatif au dossier du document : c'est une chaîne de caractères, comme le chemin de `<Lire>le fichier "…"`, espaces comprises (`l'image "mon chat.png"`). La légende, elle, est du texte affiché : elle reste entre accolades, sans guillemets. Les dimensions se disent **en prose**, comme tout attribut (règle n°11), l'unité (mm) obligatoire. docdg ne cherche jamais dans un dossier par défaut : omettre le chemin est refusé avec un message qui rappelle la forme.

- `avec une largeur de 30 mm` — 30 mm de large, hauteur proportionnelle ;
- `avec une hauteur de 20 mm` — 20 mm de haut, largeur proportionnelle ;
- `avec une largeur de 40 mm et une hauteur de 25 mm` — l'image tient dans 40 × 25 mm, proportions gardées ;
- `avec un côté de 30 mm` — l'image tient dans un carré de 30 mm ;
- `avec une largeur de 50 %` — la moitié de la largeur de la ligne.

**Autres attributs :**

| **Attribut** | **S'écrit**              | **Description**       | **Obligatoire** |
| ------------ | ------------------------ | ---------------------- | ---------------- |
| Chemin       | `l'image "DOSSIER/fichier.png"` | Le fichier, depuis le dossier du document, entre guillemets | oui, toujours |
| Légende      | `la légende {...}`       | Légende sous l'image   | non               |

**Exemples :**

```docdg
<Insérer>l'image "IMAGES/diagramme.png" avec une largeur de 50 mm
<Insérer>l'image "IMAGES/photo.png" avec une largeur de 80 mm, une hauteur de 60 mm et la légende {Figure 1}
<Insérer>l'image "IMAGES/GEOMETRIE/cercle.png" avec un côté de 30 mm
```

### **4️⃣ `<Dresser>une liste ADJECTIF` — Listes variées**

**Styles disponibles :**


| **S'écrit**             | **Résultat**  |
| ------------------------ | ------------- |
| `liste sans puce`        | Texte brut    |
| `liste à puces`          | •             |
| `liste à puces vides`    | ∘             |
| `liste à puces carrées`  | ▪             |
| `liste numérotée`        | 1., 2., 3.    |
| `liste alphabétique`     | a., b., c.    |
| `liste alphabétique majuscule` | A., B., C. |
| `liste en chiffres romains` | i., ii., iii. |
| `liste en chiffres romains majuscules` | I., II., III. |
| `liste à cocher`         | □             |


**Exemples :**

```docdg
<Dresser>une liste à puces{
pommes
poires
<gras>{cerises}
}

<Dresser>une liste numérotée Rouge 14 pt{
Premier point
Deuxième point
}
```

### **5️⃣ `<Afficher>une grille` — Mise en page avancée**

**La grille s'ouvre par son plan** : une ligne de largeurs au-dessus des colonnes, puis les lignes de la grille, dont chacune commence par sa hauteur et nomme ses zones. Le plan se lit à l'œil, comme un croquis tracé à la main, et une ligne vide le sépare des zones :

```docdg
<Afficher>une grille avec un écart de 3 mm {
	<24 mm>	<max>	<20 mm>
	<min>	titre	titre	date
	<10 cm>	consigne	corps	corps
	<min>	logo	corps	corps

	titre : en haut à gauche, avec un fond bleu Alice et une bordure bleu marine {
		<bleu marine gras 14 pt>Contrôle de mathématiques
	}
	date : en haut à droite {
		Le 12 mai
	}
	consigne : au centre, avec une bordure bleue et un fond gris perle {
		Calculatrice autorisée.
	}
	logo : au centre {
		<Insérer>l'image "IMAGES/oiseau.png" avec une largeur de 20 mm
	}
	corps : au centre {
		Résoudre $x^2 - 5x + 6 = 0$ et vérifier les deux solutions.
	}
}
```

**Les pistes**, entre chevrons, disent la place :

| S'écrit   | Signifie                                                    |
| --------- | ----------------------------------------------------------- |
| `<min>`   | au plus juste : la zone prend ce qu'exige son contenu        |
| `<max>`   | le reste de la place, partagé à parts égales entre les `max` |
| `<24 mm>` | une largeur ou une hauteur fixée (`mm`, `cm`)                |

La hauteur d'une ligne est facultative : sans elle, la ligne vaut `<min>`.

**Un nom de zone par case, un point pour une case vide.** Une zone qui occupe plusieurs cases répète son nom — « titre » sur deux colonnes, « corps » sur un carré de deux colonnes et deux lignes. Le point laisse une case vide :

```docdg
<Afficher>une grille avec un écart de 4 mm {
	<max>	<10 mm>	<max>
	<min>	nom	.	date
	<15 cm>	corps	corps	corps

	nom : à gauche { Nom : }
	date : à droite { Date : }
	corps : au centre { ... }
}
```

**Le plan se vérifie.** Une zone doit dessiner un rectangle plein ; une zone décrite mais absente du plan, ou annoncée dans le plan mais jamais décrite, est signalée à l'endroit même de la grille.

**Chaque zone se décrit ensuite** : son nom, un deux-points, son **placement** (`au centre`, `en haut à gauche`, ou le code à deux lettres `mc`, `hg`…), puis ses **attributs** après `avec`, séparés par des virgules, `et` avant le dernier — la même convention que `<Afficher>un cadre` et `<Dresser>un tableau` (règle n°11). Employé seul, `au centre` vaut `mc`, `à gauche` vaut `mg`, `à droite` vaut `md`. Une zone peut ainsi surcharger `une bordure <couleur>` et ajouter `un texte <couleur>, un fond <couleur>`.

**Options de la balise :**

| **Propriété**            | **S'écrit**                          | **Défaut** | **Description**                                                  |
| ------------------------- | --------------------------------------| ---------- | ------------------------------------------------------------------|
| Bordures                   | `des bordures`, une couleur peut suivre | absentes   | Affiche une bordure autour de chaque zone (`des bordures orange`)  |
| Couleur de la bordure      | `une bordure <couleur>`              | `gris`     | Couleur des bordures (par défaut, surchargeable par zone)          |
| Couleur du contenu         | `texte <couleur>`, `fond <couleur>`  | `texte noir, fond blanc` | Couleur du contenu (par défaut, surchargeable par zone) |
| Écart                      | `écart de <N> mm`                    | `3 mm`     | Espacement entre zones                                              |


### **6️⃣ Divisions — Structuration du document**

**Syntaxe :**

```docdg
<tome>Titre du tome
<livre>Titre du livre
<partie>Titre de la partie
<chapitre>Titre du chapitre
<section>Titre principal
<sous-section>Sous-titre
<sous-sous-section>Sous-sous-titre
```

**Table des matières :** `<table des matières>`

Sept niveaux, deux natures. Les trois premiers sont des **divisions majeures** :
chacune prend une page à elle seule. Les quatre autres sont des divisions
courantes insérées dans le texte.

**Toute division est numérotée automatiquement**, comme dans LaTeX. Les cinq options explicites
`num`, `roman`, `Roman`, `alpha`, `Alpha` servent à réaffirmer la numérotation décimale
(`num`) ou à en modifier la forme. Pour supprimer le numéro d'une division, écrire
**`sans numéro`**, par exemple `<section sans numéro>` (équivalent de `\section*{...}`).
Le titre non numéroté conserve son ancre de navigation, mais n'incrémente pas les compteurs.

| Division | Équivalent LaTeX | Par défaut (ou `num`) | Avec `sans numéro` |
|---|---|---|---|
| `tome` | grande division dérivée de `\part` | Tome I | Titre seul |
| `livre` | grande division dérivée de `\chapter` | Livre 1 | Titre seul |
| `partie` | `\part` | Partie I | Titre seul |
| `chapitre` | `\chapter` / `\chapter*` | 1 — Titre | Titre |
| `section` | `\section` / `\section*` | 1.1 — Titre | Titre |
| `sous-section` | `\subsection` / `\subsection*` | 1.1.1 — Titre | Titre |
| `sous-sous-section` | `\subsubsection` / `\subsubsection*` | 1.1.1.1 — Titre | Titre |

```docdg
<chapitre>Analyse
<section>Fonctions
<sous-section>Continuité
<section sans numéro>Exercices complémentaires
```

Les trois premiers titres sont numérotés `1`, `1.1` et `1.1.1` ; le dernier
ne porte aucun numéro. Les formes `sans numéro` et `roman` / `Roman` / `alpha` / `Alpha`
ne peuvent pas se combiner. Le séparateur visible est un tiret, jamais `°)` pour un titre.

Les cinq formes se distinguent ainsi : `num` produit la numérotation hiérarchique
(`1`, `1.2`, `1.2.3`) ; `roman` et `Roman` produisent le rang courant en
chiffres romains (`i`, `ii` et `I`, `II`) ; `alpha` et `Alpha` produisent le
rang courant en lettres (`a`, `b` et `A`, `B`). Le séparateur reste un tiret.
Seules les variantes `Num` et `NUM` sont refusées, car elles ne définissent
aucune nouvelle forme. Les cinq options sont sensibles à la casse (`Alpha`, mais jamais `ALPHA`).

**Aucune division majeure ne remet à zéro celle qui la suit** — c'est la conduite de la classe `book`, où les chapitres se suivent d'une partie à l'autre. Chaque échelle court sur l'ouvrage entier, aucun numéro ne paraît deux fois, et un renvoi n'a jamais à dire dans quelle partie chercher.

Une étiquette posée sur une division se renvoie **par son seul numéro** : `la partie <renvoi>{support}` donne « la partie I », jamais « la partie Partie I ». Le nom appartient à la division, la phrase appartient à l'auteur.

**Exemple :**

```docdg
soit h0 un style défini par <bleu marine gras chapitre Roman>
soit h1 un style défini par <bleu gras section Alpha>

<tome>Ce que la matière imposait

<partie>La longueur qu'un support autorise

<h0>Le volumen

<h1>Une longueur qui ne se discutait pas
```

Une division se déclare aussi bien par un style nommé — `soit p un style défini par <bleu nuit partie>` — que par son mot nu, comme ci-dessus.

---

## **🧱 La mise en colonnes**

Toutes les pages n'ont pas besoin d'être en colonnes, et c'est pourquoi la colonne n'est pas un réglage du document : **un passage se compose en colonnes, entre deux accolades**, et le reste garde la pleine largeur.

```docdg
<Composer>sur 2 colonnes {
	La colonne étroite est la respiration de la page savante : l'œil y saisit
	la ligne entière sans balayer, et la césure y trouve son plein emploi.

	Les colonnes s'équilibrent d'elles-mêmes : on ne dit pas où couper, on dit
	combien de colonnes, et le moteur répartit.
}
```

**D'une à cinq colonnes**, le nombre s'écrit en chiffres, comme partout dans la source — `sur 2 colonnes` ; l'écriture en toutes lettres est refusée avec la forme attendue. Deux pour un article, trois pour un lexique ou une liste de mots courts.

Le corps est du docdg ordinaire : des paragraphes, des listes, des cadres, des formules. **Ce qui suit l'accolade fermante retrouve la pleine largeur** — un tableau large, une frise, une figure se posent donc entre deux passages en colonnes, sans syntaxe d'échappement.

**L'espacement se règle dans le bloc `document {…}`**, et nulle part ailleurs : `espacements: {haut, droite, bas, gauche};` donne le blanc laissé au bord de la page, en millimètres. Ce blanc vaut pour le bord d'une colonne comme pour le bord de la page, si bien que **la gouttière entre deux colonnes est la somme de l'espacement droit et de l'espacement gauche**. Il n'y a pas de mot pour la gouttière — elle se déduit. Sans espacement, les colonnes se touchent ; avec deux valeurs différentes, on obtient la marge d'un cahier, large à gauche et presque nulle à droite :

```docdg
document {
	orientation: paysage;
	marges: {15, 5, 15, 0};
	espacements: {0, 0, 0, 25};
}
```

**Un filet se demande** et se décrit comme tous les traits de docdg — une couleur, un dessin, une épaisseur :

```docdg
<Composer>sur 3 colonnes avec un filet gris clair {
	Trois colonnes conviennent à un lexique : la ligne est brève, l'œil en
	saisit plusieurs d'un seul coup.

	Le filet n'est jamais obligatoire — l'écart suffit le plus souvent —, mais
	il rend service quand la gouttière est étroite.
}
```

**Un passage plus haut qu'une page se poursuit sur la suivante**, en colonnes de même, sans qu'on ait rien à déclarer : à la différence du cadre, qui est insécable tant qu'on ne le déclare pas sécable, le passage en colonnes se coupe toujours — un texte courant n'a aucune raison de rester d'un seul tenant.

`basique.txt` montre la forme (« Le passage en colonnes »), `publication3.txt` la démonstration typographique : un passage de quatre paragraphes qui traverse une page, filet compris. Une colonne accueille tout ce qu'accueille la page, [réglure Seyès comprise](#%EF%B8%8F-lécriture-en-réglure).

---

## **🧾 Les démonstrations**

Une démonstration s'écrit avec le verbe **`<Montrer>`** et lui seul — la règle d'or s'applique ici comme partout : le verbe dans la balise, le raisonnement et l'énoncé en complément, `<Montrer>par récurrence que …` — dans les manuels du supérieur, « Montrons que » écrase toutes les autres annonces. Le raisonnement direct est la forme nue ; les neuf autres se nomment après le verbe, d'un seul nom chacun, parce que **chaque raisonnement s'annonce avant de se dérouler** — une analyse-synthèse non annoncée, par exemple, ressemble à une pétition de principe pour le correcteur pressé.

Le moteur fournit la charpente — l'annonce, les étapes nommées, la conclusion quand la logique l'exige — et vous n'écrivez que les mathématiques. Les clôtures suivent l'usage réel : seules celles qui **font partie du raisonnement** sont produites (la récurrence invoque son principe, l'absurde conclut de la contradiction, la disjonction constate que les cas couvrent tout), et jamais de « ce qui achève la démonstration ».

| Raisonnement | Écriture | Étapes attendues |
|---|---|---|
| directe | `<Montrer>que …` | — |
| contraposée | `<Montrer>par contraposée que …` | `contraposée{…}` |
| absurde | `<Montrer>par l'absurde que …` | `absurde{…}`, et `contradiction{…}` en option |
| récurrence | `<Montrer>par récurrence que …` | `initialisation{…}`, `hérédité{…}` |
| disjonction de cas | `<Montrer>par disjonction de cas que …` | `cas ⟨description⟩ {…}`, répété |
| analyse-synthèse | `<Montrer>par analyse-synthèse que …` | `analyse{…}`, `synthèse{…}` |
| double implication | `<Montrer>par double implication que …` | `directe{…}`, `réciproque{…}` |
| double inclusion | `<Montrer>par double inclusion que …` | `directe{…}`, `réciproque{…}` |
| propriété universelle | `<Montrer>par élément quelconque …` | `soit{…}` |
| tiroirs | `<Montrer>par le principe des tiroirs que …` | `objets{…}`, `tiroirs{…}` |
| existence et unicité | `<Montrer>l'existence et l'unicité de …` | `existence{…}`, `unicité{…}` |

> ⚠️ **Double implication ou double inclusion ?** Deux lettres les séparent, et
> elles ne démontrent pas la même chose.
>
> - La **double implication** démontre une **équivalence entre deux
>   propositions** : « *f* est injective **si et seulement si** son noyau est
>   réduit au vecteur nul ». On prouve une implication, puis sa réciproque.
> - La **double inclusion** démontre une **égalité entre deux ensembles** : « le
>   complémentaire d'une réunion **est** l'intersection des complémentaires ».
>   On prouve *A* ⊂ *B*, puis *B* ⊂ *A*.
>
> Un énoncé en « si et seulement si » ou en « équivaut à » relève de la première.
> docdg le vérifie : écrire `par double inclusion` sur une équivalence est
> refusé, avec le nom du raisonnement qui convient.
>
> **Quel sens est le « direct » ?** Pour « *P* si et seulement si *Q* », le sens
> direct est *P* ⟹ *Q*, et la réciproque *Q* ⟹ *P*. Les étapes portent le nom de
> la **direction**, non celui du rang — `directe{…}` et `réciproque{…}` —, si
> bien qu'inverser les deux temps dans la source inverse aussi les intitulés :
> le document ne peut pas mentir sur ce qu'il démontre.
>
> **Ce que la double implication n'est pas.** Une **chaîne d'équivalences**
> (« *x* ∈ *A* ⟺ … ⟺ *x* ∈ *B* ») ne se coupe pas en deux temps : elle
> s'écrit au fil de la prose, en raisonnement **direct**. Et l'équivalence de
> **trois propositions ou plus** se démontre en cycle — (i) ⟹ (ii) ⟹ (iii) ⟹
> (i) — ce que docdg ne charpente pas encore : écrivez-la en raisonnement
> direct.

**Exemple :**

```docdg
<Montrer>par récurrence que pour tout entier $n$, $somme(k=0, n) k = (n(n+1))/2$ {
	initialisation{
		Pour $n = 0$, les deux membres valent $0$.
	}
	hérédité{
		Soit $n$ un entier pour lequel la propriété est vraie.
		Alors $somme(k=0, n+1) k = (n(n+1))/2 + (n+1) = ((n+1)(n+2))/2$.
	}
}
```

Le moteur annonce « Montrons par récurrence que… », étiquette **Initialisation** et **Hérédité**, et conclut : « La propriété est vraie au premier rang et héréditaire : d'après le principe de récurrence, … ». Une étape oubliée est signalée — `il manque l'étape « initialisation{…} »` — et un raisonnement inconnu liste les formes admises.

Le corps d'une étape est du docdg vivant : prose, mathématiques `$…$`, interpolations `#variable` et commandes du langage s'y composent librement.

### **La preuve logée dans l'énoncé**

Les dix formes valent aussi **à l'intérieur d'un environnement numéroté**, sous le mot **`démonstration`** : la preuve suit son énoncé au lieu d'en être séparée, et le renvoi porte sur le numéro. Le raisonnement se nomme après le mot, exactement comme après le verbe.

```docdg
<Énoncer>le théorème <étiquette>{carre-impair} {
Le carré d'un entier impair est impair.

démonstration par élément quelconque entier impair $n$, $n^2$ est impair {
soit{
$n$ un entier impair, qui s'écrit donc $n = 2k + 1$ avec $k$ entier
}
Son carré vaut $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, qui est impair.
}
}
```

Le mot **`démonstration` seul** suffit lorsque la preuve n'a pas de charpente à nommer : le moteur la compose sous son intitulé, sans annonce ni conclusion — c'est la forme des corollaires immédiats. Et **`démonstration que …`** restitue la propriété à démontrer quand l'énoncé compte plusieurs phrases.

### **Trois parties, trois usages**

Les trois parties de `exemples/demonstration.txt` :

| Partie | Ce qu'elle montre |
|---|---|
| « Démonstrations rédigées par l'auteur » | **l'auteur écrit, le moteur charpente** — les raisonnements écrits à la main, plus la preuve logée dans l'énoncé |
| « Démonstrations automatiques : lycée » | **le moteur démontre seul** au lycée — aucun corps entre accolades |
| « Démonstrations automatiques : supérieur » | **le moteur démontre seul** dans le supérieur — suites, séries, structures algébriques, algèbre linéaire, arithmétique, analyse et topologie |

### **Trois sources, une seule rédaction**

Une démonstration peut venir de trois endroits, et sort toujours dans la même langue :

| Source | Quand | Ce qu'elle apporte |
|---|---|---|
| **Vous** | vous écrivez le corps entre accolades | les mathématiques ; le moteur fournit la charpente |
| **Le calcul formel** (SymPy) | pas de corps, et l'énoncé est calculable | la vérification **et** la rédaction, chaîne d'égalités comprise |
| **La bibliothèque** (`demonstrations.json`) | pas de corps, et l'énoncé y figure | les démonstrations d'idée, que rien ne calcule |

**Sans corps, le moteur démontre lui-même** ce qui est à la portée du calcul formel — comme partout dans le langage, l'absence d'accolades signifie que le moteur fait le travail :

```docdg
<Montrer>par récurrence que pour tout entier $n$, $somme(k=0, n) k = (n(n+1))/2$
<Montrer>par élément quelconque réel $x$, $x^2 + 1 >= 2x$
```

La première vérifie l'initialisation et l'hérédité par le calcul, puis rédige la démonstration complète ; la seconde établit l'inégalité par la forme canonique. Une formule fausse est **refusée avec la raison** — le moteur ne démontre pas un mensonge.

**Ce que le calcul n'atteint pas, la bibliothèque le fournit.** Une idée ne se calcule pas : cent une démonstrations classiques — treize au lycée, vingt-neuf en L1, vingt-cinq en L2, trente-cinq en classes préparatoires — sont écrites une fois et appelées par leur seul énoncé. La base ne contient **que** cela — tout ce qu'une identité ou une inégalité vérifiable démontre relève de SymPy, jamais d'une fiche.

```docdg
<Montrer>que $racine(2)$ est irrationnel
<Montrer>qu'il existe une infinité de nombres premiers
<Montrer>l'existence et l'unicité de la division euclidienne
```

La bibliothèque ne contient **que** ce qu'aucun outil ne sait faire : une idée, une construction, un argument de structure. Tout ce qu'une identité ou une inégalité vérifiable démontre relève de SymPy — deux sources pour un même résultat finiraient par diverger. On y trouve donc l'irrationalité de √2, le théorème de Cantor, la divergence de la série harmonique, la caractérisation d'un sous-groupe ; on n'y trouve ni la formule du binôme ni l'inégalité de Bernoulli, qui se vérifient par le calcul.

L'énoncé est reconnu après normalisation — accents, mathématiques et ponctuation n'y font rien. Un raisonnement précisé dans la balise l'emporte sur celui de la fiche, et un énoncé absent fait proposer les plus proches. La bibliothèque vit dans `transpiler/src/maths/demonstrations.json` et suit les versions du logiciel : chaque fiche porte son identifiant, ses clés, son niveau, son raisonnement et son corps **en docdg**.

<a id="les-actions"></a>

## **✏️ Les actions**

### **`<Soit>` — Poser des hypothèses de départ**

**Rôle :** `<Soit>` déclare un ou plusieurs éléments ou hypothèses d'un coup (points, valeurs, fonctions, champs, systèmes...) *et les affiche* dans le document sous la forme d'un énoncé « Soit ... ». Une déclaration complète avec `soit` en minuscule est exécutée silencieusement, sans rien afficher (voir « Alias et macros »). Une ligne qui n'en respecte pas la syntaxe reste de la prose, sans alerte. C'est le même verbe sous deux formes — la casse suit la règle n°9.

**Syntaxe (plusieurs éléments) :**

```docdg
<Soit>{
	A(2 ; -1,5) un point
	B(-4,1 ; 3,4) un point
}
```

**Syntaxe (un seul élément) :** comme pour `<Tracer>`, le contenu suit directement le chevron fermant sans accolades — celles-ci ne servent qu'à regrouper plusieurs lignes.

```docdg
<Soit>A(2 ; -1,5) un point
```

**Affiche :**

```
Soit A le point de coordonnées (2 ; -1,5).
```

La forme en bloc, elle, affiche un énoncé par ligne :

```
Soit A le point de coordonnées (2 ; -1,5).
Soit B le point de coordonnées (-4,1 ; 3,4).
```

**L'ordre suit l'usage du supérieur : le nom, puis la nature.** « Soit A le point de coordonnées (2 ; 3) », et non « Soit le point A(2 ; 3) ». Au pluriel, la balise ne change pas et la phrase rendue s'accorde — `<Soit>A et B 2 points de coordonnées respectives …` donne « Soient A et B deux points de coordonnées respectives … » : le nombre s'écrit en chiffres dans la source, où il ne dépend d'aucune orthographe, et se rend en toutes lettres. Chaque déclaration est une **phrase**, non une formule affichée — sauf la fonction, qui se compose hors texte comme au tableau, sur deux lignes alignées :

| Déclaration | Rendu |
|---|---|
| `<Soit>f une fonction définie par f(x) = x² − 2` | Soit *f* la fonction définie par *f*(*x*) = *x*² − 2. |
| `<Soit>f une fonction de ℝ dans ℝ définie par f(x) = x² − 2` | Soit *f* : ℝ ⟶ ℝ, puis à la ligne *x* ⟼ *x*² − 2 |
| `<Soit>f et g 2 fonctions définies par f(x) = x² et g(x) = −x²` | Soient *f* et *g* deux fonctions définies par *f*(*x*) = *x*² et *g*(*x*) = −*x*². |
| `<Soit>u(3, -2) un vecteur` | Soit *u⃗* le vecteur de coordonnées (3 ; −2). |
| `<Soit>M une matrice définie par (…)` | Soit *M* la matrice définie par : puis la matrice hors texte |
| `<Soit>s un système défini par {…}` | Soit (*s*) le système : puis le système hors texte |

Le système garde l'ordre inverse : son nom est une étiquette parenthésée, non le nom propre de l'objet.

**Une fonction se déclare comme on l'écrit au tableau, dans l'un de trois registres.** Le nom, puis son type introduit par l'article, sans virgule — « f une fonction » —, puis sa définition ; le registre dit seulement comment les ensembles sont donnés :

| Registre | Écriture | Ensembles | Rendu |
|---|---|---|---|
| Simplifié | `<Soit>t une fonction définie par t(x) = tan(x)` | implicites | la phrase « Soit t la fonction définie par t(x) = tan(x). » |
| Rédigé | `<Soit>f une fonction de ℝ dans ℝ définie par f(x) = x²` | en mots | « Soit f : ℝ ⟶ ℝ », puis « x ⟼ x² » |
| Formel | `<Soit>f : ℝ → ℝ, x ↦ x²` | en symboles | « Soit f : ℝ ⟶ ℝ », puis « x ⟼ x² » |

Sans ensembles écrits, la convention est celle de la fonction de la variable réelle : définie sur son ensemble de définition, à valeurs dans ℝ (ℝ² au départ pour deux variables) ; `<Déterminer>le domaine de t` le calcule. Avec ensembles, la déclaration se compose hors texte, à gauche, comme un tableau à trois colonnes : la variable calée sous l'ensemble de départ, ⟼ sous ⟶, l'image sous l'ensemble d'arrivée. Dans cette déclaration, le lien est toujours « définie par » — DocDG refuse « telle que » et rappelle la forme admise — et le participe s'accorde. Plusieurs fonctions se déclarent ensemble avec leur nombre en chiffres, que docdg contrôle : `<Soit>f et g 2 fonctions définies par f(x) = x² et g(x) = 2x`. Dans DocDG, le mot-clé `<Soit>` reste invariable (« Soit deux droites ») : `<Soient>`, que la langue admet, y est refusé avec la forme corrigée.

Un nom de plusieurs lettres se compose droit, comme `\operatorname`, jusque dans ses appels, si bien qu'une définition récursive reste lisible ; une définition par morceaux prend l'accolade des cas, une ligne « valeur si condition », la dernière « valeur sinon » :

```docdg
<Soit>factorielle une fonction de ℕ dans ℕ définie par
factorielle(n) = {
    1 si n = 0
    n factorielle(n − 1) sinon
}
```

Déclarée par `soit` en minuscule, une fonction devient algorithmique : elle se calcule sans s'afficher (`#{factorielle(5)}` vaut 120), et, typage oblige, elle donne toujours ses ensembles — `soit g une fonction de ℤ dans ℤ définie par g(n) = n + 1` ou `soit g : ℤ → ℤ, n ↦ n + 1` ; le registre simplifié lui est refusé. Les ensembles s'écrivent comme on les lit : `ℝ²*+` donne ℝ avec 2 en exposant et ∗+ en indice, en prose comme entre dollars.

Les points ainsi déclarés peuvent ensuite être repris par `<Tracer>` (voir plus bas) sans qu'il soit nécessaire de redonner leurs coordonnées.

**Les points et les vecteurs, sous deux formes.** Comme toute déclaration, celle d'un point suit l'ordre de l'usage : le nom, puis le type introduit par l'article — ou par le nombre en chiffres quand on en déclare plusieurs —, sans virgule entre eux. Les coordonnées se donnent soit **accolées aux noms**, comme on écrit un vecteur u(1, 0) — la forme courte des énoncés, « Soit A(1, 2), B(−1, 2) et C(−1, −2) trois points » —, soit en fin de phrase, par la **distribution respective** :

```docdg
<Soit>A(1, 2), B(-1, 2) et C(-1, -2) 3 points
<Soit>A, B et C 3 points de coordonnées respectives (1, 2), (-1, 2) et (-1, -2)
```

Au singulier : `<Soit>A(1, 2) un point` ou `<Soit>A un point de coordonnées (1, 2)`. Les vecteurs suivent les mêmes deux formes (`<Soit>u(1, 0, 1) et v(0, 1, 1) 2 vecteurs`). Les autres objets prennent leur lien : `<Soit>u une suite définie par u(0) = 1 et u(n+1) = 2u(n) + 1` (ou `u_0 = 1 et u_(n+1) = 2u_n + 1`), `<Soit>S un système défini par {` … `}`, `<Soit>M une matrice définie par (` … `}` ou, d'une ligne, `<Soit>M une matrice telle que M = ((1, 2), (3, 4))`. Les anciennes tournures (`<Soit>les points A(1, 2)…`, `<Soit>un point A(…)`, `<Soit>la matrice M {`) sont refusées avec la forme attendue.

Les deux phrases posent exactement les trois mêmes points. Deux garde-fous, dits en français : le **compte** annoncé par le nombre doit correspondre au nombre de points décrits, et la distribution respective exige **autant de couples de coordonnées que de noms**, appariés dans l'ordre. La factorisation vaut aussi pour les **fonctions** — une seule phrase les pose toutes :

```docdg
<Soit>f, g et h 3 fonctions définies par f(x) = exp(−x²), g(x) = −x⁴ + 2x² + 1 et h(x) = (x+1)/(x−2)
```

et chacune est enregistrée comme si elle avait été posée seule (tableaux de variations, dérivées, zéros, tracé : tout suit). Les coefficients décimaux s'écrivent à la française (`-4,9t^2 + 20t`) : la virgule décimale, encadrée de chiffres, n'est jamais confondue avec la virgule qui sépare les fonctions. Elle vaut de même pour les **phrases calculantes** — `<Calculer>la dérivée de f, g et h` vaut trois calculs, un par fonction, et de même pour la dérivée seconde, la primitive, les zéros... — et pour le **tracé** : `<Représenter>graphiquement les fonctions f, g et h pour x dans [-2, 2] et y dans [-3, 3]` dessine les trois courbes dans le même repère, chacune avec sa couleur et sa légende. La distribution respective sert aussi au repère (`avec des unités respectives de 2 cm et 0,5 cm`, voir `<Tracer>`) ; son extension aux autres objets (sphères, événements) suivra au fil des versions.

> **Règle de l'article :** indéfini à la déclaration (`<Soit>A(1, 2) un point`), défini à toute reprise ultérieure (`<Tracer>` ou une autre action : `le point A`).

**Le champ de vecteurs.** Pour les classes préparatoires, `<Soit>` sait déclarer un champ :

```docdg
<Soit>F un champ de vecteurs de ℝ³ dans ℝ³ défini par F(x, y, z) = (x², yz, sin(z))
```

qui s'affiche « Soit F le champ de vecteurs de ℝ³ dans ℝ³ défini par F(x, y, z) = (x², yz, sin(z)) ». Comme toute déclaration, le nom vient d'abord, puis le type ; les ensembles s'écrivent comme partout, ℝ³, ℝ²*+. La déclaration est **purement notationnelle** : un champ vectoriel n'a ni courbe ni tableau de variations associables, il n'est donc pas enregistré comme les fonctions scalaires le sont.


### **`<Tracer>` — Dessiner tout type de figure**

**Une seule action pour :** figures géométriques, courbes de fonctions, repères, cercles trigonométriques, solides 3D.

#### **🔺 Figures géométriques planes**

**Formes disponibles :**


| **Forme** | **Syntaxe**         | **Propriétés clés**                              |
| --------- | ------------------- | ------------------------------------------------ |
| Triangle  | `le triangle ABC équilatéral`, `le triangle ABC isocèle en A, de côté 5 cm`, `le triangle ABC rectangle en A, de côté AB 3 et de côté AC 4` | qualificatif accolé, attributs en `de...` ; l'isocèle prend `de côté` pour les deux côtés égaux et `de base` pour le troisième, qui vaut les trois quarts du côté s'il est omis |
| Carré     | `le carré ABCD, de côté 4 cm`        | `de côté N`                                         |
| Rectangle | `le rectangle ABCD, de côté AB 3 et de côté BC 5`    | `de côté AB N`, `de côté BC N`                      |
| Losange   | `le losange ABCD, de côté 4 cm et d'angle 60`      | `de côté N`, `d'angle N`                            |
| Cercle    | `le cercle O, de rayon 3 cm`  | `de centre A`, `de rayon N`, `de diamètre N`          |
| Disque    | `le disque O, de rayon 3 cm, rempli`  | `de centre A`, `de rayon N`, `de diamètre N`, `rempli` (flag) |
| Polygone  | `le polygone ABCD, de centre O et de rayon 3 cm` | `de centre A`, `de rayon N`                                         |


**Propriétés communes :**  
en prose — unité accolée au nombre (`5 cm`), couleur avec `en` (`en bleu`), épaisseur avec `de trait N` (`de trait 0,5 mm`), `avec les marques`, `sans labels` ;  
en clé:valeur (le seul réglage technique restant à ce niveau) — `rotation:N`

**Convention pour les longueurs :** toute propriété de longueur (`côté`, `rayon`, `diamètre`, `AB`, etc.) accepte soit un nombre suivi de son unité **obligatoire** (`5 cm`, `30 mm`), soit le nom d'un segment déjà défini entre deux points existants (ex. `de rayon AB`). Une longueur numérique sans unité n'est acceptée qu'à l'intérieur d'un repère, où elle se lit en graduations (règle n°10).

**Exemples :**

```docdg
<Tracer>le triangle ABC équilatéral, de côté 5 cm, avec les marques
<Tracer>le carré ABCD, de côté 4 cm, avec les marques
<Tracer>le triangle ABC rectangle en A, de côté AB 3 mm et de côté AC 4 mm, avec les marques
```

**Le cercle en détail :**

```docdg
<Tracer>le cercle O, de rayon 3 cm
<Soit>A(0, 0) et B(3, 0) 2 points
<Tracer>le cercle O, de rayon AB
<Tracer>le cercle O, de diamètre 6 cm
<Tracer>le cercle, de centre O et de rayon 4 cm
<Tracer>le cercle, de centre (2, 3) et de rayon 4 cm
<Tracer>le disque O, de rayon 3 cm, rempli
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `<Tracer>le cercle O, de rayon 3 cm` | rayon en cm |
| `<Tracer>le cercle O, de rayon AB` | rayon = longueur du segment AB |
| `<Tracer>le cercle O, de diamètre 6 cm` | via le diamètre plutôt que le rayon |
| `<Tracer>le cercle, de centre O et de rayon 4 cm` | centre nommé, sans coordonnées |
| `<Tracer>le cercle, de centre (2, 3) et de rayon 4 cm` | centre positionné explicitement |


Mêmes options pour `disque` (`de centre A`, `de rayon N` ou `de diamètre N`, `rempli`) et pour `polygone` (`de centre A`, `de rayon N` pour un polygone régulier inscrit).

#### **🧭 Déclarer le repère**

Un repère se déclare comme tout objet, nom puis type : son origine et sa base, sa nature, son espace.

```docdg
<Soit>(O, i, j) un repère orthonormé du plan
<Soit>(O, i, j, k) un repère orthonormé de l'espace
<Soit>(O, i, j) un repère orthogonal du plan
<Soit>(O, i, j) un repère du plan
```

La nature compte, parce que les formules en dépendent. Dans un repère **orthonormé**, ‖u‖² = x² + y². Dans un repère **orthogonal**, les vecteurs de base ont chacun leur longueur, et ‖u‖² = x²‖i‖² + y²‖j‖² : la norme, le produit scalaire, l'angle et le projeté orthogonal se calculent dès que ces longueurs sont déclarées.

```docdg
<Soit>(O, i, j) un repère orthogonal du plan tel que ‖i‖ = 2 et ‖j‖ = 1
<Soit>u(3, 4) un vecteur
<Calculer>la norme de u
```

Le calcul affiché porte les longueurs : ‖u‖ = √(3² × 2² + 4²) = 2√13. Si elles manquent, `<Calculer>la norme de u` est refusé, et le message dit lesquelles déclarer. Dans un repère **quelconque**, les coordonnées ne suffisent pas : il faudrait aussi les angles des vecteurs de base, et le calcul est refusé pour cette raison. Sans repère déclaré, rien ne change : les calculs supposent, comme toujours, un repère orthonormé.

Le repère est un objet du document. Sa déclaration pose aussi son origine comme point et ses vecteurs de base comme vecteurs : après `<Soit>(O, i, j) un repère orthogonal du plan tel que ‖i‖ = 2 et ‖j‖ = 1`, `<Calculer>la norme de i` donne 2 et `<Calculer>le produit scalaire de i et j` donne 0. La distance d'un point à un plan suit les mêmes longueurs. Les figures en héritent : `<Tracer>dans un repère où…` prend les proportions du repère déclaré, et une figure qui demanderait un repère orthonormé alors qu'il est déclaré orthogonal est refusée.

**Vecteur par combinaison.** Un vecteur se pose aussi comme combinaison de vecteurs déjà posés, ceux du repère compris : `<Soit>u un vecteur tel que u = 2i + 3j`, `<Soit>w un vecteur tel que w = 2u − 3v`, ou avec un coefficient nommé, `w = k u`. docdg en calcule les coordonnées, et le vecteur sert ensuite comme tout autre. Un nom qui n'est ni un vecteur ni un nombre est signalé.

**Opérateur.** `soit rg un opérateur` déclare une notation : dans les formules, `rg` est alors composé en droit avec l'espacement d'un opérateur, `$rg(A)$` comme `$rg A$`. Les opérateurs usuels n'ont pas à être déclarés — `rang`, `noyau`, `image`, `trace`, `déterminant`, `dim`, `pgcd`, `card` et leurs voisins sont connus.

**Autres objets nommés.** Une suite explicite et un polynôme se posent comme une fonction et se calculent de même : `<Soit>v une suite définie par v(n) = (n + 1) / (2n + 3)`, puis `#{v(3)}` ; `<Soit>P un polynôme défini par P(X) = X³ − 2X + 1`, puis `#{P(2)}`. Un intervalle et un cercle sont des objets contrôlés — les bornes d'un intervalle se suivent, le centre d'un cercle est un point déjà posé, son rayon est strictement positif — et reçoivent un nom que le moteur résout partout où une commande le cite, quelle que soit la tournure — `sur I`, `dans I`, `l'abscisse appartient à I` — : `<Soit>I un intervalle tel que I = [0, 1]`, puis `<Soit>f une fonction de I dans ℝ définie par f(x) = x²` ; `<Soit>C un cercle de centre A et de rayon 3`, puis `<Tracer>le cercle C`.

#### **📊 Repère orthonormé**

**Syntaxe :** `un repère où l'abscisse appartient à [-5, 5] et l'ordonnée à [-5, 5]`. Le repère est **orthonormé** par défaut : une graduation vaut la même longueur sur les deux axes (1 cm si rien n'est précisé), et l'adjectif `orthonormé` peut se dire explicitement.

**L'unité se règle en prose**, et son unité de longueur (cm ou mm) est obligatoire, comme pour toute mesure (règle n°10) :

- `avec une unité de 1,5 cm` — la même unité sur les deux axes, le repère reste orthonormé ;
- `avec des unités respectives de 2 cm et 0,5 cm` — la première pour l'axe des abscisses, la seconde pour celui des ordonnées (**distribution respective**, règle n°10) : le repère est alors **orthogonal**, et se dit tel.

**Exemples :**

```docdg
<Tracer>dans un repère où l'abscisse appartient à [-5, 5] et l'ordonnée à [-5, 5] {
	le point A(1, 2)
}
<Tracer>dans un repère orthonormé où l'abscisse appartient à [-4, 4] et l'ordonnée à [-3, 3], avec une unité de 1,5 cm {
	le point A(1, 2)
}
<Tracer>dans un repère orthogonal où l'abscisse appartient à [-3, 3] et l'ordonnée à [-3, 3], avec des unités graphiques de 2 cm pour l'axe des abscisses et de 0,5 cm pour l'axe des ordonnées {
	le point A(1, 2)
}
```

Déclarer un repère `orthonormé` avec deux unités distinctes est une contradiction : docdg la refuse et rappelle la forme `orthogonal`. *(L'ancien réglage `unité:N` en clé:valeur, comme les réglages d'affichage `avec le quadrillage`, `avec les axes` et `avec les noms`, n'existent plus : l'unité est une grandeur qui se dit en prose, et les axes gradués sont constitutifs du repère.)*

#### **🎡 Cercle trigonométrique**

**Syntaxe :** `le cercle trigonométrique, de rayon 4 cm`, suivi du réglage d'affichage `avec les valeurs` / `sans valeurs`, et des réglages techniques `pas:N`, `plage:A;B` en clé:valeur.

**Exemple :**

```docdg
<Tracer>le cercle trigonométrique, de rayon 4 cm, avec les valeurs
<Tracer>le cercle trigonométrique, de rayon 3,2 cm, avec les valeurs et un pas de $pi/6$
```

#### **🎲 Solides en 3D**

**Formes :** `le cube`, `le pavé`, `la pyramide`, `le cylindre`, `le cône`, `la sphère`

**Attributs constitutifs (en prose « de... ») :** `d'arête N`, `de côté N;N;N`, `de base N`, `de hauteur N`, `de rayon N`, `de diamètre N`, `d'angle N`, `de coefficient N`

Même convention que pour les figures planes : `arête`, `rayon`, `diamètre`, `hauteur` acceptent une valeur en cm ou le nom d'un segment déjà défini.

> ✅ **Arêtes cachées calculées automatiquement !**

**Exemple :**

```docdg
<Tracer>{
    le solide cube ABCDEFGH, d'arête 3 cm
    le solide pyramide SABCD, de base 3 cm et de hauteur 4 cm
    le solide cylindre, de rayon 1,5 cm et de hauteur 3 cm
    le solide sphère, de centre (0, 0, 0) et de rayon 2 cm
    le solide cône, de rayon 2 cm et de hauteur 5 cm
}
```

#### **📍 Points, droites, demi-droites et segments**

Pour tracer un élément isolé, sans ouvrir un repère complet :

```docdg
<Soit>A(2 ; -1,5) un point
<Placer>le point A
<Placer>un point B(3, 1)
<Placer>les points A, B et C tels que AB = 5 cm, BC = 4 cm et AC = 3 cm
<Tracer>la droite (AB)
<Tracer>la demi-droite [AB)
<Tracer>la demi-droite (AB]
<Tracer>le segment de droite [AB]
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `<Placer>le point A` | A doit avoir été défini au préalable (ex. via <Soit>) |
| `<Placer>un point B(3, 1)` | place B : le déclare et le marque |


**Placer par les distances.** En géométrie, un point se donne rarement par ses
coordonnées : il se construit au compas, à partir de ses distances aux autres.
`<Placer>les points A, B et C tels que AB = 5 cm, BC = 4 cm et AC = 3 cm` pose
les trois points à ces longueurs exactes — le premier à l'origine, le deuxième
sur l'horizontale, les suivants par intersection de deux cercles. Les points
sont déclarés comme par `<Soit>`, donc les figures suivantes peuvent s'y
référer. Trois longueurs incompatibles — un côté plus long que la somme des
deux autres — laissent le triangle introuvable, et docdg le dit.

**Convention pour les droites :** `[` / `]` = point inclus, `(` / `)` = point exclu — la même convention que pour la [droite graduée](#-droite-graduée).

La même prose (`la droite (AB)`, `la demi-droite [AB)`, `le segment de droite [AB]`) fonctionne aussi bien **dans un repère**, dès que les points portent des coordonnées connues (posés par `<Soit>`, ou placés dans le même bloc) : la droite et la demi-droite s'arrêtent alors au bord du repère plutôt qu'à une longueur fixe, et le segment relie exactement les deux points. C'est la même phrase, seul le contexte — avec ou sans repère ouvert — décide de l'échelle.

**Construction avec longueur imposée.** Le geste de base au collège — tracer un segment ou une demi-droite d'une longueur donnée — s'écrit avec la clause `tel que` (ou `telle que`), suivie de la longueur avec son unité :

```docdg
<Tracer>le segment de droite [AB] tel que AB = 4 cm
<Tracer>le segment [CD] tel que CD = 28 mm
<Tracer>la demi-droite (AB] telle que AB = 3,5 cm
```

Le segment est dessiné à l'échelle (1 cm = 1 cm sur le papier), ses extrémités nommées et pointées, la longueur inscrite au-dessus. L'unité (`cm` ou `mm`) est **obligatoire** : `tel que AB = 5` seul est refusé, avec un message qui le rappelle. Sans clause `tel que`, le segment garde une longueur d'affichage par défaut.

#### **📐 Mode analytique**

Pour construire une figure complète dans une partie (ou un cadre) — plusieurs points, droites, courbes, vecteurs liés entre eux — **avec ou sans repère**, on ouvre un bloc `<Tracer>{...}` : tout ce qui se trouve entre les accolades sera dessiné dans le même canevas. Si la première phrase du bloc est **le repère lui-même** — `un repère où l'abscisse appartient à [a, b] et l'ordonnée à [c, d]` — ses bornes fixent le canevas, et tout ce qui suit s'y inscrit ; sans cette phrase, la figure se construit librement, hors de tout repère. Le repère se dit `orthonormé` explicitement si l'on veut le préciser (c'est le défaut) ; le repère `orthogonal` prend des unités distinctes sur les deux axes : `un repère orthogonal où ..., avec des unités respectives de 2 cm et 0,5 cm` (abscisses puis ordonnées).

**Syntaxe :**

```docdg
<Tracer>dans un repère où l'abscisse appartient à [-5, 5] et l'ordonnée à [-5, 5] {
	le point A(-1, 0)
	le point B(2, 3)
	la droite y = 2x + 1
	la droite passant par A et B
	le vecteur u(1, 2)
	le cercle C, de centre (1, -2) et de rayon 1,5
	la région y > x + 1
}
```

**Médiatrice, bissectrice et angle.** Trois constructions de collège s'écrivent dans le repère, en prose ordinaire, à condition que les points concernés y soient posés :

```docdg
<Tracer>dans un repère où l'abscisse appartient à [-5, 5] et l'ordonnée à [-5, 5]{
    un point A(-3, 1)
    un point B(3, -1)
    un point C(2, 4)
    la médiatrice de [AB], en bleu
    la bissectrice de l'angle ABC, avec les marques
    l'angle BAC, en vert
}
```

- **La médiatrice** se dit `la médiatrice de [AB]` — le segment entre crochets, notation française, cohérente avec la droite `(AB)`. Elle se trace comme droite complète, coupée aux bords du repère. `avec les marques` ajoute le codage d'égalité sur les deux moitiés du segment et le petit carré de l'angle droit au milieu.
- **La bissectrice** se dit `la bissectrice de l'angle ABC` — le **sommet est la lettre centrale** (ici `B`), convention géométrique française. Elle se trace comme demi-droite issue du sommet, prolongée jusqu'au bord du repère. `avec les marques` ajoute les deux arcs égaux de part et d'autre.
- **L'angle** seul, `l'angle BAC`, trace la marque d'arc au sommet (lettre centrale) — utile pour désigner un angle sur une figure sans le bissecter. Ne pas confondre avec l'*attribut* `d'angle N` (une mesure, en degrés) du losange ou du parallélogramme.

> Les points posés par un `<Soit>` antérieur — au singulier (`<Soit>A(2, 7) un point`) comme au pluriel factorisé (`<Soit>A(-3, 1), B(3, -1) et C(2, 4) 3 points`) — **persistent** : tout bloc `<Tracer>` qui les nomme les reçoit automatiquement. La médiatrice et la bissectrice sur figure métrique (hors repère, `le triangle ABC...`) restent prévues pour une version ultérieure.

**L'angle sous toutes ses formes.** Au-delà de `l'angle BAC` (trois points, sommet central), le repère accepte :

```docdg
<Tracer>dans un repère où l'abscisse appartient à [-2, 2] et l'ordonnée à [-2, 2]{
    un point O(0, 0)
    un point A(1, 0)
    un point B(0, 1)
    un point C(1, 1)
    l'angle AOB, en bleu et de mesure 90°
    l'angle orienté (OA, OB), en vert
    l'angle entre OA et OC, en rouge
    le vecteur u(1, 0)
    le vecteur v(0, 1)
    l'angle entre le vecteur u et le vecteur v, en orange et de mesure 90°
}
```

- **`de mesure 90°`** pose la mesure en étiquette, sur la direction médiane de l'arc, un peu au-delà. La valeur est reprise telle quelle (`90°`, `pi/3`, `60°`...) — docdg ne vérifie pas qu'elle est exacte : c'est une annotation, pas un calcul.
- **`l'angle orienté (OA, OB)`** — deux demi-droites de même origine, notation française du couple — trace l'arc **fléché** de la première vers la seconde. Les deux origines doivent coïncider, sinon l'erreur le dit.
- **`l'angle entre OA et OC`** est la forme non orientée de la même construction.
- **`le vecteur u(1, 0)`** pose un vecteur libre, tracé depuis l'origine ; **`l'angle entre le vecteur u et le vecteur v`** marque l'arc entre leurs directions, au point de départ du premier. Les deux vecteurs doivent avoir été tracés dans le même bloc.

> **Périmètre du moteur de figures — et feuille de route.** Le moteur de figures est un moteur **plan**. L'angle dièdre entre deux plans, le plan défini par trois points de l'espace, l'angle entre une droite et un plan — toutes les constructions qui exigent une vraie troisième dimension — sont notés pour une version ultérieure dotée d'un moteur 3D (les solides actuels sont des projections câblées, pas un espace calculé). De même, `la droite d, passant par A et B` comme objet *nommé* réutilisable attend le mécanisme d'alias de figures (`soit d une droite telle que d = ...`), prévu avec la persistance des points entre blocs. Cette forme est prospective, non disponible en 3.9.

> **Un seul verbe, une seule prose.** Le mode analytique n'introduit aucune syntaxe nouvelle : c'est un `<Tracer>le repère, ...` ordinaire (règle n°10, article défini, bornes en prose `où l'abscisse appartient à [a, b] et l'ordonnée à [c, d]`) dont le contenu entre accolades énumère les objets à inscrire dans ce repère, chacun à son tour avec sa propre prose. Une ébauche antérieure du langage ouvrait ce mode par un réglage `axes:{...}` en clé:valeur ; mais les bornes décrivent *ce que montre* la figure, au même titre qu'un rayon ou un côté — elles sont donc en prose, et le mot `axes:` n'existe pas. On n'écrit jamais `<Tracer, où l'abscisse ...>` (virgule après un verbe sans objet, incorrecte en français) : le repère est toujours nommé (`le repère`), exactement comme on nomme `le cercle` ou `la fonction`. Le même repère se dit aussi bien `<Représenter>graphiquement le repère, ...` dès que son contenu relève de l'analyse (courbes de fonctions) plutôt que de la géométrie plane — voir l'encadré ci-dessous.

**Le repère est un objet : il accueille des courbes de fonctions.** Une fonction posée par `<Soit>` se trace *dans* un repère qui contient aussi des points, des droites ou des vecteurs — la courbe est un habitant du repère parmi les autres :

```docdg
<Soit>f et g 2 fonctions définies par f(x) = x² − 2 et g(x) = −x² + 3

<Représenter>graphiquement un repère où l'abscisse appartient à [-3, 3] et l'ordonnée à [-4, 4]{
    les courbes des fonctions f et g
    la droite d'équation y = x
    le point A(-2 ; 3,5)
}
```

Chaque courbe reçoit sa couleur et son nom en étiquette. Trois proses équivalentes pour la courbe : `la fonction f`, `la courbe de la fonction f`, et au pluriel factorisé `les courbes des fonctions f et g` (ou `les fonctions f et g`). La droite se dit par son équation, `la droite d'équation y = ...`, avec n'importe quelle expression affine au second membre : `y = 2x + 1`, `y = 3 − x/2`, `y = (x + 1)/2`. Une ligne refusée dans le bloc (`y = 2*x + 1`, `y = 2 × x + 1`) est signalée avec sa forme attendue, et la figure n'est pas tracée tant qu'elle n'est pas corrigée. Le second membre se lit sur son écriture, jamais sur quelques valeurs : `y = x(x − 1)`, `y = x/x` ou `y = (x² − 1)/(x − 1)` ne sont pas des droites et sont refusés à leur ligne. Une région se donne par une inégalité, large ou stricte (`la région y ⩾ 2x`, `la région y < 3 − x`) : elle se découpe exactement dans le repère, bord plein pour une inégalité large, pointillé pour une stricte. Un point du plan a deux coordonnées ; `A(1, 2, 3)` y est refusé. Un point garde ses coordonnées décimales, séparées par le point-virgule : `le point A(2 ; 1,5)`. La fenêtre et les unités viennent du repère englobant — la courbe n'en redit rien.

**La forme académique du repère.** Les énoncés du secondaire et du supérieur nomment le repère et détaillent chaque axe ; docdg les lit tels quels :

```docdg
<Représenter>graphiquement dans un repère orthogonal (O, i, j) pour x ∈ [-3, 3] et y ∈ [-9, 9] avec des unités graphiques de 1,5 cm pour l'axe des abscisses et de 0,5 cm pour l'axe des ordonnées{
    les courbes des fonctions f et g
    la droite d'équation y = x
    le point A(-2 ; 3,5)
}
```

- **`<Représenter>graphiquement ...`** est le verbe de l'**analyse** : fonction, courbe, diagramme en escalier d'une suite, statistique (voir plus loin) — la représentation d'un concept abstrait, avec ou sans repère explicite. `<Tracer>` reste le verbe de la **géométrie**, plane ou dans l'espace : triangle, cercle, droite, polygone, médiatrice, bissectrice, solide — le tracé concret d'une figure, **même posée dans un repère** (un point, une droite ou une médiatrice entre coordonnées se trace, elle ne se représente pas graphiquement). Les deux verbes peuvent ouvrir le même mode analytique et les mêmes blocs ; seul le contenu — fonction ou figure — décide lequel s'emploie. Une figure mixte (une droite tracée à côté d'une courbe, par exemple) se range du côté de son objet principal.

| Domaine | Verbe | Exemples |
| --- | --- | --- |
| Analyse | `<Représenter>graphiquement` | fonctions, courbes, diagrammes en escalier, statistiques |
| Géométrie plane | `<Tracer>` | triangles, cercles, droites, polygones, médiatrices |
| Géométrie dans l'espace | `<Tracer>` | cubes, pyramides, sphères |
| Probabilités | `<Construire>` | arbres de probabilités |
| Algèbre linéaire | `<Afficher>` | matrices, tableaux |

- **`dans un repère ...`** : le `dans` de la tournure académique se lit naturellement après le verbe.
- **`(O, i, j)`** nomme le repère, comme au tableau — la notation est acceptée et consommée ; elle n'ajoute rien au tracé (l'origine s'appelle toujours O).
- **`pour x ∈ [a, b] et y ∈ [c, d]`** — qui se dit aussi `pour x appartient à [a, b] et y à [c, d]` — est l'équivalent de `où l'abscisse appartient à ... et l'ordonnée à ...` — les deux tournures se valent.
- **`avec des unités graphiques de 1,5 cm pour l'axe des abscisses et de 0,5 cm pour l'axe des ordonnées`** est la forme longue, chaque axe nommé en toutes lettres, de `avec des unités respectives de 1,5 cm et 0,5 cm` — l'ordre des axes peut être inversé, les valeurs se remettent d'elles-mêmes dans le bon ordre.

---

<a id="les-saisies-interactives"></a>

## **🖊️ Les saisies interactives**

**La grande nouveauté de docdg 2.0** : un document docdg peut poser des questions au lecteur, et se construire avec ses réponses. C'est ce qu'aucun document figé — LaTeX, Typst, PDF statique — ne peut faire : puisque docdg compose lui-même son rendu, le document devient **vivant**.

### La balise `<Saisir>`

Une saisie se déclare comme une définition ordinaire : le type à sa place habituelle, à gauche du signe égal, et la balise ne porte que la question entre accolades.

```docdg
soit prénom une chaîne de caractères telle que prénom = <Saisir>{Quel est le prénom de l'élève ?}
soit âge ∈ ℤ tel que âge = <Saisir>{Quel est son âge ?}
soit taille ∈ 𝔻 tel que taille = <Saisir>{Quelle est sa taille, en mètres ?}
soit fraction ∈ ℚ tel que fraction = <Saisir>{Quelle fraction (ex. 1/3) ?}
soit mesure ∈ ℝ tel que mesure = <Saisir>{Quel réel (ex. racine(2)) ?}
soit affixe ∈ ℂ tel que affixe = <Saisir>{Quel complexe (ex. 1 + 2i) ?}
soit marié ∈ 𝔹 tel que marié = <Saisir>{Est-il marié ?}
soit initiale un caractère tel que initiale = <Saisir>{Quelle est sa lettre préférée ?}
```

Le type s'écrit là où tout type s'écrit — la saisie ne fait aucune exception à la règle. Neuf types simples se saisissent : **un entier naturel** (positif ou nul), **un entier**, **un décimal** (écrit avec **la virgule**, jamais le point — `1,65`), **un rationnel** (par exemple `1/3`), **un réel** (par exemple `racine(2)`), **un complexe** (par exemple `1 + 2i`), **un booléen**, élément de 𝔹 = {vrai ; faux} (réponse `vrai`, `faux`, `oui`, `non`, `1` ou `0`), **un caractère** (une seule lettre — un type propre à la saisie : la valeur obtenue est une chaîne de caractères), **une chaîne de caractères** (non vide). Un entier, un décimal, un rationnel ou un réel se restreint aussi à une partie usuelle — `soit h ∈ ℝ*₊ tel que h = <Saisir>{Une hauteur, en mètres}` n'admet qu'une réponse strictement positive, et `ℤ*`, `ℝ₊`, `ℝ₋`, `ℝ*` de même. Les nombres sont évalués et vérifiés par le même moteur de typage exact que les déclarations ordinaires : une valeur irrationnelle n'est pas admise comme rationnelle et un complexe non réel n'est pas admis comme réel. Le type se déclare avec la variable, et non dans la balise. Une déclaration algorithmique de saisie sans type, ou dont la syntaxe n'est pas reconnue, reste du texte sans avertissement et sans poser la question. Une déclaration reconnue dont le type n'est pas directement saisissable — une liste ou une matrice — conserve un diagnostic sur ce type.

### Aucune saisie ne bloque

**Le document s'affiche en entier dès l'ouverture.** Chaque champ sans réponse part d'une **valeur provisoire**, écrite en gris, choisie dans son type et dans son domaine : 1 quand il l'admet, sinon la valeur admise la plus proche, `…` pour une chaîne ou un caractère, `oui` pour 𝔹. Une réponse validée, elle, s'écrit en bleu ; le PDF exporté reprend exactement ce que montre l'écran, gris et bleu compris.

**La valeur provisoire n'engendre pas d'erreur.** Si un calcul qui dépend d'un champ sans réponse échoue — une division par zéro, une racine d'un négatif, un logarithme hors de son domaine, une table ou une requête refusée —, docdg essaie d'autres valeurs du domaine, dans un ordre fixe, en recomposant le document avec le moteur lui-même, au plus huit fois. Il garde la première combinaison qui fait disparaître ces erreurs sans en créer d'autres. La recherche est déterministe : à l'ouverture, le même document reçoit les mêmes valeurs provisoires sur toutes les machines ; pendant la frappe, une valeur retenue est gardée tant qu'elle convient, pour ne pas sauter à chaque touche ; et la recherche ne touche jamais une réponse donnée par le lecteur. Une erreur qui ne dépend d'aucun champ, ou que nulle valeur admise ne lève, reste signalée à sa ligne.

```docdg
soit x ∈ ℝ ∖ {1} tel que x = <Saisir>{Valeur de x :}
Résultat : #{1/(x − 2)}
```

Ici 1 est écarté par le domaine déclaré et 2 par le dénominateur : le champ part de 3 et le résultat s'affiche aussitôt.

**Les champs se remplissent l'un après l'autre.** À l'ouverture, le premier champ sans réponse prend le focus et la vue s'y place. Une première saisie part d'un champ **vide**, qui ne rappelle que le type attendu (« un réel ») : la valeur provisoire reste dans la page, en gris, mais n'est pas proposée comme réponse. **Entrée** valide la réponse tapée et passe au champ suivant, dans l'ordre du document ; Entrée sur un champ vide répond « Une réponse est attendue. » ; **Échap** conserve le champ en attente et son contenu. Une réponse refusée — vide, du mauvais type, hors du domaine, ou qui ferait naître une erreur dans la suite (`x = 2` quand le document calcule `1/(x − 2)`) — garde le champ ouvert, et la raison s'écrit en rouge **dans la page, sur la ligne qui suit le champ** : le texte en dessous se décale, rien n'est recouvert. L'ancienne valeur reste en vigueur, et le message disparaît après correction. Un changement de mode conserve la saisie en cours.

Après le parcours, chaque valeur reste dans la page. **Cliquer dessus ouvre un champ à sa place** — ou, pour une saisie qui le demande, son contrôle (voir plus bas) : la valeur courante y est déjà, sélectionnée ; Entrée valide la nouvelle, qui met à jour tout ce qui en dépend, tandis que le reste du document demeure affiché et que la vue ne bouge pas ; Échap referme le champ sans rien changer.

### Le domaine d'une variable réelle

Une variable réelle se déclare dans **ℝ privé d'un ensemble fini de points**, dans un **intervalle**, borné ou non, ou dans une **réunion d'intervalles**, comme au tableau. Ces écritures valent pour une déclaration ordinaire comme pour une saisie simple.

```docdg
soit x ∈ ℝ ∖ {1} tel que x = 2
soit y ∈ ]−∞, −5[ tel que y = −6
soit z ∈ ]−3, −2[ ∪ ]2, 3[ tel que z = 2,5
soit t ∈ ]0, π[ tel que t = 1
soit u ∈ [0, 1/3] tel que u = 1/4
x ← 3
```

Les bornes et les points retirés sont des réels exacts : entiers, décimaux, fractions, π, e, racines. Une borne infinie reste exclue — `]−∞, −5[`, `[0, +∞[`. **Le domaine suit la variable pendant toute sa vie** : il est vérifié à la déclaration, à chaque saisie et à chaque réaffectation. Après les lignes ci-dessus, `x ← 1` est refusé à sa ligne : « x ← 1 — 1 n'appartient pas à ℝ ∖ {1} ». Le séparateur suit la règle commune : la virgule entre des bornes entières ou symboliques, le point-virgule dès qu'une borne est décimale, `]0,5 ; 1,5[`.

Dans un champ, `<Saisir>{…}`, l'intervalle `[a, b]` désigne les **réels** de a à b ; un intervalle d'entiers s'écrit `⟦a, b⟧`. Un curseur, une liste déroulante ou des boutons d'option parcourent l'intervalle de cran en cran, selon `par pas de` (1 par défaut).

### Les réponses sont des valeurs comme les autres

Une saisie s'affiche avec `#nom` et entre dans les calculs comme n'importe quelle variable :

```docdg
soit prénom une chaîne de caractères telle que prénom = "Iris"
soit âge ∈ ℕ tel que âge = 9
soit taille ∈ 𝔻 tel que taille = 1,32
soit a ∈ ℕ tel que a = 3
#prénom a #âge ans et mesure #taille m, soit #{100 taille} cm.
<Tracer>le cube d'arête #a cm
```

Une réponse booléenne s'affiche telle que le lecteur l'a donnée — `oui`, `Vrai`, `1`… — et vaut 1 ou 0 dans les conditions ; un booléen déclaré dans la source s'affiche `vrai` ou `faux` ; les descriptions de balises interpolent aussi les `#`, si bien qu'un solide, un calcul ou une figure peuvent dépendre d'une réponse du lecteur.

### L'alternative : le bloc et la ligne

L'alternative existe sous deux formes. Les exemples suivants fixent les réponses pour pouvoir être exécutés séparément. **Le bloc**, pour dérouler du contenu :

```docdg
soit marié ∈ 𝔹 tel que marié = vrai
si marié {
	Il est marié.
} sinon {
	Il n'est pas marié.
}
```

**La ligne**, pour produire une valeur — du texte ou un nombre :

```docdg
soit marié ∈ 𝔹 tel que marié = vrai
soit âge ∈ ℕ tel que âge = 17
soit statut une chaîne de caractères telle que statut = si marié { "marié" } sinon { "célibataire" }
soit tarif ∈ ℕ tel que tarif = si âge est strictement inférieur à 18 { 5 } sinon { 9 }
```

La condition s'écrit nue (`si marié` — vrai si non nul), avec `vaut vrai` / `vaut faux`, ou avec tout comparateur du langage : `vaut`, `moins de`, `plus de`, `au moins`, `au plus`, `différent de`. Une valeur produite en ligne se comporte comme les autres : `#statut` l'affiche, `#{2 tarif}` la calcule.

### Le domaine d'une saisie et son contrôle

Une saisie peut déclarer son **domaine** — un intervalle, un ensemble fini ou 𝔹 — et dire, en prose, le **contrôle** par lequel le lecteur répond. Une liste déroulante et des boutons d'option présentent les éléments d'un ensemble fini dans l'ordre où il est écrit, la règle de présentation de tous les ensembles de docdg ; une question à valeur dans 𝔹 propose `oui`, puis `non` :

```docdg
soit n ∈ ⟦1, 12⟧ tel que n = <Saisir>avec un curseur {Combien de lignes ?}
soit b ∈ [−5, 5] tel que b = <Saisir>{Coefficient b ?}
soit loi ∈ {"binomiale", "de Poisson"} tel que loi = <Saisir>avec une liste déroulante {Quelle loi ?}
soit corrigé ∈ 𝔹 tel que corrigé = <Saisir>avec des boutons d'option {Afficher le corrigé ?}
```

**Le domaine dit les valeurs admises.** Une réponse qui en sort est refusée par un message précis — « « 0,3 » n'est pas un cran de [−3, 3] par pas de 0,5. », « « 25 » n'est pas dans ⟦1, 20⟧. », « « uniforme » n'est pas un élément de {"binomiale", "de Poisson"}. » —, et la question reste posée. `par pas de 0,5` fixe les crans d'un intervalle ; sans lui, le pas est une unité du dernier chiffre des bornes : `[0,0 ; 2,0]` avance de 0,1, `[−5, 5]` de 1. Les valeurs sont des décimaux exacts.

**Le contrôle se dit après `<Saisir>`, avant la question**, comme tout attribut en prose : `avec`, l'article, le nom.

| Écriture | Contrôle | Domaine |
|---|---|---|
| `<Saisir>{…}` | champ | tout domaine, 𝔹 compris |
| `<Saisir>avec un curseur {…}` | curseur, de cran en cran | intervalle borné, `[a, b]` ou `⟦a, b⟧` |
| `<Saisir>avec une liste déroulante {…}` | liste déroulante | domaine fini d'au plus 200 valeurs : ensemble, 𝔹, intervalle borné |
| `<Saisir>avec des boutons d'option {…}` | boutons d'option | domaine fini d'au plus 10 valeurs |

Un contrôle qui ne convient pas à son domaine est refusé à sa ligne, avec la forme attendue : un curseur sur un ensemble de chaînes, une liste déroulante sur ℕ, un contrôle sans domaine déclaré par `∈`.

**Aucun contrôle ne bloque.** Un champ, `<Saisir>{…}`, part d'une valeur provisoire (voir plus haut). Sans choix mémorisé, une liste déroulante, des boutons d'option ou un curseur partent de la **première valeur de leur domaine** — le premier élément de l'ensemble dans l'ordre où il est écrit, la borne inférieure de l'intervalle, `oui` pour 𝔹 —, si bien que tout le document s'affiche dès l'ouverture, comme un tableau de bord. Pour qu'un contrôle parte d'une autre valeur, on l'écrit en tête de l'ensemble : `{"Toutes", "Occitanie", …}`. `par défaut` est refusé à sa ligne : la valeur de départ se lit dans le domaine.

**La réponse se change sur place.** Un clic sur la valeur en bleu rouvre son champ, ou son contrôle par-dessus la page : la liste déroulante se déplie à la valeur même, le curseur et les boutons d'option s'ouvrent juste dessous. Le tableau, la courbe, la requête ou le corrigé qui dépendent de la réponse suivent aussitôt, sans rien valider — au curseur, en temps réel pendant qu'on le fait glisser, ou au relâchement quand le document est long à composer. Un choix referme la liste ou les boutons ; relâcher le curseur le referme et ne laisse que la valeur retenue ; Échap referme sans rien changer. La source n'est jamais touchée, la mise en page ne bouge pas, et le PDF exporté reprend les valeurs affichées.

**La réponse est une variable comme les autres.** Elle s'emploie dans `#a`, `#{2a}`, `si corrigé { … }`, `selon la valeur de loi { … }`, `pour k ∈ ⟦1, n⟧ { … }`, dans une requête (`WHERE note >= :seuil`, paramètre lié et non texte recopié, voir **Un paramètre reçoit une variable du document**) et jusque dans une définition, `<Soit>f : ℝ → ℝ, x ↦ #a x² + #b`, où le coefficient s'écrit sous sa forme usuelle : $-x^2 + 4$ pour $a = −1$ et $b = 4$, $x^2 - 2$ pour $a = 1$ et $b = −2$, le terme nul disparaissant. Chaque faute de domaine est dite à sa ligne : intervalle vide, bornes décimales dans `⟦ ⟧`, pas nul, chaîne sans guillemets, élément répété, ensemble mêlant nombres et chaînes, `par pas de` hors d'un intervalle borné. [basique.txt](exemples/basique.txt) et [analyse.txt](exemples/analyse.txt) montrent le champ et les domaines réels ; [tableau-de-bord.txt](exemples/tableau-de-bord.txt) s'affiche en entier dès l'ouverture, filtres compris.

### Les tirages

`aléatoire(a, b)`, les simulations et le bootstrap tirent au hasard. **Les tirages changent à chaque ouverture du document et restent les mêmes tant qu'il est ouvert** : taper dans la source, répondre à une question ou changer `corrigé` ne refait pas les tirages, si bien que le corrigé est celui des exercices affichés. Le bouton **Nouveau tirage**, dans le ruban Document, en tire d'autres sans rouvrir le fichier. Le PDF reproduit les tirages affichés.

Pour reproduire exactement un tirage, d'une ouverture et d'une machine à l'autre, l'auteur écrit une graine : `graine: 41;` dans le bloc `document`, pour tout le document, ou `avec la graine 42` à la fin d'une simulation, pour elle seule. Une simulation dit toujours la graine qu'elle a employée : la recopier dans la commande reproduit le tirage affiché.

---

## **🎨 Les styles et la mise en forme**

### **🎨 Styles en ligne**


| **Style**           | **Résultat**      |
| ------------------- | ----------------- |
| `gras`              | **gras**          |
| `italique`          | *italique*        |
| `souligné`          | ++souligné++      |
| `barré`             | ~~barré~~         |
| `sans empattements` | sans empattements |
| `petites capitales` | Petites Capitales |


**Combinaison :** `<gras italique rouge>{texte}` ou `<g i s>{texte}`

### **🎨 Couleurs et tailles**

**Couleurs :** `rouge`, `bleu foncé`, `vert forêt` — les 148 noms français listés dans la [référence des couleurs](#-référence-des-couleurs-148-disponibles), avec leurs accords. Dans une balise de style, **la couleur nue est celle du texte**, et `fond <couleur>` celle du fond : `<gris clair>` écrit en gris clair, `<fond gris clair>` pose un fond gris clair. Un style nommé les combine — `soit correction un style défini par <fond gris clair>`.

**Filet de sécurité — teinte absente de la palette française :** les 148 noms français couvrent l'intégralité de la palette CSS usuelle ; il ne devrait donc jamais être nécessaire d'en sortir. Aucun exemple de ce guide n'utilise de nom anglais — docdg se lit et s'écrit intégralement en français.

**Tailles :** `12 pt`, `14 pt`

**Polices :** `<ARIAL>`, `<TIMES NEW ROMAN 12 pt>` — Georgia, Times New Roman et Arial voyagent avec le document et s'affichent à l'identique sur toutes les machines ; tout autre nom est cherché sur le système qui compose.

### **📏 Alignements**

**Horizontal :** `à gauche`, `au centre`, `à droite`, `justifié`

**Vertical (dans cellules) :** `hg`, `hc`, `hd`, `mg`, `mc`, `md`, `bg`, `bc`, `bd` (alias en toutes lettres : voir [Les objets - le tableau](#2%EF%B8%8F%E2%83%A3-dresserun-tableau--tableaux-simplifiés))

### **📄 Tabulations et sauts**


L'alinéa s'écrit par une **tabulation en tête de ligne** — une tabulation, un
alinéa ; deux tabulations, deux alinéas. Le saut de ligne s'écrit par une
**ligne vide**. Ni l'un ni l'autre n'ont de balise : le source dit l'espace
comme il dit le texte.

| **Balise**        | **Description**              |
| ----------------- | ---------------------------- |
| `<page suivante>` | Saut de page                 |


### **📌 Exposants et indices**

```docdg
x<exposant>{2}
y<indice>{1}
H<indice>{2}O
x<exposant 4 mm>{2}
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `x<exposant>{2}` | x² (décalage par défaut de la classe) |
| `y<indice>{1}` | y₁ |
| `H<indice>{2}O` | H₂O |
| `x<exposant 4 mm>{2}` | x² avec exposant relevé de 4 mm (mesure explicite) |


> **Nombre collé ou séparé ?** Deux familles, deux conventions, une seule logique. Quand le nombre **compte des objets** (une multiplicité), il est **collé** au mot : `<4 colonnes>` (voir « Fusion de cellules »). Quand le nombre est une **mesure** avec une unité (mm), il est **séparé** et porte son unité : `<exposant 4 mm>`. Sans nombre, `<exposant>` et `<indice>` prennent le décalage par défaut fixé par l'option de classe `décalage` — c'est la forme courante, le nombre n'étant utile que pour un ajustement ponctuel.

### **📎 `<note>` — Notes de bas de page**

Une note de bas de page s'insère au fil du texte avec la balise `<note>` suivie de son contenu entre accolades. L'appel de note (le petit numéro en exposant) se place exactement là où figure la balise ; le texte de la note descend automatiquement en bas de la page, numéroté en continu :

```docdg
Selon Bourdieu<note>{BOURDIEU Pierre, La distinction : critique sociale
du jugement, Paris, Éditions de Minuit, 1979}, les habitus structurent
les pratiques.
```

Trois points d'usage, hérités de la typographie française :

- **Placement de la balise :** collée au mot qu'elle annote, *avant* la ponctuation (`...Bourdieu<note>{...},` et non `...Bourdieu,<note>{...}`) — c'est la convention française de l'appel de note.
- **Contenu :** tout ce que le corps du texte accepte est admis dans la note — styles (`<italique>`), mathématiques (`$...$`), calculs (`#{...}`). Une référence bibliographique s'écrit naturellement : NOM Prénom, *Titre*, Ville, Éditeur, année.
- **Longueur :** une note tient sur son accolade, même répartie sur plusieurs lignes du fichier source (l'accolade fermante marque la fin, comme partout ailleurs — règle n°2).

> **Pourquoi `<note>` et pas « note de bas de page » en toutes lettres ?** Le mot seul suffit : il n'existe qu'une sorte de note dans un document scolaire, et la brièveté compte pour une balise appelée au fil de la phrase. La marge (`marginpar`) et les notes de fin de document, plus rares, ne sont pas retenues.

### **🔖 Alias et macros avec `soit`**

> **Reconnaissance des instructions :**
>
> - `soit` (minuscule) ouvre une déclaration **si la ligne complète en respecte la syntaxe** ; la déclaration est alors exécutée sans s'afficher.
>   Exemple conforme : `soit x ∈ ℤ tel que x = 5`. `soit x = 5` reste du texte sans alerte et ne crée pas `x`.
> - `<Soit>` (majuscule) : **Action-phrase** qui affiche un énoncé dans le PDF.
>   Exemple : `<Soit>A(1, 2) un point`
>
> Cette distinction suit la **règle n°9** : seules les actions-phrases (qui s’écrivent comme des phrases françaises) commencent par une majuscule.

**Mauvaise et bonne pratiques**

À éviter : « Soit » en majuscule pour une déclaration technique. Cette ligne n'est pas une instruction ; elle s'imprime telle quelle dans le PDF :
```text
Soit titre = <gras 18 pt au centre>
```

Pour déclarer un style, écrire une déclaration complète en minuscule ; pour afficher un énoncé, utiliser la balise d'action `<Soit>` :
```docdg
soit titre un style défini par <gras 18 pt au centre>
<Soit>A(2, 3) un point
```

**La minuscule ne suffit pas à reconnaître une instruction.** En tête de ligne, `soit`, `pour`, `si`, `sinon`, `tant que`, `faire` et `selon la valeur de` ne sont exécutés que si leur construction complète respecte la grammaire. Sinon, la ligne reste affichée comme du texte ordinaire, sans avertissement et sans effet sur les variables. Ainsi `soit $x = 2$ ou $x = -2$.`, `pour cette raison, le résultat est vrai.` et `selon la valeur de $x$, le signe change.` sont des phrases. « Soit $x$ un réel positif. » avec une majuscule reste aussi du texte. Au milieu d'une phrase, « soit » garde son sens de « ou bien ».

**Le diagnostic se place à l'utilisation d'une variable.** Après une ligne mal formée telle que `soit n = 12`, `#n` demande une valeur qui n'a pas été déclarée : le message explique que la déclaration est absente ou ne respecte pas la syntaxe de DocDG. Il apparaît à l'endroit de cette utilisation ; le reste du document est composé. Les symboles d'une formule, comme `$n$` ou `$x_{n}$`, sont des notations mathématiques libres. Une instruction reconnue reste soumise aux contrôles de valeur, de type et de calcul.

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `Soit titre = <gras 18 pt au centre>` | Texte affiché ; aucune déclaration de style |
| `<Soit>A(2, 3) un point` | → Correct : action-phrase |


**Définir un style :**

```docdg
soit titre un style défini par <bleu marine gras 18 pt au centre>
soit important un style défini par <gras souligné rouge>
```

**Variables numériques :**

```docdg
soit pi ∈ 𝔻 tel que pi = 3,141 59
soit rayon ∈ ℕ tel que rayon = 5
soit aire ∈ ℝ tel que aire = pi rayon^2
L'aire vaut #aire cm².
```

**Macros avec paramètres :**

```docdg
soit bonjour{nom} = Bonjour #nom !
soit carre{x} = #{x^2}

<bonjour{Jean}>
<carre{5}>
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `<bonjour{Jean}>` | → Bonjour Jean ! |
| `<carre{5}>` | → 25 |


**Exemple complet** — les trois premières lignes déclarent sans rien afficher (`soit`, mot-clé technique) ; les deux dernières sont des actions-phrases, qui s'affichent dans le PDF. docdg n'a pas de commentaire : toute ligne qui n'est pas une instruction s'imprime.
```docdg
soit titre un style défini par <gras 18 pt au centre>
soit pi ∈ 𝔻 tel que pi = 3,141 59
soit bonjour{nom} = Bonjour #nom !

<Soit>A(2, 3) un point
<Tracer>le cercle, de centre A et de rayon 5 cm
```

### **🔁 Structures de contrôle**

> **💡 Les deux branches s'accordent en nature.** Dans `soit statut une chaîne de caractères telle que statut = si marié { "marié" } sinon { "célibataire" }`, la variable est une chaîne de caractères : chaque branche en est une, et s'écrit donc entre guillemets, comme toute valeur de ce type — un mot nu serait pris pour une variable, et il est refusé avec la forme corrigée. Deux branches numériques donnent un nombre, calculable comme les autres.


**Boucles `pour` :**

```docdg
pour n ∈ ⟦1, 5⟧ {
  <gras>Exercice #n
}
```

**La variable de parcours dit son domaine**, comme au tableau : `pour k ∈ ⟦1, 10⟧` parcourt l'intervalle d'entiers, bornes incluses.

```docdg
pour k ∈ ⟦1, 10⟧ {
  #k
}
```

Ce programme affiche les dix valeurs de 1 à 10. Le domaine porte le type : `⟦1, 10⟧` donne un entier naturel, `⟦-2, 2⟧` un entier, `[0, 2] par pas de 0,25` un décimal, et `pour x ∈ v` prend le type des éléments de `v`. La forme non typée `pour k de ... à ...` et l'écriture à deux-points `pour k: un entier naturel de 1 à 3` sont refusées. Un **ensemble écrit sur place** se parcourt aussi : `pour k ∈ {1, 3, 5}` donne à `k` le plus petit type de la hiérarchie numérique ℕ ⊂ ℤ ⊂ 𝔻 ⊂ ℚ ⊂ ℝ capable de représenter exactement toutes les valeurs — ℕ ici, qui contient 0, ℤ pour `{-1, 2}`, 𝔻 pour `{0,5 ; 1}`, ℚ pour `{1/3, 2}` —, et `pour jour ∈ {"lundi", "mardi"}` une chaîne de caractères. Une chaîne s'écrit **entre guillemets** : un mot nu serait pris pour une variable, il est refusé avec la forme corrigée. Un ensemble **n'a pas d'élément répété** : `{1, 3, 3, 5}` est refusé, et l'on parcourt des répétitions en déclarant une liste, puis en la parcourant. L'ordre d'écriture est une convention de parcours, non une propriété de l'ensemble. Les éléments ont tous la même nature, des nombres ou des chaînes ; écrit sur place, un ensemble vide, des éléments mêlés ou composés sont refusés, avec la forme attendue — un ensemble déclaré, `soit E un ensemble d'entiers tel que E = ∅`, se parcourt même vide. Un paramètre de fonction se parcourt de même, selon son type déclaré.

**Les deux bornes sont incluses** : `pour n ∈ ⟦1, 5⟧` parcourt 1, 2, 3, 4 **et** 5 (cinq passages), exactement comme on le lirait à voix haute. Contrairement à la plupart des langages de programmation (où une borne « à N » exclut souvent N), docdg ne demande pas à un professeur de compter « il faut mettre 6 pour aller jusqu'à 5 » — la phrase française fait foi.

```docdg
soit noms une liste de chaînes de caractères telle que noms = ("chat.png", "chien.png")
pour f ∈ noms {
  <Insérer>l'image "IMAGES/#f" avec une largeur de 20 mm
}
```

**Le pas** se règle en prose, à la suite du domaine : `par pas de p`. Les bornes et le pas acceptent les **décimaux**, virgule française comprise :

```docdg
pour i ∈ 𝔻, allant de 0,5 à 2,5 par pas de 0,5 {
  Valeur : #i
}
```

**Le booléen s'écrit en quatre mots.** `vrai` et `oui` d'un côté, `faux` et `non` de l'autre, la casse étant indifférente : `Oui`, `NON` et `Faux` sont lus comme leurs minuscules. Une question fermée posée à l'élève se répond donc comme on la lit.

```docdg
soit inscrit ∈ 𝔹 tel que inscrit = <Saisir>{L'élève est-il inscrit ?}
```

**Boucles `répéter … fois` :** quand le rang n'a pas à paraître, la répétition se dit comme en Logo — un nombre de tours, rien d'autre. Aucune variable de boucle n'est introduite, donc aucune à nommer ni à ignorer.

```docdg
répéter 4 fois {
  <Tracer>le segment [AB] tel que AB = 3 cm
}
```

Le nombre de tours accepte une expression : `répéter n fois`, `répéter 2k fois`. Le mot-clé est à l'infinitif, comme tous les verbes du langage : `répète` est refusé, avec la ligne corrigée. Les boucles s'imbriquent. Écrire « il faut répéter l'exercice trois fois » dans une phrase ne déclenche rien : la structure ne se reconnaît qu'à l'accolade ouvrante qui la suit sur la même ligne.

**Boucles `tant que` :** la condition est vérifiée **avant** chaque passage. L'accolade ouvre le bloc, comme après `si` et `pour` ; `tant que n < 3 faire {`, la forme du pseudo-code français, est admis comme variante et lu de même — en tête de ligne, `faire {` ouvre la boucle à test final, ci-dessous.

```docdg
soit n ∈ ℕ tel que n = 0
tant que n < 3 {
  Passage numéro #n
  n ← n + 1
}
```

**Boucles `faire ... tant que` :** le corps s'exécute **au moins une fois**, la condition est vérifiée **après** chaque passage.

```docdg
soit n ∈ ℕ tel que n = 0
faire {
  Passage numéro #n
  n ← n + 1
} tant que n < 3
```

**Boucles `répéter … jusqu'à ce que` :** l'écriture du pseudo-code français. Le corps s'exécute au moins une fois, et la boucle s'arrête dès que la condition devient **vraie** : c'est `faire … tant que` avec la condition contraire : `répéter … jusqu'à ce que c` continue tant que c est faux, `faire … tant que c` tant que c est vrai. Les deux s'écrivent partout où une boucle est admise, dans le document comme dans un corps de fonction ; on choisit celle qui se lit le mieux.

```docdg
soit n ∈ ℕ tel que n = 0
répéter {
  n ← n + 1
} jusqu'à ce que n = 3
```

> **Compteurs et portées.** `soit` **déclare**, une fois ; `n ← n + 1` **réaffecte** un nom déjà posé, et c'est ce qui fait avancer la boucle. Le répéter à chaque tour n'apprendrait rien. La flèche rend cette écriture sûre deux fois : `←` ne se confond avec rien d'autre dans une phrase, et le nom doit déjà exister. Un nom posé pour la première fois *à l'intérieur* d'un bloc, lui, reste local au bloc (règle des portées, plus bas) : ce qu'on pose en tête sert partout, ce qu'on pose dans un tiroir reste dans le tiroir.

> **Minuscule ou majuscule.** La majuscule initiale marque la classe **là où une classe est attendue** : après un deux-points et devant la parenthèse d'instanciation — `soit c un Carré tel que c = Carré("c", 3)`. Partout ailleurs elle ne dit rien de particulier, et `A` nomme une matrice comme au tableau noir. Un nom de variable identique à une primitive — `somme`, `min`, `max`, `trier`, `longueur` — est en revanche refusé : une fonction que vous écrivez remplace la primitive du même nom, ce qui est voulu ; une variable ne ferait que la masquer, en silence.

**Conditions `si` :**

```docdg
soit note ∈ ℤ tel que note = 15

si note >= 10 {
  <vert gras>Admis !
} sinon {
  <rouge gras>Échoué.
}
```

Les comparateurs s'écrivent comme au tableau, par leur symbole ou en toutes lettres, au choix ; la version en toutes lettres reste toujours disponible :

| Symbole | En toutes lettres | Symbole | En toutes lettres |
| ------- | ----------------- | ------- | ----------------- |
| `⩾` | `est supérieur ou égal à`, `au moins` | `⩽` | `est inférieur ou égal à`, `au plus` |
| `>` | `est strictement supérieur à`, `plus de` | `<` | `est strictement inférieur à`, `moins de` |
| `=` | `est égal à`, `vaut` | `≠` | `est différent de`, `différent de` |

**« Supérieur à » se précise.** Selon les conventions, « x est supérieur à y » se lit x ⩾ y — l'usage de nombreux cours de mathématiques, où « positif » comprend 0 — ou x > y — celui d'autres cours, dès la première année d'université, et des langages de programmation. Les écritures `est supérieur à` et `est inférieur à`, sans « strictement » ni « ou égal », sont donc refusées : le message donne les deux lectures, `est strictement supérieur à` et `est supérieur ou égal à`, et docdg ne choisit pas à votre place ; le mode Corrige les laisse telles quelles.

`⩾` et `⩽` sont les signes de la typographie française ; `≥` et `≤` en sont la variante typographique, et `>=` et `<=` la transcription au clavier — comme `pi` pour `π` ou `ℳ_(2,3)` pour `ℳ₂,₃`. Une transcription n'est pas une seconde écriture : elle se lit et s'affiche comme le signe qu'elle transcrit. Les graphies de l'informatique `==` et `!=` n'existent pas : l'égalité s'écrit `=`, la différence `≠`, et le refus donne la ligne corrigée.

**L'appartenance, l'inclusion et la vacuité se disent aussi comme au tableau.** `x ∈ v` et `x ∉ v` — en toutes lettres `x appartient à v` et `x n'appartient pas à v` — testent un élément dans un intervalle `[a, b]`, un ensemble, une liste, une pile, une file, une chaîne de caractères ou parmi les clés d'un dictionnaire ; `n ∈ ℕ` teste l'appartenance d'un nombre à l'un des ensembles de nombres. `A ⊂ B` teste l'inclusion. `v est vide` et `v n'est pas vide` s'appliquent à tout conteneur et à une chaîne de caractères ; la forme fonctionnelle `est vide(v)` est refusée, avec la ligne corrigée. Une écriture, et le type de la structure choisit l'opération :

| `x ∈ S` où S est… | l'opération |
|---|---|
| un intervalle `[a, b]`, `]a, b[` | l'appartenance de x à l'intervalle, dans le respect de ses bornes ouvertes ou fermées |
| ℕ, ℤ, 𝔻, ℚ, ℝ, ℂ | l'appartenance de x à l'ensemble de nombres, sur sa valeur exacte |
| un ensemble | l'appartenance mathématique |
| une liste, une pile, une file | la présence d'un élément égal à x |
| une chaîne de caractères | la présence de x, caractère ou sous-chaîne |
| un dictionnaire | la présence de la **clé** x, et non d'une valeur |

Une structure qui ne s'y prête pas — un nombre, une matrice — est refusée, et le diagnostic énumère les six cas.

```docdg
soit attente une file d'entiers telle que attente = (4, 8)
tant que attente n'est pas vide {
	attente ← défiler(attente)
}
si 8 ∉ attente {
	La file est épuisée.
}
```

```docdg
soit note ∈ ℤ tel que note = 15
si note au moins 10 {
  <vert gras>Admis !
}
```

**Choisir parmi plusieurs cas : `selon la valeur de`.** Quand une même valeur se compare à plusieurs cas, `selon la valeur de` remplace la cascade de `si`. Un cas est une valeur isolée, plusieurs valeurs séparées par des virgules, un intervalle — fermé `[4, 10]`, demi-ouvert `]10, 20]` ou `[0, 10[`, ouvert `]0, 1[` — ou une combinaison par `ou` ; le premier cas compatible est retenu, et `sinon` reste facultatif.

**Une déclaration calculée choisit aussi sa valeur.** `selon la valeur de` et `si … sinon …` se placent à droite du signe égal, avec les mêmes cas, et s'enchaînent par `sinon si` ou s'imbriquent à toute profondeur ; seule la branche retenue est évaluée, les autres étant vérifiées contre le type déclaré.

```docdg
soit note ∈ ℤ tel que note = 15
soit période ∈ {"année entière", "1er semestre", "2d semestre"} tel que période = <Saisir>avec une liste déroulante {Période ?}
soit début ∈ ℕ tel que début = selon la valeur de période {
	"2d semestre" { 7 }
	sinon { 1 }
}
soit fin ∈ ℕ tel que fin = si période = "1er semestre" { 6 } sinon { 12 }
soit mention une chaîne de caractères telle que mention = si note ⩾ 16 { "très bien" } sinon si note ⩾ 14 { "bien" } sinon { "sans mention" }
```

```docdg
soit note ∈ ℤ tel que note = 15
selon la valeur de note {
	0 { <rouge gras>Nulle. }
	1, 2, 3 { Faible. }
	[4, 10] { Moyenne. }
	]10, 20] { <vert gras>Bonne. }
	sinon { La note est hors barème. }
}
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `si note au moins 10 {` | strictement équivalent à : si note >= 10 |


Les conditions se **combinent** avec les connecteurs du français, `et`, `ou` et `non`, ou avec leurs symboles `∧`, `∨` et `¬`, et s'enchaînent avec `sinon si` — seule la première branche vraie est retenue :

```docdg
soit note ∈ ℤ tel que note = 12
soit rattrapage ∈ ℤ tel que rattrapage = 8

si note >= 10 et rattrapage >= 10 {
  <vert gras>Admis sans réserve.
} sinon si note >= 10 ou rattrapage >= 12 {
  <orange gras>Admis de justesse.
} sinon {
  <rouge gras>Échoué.
}
```

### **➗ Calculs dans le texte : `#{...}`**

**Fonctions disponibles :**

- Algébriques : `abs(x)`, `racine(x)`, `min(a, b)`, `max(a, b)`, `pgcd(a, b)`, `ppcm(a, b)`
- Exponentielles : `exp(x)`, `ln(x)`, `log(x)` (décimal)
- Trigonométriques, en radians : `sin(x)`, `cos(x)`, `tan(x)`
- Arrondi : `arrondi(x)` à l'unité, `arrondi(x, d)` au rang `d`, `défaut(x)` et `excès(x)` à l'entier inférieur et supérieur
- Constantes : `π` (au clavier `pi`) et `e` — une variable déclarée `e` l'emporte sur la constante dans toute sa portée ; la constante y reste accessible par `exp(1)`, qui est aussi l'écriture de sa valeur exacte

Un réel qui n'est pas rationnel garde sa forme exacte : `#{2π}` s'écrit 2π, `#{racine(2) + 1}` s'écrit racine(2) + 1 ; `arrondi` en donne une valeur approchée.

**Exemples :**

```docdg
Le carré de 5 vaut #{5^2}.
La racine de 16 vaut #{racine(16)}.
La valeur de π est environ #{arrondi(π, 4)}.
```

### **∑ Le calcul reprend l'écriture des formules**

Un document a trois couches : la prose (`<Calculer>la moyenne de…`), la formule (`$…$`, ce qui s'affiche) et le calcul (`soit`, `si`, `pour`, `#{…}`, ce qui s'évalue). **Une écriture calculable est celle de la formule** : on n'apprend pas une écriture pour afficher et une autre pour calculer. Les notations suivantes se calculent dans `#{…}`, dans une condition et dans la valeur d'une déclaration ou d'une fonction, exactement — une somme de fractions reste une fraction.

| Notion | Écriture | En toutes lettres | Résultat |
|---|---|---|---|
| somme, produit indexés | `∑(k = 1, n) k²`, `∏(k = 1, n) k`, `∑(k ∈ E) k` | `la somme des k² pour k de 1 à n`, `le produit des k pour k ∈ E` ; au clavier `somme(k = 1, n)`, `produit(…)` | un nombre |
| pour tout | `∀ x ∈ E, P(x)` | `pour tout x ∈ E, P(x)` | vrai ou faux |
| il existe | `∃ x ∈ E, P(x)`, `∃! x ∈ E, P(x)` | `il existe x ∈ E tel que P(x)`, `il existe un unique x ∈ E tel que P(x)` | vrai ou faux |
| implication, équivalence | `P ⇒ Q`, `P ⇔ Q` | `P implique Q`, `P équivaut à Q`, `P si et seulement si Q` ; au clavier `=>`, `<=>` | vrai ou faux |
| divisibilité | `a ∣ b`, `a ∤ b` | `a divise b`, `a ne divise pas b` | vrai ou faux |
| congruence | `a ≡ b [n]` | `a congru à b modulo n` ; `a ≡ b (mod n)` admis | vrai ou faux |
| partie entière | `⌊x⌋`, `⌈x⌉` | `la partie entière de x`, `partie entière(x)`, `partie entière par excès(x)` | un entier |
| ensemble en compréhension | `{x ∈ E \| x > 1}`, `{x² \| x ∈ E}` | `{x ∈ E tel que x > 1}`, `{x² pour x ∈ E}` | un ensemble |

Le terme général d'une somme s'arrête au premier `+` ou `−` qui la suit, comme au tableau : `∑(k = 1, n) k² + 1` ajoute 1 à la somme ; `∑(k = 1, n) (2k + 1)` somme des nombres impairs. La propriété d'un quantificateur, elle, va jusqu'au bout de l'expression ou jusqu'à la parenthèse qui le referme : `(∀ x ∈ E, x > 0) ⇒ n > 7`.

**Un domaine fini.** Un quantificateur, une somme ou une compréhension parcourent un ensemble, une liste ou un intervalle d'entiers `⟦a, b⟧`. Sur un ensemble infini, le calcul est refusé et le dit : « ∀ x ∈ ℝ ne se calcule pas : le domaine est infini ». Dans une formule `$…$`, ces notations s'affichent sans restriction.

```docdg
soit E ⊂ ℤ tel que E = {−3, −1, 2, 5}
soit est_premier : ℕ → 𝔹, n ↦ n ≥ 2 et ∀ d ∈ ⟦2, n − 1⟧, d ∤ n
soit P ⊂ ℕ tel que P = {p ∈ ⟦2, 30⟧ | est_premier(p)}
La somme des carrés jusqu'à 10 vaut #{∑(k = 1, 10) k²}. Tous les carrés des éléments de E dépassent 1 : #{∀ x ∈ E, x² ≥ 1}.
Les nombres premiers jusqu'à 30 : #P, au nombre de #{cardinal de P}. ⌊17/5⌋ vaut #{⌊17/5⌋}.
```

**Les parties usuelles comme domaines.** `ℕ*`, `ℤ*`, `ℝ₊`, `ℝ₋`, `ℝ*`, `ℝ*₊`, `ℝ*₋` (et leurs analogues sur 𝔻 et ℚ) déclarent une variable dont la valeur est contrôlée — `soit h ∈ ℝ*₊ tel que h = 0` est refusé — et restreignent de même une saisie : `soit h ∈ ℝ*₊ tel que h = <Saisir>{Une hauteur, en mètres}` n'admet qu'une réponse strictement positive.

### **🎲 Suites et variables aléatoires**

**Une suite récurrente** se déclare comme au tableau, avec ses indices ou au clavier, et ses termes se lisent dans le calcul, exactement.

| Écriture | Au clavier | Lecture d'un terme |
|---|---|---|
| `<Soit>(uₙ) une suite définie par u₀ = 1 et uₙ₊₁ = 2uₙ + 1` | `<Soit>(u_n) une suite définie par u_0 = 1 et u_(n+1) = 2u_n + 1` | `#{u₁₀}`, `#{u(10)}`, `#{u_(k+1)}` |
| `<Soit>u une suite définie par u(0) = 1 et u(n+1) = 2u(n) + 1` | — | `#{u(10)}` |

Le rang commence où le premier terme le fixe : avec `v₁ = 2`, la suite commence au rang 1, et `#{v(0)}` est refusé avec ce motif. Une relation qui remonte de plusieurs rangs — une récurrence forte, `F(n+2) = F(n+1) + F(n)` — demande autant de termes initiaux consécutifs.

**Une variable aléatoire** se déclare par sa loi ; `soit` la pose sans l'afficher, `<Soit>` l'affiche.

| Loi | Écriture | En toutes lettres |
|---|---|---|
| Bernoulli, binomiale | `X ∼ ℬ(p)`, `X ∼ ℬ(n, p)` | `X une variable aléatoire qui suit la loi binomiale de paramètres 20 et 0,3` |
| géométrique | `X ∼ 𝒢(p)` | `… la loi géométrique de paramètre 1/6` |
| Poisson | `X ∼ 𝒫(λ)` | `… la loi de Poisson de paramètre 2` |
| uniforme | `X ∼ 𝒰(⟦a, b⟧)`, `X ∼ 𝒰([a, b])` | `… la loi uniforme sur ⟦1, 6⟧` |
| normale | `X ∼ 𝒩(μ, σ²)` | `… la loi normale de paramètres 0 et 1`, `la loi normale centrée réduite` |
| exponentielle | `X ∼ ℰ(λ)` | `… la loi exponentielle de paramètre 2` |

Le second paramètre de 𝒩 est la variance, comme en France. La loi géométrique compte le rang du premier succès : elle porte sur ℕ\*, `P(G = 0) = 0` et `P(G = 1) = p`. Les paramètres se tiennent dans leur domaine : une probabilité dans [0, 1] — `ℬ(n, 0)` et `ℬ(n, 1)` sont des lois certaines —, λ et σ² strictement positifs, `𝒢(p)` avec p > 0 ; `𝒩(0, 0)` ou `𝒫(0)` sont refusés, le message nommant le paramètre fautif. `suivant la loi ℬ(10, 1/2)`, l'écriture du rendu, se lit comme `∼ ℬ(10, 1/2)`. `~` s'accepte au clavier pour `∼`, et les lettres droites `B`, `G`, `P`, `N`, `E`, `U` pour les lettres rondes. Le point-virgule de `ℬ(20 ; 0,3)` vient du décimal 0,3 ; un paramètre nommé garde la virgule, `ℬ(20, p)`.

Dans le calcul : `P(X = k)`, `P(X ≤ k)`, `P(X > k)`, `P(a < X ≤ b)`, `P(X ≠ k)`, `E(X)`, `V(X)`, `σ(X)`, et `l'espérance de X`, `la variance de X`, `l'écart-type de X`, `la probabilité que X ≥ 3`. Une loi discrète à paramètres rationnels rend une valeur exacte ; une loi à densité, la loi de Poisson, un écart-type irrationnel ou un décimal trop long rendent une valeur approchée à la précision du document — quatre décimales par défaut, et les chiffres significatifs d'une probabilité minuscule : `P(N ≥ 9)` vaut 0,000 000 000 000 000 000 112 9 pour N ∼ 𝒩(0, 1), et non 0 — une valeur inférieure à 10⁻⁵ s'écrit en notation scientifique, car les queues se calculent par la fonction de survie et non par différence avec 1. Le résultat approché s'écrit précédé de `≈` dans la phrase, comme dans l'exemple ci-dessous. La loi binomiale reste exacte jusqu'à 5 000 épreuves ; au-delà, elle est approchée par sommation logarithmique, sans perte des queues.

```docdg
<Soit>X ∼ ℬ(20 ; 0,3)
soit G une variable aléatoire qui suit la loi géométrique de paramètre 1/6
P(X = 3) ≈ #{P(X = 3)}, E(X) = #{E(X)}, σ(X) ≈ #{σ(X)} ; P(G = 2) = #{P(G = 2)}.
```

---

## **🧮 Le langage algorithmique**

**Ce chapitre décrit le langage exécuté par le document lui-même** : ce qu'on déclare, ce qu'on range, ce qu'on nomme et ce qu'on répète. Il couvre le programme de NSI du lycée et l'informatique commune des classes préparatoires. Les structures de contrôle sont décrites plus haut, dans [Structures de contrôle](#-structures-de-contrôle) ; ce chapitre part de là.

### **🧭 Une notion, une écriture canonique**

Les langages de programmation ne s'accordent ni sur leurs mots ni sur leurs signes : la liste s'écrit `[a, b]` en Python et `[a; b]` en OCaml ; le reste se dit `%` en Python et en C, `mod` en OCaml ; l'égalité se teste par `==` en Python et en C, par `=` en OCaml ; les positions partent de 0 en Python, en OCaml et en C, de 1 en Scilab et en Julia. L'élève qui passe de l'un à l'autre réapprend des conventions, et non des notions. La notation mathématique, elle, est **commune** : l'enseignant de mathématiques et l'enseignant d'informatique écrivent au tableau la même famille finie, le même ensemble, la même appartenance. docdg la prend pour **base de son vocabulaire et de sa syntaxe**.

**Chaque notion a une écriture canonique, et une seule** : c'est celle que docdg écrit partout — le bandeau, les exemples, les manuels, les messages, les lignes corrigées. Elle se choisit par trois règles :

1. **Une notion qui existe en mathématiques s'écrit sous sa forme mathématique** : la famille `(a, b, c)`, l'ensemble `{a, b}` et `∅`, l'appartenance `∈`, la réunion `∪`, le produit par juxtaposition, l'intervalle d'entiers `⟦1, n⟧`. Le **type déclaré** en fixe la lecture algorithmique : la même famille `(3, 5)` est une liste ou un couple selon qu'on a déclaré `une liste d'entiers` ou `ℤ²` — écrit aussi `ℤ × ℤ`, le même ensemble.
2. **Une notion qui n'existe qu'en algorithmique garde sa forme algorithmique** : l'affectation `←`, la valeur renvoyée par `renvoyer`, le reste `%`, les boucles `tant que` et `répéter`, les tranches `v[1 à 3]` ; les positions partent de 1, comme au tableau, ou de 0 quand l'entête le déclare (`indice: 0;`).
3. **Chaque notion garde sa version en toutes lettres** : `reste de a par b`, `non`, `et`, `ou`, `appartient à`, `différent de`, `cardinal de E`, `un vecteur de 4 réels`.

**Les variantes admises.** Le lecteur admet aussi, **sans message**, les variantes d'usage du tableau qui réunissent quatre conditions : un usage attesté dans le supérieur (C1), aucune ambiguïté (C2), aucun conflit avec une notation française (C3), et pas une graphie de programmeur (C4). `si c alors {`, `pour k ∈ ⟦1, n⟧ faire {` et `tant que c faire {` se lisent comme `si c {`, `pour k ∈ ⟦1, n⟧ {` et `tant que c {` ; `retourner x` comme `renvoyer x` ; `card(E)` comme `cardinal de E` ; `A[i][j]` comme `A[i, j]` ; `a ≡ b (mod n)` et `a congru à b modulo n` comme `a ≡ b [n]`. Une matrice du calcul s'écrit aussi entre crochets, `A = [[1, 2], [3, 4]]`, et garde ses crochets au rendu ; `soit (x, y) ∈ ℝ² tel que (x, y) = u` délie un vecteur comme `soit x, y ∈ ℝ tels que (x, y) = u`. Toute autre graphie est **refusée** : elle est signalée à sa ligne, qui n'est pas exécutée, et le message donne la forme attendue — `==`, `!=`, `**`, `2 * k`, `2 × k`, `17 mod 5`, `[12, 15, 9]` pour une liste. Le [guide](GUIDE_UTILISATEUR.md#une-notion-une-écriture-canonique) détaille les quatre conditions.

**Aucune variante de norme.** La ponctuation des nombres et leur groupement n'ont pas de variante (règle n°8 de [La syntaxe](#-la-syntaxe)) : `A[i ; j]`, `[0 ; 5]`, `2.5` et un groupement fautif comme `3,14 159` sont refusés avec leur forme corrigée, `(1,5,2)` et `12 34` avec leurs deux lectures ; un nombre écrit d'un bloc, `1234567`, est admis et se compose groupé. Le seul piège qui reste est la famille d'un seul décimal : une liste de décimaux écrite `(2,5)` contient le seul nombre 2,5 ; le [guide](GUIDE_UTILISATEUR.md#la-ponctuation-des-nombres) l'explique.

**Trois couches, une seule écriture.** Un document mêle la prose (`<Calculer>la moyenne de…`), la formule (`$…$`, qui s'affiche) et le calcul (`soit`, `si`, `pour`, `#{…}`, qui s'évalue). Une écriture calculable est celle de la formule : `∑`, `∀`, `∃`, `⇒`, la congruence, la divisibilité, les suites et les probabilités se calculent avec leur écriture du tableau ([Le calcul reprend l'écriture des formules](#-le-calcul-reprend-lécriture-des-formules)).

Une notion n'a donc qu'**une** forme canonique, plus sa lecture en toutes lettres et les variantes admises. Seul le type déclaré change le sens d'une écriture, jamais le texte qui l'entoure : `+` additionne deux vecteurs et concatène deux listes. Là où le type ne suffit pas à trancher, docdg refuse et dit pourquoi, plutôt que de choisir une lecture en silence : `S + (x)` sur une liste en est l'exemple.

**ℤ² et ℤ × ℤ, un seul ensemble.** Comme en mathématiques, Eⁿ abrège E × … × E : `ℤ²` et `ℤ × ℤ`, `ℝ³` et `ℝ² × ℝ` désignent le même ensemble, partout — déclaration, paramètre, valeur renvoyée. Ses éléments s'additionnent, se multiplient par un nombre et par une matrice ; docdg identifie 𝕂ⁿ à ℳₙ,₁(𝕂), comme en algèbre linéaire, et les affiche en colonne. Un produit de facteurs distincts, `ℤ × ℚ` ou `ℤ × une chaîne de caractères`, désigne des **p-uplets**, des membres de natures différentes, affichés `(3, 1/2)`. Une fonction reçoit toujours **un** élément de son ensemble de départ : dans `(a, b) ↦ a + b`, les parenthèses délient cet élément en ses membres, comme le motif `(q, r) = divise(17, 5)` ; l'appel `f(3, 5)` est l'écriture usuelle de f((3, 5)), et `f(u)` reçoit tout aussi bien un élément déclaré. `divise : ℤ × ℤ → ℤ × ℤ` et `divise : ℤ² → ℤ²` sont la même signature.

| Notion | docdg | En toutes lettres |
|---|---|---|
| liste (famille finie) | `(a, b, c)`, `()` | `une liste d'entiers` |
| ensemble | `{a, b}`, `∅` | `un ensemble d'entiers` |
| p-uplet | `(a, b)` | `ℤ × ℝ` |
| dictionnaire | `{"a": 1}` | `un dictionnaire de chaînes de caractères et d'entiers` |
| affectation | `←` | |
| égalité, différence | `=`, `≠` | `différent de` |
| produit | `2k`, `a × b` | |
| puissance | `n²`, `2^10` | |
| reste | `%` | `reste de a par b` |
| quotient entier | `quotient(a, b)` | `quotient de a par b` |
| pgcd, ppcm | `pgcd(a, b)`, `ppcm(a, b)` | `pgcd de a et b` |
| connecteurs | `¬`, `∧`, `∨` | `non`, `et`, `ou` |
| appartenance | `x ∈ E`, `x ∉ E` | `appartient à` |
| réunion, intersection, différence | `∪`, `∩`, `∖` | |
| nombre d'éléments | `cardinal de E`, `longueur(v)` | |
| structure vide | `v est vide` | |

Le guide compare ces écritures à celles de Python, d'OCaml, de C, de Scilab et de Julia : [Ce que docdg écrit autrement](GUIDE_UTILISATEUR.md#ce-que-docdg-écrit-autrement).

```docdg
soit notes une liste de décimaux telle que notes = (12 ; 15,5 ; 9)
soit pairs un ensemble d'entiers tel que pairs = {2, 4, 6}
soit c ∈ ℤ × ℤ tel que c = (3, 5)
soit u ∈ ℤ² tel que u = (3, 5)
#{notes + (8, 10)}      #{pairs ∪ {8}}      #{c + u}      #{2u}
```

La concaténation `notes + (8, 10)` donne une liste de cinq notes ; `c + u` et `2u`, le couple `(6, 10)` ; `c` se lit par son rang, `c[1]`. L'écriture `S + (x)`, qu'un mathématicien lit S + x, est refusée sur une liste : un élément s'ajoute par `ajouter(S, x)`.

### **🔢 Les types**

Le type se dit comme au tableau noir. Pour les nombres, c'est l'appartenance à un ensemble qui le porte : `soit n ∈ ℕ tel que n = 7`, `soit x ∈ ℝ tel que x = racine(2)` — sept ensembles s'écrivent ainsi, ℕ, ℤ, 𝔻, ℚ, ℝ, ℂ et 𝔹. Leurs parties usuelles aussi : `ℕ*`, `ℤ*`, `ℚ*`, `ℝ*` excluent 0, `ℝ₊` et `ℝ₋` gardent les nombres positifs ou négatifs, `ℝ*₊` et `ℝ*₋` les strictement positifs ou négatifs — `soit n ∈ ℕ* tel que n = 3`, `soit x ∈ ℝ*₊ tel que x = 0,5`. La restriction est contrôlée comme le type : `soit n ∈ ℕ* tel que n = 0` est refusé, « 0 n'appartient pas à ℕ* : il faut un nombre non nul », et elle vaut aussi dans une signature, `soit inverse : ℝ*₊ → ℝ*₊, x ↦ 1/x`. Pour tout autre type, le nom du type se lit en toutes lettres, à la suite du nom et sans virgule, et **porte toujours son article** : `soit v un vecteur de 4 réels tel que v = …`, `soit s une chaîne de caractères telle que s = "été"` — `tel`, `telle`, `tels` ou `telles` s'accordent avec lui. Un style se déclare par `défini par` : `soit h0 un style défini par <bleu marine gras chapitre num>`. L'article n'est pas un ornement — c'est la règle du langage tout entier, celle qui vaut déjà pour l'objet d'une balise (`<Afficher>un cadre`, jamais `<cadre>`) et pour la prose de `<Soit>`. Un nom sans article sonne faux en français, et docdg se veut le plus proche possible de la langue. Plusieurs nombres se posent d'un trait : `soit a, b ∈ ℤ tels que (a, b) = (3, -5)`, et plusieurs conteneurs de même type de même façon : `soit u, v des vecteurs de 2 rationnels tels que u = (1, 2) et v = (3, 4)`. Le mot-clé algorithmique `soit` est invariable dans DocDG. Une phrase commençant par `soient` reste de la prose. L'ancienne écriture à deux-points, `soit prix: un entier = 150`, ne constitue pas une déclaration reconnue : elle est affichée sans alerte et ne crée pas `prix`.

Le type n'est pas décoratif : il est vérifié à la déclaration, à chaque réaffectation et à la sortie d'une boucle, et l'erreur nomme la variable fautive.

**Le type est obligatoire : l'ensemble pour un nombre, l'article pour tout type dit en toutes lettres.** Toute variable déclare son type à sa naissance — valeurs, conteneurs, styles, résultats de saisie, indices de boucle, paramètres et types de retour. `soit prix = 150` ne déclare rien — aucun type n'est dit ; la forme correcte est `soit prix ∈ ℤ tel que prix = 150`. `soit s, chaîne de caractères, telle que …` ne constitue pas non plus une déclaration : l'article fait partie du type dit en toutes lettres (`soit s une chaîne de caractères telle que …`). L'écriture antérieure `soit prix: un entier = 150` reste également du texte. Ces lignes n'émettent aucun avertissement ; l'erreur n'apparaît que si l'on utilise ensuite un nom sans déclaration valide.

**Aucune variable nommée n'échappe au typage**, y compris un dictionnaire ou une liste de données déclarés sur plusieurs lignes : ils se déclarent avec un type explicite. Les composants paramétrés comme `soit exo{n} = ...` sont des **gabarits textuels**, et non des variables de valeur ; leur statut lexical spécifique ne justifie aucune déclaration de valeur non typée. Toute nouvelle forme de macro produisant une valeur devra elle aussi être typée. Voir le [contrat de typage](docs/TYPAGE_OBLIGATOIRE.md) pour les points du moteur restant à aligner.

**Une réaffectation ne redit ni `soit` ni le type** : ils ont été posés à la déclaration. Elle s'écrit avec la flèche d'affectation des manuels d'algorithmique : après `soit prix ∈ ℤ tel que prix = 150`, on écrit `prix ← 180`. Écrire une seconde déclaration `soit prix ∈ ℤ tel que prix = 180` serait incorrect. La flèche `←` s'insère d'un clic depuis le ruban Symboles ; la graphie ASCII `<-` n'existe pas, car `x <- 5` ne se distinguerait pas de la comparaison `x < -5`. Le signe `=` est réservé à la déclaration : hors d'elle, `prix = #prix` est une égalité du texte qui s'affiche. Dans le corps d'une fonction, écrire `prix = 180` à la place de `prix ← 180` rend le bloc non reconnu : il reste du texte, sans alerte et sans créer de fonction.

| Type | Ce qu'il contient |
|---|---|
| `entier naturel` | un élément de ℕ — entier positif ou nul |
| `entier` | un élément de ℤ |
| `décimal` | un élément de 𝔻 — développement décimal fini |
| `rationnel` | un élément de ℚ — affiché en fraction irréductible : `1/3 + 1/6` s'écrit `1/2` |
| `réel` | un élément de ℝ |
| `complexe` | un nombre de la forme `a + ib`, écrit en notation algébrique : `3 - 4i`, `2i`, `-i` |
| `booléen` | un élément de 𝔹 = {vrai ; faux}, l'ensemble des valeurs de vérité |
| `chaîne de caractères` | du texte |
| `date` | un jour du calendrier : `14/07/2026`, `2026-07-14` ou `14 juillet 2026` ; affichée `14/07/2026` |
| `horodatage` | une date et son heure, sans fuseau : `14/07/2026 08:30` — voir [Tables de données](#%EF%B8%8F-tables-de-données) |
| `durée` | la différence de deux horodatages : `1:30`, `0:02:15,5` |
| `table` | des colonnes nommées et typées, lues dans un fichier — voir [Tables de données](#%EF%B8%8F-tables-de-données) |

**La lettre `i`.** Elle n'est pas une constante prédéfinie : c'est la marque de l'unité imaginaire dans l'écriture algébrique d'un nombre complexe, `2i`, `1 + 2i`, `-i`. Elle s'emploie dans toute expression, et pas seulement dans la valeur initiale d'une déclaration : `soit z ∈ ℂ tel que z = 1 + 2i`, puis `soit w ∈ ℂ tel que w = z + 3i`, `w ← w i`, `#{(1 + i)(1 - i)}`. Un nom déclaré `i` — variable, indice de boucle, paramètre de fonction — masque la marque dans toute sa portée : `i` y désigne la variable, et un nombre suivi de `i`, comme `2i`, y est refusé, car il se lirait comme un complexe alors que l'auteur pense au produit. Le diagnostic propose le produit `2 × i`, ou de renommer la variable, `k` par exemple. Déclarer `z ∈ ℂ` ne lève donc pas le conflit : c'est le nom de la variable qui le lève.

L'inclusion ℕ ⊂ ℤ ⊂ 𝔻 ⊂ ℚ ⊂ ℝ ⊂ ℂ ne se remonte jamais, et **l'appartenance se décide sur la représentation exacte, jamais sur un flottant** : `-3` appartient à ℤ et non à ℕ, `1/3` à ℚ et non à 𝔻, `racine(2)` et `π` à ℝ et non à ℚ. En sens inverse elle s'emploie librement : `soit z ∈ ℂ tel que z = 3` est accepté, puisque ℝ ⊂ ℂ. Le refus nomme les deux ensembles, le sens de l'inclusion et la sortie :

> ⚠ **π est un réel : il n'appartient pas à ℚ. L'inclusion ℚ ⊂ ℝ ne se remonte pas — déclarez « un réel », ou demandez une valeur approchée avec arrondi(… ; n).**

Deux notions se distinguent, et c'est le cœur du typage. Le **domicile** d'une valeur — le plus petit ensemble de la chaîne auquel elle appartient — décide de la **validité**. Le **type déclaré** — l'ensemble où l'on a choisi de travailler — décide de l'**écriture**, car une même valeur a plusieurs notations également justes : `soit q ∈ ℚ tel que q = 1/3 + 1/6` donne `1/2`, `soit d ∈ 𝔻 tel que d = 1/3 + 1/6` donne `0,5`. `<Afficher>le type de q` dit les deux d'un trait : **un rationnel mais sa valeur appartient à 𝔻**.

Un type n'a qu'un nom : `liste` (et non `tableau` ni `collection`), `chaîne de caractères` (et non `chaîne` ni `texte`), `entier` (et non `entier relatif`). Un synonyme est refusé, et le message donne la déclaration corrigée.

Les entiers sont des grands entiers : `#{2^64}` vaut 18 446 744 073 709 551 616, sans saturation. Une variable typée s'emploie partout comme une autre : dans `pour`, `tant que`, `si` et `#nom`.

### **📦 Les conteneurs**

Cinq conteneurs, une seule grammaire — le nom, puis le type avec son article, puis `tel que` et la valeur, sans virgule, comme on écrit « Soit n un entier tel que… ». **Le type se dit avec son article**, comme tout nom français : `une liste de décimaux`, jamais `liste` nue. La grammaire est la même partout où un nom naît côté langage — déclaration, paramètre et valeur d'une fonction, déstructuration, indice de boucle, saisie — et elle ne souffre aucune exception, y compris quand le type semble évident. Le **délimiteur dit l'objet mathématique** : la parenthèse rassemble une famille finie, l'accolade un ensemble ou un dictionnaire ; le **type déclaré** en donne la lecture algorithmique. Les positions commencent à **1**, comme au tableau : une liste de n éléments est la famille (x₁, …, xₙ). Un cours d'informatique qui suit l'usage de Python déclare `indice: 0;` dans l'entête (voir **Compter à partir de 0**).

```docdg
soit notes une liste de décimaux telle que notes = (12,5 ; 15 ; 9,5)
soit pairs un ensemble d'entiers tel que pairs = {2, 4, 6}
soit trajets un dictionnaire de chaînes de caractères et d'entiers tel que trajets = {"Marche": 5, "Bus": 3}
soit A une matrice 2×2 d'entiers telle que A = ((1, 2), (3, 4))
soit devise une chaîne de caractères telle que devise = "liberté égalité fraternité"
```

`vecteur` se déclare et s'écrit de la même façon qu'une liste, mais c'est une matrice à une colonne : il porte l'algèbre linéaire (transposée, produit, norme), et une `liste de réels` ne se substitue pas à lui sans conversion déclarée. Une liste vide s'écrit `()`, une pile et une file s'écrivent entre parenthèses comme une liste. Une accolade autour d'une liste est refusée, avec la forme corrigée.

**L'ensemble.** Il n'a ni ordre ni répétition, et un élément écrit deux fois est refusé, comme dans `pour k ∈ {…}` — des répétitions demandent une liste. docdg le **présente** dans l'ordre où ses éléments ont été écrits, puis ajoutés : c'est une règle de présentation, commune à tous les ensembles du langage — parcours, affichage, liste déroulante d'une saisie —, et non une propriété de l'ensemble. L'égalité et l'inclusion l'ignorent : `{3, 1, 2} = {1, 2, 3}` est vrai. L'ensemble vide s'écrit `∅` — `{}` reste le dictionnaire vide. Il se manipule comme au tableau, par `∈`, `∉`, `⊂`, `∪`, `∩`, `∖` et `cardinal de E`, et comme en algorithmique, par `ajouter(E, x)` et `retirer(E, x)`, qui rendent un nouvel ensemble. Il se parcourt par `pour x ∈ E`. Son nombre d'éléments est son **cardinal** : `longueur(E)` est refusé, avec la forme attendue.

```docdg
soit E un ensemble d'entiers tel que E = {1, 2, 3}
soit F ⊂ ℤ tel que F = {2, 5}
#{E ∪ F}    #{E ∩ F}    #{E ∖ F}    #{cardinal de E}
soit P ⊂ ℤ tel que P = {2, 3}
si P ⊂ E {
	P est inclus dans E.
}
```

**Les ensembles de l'enseignement supérieur.** Un vecteur, une matrice ou un p-uplet se déclarent aussi par l'ensemble auquel ils appartiennent, comme au tableau ; la forme en toutes lettres reste disponible :

| En toutes lettres | Par l'ensemble |
|---|---|
| `soit v un vecteur de 4 réels tel que v = (1, 2, 3, 4)` | `soit v ∈ ℝ⁴ tel que v = (1, 2, 3, 4)` |
| `soit u et v des vecteurs de 2 rationnels tels que …` | `soit u, v ∈ ℚ² tels que …` |
| `soit A une matrice 2×3 de rationnels telle que A = ((1, 2, 3), (4, 5, 6))` | `soit A ∈ ℳ₂,₃(ℚ) telle que A = …` (au clavier `ℳ_(2,3)(ℚ)`) |
| `soit B une matrice 2×2 d'entiers telle que …` | `soit B ∈ ℳ₂(ℤ) telle que …` |
| `soit c (un entier, un rationnel) tel que c = (3, 1/2)` | `soit c ∈ ℤ × ℚ tel que c = (3, 1/2)` |
| `soit E un ensemble d'entiers tel que E = {1, 2}` | `soit E ⊂ ℤ tel que E = {1, 2}` |

`∈ 𝕂ⁿ` déclare un vecteur de 𝕂ⁿ, `∈ A × B` un p-uplet, `⊂ 𝕂` un ensemble — comme dans les signatures de fonctions.

Les coefficients d'une matrice s'écrivent aussi en tableau, une ligne de la matrice par ligne de la source, entre parenthèses ou entre crochets selon les délimiteurs voulus :

```
soit A ∈ ℳ₂,₃(ℤ) telle que A = [
	1, 2, 3
	4, 5, 6
]
```

Dans **Programmation → Déclarations → conteneurs**, « matrice dans ℳ₂,₃(ℤ) » insère ce bloc. Le bouton voisin « ∈ ℳ₂,₃(ℤ) » insère uniquement l’appartenance au curseur, avec une espace initiale. La palette « Nombres » propose aussi `ℳₙ(ℝ)` et `ℳₙ,ₚ(ℝ)`. La palette « Indice » contient les indices `₀` à `₅`, `ₙ`, `ₚ`, `ᵢ` et `ⱼ`. Dans une formule, `ℳ₂,₃(ℤ)` et `aᵢ,ⱼ` gardent la virgule dans l’indice.

La matrice identité se trouve dans **Programmation → Calcul matriciel → algèbre**. La page 7 de [vitrine.txt](exemples/vitrine.txt) transforme une matrice rectangulaire en table puis en présente la transposée.

**Nommer les dimensions.** Dans un type, une dimension peut s'écrire par un nom : `ℳₙ(ℝ)`, `ℳₙ,ₚ(ℝ)`, `ℝⁿ`, `𝕂ⁿ` — au clavier `M_n(RR)`, `M_(n, p)(RR)`, `RR^n`. Trois règles suffisent :

| Le nom… | Effet | Exemple |
|---|---|---|
| n'est pas encore déclaré | il est **lié par la valeur**, puis se lit comme une variable | `soit A ∈ ℳₙ,ₚ(ℚ) telle que A = ((1, 2, 3), (4, 5, 6))` donne `n` = 2 et `p` = 3 |
| est déjà déclaré | la dimension est **contrôlée** | après `soit n ∈ ℕ tel que n = 3`, `soit A ∈ ℳₙ(ℝ) telle que A = ((1, 2), (3, 4))` est refusé : « A a 2 lignes ; ℳₙ(ℝ) en demande n = 3 » |
| est répété | il impose l'**égalité** | `ℳₙ(ℝ)` refuse une matrice 2 × 3 : « ℳₙ(ℝ) attend une matrice carrée ; A est de taille 2 × 3 » |

Dans une signature, le nom est lié à chaque appel par la valeur reçue et se lit dans le corps de la fonction ; un nom répété d'un argument à l'autre impose l'égalité :

```docdg
soit trace : ℳₙ(ℝ) → ℝ, A ↦ {
	soit t ∈ ℝ tel que t = 0
	pour i ∈ ⟦1, n⟧ {
		t ← t + A[i, i]
	}
	renvoyer t
}
soit produit : ℳₙ,ₚ(ℝ) × ℝᵖ → ℝⁿ, (M, x) ↦ M x
soit A ∈ ℳ₂,₃(ℝ) telle que A = ((1, 2, 3), (4, 5, 6))
L'image de (1, 1, 1) par A est #{produit(A, (1, 1, 1))}.
```

`produit(A, (1, 1, 1, 1))` est refusé : « la matrice M a 3 colonnes et le vecteur x 4 coordonnées : p ne peut valoir les deux ». Une dimension liée se lit, mais ne se modifie pas : `n ← 5` est refusé, « n est une dimension de A : elle se lit, mais ne se modifie pas ».

**Lire, écrire, découper.** Les positions commencent à **1**, comme au tableau : `notes[1]` lit la première note, `notes[longueur(notes)]` la dernière, `notes[1] ← 14` écrit, `notes[1 à 3]` découpe une tranche **bornes incluses** — comme « de 1 à 5 » fait cinq tours. Une tranche dont la borne de gauche dépasse celle de droite est simplement **vide**, ce n'est pas une faute : c'est ce qui permet de conclure une fusion de deux listes triées en une ligne. Une matrice se lit par `A[ligne, colonne]` — `A[i]` est sa ligne `i`, et `A[i][j]` se lit aussi —, un dictionnaire par sa clé. `v[0]` est refusé, comme un indice négatif, avec la bonne écriture ; `pour i ∈ ⟦0, longueur(v) − 1⟧` l'est avec sa ligne corrigée `⟦1, longueur(v)⟧`.

**Compter à partir de 0.** Un cours d'informatique qui suit l'usage de Python le déclare une fois, dans l'entête : `document { indice: 0; }`. Toutes les positions du document suivent alors — lecture, écriture, tranche, `insérer`, `supprimer`, `indice de`, cellule de table, positions du SQL français —, et les messages aussi ; les suites mathématiques, `u_0`, `uₙ`, gardent leur propre premier rang. [`exemples/algo.txt`](exemples/algo.txt) est écrit ainsi, de bout en bout.

**Grandir.** `ajouter(v, x)` ajoute un élément à une liste ou à un ensemble ; le `+` concatène deux listes, `∪` réunit deux ensembles. L'écriture `S + (x)`, que le mathématicien lit S + x, est refusée sur une liste, avec la forme corrigée `ajouter(S, x)`. Une famille d'un seul élément `(x)` reste une liste là où le type l'attend — argument d'une fonction, valeur d'une déclaration typée.

### **🧰 Les primitives**

Une primitive se nomme comme l'opération qu'elle accomplit : un **nom** pour la grandeur qu'on lit (`longueur`, `cardinal`, `somme`, `min`, `max`, `indice de`), un **verbe à l'infinitif** pour la transformation qu'on applique (`trier`, `inverser`, `insérer`, `supprimer`, `ajouter`, `retirer`, `joindre`, `découper`), et une **condition** pour la question posée par oui ou non, écrite comme au tableau (`x ∈ v`, `v est vide`). Chacune rend une **nouvelle** valeur : la série de départ n'est jamais modifiée.

| Primitive | Rend |
|---|---|
| `longueur(v)` | le nombre d'éléments — liste, dictionnaire, matrice ou chaîne de caractères |
| `cardinal de E` ou `card(E)` | le cardinal d'un ensemble, ou celui de l'ensemble des valeurs d'une liste |
| `somme(v)`, `min(v)`, `max(v)` | un scalaire |
| `trier(v)`, `inverser(v)` | une nouvelle liste |
| `x ∈ v`, `v est vide` | vrai ou faux |
| `indice de(x, v)` | la position — `0` pour un élément absent, qui n'est jamais une position (`−1` avec `indice: 0;`) |
| `insérer(v, i, x)`, `supprimer(v, i)` | une nouvelle liste, l'élément placé ou ôté au rang `i` |
| `ajouter(v, x)` | une nouvelle liste ou un nouvel ensemble, augmenté de `x` |
| `retirer(E, x)` | un nouvel ensemble, privé de `x` ; une liste perd un élément par son rang, avec `supprimer` |
| `joindre(v, séparateur)` | une ligne de texte |
| `découper(t, séparateur)` | une liste de chaînes de caractères |

`min(a, b)` à deux arguments reste la fonction mathématique. Une fonction que vous écrivez **l'emporte sur la primitive du même nom** : l'exercice qui demande d'écrire soi-même `sommet` ou `dépiler` reste possible.

**Écrire une suite sur une ligne.** Une boucle qui affiche met chaque tour sur sa ligne ; `joindre` aligne une suite avec le séparateur voulu, sans l'écueil de l'accumulateur qui en laisse un de trop à la fin.

```docdg
#{joindre((2, 3, 5, 7), ", ")}
#{découper("un code", " ")}
```

**Une écriture par primitive.** La forme fonctionnelle, le conteneur parmi les arguments : `insérer(notes, 1, 20)`, `indice de(15, notes)`. La question par oui ou non s'écrit comme au tableau : `15 ∈ notes`, ou en toutes lettres `15 appartient à notes`. Les formes des versions antérieures — `dans notes insérer(0, 20)`, `notes contient(15)`, `contient(15, notes)`, `est vide(notes)` — sont refusées, avec la ligne corrigée.

**La division euclidienne se dit comme au collège** : `quotient de 17 par 5`, `reste de 17 par 5` — la phrase dit lequel des deux nombres est le dividende. Les formes brèves `quotient(17, 5)` et `17 % 5`, l'écriture de l'algorithmique, restent admises.

**Le produit s'écrit par juxtaposition, comme au tableau** : `2k`, `x exp(x)`, `2(a + b)`, `n(n + 1)(2n + 1)`, `a b`, et `k²` plutôt que `k k`. Le signe `×` reste admis comme **produit explicite** de deux nombres ou de deux noms — `3 × 4`, `prix × quantité` — : c'est l'écriture la plus sûre entre deux noms de plusieurs lettres. Un coefficient numérique se juxtapose à une lettre ou à une parenthèse : `2x`, `2π`, `2(x + 1)`, et non `2 × x`, dans le calcul comme dans les figures ; `×` garde le produit de deux nombres (`3 × 4`), la notation scientifique (`6,6 × 10^-34`) et le produit par un nom de plusieurs lettres (`2 × puissance`, `prix × quantité`). `*` n'existe pas, ni `**` : la puissance s'écrit `^` ou en exposant (`2^10`, `n²`). Le signe moins se tape `-` ou `−`, au choix : les deux se lisent de même, et docdg imprime partout le signe moins typographique `−`, dans le texte, les formules et les graduations des figures. Le reste s'écrit `%` ou `reste de a par b` ; `mod` est refusé. Chaque refus donne la ligne corrigée. Entre deux expressions, `×` est donc une multiplication ; dans un type, il garde ses deux sens mathématiques, le produit cartésien (`ℤ × ℚ`) et les dimensions (`une matrice 2×3`).

### **🔤 Les chaînes de caractères**

Les guillemets, droits ou français, délimitent sans appartenir à la valeur.

```docdg
soit m une chaîne de caractères telle que m = "Bonjour"
```

`m[1]` rend une lettre, c'est-à-dire une chaîne d'un seul caractère : docdg n'a pas de type distinct pour la lettre. Seule une saisie peut exiger une réponse d'un seul caractère, par `soit c un caractère tel que c = <Saisir>{…}` ; la valeur obtenue est une chaîne de caractères. `pour c ∈ m` la parcourt lettre à lettre. S'y ajoutent `majuscule`, `minuscule`, `sans accents`, `élaguer` (les espaces des deux bouts), `compacter` (tous les espaces) et `remplacer(m, "o", "ou")`, `code("B")` et `caractère(97)` pour le va-et-vient avec le rang Unicode, et les conversions `texte(42)` et `nombre("1,5")`.

**Les guillemets délimitent, ils n'appartiennent pas à la valeur** — droits ou français. C'est ce qui distingue le texte d'un document, qui s'écrit nu comme en LaTeX, de la chaîne de caractères qui relève de la programmation : elle se cite, y compris dans une liste et en clé de dictionnaire.

```docdg
soit mots une liste de chaînes de caractères telle que mots = ("chat", "chien")
soit trajets un dictionnaire de chaînes de caractères et d'entiers tel que trajets = {"Marche": 5}
```

`majuscule("été")` rend **ÉTÉ**, non ETE : la typographie française accentue les capitales. Le tri suit la **collation française** — « école » se classe avant « Zoé », alors que le codepoint de « é » vient après celui de « z ».

### **🧩 Les fonctions algorithmiques**

Les chevrons marquent la fonction **mathématique** — objet d'étude qu'on dérive et qu'on trace ; le `soit` nu marque la fonction **algorithmique** — calcul nommé qu'on réutilise. Un même nom ne peut désigner les deux.

```docdg
soit addition : ℤ² → ℤ, (a, b) ↦ a + b
```

La signature se lit comme au tableau : le domaine, la flèche `→`, le codomaine, puis la variable et son image par `↦`. Les ensembles s'y disent par leurs symboles, un produit par l'exposant (`ℝ²`) ou par `×` (`une liste d'entiers × ℤ → ℤ`), et les autres types en toutes lettres. Les paramètres sont des noms, séparés par la virgule : `(a, b) ↦` ; `(a ; b) ↦` est refusé avec la forme corrigée. Un seul paramètre sur un domaine produit reçoit la valeur entière : `c ↦ c[1] + c[2]` reçoit un couple, sur `ℤ²` comme sur `ℤ × ℤ`. Dès que le corps compte plusieurs lignes, il suit entre accolades et la valeur produite se désigne par `renvoyer`, et rien n'est implicite :

```docdg
soit hypoténuse : ℝ² → ℝ, (a, b) ↦ {
	soit carrés ∈ ℝ tel que carrés = a² + b²
	renvoyer racine(carrés)
}
```

Une fonction dont le bloc d'instructions ne définit aucune valeur de retour reste du texte, sans avertissement et sans créer de fonction. Si une fonction reconnue atteint à l'exécution une branche qui ne renvoie aucune valeur, cette erreur reste signalée à son appel. `renvoyer` placé dans une boucle en sort sur-le-champ ; `retourner`, courant dans les manuels d'algorithmique, est admis comme variante et lu sans message, `retourne` est refusé avec la ligne corrigée. À l'intérieur d'une classe, une méthode se déclare comme toute fonction : `soit translaté : ℝ² → un Point, (dx, dy) ↦ …`, ou, sans argument, `soit norme une fonction à valeurs dans ℝ définie par norme() = …`.

**Un paramètre peut être un conteneur ou une chaîne**, et la valeur rendue aussi. Le passage se fait **par copie** : une fonction reçoit une valeur, elle ne peut rien renvoyer dans la série de l'appelant. C'est ce qui rend saine l'acceptation d'une `liste d'entiers` là où une `liste de réels` est attendue.

Une fonction peut s’appeler elle-même. Par défaut, le moteur limite la profondeur de récursion à 500 appels imbriqués. Le réglage `récursion` du bloc `document` accepte un entier de 10 à 100 000. Lorsque la limite est atteinte, le moteur signale l’appel concerné.

### **🎁 Le p-uplet**

Longueur fixe, types pouvant différer — le programme le distingue explicitement de la liste. Il s'écrit entre parenthèses, comme un point du plan.

```docdg
soit divise : ℤ × ℤ → ℤ × ℤ, (a, b) ↦ (quotient de a par b, reste de a par b)
soit résultats (un entier, un entier) tel que résultats = divise(17, 5)
soit q ∈ ℤ tel que q = résultats[1]
soit r ∈ ℤ tel que r = résultats[2]
```

Les **deux valeurs sont introduites avec un type déclaré**. On peut extraire les membres du p-uplet par leur rang (`résultats[1]`, `résultats[2]`), ou les **délier** d'un trait : `soit q, r ∈ ℤ tels que (q, r) = divise(17, 5)`. Le motif nomme les variables déclarées, dans le même ordre, séparées par la virgule comme tout nom ; `(q, r)` est refusé avec la forme corrigée. La déliaison s'applique aussi à un vecteur et à une liste : `soit x, y ∈ ℤ tels que (x, y) = u`. L'ancienne déliaison `soit (q, r) = ...` crée deux noms sans annotation : **elle ne constitue pas une syntaxe conforme au contrat de typage obligatoire** ; l'écriture de la 3.9, `soit (q: un entier, r: un entier) = …`, reste du texte et ne crée aucun des deux noms.

### **🎲 Le hasard, et le cours d'une boucle**

`aléatoire(a, b)` tire un entier entre les deux bornes, comprises. Deux compositions donnent deux tirages : c'est ce qu'une simulation attend — Monte-Carlo, marche aléatoire, étude de fréquences.

`sortir` arrête une boucle entière ; `continuer` n'arrête que le tour en cours. Les deux valent dans un document comme dans un corps de fonction.

### **🥞 Les piles et les files**

Les structures nommées du programme de terminale, avec leur discipline — c'est tout leur intérêt.

```docdg
soit p une pile d'entiers telle que p = ()
p ← empiler(p, 1)
p ← empiler(p, 2)
#{sommet(p)}    #{dépiler(p)}

soit f une file de chaînes de caractères telle que f = ("a", "b")
#{tête(f)}      #{défiler(f)}
```

`empiler`, `dépiler`, `sommet` d'un côté ; `enfiler`, `défiler`, `tête` de l'autre ; `est vide` et `longueur` pour les deux. Chaque opération rend une **nouvelle** structure. Une file n'a pas de sommet, une pile n'a pas de tête, et aucune des deux ne s'indexe ni ne se parcourt : on la vide.

### **🧱 Les objets**

Une classe rassemble des données et ce qu'on sait en faire. Son nom commence par une majuscule. Ses membres se déclarent comme partout ailleurs : un attribut numérique par son ensemble (`abscisse ∈ ℝ`), les autres par leur type et son article (`titulaire une chaîne de caractères`, `gauche un Arbre`), une méthode comme une fonction.

```docdg
soit une classe Point {
	abscisse ∈ ℝ
	ordonnée ∈ ℝ

	soit norme une fonction à valeurs dans ℝ définie par norme() = racine(abscisse² + ordonnée²)
}

soit p un Point tel que p = Point(3, 4)
#{p.abscisse}    #{p.norme()}
p.abscisse ← 6
```

Dans le corps d'une méthode, les attributs sont visibles par leur nom : la formule s'écrit comme au tableau. Un attribut se modifie sans `soit`, puisque rien n'est déclaré.

**Les quatre piliers** sont couverts, chacun d'un seul mot :

| Pilier | Écriture |
|---|---|
| **Encapsulation** | `privé solde ∈ ℝ`, `privé soit taux une fonction à valeurs dans ℝ définie par taux() = 0,02` |
| **Héritage** | `soit une classe Chien qui hérite de la classe Animal { … }` |
| **Polymorphisme** | la valeur décide de la méthode appelée, non le type écrit |
| **Abstraction** | `soit une classe abstraite Forme { … }`, où `soit aire une fonction à valeurs dans ℝ`, sans « définie par », n'a pas de corps |

Ce qui est privé reste visible **depuis la classe** ; du dehors, la lecture comme l'écriture sont refusées. Un enfant tient la place de son parent, l'inverse est dit. Une classe abstraite ne s'instancie pas, et une classe concrète ne peut rien laisser sans corps.

**Arbres et graphes** s'écrivent avec ce qui précède, sans type nouveau : un graphe est une liste d'adjacence, un arbre binaire se fait d'objets qui se contiennent — l'arbre vide étant une classe, non une valeur nulle.

### **⚠️ Les fautes sont dites**

Un indice hors bornes, une clé absente, un type qui ne convient pas, une récursion sans arrêt, une boucle qui ne finit pas : chaque cas produit un message français nommant ce qui était attendu, avec la ligne fautive — jamais un silence ni un document faux.

---

## **📊 Les graphiques de fonctions**

### **Déclaration d'une fonction**

Déclarer une fonction, c'est **poser un objet nouveau** — exactement ce que fait `<Soit>` pour un point. On emploie donc la même action, avec l'article indéfini (règle n°10) :

```docdg
<Soit>f une fonction définie par f(x) = x² − 2
<Soit>g une fonction définie par g(t) = sin(t) + cos(t)
```

> **Pourquoi `<Soit>` et non un objet `<fonction>` ?** Une fonction est une **hypothèse de départ** au même titre qu'un point : elle se *pose*, elle ne se *dessine* pas (c'est `<Représenter>graphiquement` qui la dessinera ensuite). La formule scolaire canonique est d'ailleurs « **Soit** f la fonction définie par… ». Unifier toute déclaration sous le verbe `<Soit>` (points, valeurs, fonctions) évite d'avoir à retenir un objet spécial `<fonction>` : un seul verbe pour tout ce qu'on pose, un seul verbe de graphage (`<Représenter>graphiquement`) pour tout ce qu'on représente dans un repère.

Plusieurs déclarations, de natures différentes si l'on veut, se regroupent entre accolades ; chaque ligne doit être une déclaration complète. Un groupe dont la syntaxe n'est pas reconnue reste affiché comme du texte, sans déclaration partielle :

```docdg
<Soit>{
    f une fonction définie par f(x) = x² − 2
    g une fonction définie par g(t) = sin(t) + cos(t)
}
```

### **Tracé de la courbe**

```docdg
<Soit>f une fonction définie par f(x) = x² − 2
<Représenter>graphiquement la fonction f
<Représenter>graphiquement la fonction f pour x appartient à [-5, 5] et y à [-10, 10]
<Représenter>graphiquement la fonction f, en rouge et de trait 0,5 mm
```

**Bornes d'affichage :** `pour x appartient à [A, B] et y à [C, D]`, en prose — même convention que le repère (voir règle n°10). Les variantes `pour x dans [A, B]` et `sur [A, B]` (abscisse seule) sont acceptées.

**En prose :** couleur (`en rouge`), épaisseur (`de trait 0,5 mm`), bornes d'affichage (`pour x appartient à [A, B] et y à [C, D]`), finesse (`avec 200 échantillons`).

**Plusieurs courbes dans le même repère** (factorisation plurielle, règle n°10) : `<Représenter>graphiquement les fonctions f, g et h pour x dans [-2, 2] et y dans [-3, 3]` — article pluriel (`les`, `des`) ou nombre (`3 fonctions f, g et h`, le compte est vérifié). Chaque courbe reçoit sa couleur et son entrée de légende ; les fonctions doivent avoir été posées par `<Soit>` auparavant.

**En prose également :** finesse (`avec 200 échantillons`), aire sous la courbe (`avec l'aire entre A et B`, ou `area:{a, b}` quand les bornes sont des nombres à donner tels quels), aire entre deux courbes (`avec l'aire jusqu'à g`), et le tracé en escalier d'une suite récurrente : `avec le diagramme en escalier depuis U0 sur N termes` (N vaut 8 si omis).

### **Analyse et algèbre du supérieur**

Chaque construction se pose en une phrase, sur une fonction ou une matrice déjà introduite par `<Soit>` ; le calcul est formel (SymPy), le rendu suit les notations du supérieur.

```docdg
<Soit>f une fonction définie par f(x) = sin(x)/x

<Calculer>la limite de f en 0
<Calculer>la limite de f en +infini
<Calculer>la limite de f en 0 à droite

<Calculer>le développement limité de f en 0 à l'ordre 4

<Calculer>les racines cinquièmes de l'unité
<Calculer>les racines cubiques de 8i

<Factoriser>x^2 - 5x + 6
<Simplifier>(x^2 - 1)/(x - 1)
<Résoudre>l'équation x^2 = 2x + 1

<Soit>M une matrice définie par (
    2, 1
    1, 1
)
<Calculer>le déterminant de M
<Calculer>l'inverse de M
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `<Calculer>la limite de f en 0` | lim f(x) = 1, x -> 0 |
| `<Calculer>la limite de f en +infini` | ... et -infini |
| `<Calculer>la limite de f en 0 à droite` | ... ou à gauche |
| `<Calculer>le développement limité de f en 0 à l'ordre 4` | avec le o(x^4) français |
| `<Calculer>les racines cinquièmes de l'unité` | S = (1, e^(2ipi/5), ...) |
| `<Calculer>les racines cubiques de 8i` | racines n-ièmes complexes |
| `<Factoriser>x^2 - 5x + 6` | (x - 2)(x - 3) |
| `<Simplifier>(x^2 - 1)/(x - 1)` | x + 1 |
| `<Résoudre>l'équation x^2 = 2x + 1` | S = (1 - rac(2), 1 + rac(2)) |
| `<Résoudre>l'inéquation |x - 2| ⩽ 3` | S = [−1, 5], en intervalles |
| `<Calculer>le déterminant de M` | det(M) = 1 (exact) |
| `<Calculer>l'inverse de M` | M^(-1), fractions exactes |


Le développement limité s'écrit avec le petit o de l'usage français (`+ o(x^n)`), les solutions d'équations sortent en radicaux exacts, le déterminant et l'inverse en fractions. Une matrice non inversible ou une fonction non posée sont dites en français.

Une inéquation à une inconnue se résout dans ℝ et rend ses solutions en intervalles : `<Résoudre>l'inéquation 2x - 4 > 0` donne $\mathscr{S} = \left]2,\,+\infty\right[$, et une double inégalité s'écrit d'un trait, `<Résoudre>l'inéquation -1 ⩽ 2x + 1 < 5`. Les signes `<=`, `>=`, `≤`, `≥`, `⩽` et `⩾` sont compris. Une inéquation périodique, comme `sin(x) > 1/2`, est refusée : ses solutions forment une infinité d'intervalles. `<Résoudre>l'équation 2x - 4 > 0` est refusé avec la forme attendue.

Un décimal saisi est un nombre exact : `0,5` vaut 1/2 et le calcul reste formel. `<Résoudre>l'équation 2x + 1 = 7,5` donne $\mathscr{S} = \{3{,}25\}$, `<Développer>et réduire (x + 0,5)^2` donne $x^2 + x + 0{,}25$, et la dérivée de $0{,}5x^2 - 2x + 1{,}5$ s'écrit $x - 2$. Un résultat décimal reprend l'écriture décimale des données ; un résultat qui ne l'est pas garde sa forme exacte, $\frac{200}{49}$ ou $\frac{5}{2} - \frac{\sqrt{2}}{2}$. Le PGCD et la division euclidienne de deux nombres exigent des entiers.

La puissance d'une matrice s'écrit en toutes lettres ou en exposant : `<Calculer>la puissance 3 de M`, `<Calculer>M^3`, `<Calculer>M^(-1)`.

Une limite demandée sans côté se prend dans le domaine de la fonction : si les limites à gauche et à droite diffèrent, docdg écrit les deux et conclut que la limite n'existe pas. Un développement limité n'est écrit que s'il existe : celui de `|x|` en 0 à l'ordre 1 est refusé, parce que ses développements à gauche et à droite diffèrent.

### **Poser et résoudre un système**

Le système se pose par `<Soit>`, qui l'affiche et le mémorise, puis se résout par `<Résoudre>` — en **calcul exact** : coefficients entiers, décimaux ou fractions `p/q`, solutions rendues en fractions irréductibles. Le solveur dit aussi, en français, quand le système n'a aucune solution ou en admet une infinité.

```docdg
<Soit>s un système défini par {
    a + b + c = 2
    4a + 2b + c = 3
    9a + 3b + c = 6
}

<Résoudre>le système s
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `<Résoudre>le système s` | Le pivot de Gauss déroulé étape par étape, jusqu'à (1, -2, 3). |


> **Les deux moteurs de calcul.** docdg calcule à deux niveaux, sans option à régler : le **moteur interne** — arithmétique exacte et méthode de Gauss-Jordan, intégrées à docdg, `<Résoudre>` et `#{...}` fonctionnent partout — et **SymPy**, sollicité automatiquement par les constructions de calcul formel (dérivées, zéros exacts, variations automatiques, [sympy.org](https://www.sympy.org)). SymPy et SciPy sont embarqués dans docdg avec leur propre Python : rien à installer, aucune option à activer, aucune ligne de commande à modifier. Chaque calcul est mémorisé — une expression répétée ne se recalcule pas — et ses erreurs sont dites en français : rien n'est passé sous silence.

### **Déterminer le domaine de définition d'une fonction**

Après avoir défini une fonction réelle d'une variable, demandez son domaine de définition dans le langage usuel de l'analyse :

```docdg
<Soit>q une fonction définie par q(x) = |x|racine((1−x)/(1+3x))
<Déterminer>le domaine de définition de q
```

Le moteur affiche le domaine exact : \(D_q=\left]-\frac13\,;\,1\right]\). Il distingue les bornes incluses et exclues, les intervalles disjoints, l'ensemble vide et l'ensemble des réels. La formulation `<Déterminer>le domaine de définition de la fonction q` est également acceptée. Cette opération relève du calcul formel (SymPy, embarqué). Si le domaine ne peut pas être déterminé exactement, docdg affiche un diagnostic plutôt qu'un ensemble approximatif ou incorrect.

### **Tableau de variations**

Le tableau de variations **se calcule tout seul** — dérivée, zéros réels, signes et valeurs exactes. La fonction doit avoir été posée par `<Soit>` auparavant : le tableau retrouve sa définition et l'affiche en tête.

```docdg
<Soit>q une fonction définie par q(x) = −x⁴ + 2x² + 1

<Dresser>le tableau de variations de q
```

C'est la seule forme : on nomme la fonction, docdg fait le reste. `<Étudier>les variations de q` en est le synonyme conjugué.

Les compagnons du calcul formel s'écrivent tous par une **action** — un verbe à l'infinitif, jamais un nom seul : `<Calculer>la dérivée de q` (et `<Calculer>la dérivée seconde de q`) affiche la dérivée simplifiée ; `<Déterminer>les zéros de q` l'ensemble exact des solutions de q(x) = 0, radicaux compris ; `<Calculer>une primitive de q` les primitives, à une constante près (« la primitive » est refusée : une fonction en admet une infinité). Les verbes interchangeables sont `Calculer`, `Déterminer` et `Donner`. Ces phrases se **factorisent** au pluriel (règle n°10) : `<Calculer>la dérivée de f, g et h` affiche les trois dérivées, une par ligne — l'argument doit être une pure liste de noms, virgules entre eux, « et » avant le dernier. Le tracé de la même fonction se fait par une phrase en langage naturel :

```docdg
<Soit>q une fonction définie par q(x) = x³ − x
<Représenter>graphiquement la fonction q pour x appartient à [-2, 2] et y à [-3, 3], avec 200 échantillons
```

### **Tableau de signes**

```docdg
<Soit>f une fonction définie par f(x) = (x+2)(x−3)
<Dresser>le tableau de signes de f
```

---

## **🔢 Les mathématiques**

> **Le cœur de docdg** : Un mini-langage mathématique puissant.

**Syntaxe :** `$EXPRESSION MATHÉMATIQUE$`

### **Fractions et racines**

```docdg
$1/2 + 1/3$
$racine(2)$
$racine[3](8)$
$|x - 2|$
$E(x)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$1/2 + 1/3$` | Fractions enchaînées |
| `$racine(2)$` | Racine carrée |
| `$racine[3](8)$` | Racine cubique |
| `$\|x - 2\|$` | Valeur absolue, entre barres |
| `$E(x)$` | Partie entière (ent(x) et floor(x) tolérés) |


La valeur absolue s'écrit entre barres partout — dans une formule, dans une fonction posée (`<Soit>k une fonction définie par k(x) = |x − 2|`) comme dans une équation à résoudre (`<Résoudre>l'équation |x - 2| = 3`). La partie entière s'écrit `E(x)` — la notation la plus simple — et se rend $E(x)$ (`ent` et `floor` restent compris) ; toutes deux s'évaluent, se tracent et se prêtent aux limites à gauche et à droite (`<Calculer>la limite de pe en 2 à gauche`).

**Le tracé d'une courbe est complet d'office** — même doctrine que la rédaction : dans un repère, `la courbe de la fonction f` embarque ce que dit le tableau de variations. Les tangentes horizontales se tracent aux extremums (avec le point marqué), les asymptotes verticales, horizontales et obliques viennent en tirets, et les fonctions en escalier dessinent leurs marches sans faux traits verticaux, avec le point plein au bord atteint et le cercle ouvert au bord exclu, comme au tableau. Il n'y a rien à demander.

### **Puissances et indices**

```docdg
$x^2$
$x^(a+b)$
$u_n$
$u_(n-1)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$x^2$` | x² |
| `$x^(a+b)$` | x^(a+b) - parenthèses importantes ! |
| `$u_n$` | uₙ |
| `$u_(n-1)$` | uₙ₋₁ |


### **Ensembles de nombres**

Chaque ensemble s'écrit soit avec l'abréviation à double lettre (usage mathématique courant), soit en toutes lettres — les deux formes sont équivalentes :

```docdg
$NN$ ou $naturels$
$ZZ$ ou $entiers$
$DD$ ou $décimaux$
$QQ$ ou $rationnels$
$RR$ ou $réels$
$CC$ ou $complexes$
$PP$ ou $probabilité$
$KK$ ou $corps$
$HH$ ou $quaternions$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$NN$ ou $naturels$` | ℕ |
| `$ZZ$ ou $entiers$` | ℤ |
| `$DD$ ou $décimaux$` | 𝔻 |
| `$QQ$ ou $rationnels$` | ℚ |
| `$RR$ ou $réels$` | ℝ |
| `$CC$ ou $complexes$` | ℂ |
| `$PP$ ou $probabilité$` | ℙ |
| `$KK$ ou $corps$` | 𝕂 |
| `$HH$ ou $quaternions$` | ℍ |


### **Quantificateurs et logique**

```docdg
$pour tout x appartenant à RR$
$pour tout x appartenant à RR$
$pour tout x n'appartenant pas à RR$
$il existe x$
$il n'existe pas de x$
$x appartient à NN$
$x n'appartient pas à NN$
$tel que x appartient à RR$
$(P et Q) ou non P$
$(P et Q) ou non P$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$pour tout x appartenant à RR$` | ∀x ∈ ℝ |
| `$pour tout x appartenant à RR$` | ∀x ∈ ℝ |
| `$pour tout x n'appartenant pas à RR$` | ∀x ∉ ℝ |
| `$il existe x$` | ∃x |
| `$il n'existe pas de x$` | ∄x |
| `$x appartient à NN$` | x ∈ ℕ |
| `$x n'appartient pas à NN$` | x ∉ ℕ |
| `$tel que x appartient à RR$` | \| x ∈ ℝ |
| `$(P et Q) ou non P$` | (P ∧ Q) ∨ ¬P |
| `$(P et Q) ou non P$` | (P ∧ Q) ∨ ¬P |


L'appartenance se dit de trois façons, au choix de la rédaction : `dans` — la
plus brève —, `appartient à` pour le verbe conjugué, et `appartenant à` pour
le participe présent, tournure la plus fréquente dans le supérieur (« pour
tout x appartenant à ℝ »). Chacune se nie en insérant `n'` et `pas` :
`n'appartient pas à`, `n'appartenant pas à`. Le mot `tel que` pose la barre de
condition (∣), la même qu'en probabilités conditionnelles.

Dans une zone mathématique, `et` et `ou` sont les connecteurs logiques (∧, ∨) ; `non` donne ¬ (`négation de` est refusé, avec la forme attendue). Suivi d'une parenthèse, en revanche, `non` désigne le **complémentaire** d'un ensemble ou d'un événement : `non(A)` s'affiche $\overline{A}$.

### **Opérations sur les ensembles**

Chaque opération se dit en toutes lettres, en français :

```docdg
$A inclus dans B$
$A inclus dans ou égal à B$
$A non inclus dans B$
$A non inclus dans ou égal à B$
$A union B$
$A inter B$
$A privé de B$
$vide$
$non(A union B) = non(A) inter non(B)$
$parties de(A)$
$cardinal(A)$
$a congru à b modulo n$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$A inclus dans B$` | A ⊂ B |
| `$A inclus dans ou égal à B$` | A ⊆ B |
| `$A non inclus dans B$` | A ⊄ B |
| `$A non inclus dans ou égal à B$` | A ⊈ B |
| `$A union B$` | A ∪ B |
| `$A inter B$` | A ∩ B |
| `$A privé de B$` | A \ B |
| `$vide$` | ∅ |
| `$non(A union B) = non(A) inter non(B)$` | loi de De Morgan |
| `$parties de(A)$` | 𝒫(A) |
| `$cardinal(A)$` | Card(A) |
| `$a congru à b modulo n$` | a ≡ b [n] |


Les grands opérateurs indexés se disent `réunion de` et `intersection de` :

```docdg
$réunion de(i=1, n) A_i$
$intersection de(i=1, n) A_i$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$réunion de(i=1, n) A_i$` | ⋃ de i=1 à n |
| `$intersection de(i=1, n) A_i$` | ⋂ de i=1 à n |


### **Probabilités : conditionnement et complémentaire**

```docdg
$PP(A sachant B)$
$PP(non(B))$
$répartition de(X, x)$
$densité de(X, t)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$PP(A sachant B)$` | P(A \| B) |
| `$PP(non(B))$` | P(B̄) |
| `$répartition de(X, x)$` | F_X(x) |
| `$densité de(X, t)$` | f_X(t) |


### **Algèbre linéaire**

Les opérateurs suivent les usages du supérieur ; les majuscules sont celles de la tradition (Vect, Tr, Ker...) :

```docdg
$engendré par(u, v)$
$trace(A)$
$déterminant(A)$
$^t{A}$
$A^(-1)$
$comatrice(A)$
$spectre(A)$
$A^*$
$noyau(A)$
$image(A)$
$rang(A)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$engendré par(u, v)$` | Vect(u, v) |
| `$trace(A)$` | Tr(A) |
| `$déterminant(A)$` | det(A) |
| `$^t{A}$` | transposée |
| `$A^(-1)$` | inverse |
| `$comatrice(A)$` | Com(A) |
| `$spectre(A)$` | Sp(A) |
| `$A^*$` | adjoint |
| `$noyau(A)$` | Ker(A) |
| `$image(A)$` | Im(A) |
| `$rang(A)$` | rg(A) |


### **Fonctions mathématiques**

```docdg
$sin(x)^2 + cos(x)^2 = 1$
$arcsin(1/2) = pi/6$
$sinus en degrés(30) = 0,5$
$exp(1) = e$
$ln(e) = 1$
$log(1000) = 3$
$ch(x)^2 - sh(x)^2 = 1$
$cosh(x)^2 - sinh(x)^2 = 1$
$|-5| = 5$
$norme(vecteur(AB))$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$sinus en degrés(30) = 0,5$` | Sinus en degrés |
| `$ln(e) = 1$`, `$log(1000) = 3$` | `ln` est le logarithme népérien, `log` le logarithme décimal : le calcul formel les distingue, la dérivée de `log(x)` vaut `1/(x ln(10))` |
| `$ch(x)^2 - sh(x)^2 = 1$` | Notation française des fonctions hyperboliques, écrite par défaut : `sh`, `ch`, `th`, réciproques `argsh`, `argch`, `argth` |
| `$cosh(x)^2 - sinh(x)^2 = 1$` | Notation internationale de la norme ISO 80000-2, également admise : `sinh`, `cosh`, `tanh`, réciproques `arsinh`, `arcosh`, `artanh`. Un calcul répond dans la notation de la fonction calculée ; les noms informatiques `asinh`, `acosh`, `atanh` sont refusés |


### **Sommes et produits**

```docdg
$somme(k=1, n) k^2$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$somme(k=1, n) k^2$` | ∑ₖ=₁ⁿ k² |


**Les opérateurs différentiels, en toutes lettres.** Le gradient, la divergence, le rotationnel et le laplacien s'écrivent comme ils se disent — et sortent dans les notations françaises (`grad`, `div`, `rot`, `Δ`) :

```docdg
$gradient(f)$
$divergence(F)$
$rotationnel(F)$
$laplacien f$
$partielle f / partielle x$
$nabla f$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$gradient(f)$` | grad f |
| `$divergence(F)$` | div F |
| `$rotationnel(F)$` | rot F |
| `$laplacien f$` | Δf   (préfixe, sans parenthèses obligatoires) |
| `$partielle f / partielle x$` | ∂f/∂x |
| `$nabla f$` | ∇f, pour qui préfère la notation nabla |


Le laplacien suit la convention du symbole préfixe : `laplacien f` se lit comme `nabla f`, les parenthèses éventuelles appartiennent à l'opérande. La dérivée partielle s'obtient par la fraction : le mot `partielle` (ou `partiel`) devant chaque membre — le moteur compose alors la fraction aux ∂ droits. Les notations alternatives que vous citeriez dans un énoncé (« noté ∇f ou grad f ») s'écrivent naturellement : `$nabla f$ ou $gradient(f)$`.

```docdg
$produit(k=1, n) k$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$produit(k=1, n) k$` | ∏ₖ=₁ⁿ k |


### **Limites et intégrales**

```docdg
$lim(x->0) sin(x)/x = 1$
$intégrale(x=a, b) f(x)$
$intégrale(x) f(x)$
$intégrale contour(C) f(z)$
$intégrale valeur principale(x=a, b) f(x)$
$intégrale moyenne(x=a, b) f(x)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$lim(x->0) sin(x)/x = 1$` | limₓ→₀ |
| `$intégrale(x=a, b) f(x)$` | ∫ₐᵇ f(x) dx |
| `$intégrale(x) f(x)$` | ∫ f(x) dx (primitive) |
| `$intégrale contour(C) f(z)$` | ∮_C |
| `$intégrale valeur principale(x=a, b) f(x)$` | Valeur principale |
| `$intégrale moyenne(x=a, b) f(x)$` | ⨍ₐᵇ (moyenne) |


**Intégrales multiples :**

```docdg
$intégrale(x=a, b, y=c, d) f(x, y)$
$intégrale(x=a, b, y=c, d, z=e, g) f$
$intégrale surface(S)$
$intégrale volume(V)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$intégrale(x=a, b, y=c, d) f(x, y)$` | ∬ₐᵇᶜᵈ f(x,y) dy dx |
| `$intégrale(x=a, b, y=c, d, z=e, g) f$` | ∭ₐᵇᶜᵈᵉᵍ f dz dy dx |
| `$intégrale surface(S)$` | ∯_S (surface) |
| `$intégrale volume(V)$` | ∭_V (volume) |


### **Dérivées**

```docdg
$dy/dx$
$(d^2 y)/(dx^2)$
$partielle f / partielle x$
$(partielle u)/(partielle t) = (partielle^2 u)/(partielle x^2)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$dy/dx$` | dy/dx |
| `$(d^2 y)/(dx^2)$` | d²y/dx² |
| `$partielle f / partielle x$` | ∂f/∂x |
| `$(partielle u)/(partielle t) = (partielle^2 u)/(partielle x^2)$` | Équation chaleur |


### **Matrices et systèmes**

**Formule compacte, en ligne :**

```docdg
$matrice(1 2, 3 4)$
$matrice crochets(1 2, 3 4)$
$det(1 2, 3 4)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$matrice(1 2, 3 4)$` | Matrice avec parenthèses |
| `$matrice crochets(1 2, 3 4)$` | Matrice avec crochets |
| `$det(1 2, 3 4)$` | Déterminant |


**Bloc, sur plusieurs lignes — parenthèses ou crochets comme délimiteur :**

```docdg
<Afficher>la matrice(
	1, 2, 3
	-x, 0, x^2
)

<Afficher>la matrice[
	1, 0
	0, 1
]
```

Parenthèses ou crochets s'écrivent une fois, à l'ouverture, et referment le bloc eux-mêmes — ce que l'on tape est ce que l'on voit au rendu. Le verbe seul, suivi de l'objet en toutes lettres (`<Afficher>la matrice(`, refermé par `)` seul — la même convention qui referme `<Tracer>le cercle...`), sépare nettement la consigne de l'objet qu'elle concerne.

La même forme scindée s'applique aux objets **nommés**, gardés pour un calcul ultérieur — la matrice reçoit son nom avant l'ouverture, entre parenthèses ou entre crochets, et le délimiteur écrit est celui du rendu ; le système garde l'accolade, qui est la sienne en mathématiques :

```docdg
<Soit>M une matrice définie par (
	2, 1
	1, 1
)

<Soit>s un système défini par {
	2x + 3y = 7
	x - y = 1
}
<Soit>N une matrice définie par [
	1, 0
	0, 1
]
```

Sur une ligne, la matrice s'écrit ligne par ligne : `<Soit>P une matrice telle que P = ((2, 1), (1, 3))`, ou `P = [[2, 1], [1, 3]]` pour des crochets. Une matrice entre accolades est refusée, avec la forme corrigée.

Dans ces blocs, la **virgule** sépare les colonnes — le **point-virgule**, dès qu'un coefficient est décimal — et le **saut de ligne** sépare les lignes de la matrice. Pour un système, découper la ligne en plusieurs colonnes permet d'aligner sur plusieurs points à la fois (le signe `+` et le signe `=`), pas seulement sur le `=`.

Une balise porte toujours un **verbe d'action** : il n'existe pas de balise `<matrice>` ni `<système>` qui nommerait l'objet sans le poser. C'est `<Soit>` qui déclare, ici comme partout ailleurs.

### **Opérateurs avancés**

```docdg
$grad(f)$
$div(F)$
$rot(F)$
$laplacien(f)$
$dérivée directionnelle(f, u)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$grad(f)$` | ∇f (gradient) |
| `$div(F)$` | ∇·F (divergence) |
| `$rot(F)$` | ∇×F (rotationnel) |
| `$laplacien(f)$` | Δf (laplacien) |
| `$dérivée directionnelle(f, u)$` | ∇ᵤf (dérivée directionnelle) |


### **Probabilités et statistiques**

```docdg
$C(n, k)$
$A(n, k)$
$factorielle(n)$
$n!$
$PP(A)$
$PP(A sachant B)$
$EE(X)$ ou $espérance(X)$
$variance(X)$
$écart-type(X)$
$covariance(X, Y)$
$normale(mu, sigma^2)$
$poisson(lambda)$
$binomiale(n, p)$
$fonction de répartition(X, x)$
$densité(X, x)$
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `$C(n, k)$` | Coefficient binomial ⁽ⁿₖ⁾ |
| `$A(n, k)$` | Arrangement Aₙᵏ |
| `$factorielle(n)$` | Factorielle n! |
| `$n!$` | Factorielle (alternative) |
| `$PP(A)$` | ℙ(A) Probabilité |
| `$PP(A sachant B)$` | ℙ(A∣B) Probabilité conditionnelle |
| `$EE(X)$ ou $espérance(X)$` | 𝔼(X) Espérance |
| `$variance(X)$` | Var(X) Variance |
| `$écart-type(X)$` | σ(X) Écart-type |
| `$covariance(X, Y)$` | Cov(X,Y) Covariance |
| `$normale(mu, sigma^2)$` | 𝒩(μ,σ²) Loi normale — le second paramètre est la variance, écrit tel qu'il s'affiche |
| `$poisson(lambda)$` | 𝒫(λ) Loi de Poisson |
| `$binomiale(n, p)$` | ℬ(n,p) Loi binomiale |
| `$fonction de répartition(X, x)$` | F_X(x) Fonction de répartition |
| `$densité(X, x)$` | f_X(x) Densité |


---

## **📐 La géométrie**

Toute la géométrie — plane, dans l'espace, avec ou sans repère — se trace avec l'action [**`<Tracer>`**](#%EF%B8%8F-les-actions) : figures planes, cercle trigonométrique, solides en 3D, points/droites/segments/médiatrices, y compris posés dans un repère. L'analyse se représente graphiquement avec [**`<Représenter>graphiquement`**](#%EF%B8%8F-les-actions) : courbes de fonctions, diagrammes en escalier, statistiques, et le mode analytique dès que son contenu relève de l'analyse. Voir le chapitre **Les actions** pour le détail de chaque cas.

---

## **🧊 La géométrie dans l'espace**

Un **moteur de projection cavalière** porte cette partie (fuyante à 0,45/0,35, celle des manuels) : les solides, leurs patrons, le repère de l'espace et la géométrie analytique rédigée.

### Les solides et leurs patrons

Sept solides en perspective cavalière, arêtes cachées en pointillés et cotes en centimètres :

```docdg
<Tracer>le cube d'arête 3 cm
<Tracer>le pavé droit de longueur 4 cm, de largeur 2 cm et de hauteur 3 cm
<Tracer>le prisme de base 3 cm et de longueur 5 cm
<Tracer>la pyramide à base carrée de côté 4 cm et de hauteur 3 cm
<Tracer>le cylindre de rayon 2 cm et de hauteur 5 cm
<Tracer>le cône de rayon 2 cm et de hauteur 4 cm
<Tracer>la sphère de rayon 3 cm
```

Les génératrices du cône sont les tangentes exactes à l'ellipse de base depuis le sommet. Chaque solide dépliable a son patron, prêt à découper — `<Tracer>le patron du cône de rayon 2 cm et de hauteur 4 cm` — pour le cube, le pavé, la pyramide (apothème coté), le cylindre (rectangle de largeur 2πr) et le cône (secteur d'angle 2πr/g). Un patron qui tient dans la page s'imprime en vraie grandeur, à l'impression sans mise à l'échelle, et le dit sous la figure ; un patron trop grand est réduit et porte son échelle. Une dimension se donne en centimètres, en millimètres (`30 mm`) ou en décimètres.

### Le repère de l'espace

Les points déclarés se placent dans un repère (O ; x, y, z) gradué, avec le chemin de coordonnées en pointillés rouges depuis l'origine — le dessin canonique de Terminale :

```docdg
<Soit>A(1, 2, 3) et B(3, 1, 2) 2 points
<Tracer>dans un repère de l'espace les points A et B, le segment [AB] et le vecteur AB
```

Les segments se citent entre crochets, les vecteurs se dessinent en flèches rouges, et les droites déclarées se tracent en vert, découpées aux bords du repère.

### Les droites, les plans, les positions relatives

Une droite se déclare par un point et un vecteur directeur — ou, dans le plan comme dans l'espace, par deux points : `<Soit>d une droite passant par A(1, 0) et B(3, 2)` — en coordonnées ou par référence à des objets déclarés. Droite et plan s'affichent comme des énoncés, sous leur vrai nom : « Soit la droite *d* passant par le point de coordonnées (1 ; 0 ; 2) et de vecteur directeur de coordonnées (1 ; 1 ; −1). », « Soit le plan 𝒬 d'équation 2*x* + *y* − *z* = 3. » :

```docdg
<Soit>d une droite passant par A(1, 0, 2) et de vecteur directeur u(1, 1, -1)
<Soit>P un plan d'équation 2x + y - z = 3
<Donner>une représentation paramétrique de la droite d
<Donner>le vecteur normal du plan P
<Calculer>la distance du point (1, 2, 0) au plan P
```

Et les positions relatives se **rédigent pas à pas**, comme une copie modèle — colinéarité des vecteurs, résolution du système, vérification de la troisième équation, conclusion avec le point ou la droite d'intersection :

```docdg
<Soit>d une droite passant par A(1, 0, 2) et de vecteur directeur u(1, 1, -1)
<Soit>d' une droite passant par B(0, 1, 3) et de vecteur directeur v(2, 2, -2)
<Soit>P un plan d'équation 2x + y - z = 3
<Soit>Q un plan d'équation 2x + y - z = 5
<Étudier>la position relative des droites d et d'
<Étudier>la position relative de la droite d et du plan P
<Étudier>la position relative des plans P et Q
```

Chaque cas reçoit sa conclusion : droites confondues, strictement parallèles, sécantes en \(I\), ou non coplanaires ; droite incluse, strictement parallèle ou sécante au plan ; plans confondus, strictement parallèles ou sécants selon une droite \(Δ\) donnée en représentation paramétrique.

---

## **📊 Les statistiques**

### **🧮 Indicateurs d'une série**

Une série se donne dans la phrase, entre parenthèses — `(12, 15, 9)`, `(12,5 ; 15 ; 9)` dès qu'une valeur est décimale —, ou par le **nom d'une liste déclarée**. La réponse est rédigée : le calcul est posé, puis conclu.

```docdg
<Calculer>la moyenne de la série (12, 15, 9, 14)
<Calculer>la médiane de la série (9, 15, 12, 14)
<Calculer>l'étendue de la série (12, 15, 9, 14)
<Calculer>les quartiles de la série (2, 4, 5, 7, 8, 10, 12, 15)
<Calculer>la variance de la série (12, 15, 9, 14)
<Calculer>l'écart-type de la série (12, 15, 9, 14)
<Calculer>la covariance des séries (1, 2, 3) et (2, 4, 7)
```

| **Phrase** | **Réponse** |
| --- | --- |
| `la moyenne de la série …` | le quotient posé, puis sa valeur |
| `la médiane de la série …` | la série rangée, puis la valeur centrale si l'effectif est impair, la demi-somme des deux valeurs centrales s'il est pair |
| `l'étendue de la série …` | l'écart entre la plus grande et la plus petite valeur |
| `les quartiles de la série …` | la série rangée, puis Q₁ et Q₃ : les valeurs de rang ⌈n/4⌉ et ⌈3n/4⌉ |
| `la variance de la série …` | V = (1/n) ∑ (xᵢ − x̄)², la moyenne étant rappelée |
| `l'écart-type de la série …` | σ = √V |
| `la covariance des séries … et …` | cov(x, y) = (1/n) ∑ (xᵢ − x̄)(yᵢ − ȳ), les deux séries ayant le même effectif |

Une valeur arrondie à l'affichage est annoncée par ≈, une valeur exacte par = : la moyenne de `16 ; 0 ; 0` s'écrit `16/3 ≈ 5,3333`.

**Une longue série s'abrège.** Au-delà de douze termes, la somme d'une moyenne s'écrit par ses trois premiers termes et le dernier : `4,3 + 3 + 1,5 + ⋯ + 9,8` ; au-delà de quarante valeurs, la série rangée d'une médiane ou des quartiles s'écrit de même. Le calcul, lui, porte sur toutes les valeurs. Dans une somme, un terme négatif se met entre parenthèses : `3 + (−2) + 5`.

**Une série nommée.** Une liste déclarée se nomme à la place de ses valeurs, dans chaque indicateur. Le nom peut être une expression de liste — `trier(notes)`, `notes[1 à 3]` — et un dictionnaire donne ses valeurs.

```docdg
soit notes une liste de décimaux telle que notes = (12 ; 15,5 ; 9 ; 14)
soit tailles une liste de décimaux telle que tailles = (1,52 ; 1,61 ; 1,58 ; 1,70)
<Calculer>la moyenne de la série notes
<Calculer>la médiane de la série notes
<Calculer>l'écart-type de la série notes
<Calculer>la moyenne de la série notes[1 à 3]
<Calculer>la covariance des séries notes et tailles
```

**Une valeur calculée.** Chaque valeur d'une série écrite est une expression : une fraction, une racine, une variable déclarée. Les parenthèses sont admises autour de la série, comme pour la famille (x₁ ; … ; xₙ) ; l'accolade, qui désigne un ensemble, y est refusée.

```docdg
soit a ∈ ℝ tel que a = 2,5
<Calculer>la moyenne de la série (1/3, 2/3, racine(2))
<Calculer>la moyenne de la série (a, 2a, 3)
<Calculer>la moyenne de la série (12, 15, 9)
```

**Une série pondérée** se dit par ses valeurs, puis ses effectifs — écrits ou nommés. Tous les indicateurs l'acceptent. La médiane et les quartiles se lisent sur les **effectifs cumulés croissants**, que la réponse pose ; ils demandent des effectifs entiers. Une valeur d'effectif nul ne compte pas.

```docdg
soit x une liste d'entiers telle que x = (8, 12, 15)
soit n une liste d'entiers telle que n = (2, 5, 3)
<Calculer>la moyenne de la série de valeurs (8, 12, 15) et d'effectifs (2, 5, 3)
<Calculer>la médiane de la série de valeurs (8, 12, 15) et d'effectifs (2, 5, 3)
<Calculer>les quartiles de la série de valeurs (8, 12, 15) et d'effectifs (2, 5, 3)
<Calculer>l'étendue de la série de valeurs (8, 12, 15) et d'effectifs (2, 5, 3)
<Calculer>la variance de la série de valeurs x et d'effectifs n
<Calculer>l'écart-type de la série de valeurs x et d'effectifs n
```

**Toute faute de série est dite**, à sa ligne, au lieu d'un résultat faux :

| **Source** | **Message** |
| --- | --- |
| `la série 12, 15` | une série s'écrit entre parenthèses, ses valeurs séparées par la virgule — « (12, 15) » |
| `la série 12 ; 15 ; 9` | une famille de valeurs s'écrit entre parenthèses — « la série (12, 15, 9) » |
| `la série inconnue` | « inconnue » n'est ni une suite de valeurs ni une liste déclarée |
| `la série jours`, liste de textes | « jours » ne porte pas que des nombres |
| `de valeurs 8 ; 12 et d'effectifs 2 ; 5 ; 3` | la série compte 2 valeurs pour 3 effectifs : il en faut autant |
| `la médiane … d'effectifs 0,5 ; 1` | l'effectif 0,5 n'est pas entier |
| `la covariance des séries 1 ; 2 ; 3 et 2 ; 4` | les deux séries n'ont pas le même effectif : 3 valeurs et 2 |

```docdg refusé « entre parenthèses »
<Calculer>la moyenne de la série 12, 15
```

Les intervalles de confiance et les tests qui portent sur une série la lisent de la même façon, écrite ou nommée : voir la rubrique [Les intervalles de confiance et les tests statistiques](#les-intervalles-de-confiance-et-les-tests-statistiques).

### **📈 Diagrammes statistiques**

**Syntaxe :** `<Représenter>graphiquement une statistique en TYPE avec les données DONNÉES` — le type se dit en prose, précédé de `en`, comme le reste de la phrase. Les données s'écrivent entre parenthèses ou se nomment ; un dictionnaire d'effectifs garde ses accolades ; une option se dit avant ou après elles.

| **Type** | **Diagramme** | **Données** | **Exemple** |
| --- | --- | --- | --- |
| `en barres` | Diagramme en barres, ou en bâtons | un dictionnaire : des paires `clé: valeur` | `avec les données {1: 4, 2: 7, 3: 2}` |
| `en camembert` | Diagramme circulaire, parts arrondies au dixième | le même dictionnaire, de valeurs positives | `avec les données {"Marche": 5, "Bus": 3, "Vélo": 2}` |
| `en histogramme` | Histogramme à classes | les bornes des classes et leurs effectifs, dans l'ordre que l'on veut — une borne de plus que d'effectifs ; ou une série, que l'histogramme compte | `avec les bornes (0, 5, 10, 20) et les effectifs (3, 7, 2)`, `avec les données notes` |
| `en boîte à moustaches` | Boîte à moustaches | une série d'au moins trois valeurs | `avec les données (12, 15, 9, 21)` |
| `en nuage` | Nuage de points | des couples `(x, y)` — écrits, ou nommés par une liste de couples ou une matrice à deux colonnes —, ou deux listes | `avec les données ((1, 2), (2, 3))`, `avec les abscisses x et les ordonnées y` |

Les données des barres et du camembert **sont un dictionnaire** : ses entrées se séparent par la virgule, comme partout — par le point-virgule si une valeur est décimale —, et une clé textuelle est une chaîne de caractères, toujours entre guillemets : `{"Marche à pied": 5, "Bus": 3}`. Une clé numérique reste un nombre, `{1: 4, 2: 7}`. La barre verticale `|` est refusée, avec la forme corrigée.

**Options :** `en disposition horizontale` couche les barres ; `avec ajustement` trace la droite d'ajustement d'un nuage, par régression linéaire, et l'écrit sous la figure avec le coefficient de corrélation : « Droite d'ajustement : y = x + 0,95 ; r = 0,995 (arrondis) ».

**Exemples :**

```docdg
<Représenter>graphiquement une statistique en barres avec les données {1: 4, 2: 7, 3: 2}
<Représenter>graphiquement une statistique en barres en disposition horizontale avec les données {1: 4, 2: 7, 3: 2}
<Représenter>graphiquement une statistique en barres avec les données {1: 4, 2: 7, 3: 2} et en disposition horizontale
<Représenter>graphiquement une statistique en camembert avec les données {"Pommes": 5, "Poires": 3, "Bananes": 2}
<Représenter>graphiquement une statistique en histogramme avec les bornes (0, 5, 10, 20) et les effectifs (3, 7, 2)
<Représenter>graphiquement une statistique en boîte à moustaches avec les données (2, 3, 5, 7, 8, 11, 13)
<Représenter>graphiquement une statistique en nuage avec ajustement et les données ((1 ; 2) ; (2 ; 2,8) ; (3 ; 4,1) ; (4 ; 4,9))
<Représenter>graphiquement une statistique en nuage avec les données ((1 ; 2) ; (2 ; 2,8) ; (3 ; 4,1) ; (4 ; 4,9)) et avec ajustement
```

**Un histogramme sur une série.** Donnée par `avec les données`, une série est comptée classe par classe. Sans bornes, les classes sont de même amplitude — une amplitude ronde, leur nombre suivant la règle de Sturges, ⌈1 + log₂ n⌉. Avec `avec les bornes`, ce sont celles que l'on choisit ; une classe contient sa borne de gauche, la dernière ses deux bornes, et une valeur hors des bornes est refusée, avec l'étendue de la série. **Des classes d'amplitudes inégales se dessinent en densité**, comme le veut la statistique descriptive : la hauteur de chaque rectangle est l'effectif divisé par l'amplitude de la classe, si bien que l'aire, et non la hauteur, est proportionnelle à l'effectif ; l'axe vertical le dit (« densité : effectif par unité d'amplitude »). Des classes de même amplitude gardent l'effectif pour hauteur.

```docdg
soit notes une liste de décimaux telle que notes = (4 ; 7,5 ; 9 ; 11 ; 12 ; 12,5 ; 14 ; 16 ; 19)
<Représenter>graphiquement une statistique en histogramme avec les données notes
<Représenter>graphiquement une statistique en histogramme avec les bornes (0, 8, 12, 16, 20) et les données notes
```

**Les valeurs négatives.** Des barres debout portent une valeur négative sous la ligne de zéro ; des barres couchées la refusent. Un nuage dont des ordonnées sont négatives gradue son axe de part et d'autre de zéro.

```docdg
<Représenter>graphiquement une statistique en barres avec les données {1: -0,4 ; 2: 0,6 ; 3: 1,7 ; 4: -1,2}
<Représenter>graphiquement une statistique en nuage avec les données ((1 ; -2) ; (2 ; 2,8) ; (3 ; -4,1) ; (4 ; 4,9)) et avec ajustement
```

**Un nuage de nombreux points.** Jusqu'à douze abscisses distinctes, chacune est écrite sous son point ; au-delà, l'axe est gradué régulièrement.

**Les repères de la boîte.** Sous l'axe, la boîte à moustaches porte le minimum, les quartiles, la médiane et le maximum, chacun avec sa valeur. Deux repères confondus partagent une étiquette — « min = Q1 » pour une série dont le quart des valeurs vaut le minimum ; deux repères voisins s'écartent, reliés à leur graduation par un trait fin.

**Des données nommées.** Un dictionnaire — pour les barres et le camembert —, une liste — pour la boîte à moustaches, l'histogramme et le nuage — se déclarent une fois, sur une ligne ou une entrée par ligne, puis se réutilisent par leur nom, dans les diagrammes comme dans les indicateurs.

```docdg
soit notes un dictionnaire de chaînes de caractères et de décimaux tel que notes = {
	"Mathématiques": 15,5 ;
	"Français": 12 ;
	"Histoire": 14
}
<Représenter>graphiquement une statistique en barres avec les données notes
<Représenter>graphiquement une statistique en camembert avec les données notes
<Représenter>graphiquement une statistique en barres avec les données notes et en disposition horizontale
<Calculer>la moyenne de la série notes

soit trajets un dictionnaire de chaînes de caractères et d'entiers tel que trajets = {"Marche": 5, "Bus": 3, "Vélo": 2}
<Représenter>graphiquement une statistique en camembert avec les données trajets

soit tailles une liste de décimaux telle que tailles = {
	1,52 ;
	1,61 ;
	1,58 ;
	1,70 ;
	1,66
}
<Représenter>graphiquement une statistique en boîte à moustaches avec les données tailles

soit jours une liste d'entiers telle que jours = (1, 2, 3, 4)
soit ventes une liste de décimaux telle que ventes = (2 ; 2,8 ; 4,1 ; 4,9)
<Représenter>graphiquement une statistique en nuage avec ajustement et avec les abscisses jours et les ordonnées ventes
```

**Toute faute de diagramme est dite** : un type inconnu est refusé, et le refus nomme les cinq types ; des données mal formées, absentes ou d'un autre genre que celui du diagramme sont nommées, comme un histogramme dont les bornes et les effectifs ne s'accordent pas, ou dont une valeur sort des bornes.

```docdg refusé « le type du diagramme n'est pas reconnu »
<Représenter>graphiquement une statistique en spirale avec les données {"A": 1, "B": 2}
```

### **🗃️ Tables de données**

Dans **Fichier → Tables**, cliquez sur **Aperçu** à côté du nom pour parcourir les lignes et les colonnes. Le nom de la table permet de l’exporter. [Guide de l’aperçu et des statistiques par lots](docs/DONNEES_ARROW_D3.md).

Un fichier de données — l'export d'un tableur ou d'un logiciel de vie scolaire, un fichier écrit par Polars ou pandas, une base de données DuckDB — se charge dans une **table**. La table s'emploie ensuite par ses colonnes, dans les actions que l'on connaît déjà : `<Calculer>`, `<Représenter>`, `<Dresser>`.

`exemples/donnees.txt` mène une analyse entière sur un an de relevés : lire un fichier et une base de données, décrire une série, choisir, regrouper et joindre par des requêtes, ajuster une droite, borner une période par des dates, estimer et tester.

**Syntaxe :** `soit NOM une table telle que NOM = <Lire>le fichier "CHEMIN"` — `<Lire>` n'apparaît que là, dans la déclaration d'une table.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
<Dresser>un tableau de classe
<Calculer>la moyenne de la série classe["Note"]
<Représenter>graphiquement une statistique en boîte à moustaches avec les données classe["Note"]
```

**Le fichier se range à côté du document**, ou dans un de ses sous-dossiers, comme une image : le chemin est relatif au dossier du document, qui doit donc être enregistré. Le fichier est relu dès qu'il change.

| **Extension** | **Format** | **Écrit par** |
| --- | --- | --- |
| `.csv`, `.tsv`, `.txt` | Texte à séparateurs | un tableur, un logiciel de gestion, `to_csv`, `write_csv` |
| `.arrow`, `.feather`, `.ipc` | Apache Arrow | Polars (`write_ipc`), pandas (`to_feather`) |
| `.parquet`, `.pq` | Apache Parquet | Polars (`write_parquet`), pandas (`to_parquet`) |
| `.xlsx`, `.xlsm` | Classeur Excel, lu feuille par feuille | Excel, LibreOffice Calc, Numbers, Google Sheets (« Enregistrer sous », format Excel) |

**Le fichier CSV se lit tel qu'un tableur l'exporte, en France comme ailleurs.** Sa première ligne nomme les colonnes. Le séparateur — point-virgule, tabulation ou virgule — est reconnu ; avec le point-virgule ou la tabulation, la virgule est décimale ; avec la virgule, le point est décimal et la virgule peut séparer les milliers (`"1,234.5"`). L'encodage est reconnu lui aussi : UTF-8, Windows-1252, UTF-16. Le fichier garde sa convention, le document garde la sienne : la table s'écrit toujours à la française, `1 234,5` et `21/06/2025`.

**Chaque colonne reçoit le type de ses cellules :**

| **Cellules** | **Type de la colonne** |
| --- | --- |
| `12`, `-7`, `1 234` | liste d'entiers |
| `12,5`, `1 234,5`, `1,5e3` — et `12.5` | liste de décimaux |
| `14/07/2026`, `2026-07-14`, `14 juillet 2026` — et `07/14/2026` | liste de dates |
| `14/07/2026 08:30`, `14/07/2026 8:30:15`, `2026-07-14 08:30:15`, `2026-07-14T08:30:15.250` | liste d'horodatages |
| `1:30`, `08:30:15`, `125:10:00,5` — et `PT1H30M`, `0 days 01:30:00` | liste de durées |
| `vrai`, `faux`, `oui`, `non`, `true`, `false`, `yes`, `no`, en minuscules comme en majuscules | liste de booléens |
| tout autre texte, et les codes comme `01000` | liste de chaînes de caractères |

Une date à barres se lit jour, mois, année. Elle se lit mois, jour, année, à l'américaine, quand la colonne le prouve : une valeur au moins porte un deuxième nombre supérieur à 12, et aucune n'en porte au premier. Un **horodatage** est une date suivie d'une heure, de `0:00` à `23:59:59`, à la microseconde près ; il suit la même règle pour l'ordre du jour et du mois. Une colonne qui mêle des dates et des horodatages est une colonne d'horodatages, la date seule valant minuit. Un horodatage qui porte un fuseau — `2026-07-14T08:30:00Z`, `…+02:00` — reste une chaîne de caractères : DocDG ne déplace pas une heure d'un fuseau à l'autre. Une **durée** s'écrit en heures et minutes, avec les secondes s'il y en a : `1:30`, `0:02:15,5`, les heures n'étant pas bornées à 24. Une heure seule, `08:30`, est une durée, le temps écoulé depuis minuit — c'est le choix de R (`hms`). Les écritures de pandas (`0 days 01:30:00`) et de la norme ISO 8601 (`PT1H30M`) sont lues aussi. Une colonne qui ne contient que `0` et `1` reste une colonne d'entiers : c'est l'usage des indicatrices, dont la somme est un effectif.

Une cellule vide, ou qui porte `NA`, `N/A`, `NaN` ou `NULL`, est une **valeur manquante**. Une colonne qui mêle des nombres et autre chose reste une colonne de chaînes ; employée comme une série, elle dit la ligne du fichier qui l'empêche d'être numérique.

**Un fichier qui ne nomme pas ses colonnes reçoit leurs noms du document.** Sans précision, la première ligne d'un fichier CSV donne les noms de ses colonnes. Quand le fichier commence par une ligne de données, `avec les colonnes (…)` les donne, et la première ligne reste une donnée. Les noms forment une famille, entre parenthèses ; chacun est un texte, entre guillemets, comme toute chaîne de caractères. Ce qui est lu ne dépend que de ce qui est écrit, jamais d'une estimation.

| **Écriture** | **Première ligne du fichier** |
| --- | --- |
| `<Lire>le fichier "f.csv"` | elle donne les noms des colonnes |
| `<Lire>le fichier "f.csv" avec les colonnes ("id", "nom", "note")` | c'est une ligne de données |
| `<Lire>le fichier "f.csv" avec les noms de colonnes de la première ligne` | elle donne les noms des colonnes, même s'ils ont l'air de valeurs : `école;2024;2025` |

```docdg
soit notes une table telle que notes = <Lire>le fichier "DONNEES/notes_brutes.csv" avec les colonnes ("id", "nom", "note")
La table : #notes.
<Dresser>un tableau de notes
```

Un nom peut porter une espace, `"jour du relevé"`. Le nombre de noms égale le nombre de champs. Les types ne servent qu'au diagnostic : une première ligne lue comme les noms des colonnes alors qu'elle a le type de leurs valeurs, ou lue comme une donnée alors qu'elle ressemble à des noms, donne un avertissement en orange, et la table est lue telle que l'écriture le dit. Un fichier entièrement textuel ne permet aucune comparaison : c'est à l'auteur de dire qu'il ne nomme pas ses colonnes. Une base de données, un fichier Arrow ou Parquet nomment toujours leurs colonnes : elles se renomment par `<Renommer>`.

**Un classeur se lit par ses feuilles.** Un classeur Excel porte plusieurs feuilles : on nomme celle que l'on veut, puis le classeur. Le nom de la feuille s'écrit comme dans l'onglet du tableur, majuscules et accents compris.

**Syntaxe :** `soit NOM une table telle que NOM = <Lire>la feuille "FEUILLE" du classeur "CHEMIN"`

Une feuille de travail est souvent habillée : un titre au-dessus du tableau, une note en dessous, un second tableau à côté. On isole alors le tableau par sa **plage**, écrite comme dans le tableur, d'un coin à l'autre : `<Lire>la plage "B3:C6" de la feuille "Bilan" du classeur "CHEMIN"`. Sans plage, la table va de la première cellule remplie à la dernière ; les lignes entièrement vides sont ignorées.

```docdg
soit ventes une table telle que ventes = <Lire>la feuille "Ventes" du classeur "DONNEES/ventes.xlsx"
La table : #ventes.
<Dresser>un tableau de ventes

soit bilan une table telle que bilan = <Lire>la plage "B3:C6" de la feuille "Bilan" du classeur "DONNEES/ventes.xlsx"
<Dresser>un tableau de bilan
```

| **Dans la feuille** | **Dans la table** |
| --- | --- |
| une formule | son dernier résultat, tel que le tableur l'a enregistré : DocDG ne recalcule pas une feuille |
| un nombre, quel que soit son affichage (`25 %`, `1 250,00 €`) | sa valeur : `0,25`, `1250` |
| une date | une date |
| une date qui porte une heure | un horodatage, à la milliseconde près |
| une heure seule, une durée | une durée, à la milliseconde près |
| `VRAI`, `FAUX` | un booléen |
| une cellule en erreur — `#DIV/0!`, `#N/A`, `#VALEUR!` | une valeur manquante, et leur nombre est dit sous la déclaration |
| les couleurs, les bordures, les cellules fusionnées, les graphiques | rien : seule la valeur des cellules est lue |

Les types des colonnes, les valeurs manquantes et `avec les colonnes (…)` suivent les règles du fichier CSV. Un classeur `.xls`, `.xlsb` ou `.ods` s'enregistre d'abord au format `.xlsx` depuis le tableur. DocDG ne modifie jamais un classeur : il le lit, et l'export d'une table écrit un nouveau fichier.

**La table se lit par ses colonnes.** `classe["Note"]` est la colonne, une liste ; `classe["Élève", 3]` une cellule, par sa colonne puis son rang ; `longueur(classe)` le nombre de lignes ; `#classe` résume la table. Une colonne se déclare en liste comme toute autre valeur.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
La table : #classe. Elle compte #{longueur(classe)} lignes.

soit absences une liste d'entiers telle que absences = classe["Absences"]
Troisième élève : #{classe["Élève", 3]}, note #{classe["Note", 3]}.

pour i ∈ ⟦1, 5⟧ {
	si classe["Externe", i] {
		#{classe["Élève", i]} est externe.
	}
}
```

**Une colonne est une série.** Elle se nomme dans chaque indicateur, dans les intervalles de confiance et les tests, et dans les diagrammes : la boîte à moustaches, l'histogramme par `avec les données …`, le nuage par `avec les abscisses … et les ordonnées …`. Une table de deux colonnes donne ses paires aux barres et au camembert, ses points au nuage.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
<Calculer>la médiane de la série classe["Absences"]
<Calculer>l'écart-type de la série classe["Note"]
<Calculer>la covariance des séries classe["Absences"] et classe["Note"]
<Représenter>graphiquement une statistique en nuage avec les abscisses classe["Absences"] et les ordonnées classe["Note"]
```

**Les valeurs manquantes sont écartées, et leur nombre est dit.** La réponse d'un calcul se termine par « Une valeur manquante est écartée : le calcul porte sur 4 valeurs. » ; un diagramme le note sous sa figure. Pour deux séries — covariance, nuage, test apparié —, une ligne est écartée dès qu'une de ses deux valeurs manque. Ce que DocDG ne peut pas dire, il le refuse : les primitives `somme`, `min` et `max`, une boucle, un calcul sur une cellule manquante.

**Un tableau se dresse sur une table**, entière ou par une partie de ses lignes ; il prend les options d'un tableau, se coupe d'une page à l'autre et répète son entête. La phrase suit toujours le même ordre : la sélection, la table, puis les options après `avec`. Une seule ligne se désigne par une plage dont les bornes sont égales. `de` s'élide devant une voyelle ou un h muet : `un tableau d'indicateurs`, `un tableau d'hiver` — et reste entier devant un h aspiré : `un tableau de hauteurs`.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
<Dresser>un tableau de classe avec une bordure bleu marine
<Dresser>un tableau des 2 premières lignes de classe
<Dresser>un tableau des 2 dernières lignes de classe
<Dresser>un tableau des lignes 2 à 4 de classe
<Dresser>un tableau des lignes 3 à 3 de classe
```

**Un tableau se consulte dans le Rendu.** `avec 20 lignes par page`, `tri` et `filtre` se combinent librement après la table ; au survol, chaque entête porte sa flèche de tri et sa loupe, et les numéros de page se placent sous le tableau. La source ne change pas, et le PDF exporté reprend toutes les lignes sélectionnées, dans l'ordre et avec le filtre appliqués, sans les commandes. `insécable` se place après `un tableau`, comme pour un tableau écrit à la main.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
<Dresser>un tableau de classe avec 3 lignes par page, tri et filtre
<Dresser>un tableau insécable des 4 premières lignes de classe avec tri
```

**Une table se transforme par une déclaration ; un tableau ne fait que la présenter.** Les noms des axes se donnent quand la table naît, `avec les colonnes (…)` et `avec les lignes (…)` — une famille de noms, entre parenthèses —, et la transposée est une nouvelle table, dont les types viennent de la déclaration :

```docdg
soit A ∈ ℳ₂,₃(ℤ) telle que A = (
	1, 2, 3
	4, 5, 6
)
soit T une table telle que T = table(A) avec les colonnes ("x", "y", "z") et les lignes ("$vecteur(u)$", "$vecteur(v)$")
<Dresser>un tableau de T
soit U la table transposée de T
<Dresser>un tableau de U
```

Quand les colonnes de T n'ont pas de type commun, comme un nom et une note, chaque colonne de la transposée réunit des valeurs de natures différentes : ses cellules s'écrivent telles qu'on les lit dans T et s'alignent à gauche. Ces écritures sont les seules : la sélection, les options et les noms des axes ne s'écrivent pas autrement.

**Le tableau se met en forme dans son corps.** Entre accolades, chaque ligne est une règle de présentation. La table garde ses valeurs exactes : seule leur écriture change.

**Syntaxe :** `<Dresser>un tableau de TABLE {` puis une règle par ligne, puis `}`

| **Règle** | **Effet** |
| --- | --- |
| `"Prix" en euros` | deux décimales, le signe € : `1 250,50 €` |
| `"Part" en pourcentage` | la valeur multipliée par cent, une décimale, le signe % : `0,256` s'écrit `25,6 %` |
| `"Note" avec 1 décimale`, `"Note" sans décimale` | l'arrondi d'écriture, au plus proche, le cinq vers le haut |
| `"p_valeur" avec 3 chiffres significatifs` | `0,017 2`, `12,3`, `1 250` — les décimales s'arrêtent au troisième chiffre qui compte, sans zéro final ; la partie entière reste entière |
| `"Poids" avec l'unité "kg"` | l'unité après le nombre |
| `"Note" en rouge sous 10` | la couleur des valeurs passé un seuil : `sous`, `jusqu'à`, `au-dessus de`, `à partir de` |
| `le total de "Absences"` | une ligne « Total » en bas du tableau ; de même `la moyenne de`, `le minimum de`, `le maximum de` |
| `"ca_k" intitulée "Chiffre (k€)"` | l'entête affiché de la colonne ; le nom de la table ne change pas, et les règles suivantes s'y enchaînent : `"taux" intitulée "Marge" et en pourcentage` ; l'accord est libre, comme pour le tri (`intitulé`) ; une colonne ne reçoit qu'un intitulé |

Les nombres d'un tableau se groupent d'eux-mêmes par trois chiffres à partir de la virgule (BIPM) — `12 000`, `1 250,5` —, sauf dans une colonne qui nomme une année ou une date (`année`, `an`, `millésime`, `date`) : aucune règle n'est à écrire, et `le séparateur de milliers` est refusé.

Une règle nomme une colonne, plusieurs — `"Note" et "Absences"` — ou `toutes les colonnes`, qui vaut pour les colonnes de nombres et cède devant la règle propre à une colonne. Les formats s'enchaînent : `"Poids" avec 2 décimales et l'unité "kg"`, `"Part" en pourcentage sans décimale`. Plusieurs seuils se suivent, et le premier qui convient donne sa couleur : `"Note" en rouge sous 8 et en vert à partir de 16`. Un seuil s'écrit dans l'unité de la table, ou en pourcentage : `sous 50 %` vaut `sous 0,5`.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
<Dresser>un tableau de classe {
	"Note" avec 1 décimale et en rouge sous 10
	la moyenne de "Note"
	le total de "Absences"
}
```

Un calcul de bas de tableau porte sur toute la table : il est refusé sous un tableau qui n'en dresse que le début. Les valeurs manquantes n'y entrent pas. La première colonne porte le libellé de la ligne, « Total » ou « Moyenne ».

**La date** se déclare, se compare et se trie comme un nombre ; elle s'affiche à la française.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit naissances une liste de dates telle que naissances = classe["Né le"]
soit rentrée une date telle que rentrée = 01/09/2014
soit fête une date telle que fête = 14 juillet 2014
Du plus âgé au plus jeune : #{trier(naissances)}.

si fête < rentrée {
	La fête nationale précède la rentrée du #rentrée.
}
```

**L'horodatage** joint l'heure à la date : `14/07/2025 16:00`, ou `2025-07-14 16:00:30` à la norme ISO. Il se déclare, se compare et se trie comme une date, et s'affiche à la française, sans secondes quand elles sont nulles. Il n'a pas de fuseau : c'est l'heure telle qu'elle est écrite. Dans une requête en français, `date(h)` en donne le jour, `heure(h)`, `minute(h)` et `seconde(h)` en donnent l'heure.

```docdg
soit alertes une table telle que alertes = <Lire>le fichier "DONNEES/alertes.csv"
soit bascule un horodatage tel que bascule = 14/07/2025 16:00
soit soir une table telle que soir = <Interroger>alertes {
	avec Station, Motif, Début et tranche = heure(Début)
	où Début ⩾ #bascule
	trier par Début
}
Depuis le #bascule :
<Dresser>un tableau de soir
```

| **Écrit** | **Réponse** |
| --- | --- |
| `soit h un horodatage tel que h = 14/07/2025` | « 14/07/2025 » n'est pas un horodatage : écrivez la date puis l'heure, « 14/07/2026 08:30 » ou « 2026-07-14 08:30:15 » |
| `avec plus = Début + 1` | à un horodatage on ajoute une durée, écrite en heures et minutes : « Début + 1:30 » |
| `soit d une durée telle que d = 90` | « 90 » n'est pas une durée : écrivez les heures, les minutes et, s'il y en a, les secondes, « 1:30 » ou « 0:02:15,5 » |
| `avec h = heures(Début)` | heures(…) compte une durée : « heures(Fin − Début) » ; heure(…), au singulier, donne l'heure d'un horodatage |

**La durée** est la différence de deux horodatages. Elle s'écrit `1:30` — une heure et trente minutes —, se déclare, se compare et se trie ; dans une requête, elle s'ajoute à un horodatage ou à une date, se multiplie par un nombre, et se résume par `somme`, `moyenne`, `médiane`, `min` et `max`. `heures(d)`, `minutes(d)`, `secondes(d)` et `jours(d)` la comptent, et en font un nombre.

```docdg
soit alertes une table telle que alertes = <Lire>le fichier "DONNEES/alertes.csv"
soit seuil une durée telle que seuil = 5:00
soit longues une table telle que longues = <Interroger>alertes {
	avec Station, Motif, durée = Fin − Début et en_heures = arrondi(heures(Fin − Début), 1)
	où Fin − Début > #seuil
	trier par durée décroissant
}
Les alertes de plus de #seuil :
<Dresser>un tableau de longues
```

| **Opération** | **Résultat** |
| --- | --- |
| horodatage − horodatage, horodatage − date | durée |
| horodatage ± durée, date ± durée | horodatage |
| durée ± durée, durée × nombre, durée ÷ nombre | durée |
| durée ÷ durée | décimal |
| date − date | entier, un nombre de jours, comme avant |

**Le décimal exact** garde un nombre fixé de décimales, et ne s'arrondit pas. Un décimal ordinaire est une valeur approchée à quinze chiffres significatifs : il convient à une mesure. Un montant, lui, se compte au centime ; sa colonne se déclare `un décimal à 2 décimales`, et les colonnes `DECIMAL` d'une base de données, comme les `Decimal` d'un fichier Parquet ou Arrow, arrivent sous ce type. Un fichier CSV, lui, donne des décimaux ordinaires, comme dans pandas et R : `décimal(x, 2)` les convertit dans une requête.

```docdg
soit caisse une table définie par {
	numero un entier, clé primaire
	montant un décimal à 2 décimales, obligatoire
}

<Insérer>dans caisse {
	numero = 1 ; montant = 0,10
	numero = 2 ; montant = 0,20
	numero = 3 ; montant = 1249,90
}
soit bilan une table telle que bilan = <Interroger>caisse {
	avec total = somme(montant), ttc = arrondi(somme(montant) × 1,2 ; 2) et moyen = moyenne(montant)
}
La table : #caisse.
<Dresser>un tableau de bilan {
	"total" en euros
	"ttc" en euros
}
```

| **Calcul sur des décimaux exacts** | **Résultat** |
| --- | --- |
| `+`, `−`, `×` entre eux, avec un entier ou avec un nombre écrit dans la requête (`× 1,2`) | décimal exact |
| `somme`, `min`, `max`, `arrondi(x, n)`, `abs` | décimal exact |
| `÷`, `moyenne`, `médiane`, `variance`, `écart-type`, et tout calcul avec un décimal ordinaire | décimal ordinaire |
| `décimal(x, 2)` | conversion en décimal à 2 décimales, de 1 à 9 décimales |
| `décimal(x)` | conversion en décimal ordinaire |

Dans un tableau, un décimal exact s'écrit avec toutes ses décimales, `0,10` ; `en euros`, `en pourcentage` et `le total de` le mettent en forme et l'additionnent sans passer par une valeur approchée.

| **Écrit** | **Réponse** |
| --- | --- |
| `montant = 0,125` dans une colonne à 2 décimales | modification annulée : « montant » de caisse porte des décimaux à 2 décimales : la valeur donnée est un nombre qui a plus de 2 décimales ou trop de chiffres |
| `montant un décimal à 12 décimales` | un décimal exact garde de 1 à 9 décimales — « un décimal à 2 décimales » |

**Un conteneur devient une table par `table(…)`**, une conversion comme `entier(x)` ou `date(x)`. La table obtenue est une table du document : elle s'interroge, se modifie et s'exporte. Le chemin inverse existe déjà : `carnet["notes"]` est une liste.

| **Argument** | **Table obtenue** | **Noms des colonnes** |
| --- | --- | --- |
| des listes de même longueur, `table(prénoms, notes)` | une colonne par liste, dans l'ordre des arguments | le nom de chaque variable |
| un dictionnaire de listes de même longueur | une colonne par clé, dans l'ordre d'écriture | les clés |
| un dictionnaire de valeurs simples | une ligne par entrée ; les clés, puis les valeurs | `clé` et `valeur` |
| une matrice | une ligne par ligne, une colonne par colonne | `avec les colonnes (…)`, obligatoire |
| une liste de p-uplets | une ligne par p-uplet, une colonne par composante | `avec les colonnes (…)`, obligatoire |

```docdg
soit prénoms une liste de chaînes de caractères telle que prénoms = ("Léa", "Hugo", "Zoé", "Abel")
soit notes une liste de décimaux telle que notes = (14,5 ; 11 ; 16 ; 9,5)
soit carnet une table telle que carnet = table(prénoms, notes)
soit reçus une table telle que reçus = <Interroger>carnet {
	où notes ⩾ 10
	trier par notes décroissantes
}
<Dresser>un tableau de reçus

soit trajets un dictionnaire de chaînes de caractères et d'entiers tel que trajets = {"Marche": 5, "Bus": 3, "Vélo": 2}
soit modes une table telle que modes = table(trajets) avec les colonnes ("mode", "élèves")
<Dresser>un tableau de modes

soit A une matrice 3×2 de décimaux telle que A = ((1 ; 2) ; (3 ; 4,5) ; (5 ; 6))
soit points une table telle que points = table(A) avec les colonnes ("x", "y")
<Représenter>graphiquement une statistique en nuage avec les données points

soit fiches une liste de p-uplets (chaîne de caractères, entier, décimal) telle que fiches = (("Léa" ; 8 ; 14,5) ; ("Hugo" ; 9 ; 11) ; ("Zoé" ; 8 ; 16))
soit groupe une table telle que groupe = table(fiches) avec les colonnes ("prénom", "âge", "note")
La table : #groupe.
```

`avec les colonnes (…)` remplace toujours les noms donnés par défaut ; il est obligatoire quand le conteneur n'en a pas à offrir — une matrice, une liste de p-uplets, une liste donnée par une expression comme `table(trier(notes))`. Les types viennent de la déclaration du conteneur : un entier reste un entier ; un décimal, un rationnel ou un réel donne un décimal, valeur approchée à 15 chiffres significatifs ; une chaîne de caractères, un booléen, une date, un horodatage ou une durée gardent leur type. Un conteneur vide donne une table vide, aux colonnes typées ; une valeur manquante reste manquante ; l'ordre est celui de l'écriture. Aucune forme n'est devinée : une liste de listes est refusée, et le message propose une matrice ou une liste de p-uplets ; un complexe, une pile, une file ou un objet sont refusés avec leur raison.

**Polars et pandas écrivent, DocDG relit.** Un fichier Arrow ou Parquet garde ses types ; DocDG les ramène aux siens :

| **Dans le fichier** | **Dans la table** |
| --- | --- |
| entiers de 8 à 64 bits | entiers |
| décimaux en simple ou double précision | décimaux |
| décimaux exacts (`Decimal`), jusqu'à 38 chiffres et 18 décimales | décimaux exacts, avec leur nombre de décimales ; sans décimale et jusqu'à 18 chiffres, des entiers |
| chaînes, catégories | chaînes de caractères |
| dates ; horodatages tous à minuit, comme pandas range les dates | dates |
| horodatages sans fuseau qui portent une heure | horodatages, à la microseconde près |
| durées, heures | durées, à la microseconde près |
| horodatages avec fuseau | chaînes de caractères, au format ISO, avec leur fuseau |
| valeur nulle, `NaN` | valeur manquante |
| listes, structures, binaire | refusé : la colonne est nommée |

**Une base de données DuckDB ou SQLite se lit par ses tables.** Enregistrez la base de données à côté du document ou dans un sous-dossier, puis nommez sa table ou sa vue. L’extension usuelle d’une base de données DuckDB est `.duckdb` ; un fichier DuckDB nommé `.db` convient aussi. Une base de données SQLite — le `.db` des travaux pratiques de NSI et de classes préparatoires — se lit et s’interroge de la même façon, sans conversion : à l’ouverture, DocDG verse ses tables et ses vues dans DuckDB, qui exécute les requêtes. Le fichier n’est jamais modifié. Une base de données SQLite est reprise jusqu’à 256 Mio. Une base de données tenue par un serveur PostgreSQL, MySQL ou MariaDB se joint directement par un fichier `.connexion` (voir plus bas) ; celle d’un serveur SQL Server ou Oracle s’exporte d’abord vers un fichier `.duckdb` : [le guide des données](docs/DONNEES_DUCKDB_D2.md#apporter-une-base-de-données-dun-autre-système) donne les commandes.

**Syntaxe :** `soit NOM une table telle que NOM = <Lire>la table "TABLE" de la base de données "CHEMIN"`

```docdg
soit clients une table telle que clients = <Lire>la table "clients" de la base de données "DONNEES/magasin.duckdb"
La table : #clients.
<Dresser>un tableau de clients
```

Le nom de la table est, comme le chemin de la base de données, une chaîne de caractères : il s'écrit toujours entre guillemets, qu'il porte une espace ou non — `<Lire>la table "Élèves 2026" de la base de données "ecole.db"`.

**Une base de données se déclare une fois.** Quand un document lit plusieurs tables d'une même base de données, on la déclare par son système et son fichier ; ses tables se lisent ensuite par son nom, sans guillemets, et une requête s'adresse à elle directement. Le type s'appelle `base de données`, en toutes lettres.

**Syntaxe :** `soit NOM une base de données telle que NOM = <Connecter>la base de données SYSTÈME "CHEMIN"` — le système est `DuckDB` ou `SQLite` pour un fichier, `PostgreSQL`, `MySQL` ou `MariaDB` pour un serveur, écrit ainsi.

```docdg
soit universite une base de données telle que universite = <Connecter>la base de données SQLite "DONNEES/scolarite.sqlite"
soit salles une table telle que salles = <Lire>la table "salle" de la base de données universite
soit plan une table telle que plan = <Lire>les tables de la base de données universite
soit amphis une table telle que amphis = <Interroger>universite {
	SELECT batiment, COUNT(*) AS salles FROM salle WHERE capacite >= 60 GROUP BY batiment ORDER BY batiment
}
La base de données : #universite. Elle compte #{longueur(salles)} salles.
<Dresser>un tableau d'amphis
```

`<Lire>les tables de la base de données …` donne la structure de la base de données sous forme de table, une ligne par colonne : `table`, `colonne`, `type` — tel que la base de données le déclare —, `obligatoire` et `clé`. Elle se dresse et s'interroge comme une autre ; elle s'écrit aussi avec un chemin entre guillemets. Une base de données n'est pas une table : elle ne se dresse pas et ne s'exporte pas. La forme de la 4.1, avec le chemin entre guillemets à chaque lecture, reste valide.

| **Écrit** | **Réponse** |
| --- | --- |
| `<Connecter>la base de données duckdb "m.duckdb"` | « duckdb » s'écrit « DuckDB » : « <Connecter>la base de données DuckDB "…" » |
| `<Connecter>la base de données SQLite "m.duckdb"` | « m.duckdb » est une base de données DuckDB : écrivez « <Connecter>la base de données DuckDB "m.duckdb" » |
| `<Lire>la table "salle" de la base de données ecole`, sans déclaration | « ecole » n'est pas une base de données du document : déclarez-la avant — « soit meteo une base de données telle que meteo = <Connecter>la base de données DuckDB "meteo.duckdb" » —, ou nommez son fichier entre guillemets |
| `<Connecter>la base de données Oracle "ecole.connexion"` | DocDG ne joint pas un serveur Oracle : il joint PostgreSQL, MySQL et MariaDB — recopiez le script de la base de données entre les accolades de « <Connecter>la base de données Oracle { », ou exportez ses tables en fichier .duckdb, .parquet ou .csv |

**Une base de données se définit aussi par son script.** Un énoncé de TP donne ses tables et leurs lignes : ce script s'écrit dans le document, entre les accolades de la déclaration, et la base de données est bâtie à chaque composition — sans fichier ni serveur.

```docdg
soit club une base de données telle que club = <Connecter>la base de données DuckDB {
	CREATE TABLE adherent (id INTEGER PRIMARY KEY, prenom VARCHAR, ville VARCHAR);
	INSERT INTO adherent VALUES (1, 'Zoé', 'Lyon'), (2, 'Noël', 'Bron'), (3, 'Léa', 'Lyon');
}
soit lyonnais une table telle que lyonnais = <Interroger>club {
	SELECT prenom FROM adherent WHERE ville = 'Lyon' ORDER BY prenom
}
<Dresser>un tableau de lyonnais
```

| Règle | Raison |
| --- | --- |
| Le script crée des tables et les remplit ; `COPY`, `ATTACH`, `INSTALL`, `SET` et leurs pareils sont refusés, et aucune fonction n'y lit un fichier | un document reçu ne doit ni lire ni écrire sur votre disque |
| Une faute est dite à sa ligne du script | « ligne 3 du script — … » |
| 2 000 lignes au plus | au-delà, la base de données s'enregistre en fichier `.duckdb`, que le document nomme |
| Le nom du système dit le langage du script | DuckDB, MySQL, MariaDB, PostgreSQL, SQL Server, Oracle ou SQLite : voir « Un script écrit pour un autre système » |
| L'accolade qui ferme est seule sur sa ligne | un script peut ainsi contenir n'importe quelle chaîne |
| `<Interroger>` lit ; pour écrire, `<Exécuter>` | voir ci-dessous |

**`<Exécuter>` écrit dans une base de données définie par son script.** Il s'écrit seul, en début de ligne, comme `<Mettre à jour>` pour une table ; ses instructions s'enchaînent, chacune close par « ; ». Il n'affiche rien : la suite du document lit la base de données ainsi changée.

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

| Règle | Raison |
| --- | --- |
| Une faute annule tout le bloc | « exécution annulée : ligne 2 des instructions — … » ; la base de données reste comme avant le bloc |
| Rien n'est durable | la base de données est rebâtie à chaque composition : `<Exécuter>` ne s'applique jamais deux fois |
| Sur un fichier ou sur un serveur, `<Exécuter>` est refusé | DocDG ne modifie jamais un fichier, et ne fait que lire sur un serveur |

**Un script écrit pour un autre système est traduit.** Le script d'un TP est souvent écrit pour MySQL, PostgreSQL, SQL Server ou Oracle : nommez ce système, DocDG traduit le script et l'exécute sans serveur. Les requêtes et les instructions qui suivent s'écrivent dans le même langage.

```docdg
soit papeterie une base de données telle que papeterie = <Connecter>la base de données MySQL {
	CREATE TABLE `article` (
		`id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
		`libelle` VARCHAR(40) NOT NULL,
		`prix` DECIMAL(6,2) NOT NULL,
		`rayon` VARCHAR(20) DEFAULT 'divers',
		PRIMARY KEY (`id`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
	INSERT INTO `article` (`libelle`, `prix`) VALUES ('Cahier', 2.40), ('Stylo', 1.15), ('Gourde', 9.90);
}
soit plus_chers une table telle que plus_chers = <Interroger>papeterie {
	SELECT `id`, `libelle`, `prix`, `rayon` FROM `article` ORDER BY `prix` DESC LIMIT 0, 2
}
<Dresser>un tableau de plus_chers
```

| Ce qui est repris | Ce qui en est fait |
| --- | --- |
| Tables, colonnes, `NOT NULL`, clés primaires, `UNIQUE`, valeurs par défaut simples | gardés ; les types sont ramenés à ceux de DocDG (`DATETIME`, `NVARCHAR(40)`, `NUMBER(10)`, `VARCHAR2`, `BIT`, `TINYINT(1)`…) |
| `AUTO_INCREMENT`, `IDENTITY`, `SERIAL`, `GENERATED … AS IDENTITY` | la colonne se numérote seule |
| Une valeur par défaut « maintenant » : `CURRENT_TIMESTAMP`, `NOW()`, `GETDATE()`, `SYSDATE` | l'instant où la base de données est bâtie, en temps universel |
| Les types horaires avec fuseau : `TIMESTAMP WITH TIME ZONE`, `DATETIMEOFFSET` | ramenés à un horodatage sans fuseau, en temps universel |
| Noms entre accents graves ou entre crochets, chaînes `N'…'`, guillemets échappés de MySQL, `dbo.`, `public.`, `GO` | réécrits |
| `SELECT TOP 5`, `LIMIT 10, 5`, `ISNULL`, `NVL`, `FROM dual` | réécrits |
| Clés étrangères, `CHECK`, index, options de table (`ENGINE=…`), `SET`, `USE`, `GRANT`, `COMMIT` | laissés de côté : ils ne changent pas les lignes |
| Déclencheurs, procédures, fonctions, blocs `BEGIN … END`, `DELIMITER` | refusés à leur ligne : ils demandent un vrai serveur |

**La limite à connaître.** La base de données est exécutée par DuckDB après traduction, pas par MySQL ni par Oracle. Les résultats peuvent différer du vrai serveur sur quelques points : comparaison de textes sans égard à la casse, division de deux entiers, fonctions de date. Deux noms qui ne diffèrent que par la casse sont confondus. Une instruction que DocDG ne sait pas traduire est refusée à sa ligne, avec le message de DuckDB.

**Un serveur de bases de données se joint par un fichier de connexion.** PostgreSQL, MySQL et MariaDB se déclarent comme une base de données en fichier ; `<Connecter>` nomme alors un fichier `.connexion`, rangé dans le dossier du document. C'est lui, et lui seul, qui dit où est le serveur : un document ne porte jamais ni adresse ni mot de passe.

```text
soit ecole une base de données telle que ecole = <Connecter>la base de données PostgreSQL "ecole.connexion"
soit departements une table telle que departements = <Lire>la table "departement" de la base de données ecole
soit plan une table telle que plan = <Lire>les tables de la base de données ecole
soit plancher ∈ ℕ tel que plancher = 170 000
soit riches une table telle que riches = <Interroger>ecole {
	SELECT nom || ' (' || batiment || ')' AS departement, budget
	FROM departement WHERE budget >= :plancher ORDER BY budget DESC LIMIT 3
}
```

Le fichier de connexion est un texte, une clé par ligne ; une ligne qui commence par `#` est un commentaire.

```text
sgbd : PostgreSQL
serveur : sql.exemple.fr
port : 5432
base : scolarite
identifiant : lecture
mot de passe : …
```

| **Clé** | **Rôle** |
| --- | --- |
| `sgbd` | `PostgreSQL`, `MySQL` ou `MariaDB` ; il doit être celui de la phrase, et celui du serveur — un MariaDB annoncé MySQL est refusé, parce que le nom dit au lecteur le dialecte des requêtes |
| `serveur` | le nom ou l'adresse du serveur, sans protocole ni port |
| `port` | facultatif : 5432 pour PostgreSQL, 3306 pour MySQL et MariaDB |
| `base` | la base de données du serveur |
| `identifiant` | le compte ; un compte qui ne fait que lire est le bon |
| `mot de passe` | facultatif. Écrit, c'est le compte partagé d'une salle de TP, et le fichier voyage avec le dossier. Absent, DocDG le demande, une fois par session, sans l'enregistrer |
| `chiffrement` | `exigé` ou `sans`. Sans cette clé, la connexion est chiffrée et le certificat du serveur vérifié, sauf vers `localhost` ou `127.0.0.1`. `sans` envoie le mot de passe en clair : il ne convient qu'à un serveur de la salle |
| `certificat` | facultatif : le fichier PEM de l'autorité qui a signé le certificat du serveur, quand le poste ne la connaît pas |

Ce qui diffère d'une base de données en fichier :

| **Règle** | **Pourquoi** |
| --- | --- |
| La première connexion d'un document à un serveur attend votre accord | les documents s'échangent : en ouvrir un ne doit pas suffire à joindre un serveur |
| Une requête s'écrit dans le dialecte du serveur, et une seule à la fois | `<Interroger>ecole { … }` l'envoie telle quelle ; les variables du document y entrent sous leur nom précédé de deux points |
| Seule la lecture est admise | une instruction qui ne commence pas par `SELECT`, `WITH`, `VALUES`, `SHOW` ou `EXPLAIN` n'est pas envoyée, et la requête s'exécute dans une transaction en lecture seule ; le compte du serveur reste la vraie garantie |
| Le serveur est lu une fois par session | DocDG recompose à chaque frappe ; il ne rejoint le serveur que pour une lecture nouvelle, ou sur « Actualiser les bases de données » |
| Une requête est interrompue après 30 secondes, et une table porte un million de lignes au plus | le plafond est annoncé quand il coupe |
| Sans réseau, la table est remplacée par un message | le reste du document se compose. Un document qui doit circuler lit plutôt un fichier : exportez les tables lues en `.duckdb`, `.parquet` ou `.arrow` |

Les types sont ceux que le serveur déclare : entiers, décimaux, décimaux exacts avec leurs décimales (`NUMERIC`, `DECIMAL`), dates, horodatages, durées (`TIME`, `INTERVAL`), booléens (`BOOLEAN`, et `TINYINT(1)` sous MySQL et MariaDB), chaînes de caractères pour tout le reste. Un horodatage avec fuseau reste une chaîne ; une colonne binaire est refusée.

| **Situation** | **Réponse** |
| --- | --- |
| première connexion | la connexion à sql.exemple.fr (PostgreSQL, base de données « scolarite », compte « lecture ») attend votre accord : un document ne joint un serveur qu'avec lui |
| mauvais mot de passe | le serveur sql.exemple.fr refuse le compte « lecture » : l'identifiant ou le mot de passe ne conviennent pas — le mot de passe n'est jamais cité |
| serveur éteint | le serveur sql.exemple.fr ne répond pas sur le port 5432 |
| `<Interroger>ecole { DELETE FROM departement }` | une requête envoyée à un serveur ne fait que lire : elle commence par SELECT, WITH, VALUES, SHOW ou EXPLAIN, et non par « DELETE » |
| `<Lire>la table "departement" de la base de données "ecole.connexion"` | « ecole.connexion » décrit un serveur : déclarez la base de données par <Connecter>, puis nommez-la sans guillemets |
| `hôte : sql.exemple.fr` dans le fichier | ligne 2 : « hôte » n'est pas une clé d'un fichier de connexion ; les clés : sgbd, serveur, port, base, identifiant, mot de passe, chiffrement, certificat |

**Dans l'application**, la demande paraît en bandeau au-dessus du document, sans interrompre la frappe : elle nomme le serveur, la base de données et le compte, dit si la connexion est chiffrée, et propose « Autoriser » ou « Refuser ». Si le fichier de connexion ne porte pas de mot de passe, le bandeau le demande dans un champ masqué ; il n'est gardé que pour la session, et un mot de passe que le serveur refuse est redemandé. L'accord vaut pour ce document, ce serveur et ce compte, jusqu'à la fermeture de DocDG. « Actualiser les bases de données » se trouve dans l'intercalaire Fichier, groupe Tables, dès qu'un document joint un serveur : il relit les tables et propose de nouveau une connexion refusée.

DocDG ne joint pas de serveur SQL Server ni Oracle : leurs bases de données se recopient par leur script, comme ci-dessus.

**Un document dit d'où viennent ses données.** `<Lire>les sources du document` donne la table de tout ce que le document a lu jusque-là — fichiers, classeurs, bases de données, serveurs —, dans l'ordre des lectures. Elle se place en fin de document, et s'interroge et se dresse comme une autre.

```docdg
soit alertes une table telle que alertes = <Lire>le fichier "DONNEES/alertes.csv"
soit sources une table telle que sources = <Lire>les sources du document
soit annexe une table telle que annexe = <Interroger>sources {
	avec source, nature, lignes, empreinte
}
<Dresser>un tableau d'annexe
```

| Colonne | Ce qu'elle dit |
| --- | --- |
| `source` | le fichier, tel que le document le nomme ; pour un serveur, son fichier `.connexion` — jamais son adresse ; « le document » pour une base de données définie par son script |
| `objet` | la table, la feuille, « requête » ou « structure » ; vide pour un fichier lu en entier |
| `nature` | fichier CSV, classeur, fichier Parquet, base de données DuckDB, serveur PostgreSQL… |
| `lignes`, `colonnes` | ce que la lecture a rendu |
| `empreinte` | les seize premiers caractères de l'empreinte SHA-256 du fichier : `shasum -a 256 fichier` la redonne, et elle change dès qu'un octet change |
| `date` | la dernière modification du fichier ; pour un serveur, l'instant de la lecture |

Une même source lue deux fois ne compte qu'une fois. Placée avant les lectures, la demande répond qu'aucune source n'a encore été lue.

**Une requête remplit une table.** `<Interroger>` exécute une requête SQL et range son résultat dans une table, qui s'emploie comme toute autre : par ses colonnes, dans un tableau, dans un diagramme.

**Syntaxe :** `soit NOM une table telle que NOM = <Interroger>la base de données "CHEMIN" { REQUÊTE }` — la requête s'écrit entre accolades, sur la ligne ou sur plusieurs ; `<Interroger>` n'apparaît que là, dans la déclaration d'une table.

```docdg
soit ventes une table telle que ventes = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT rayon, SUM(quantite * prix) AS total
	FROM commandes
	JOIN produits ON produits.id = commandes.produit
	GROUP BY rayon
	ORDER BY total DESC
}
<Dresser>un tableau de ventes
<Représenter>graphiquement une statistique en barres avec les données ventes
Le premier rayon est « #{ventes["rayon", 1]} », pour #{ventes["total", 1]} €.
```

**La requête s’écrit en SQL DuckDB.** Les chaînes SQL se mettent entre apostrophes et les identifiants délimités entre guillemets doubles. On peut employer des jointures, des agrégations, des fenêtres, des expressions de table communes et des tableaux croisés à catégories explicites.

**La requête lit les données.** DocDG ouvre la base de données du document en lecture seule. Le bloc accepte une seule interrogation. La limite d’exécution est de cinq secondes.

**Une requête lit aussi les fichiers du dossier du document.** Un fichier CSV, Parquet ou JSON se nomme entre apostrophes, à la place d’une table : DuckDB le lit lui-même, sans passer par `<Lire>` et sans la borne de 32 Mio. Une même requête joint ainsi une table de la base de données, un fichier Parquet, un fichier CSV et une table du document. Sans base de données, on écrit `<Interroger>les fichiers { REQUÊTE }` — ou `<Interroger>les tables { … }`, les deux formes acceptent tables et fichiers.

```docdg
soit bilan une table telle que bilan = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT p.rayon, SUM(c.quantite * p.prix) AS total, MAX(r.remise) AS remise
	FROM commandes AS c
	JOIN produits AS p ON p.id = c.produit
	JOIN read_csv('DONNEES/remises.csv') AS r USING (rayon)
	GROUP BY p.rayon
	ORDER BY total DESC
}
<Dresser>un tableau de bilan
```

```docdg
soit classes une table telle que classes = <Interroger>les fichiers {
	SELECT Classe, COUNT(*) AS effectif, ROUND(AVG(Note), 2) AS moyenne
	FROM read_csv('DONNEES/classe.csv', decimal_separator = ',')
	GROUP BY Classe
	ORDER BY Classe
}
<Dresser>un tableau de classes
```

| **Dans la requête** | **Ce qui est lu** |
| --- | --- |
| `FROM 'ventes.parquet'`, `FROM 'ventes.csv'`, `FROM 'mesures.json'` | le fichier, reconnu à son extension |
| `read_csv('notes.csv', decimal_separator = ',')` | un CSV à la française : point-virgule entre les champs, virgule décimale |
| `read_parquet('ventes.parquet')`, `read_json('mesures.json')` | le lecteur DuckDB du format, avec ses options |
| `read_csv('mois_*.csv')`, `read_parquet(['a.parquet', 'b.parquet'])` | plusieurs fichiers de même forme, lus comme une seule table |

Le nom du fichier s’écrit en toutes lettres, relativement au dossier du document : la requête ne sort pas de ce dossier, et DuckDB lui-même n’a accès à rien d’autre. Quand le fichier change, la table est recalculée. Dans `read_csv`, DuckDB devine le séparateur et les dates, mais non la virgule décimale : on la lui dit par `decimal_separator = ','`. `<Lire>` reste la voie des fichiers à la française — virgule décimale, dates `jj/mm/aaaa`, `vrai` et `faux` — qu’il type sans option.

**Une requête peut dépasser la mémoire.** DuckDB travaille dans 512 Mio ; au-delà, un tri, une jointure ou un regroupement débordent sur le disque, dans le dossier temporaire du système, jusqu’à 4 Gio. Le résultat, lui, reste une table du document : un million de lignes au plus.

**Un paramètre reçoit une variable du document.** Dans la requête, `:seuil` prend la valeur de la variable `seuil` — un nombre, une chaîne, un booléen, une date, un horodatage ou une durée. La valeur est liée à la requête, jamais recopiée dans son texte : c'est la requête préparée, celle qu'on enseigne contre l'injection.

```docdg
soit seuil ∈ 𝔻 tel que seuil = 12,5
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit bons une table telle que bons = <Interroger>les tables {
	SELECT "Élève", Note
	FROM classe
	WHERE Note >= :seuil
	ORDER BY Note DESC
}
<Dresser>un tableau de bons
```

Le paramètre porte le nom de la variable ; les formes sans nom (`?`, `?1`) et les autres préfixes (`@`) sont refusés, comme un paramètre que le document ne déclare pas.

**Chaque colonne du résultat reçoit le type de ses valeurs :**

| **Valeurs rendues par DuckDB** | **Type de la colonne** |
| --- | --- |
| des entiers | liste d'entiers |
| des réels, ou des entiers et des réels | liste de décimaux |
| des décimaux SQL de type `DECIMAL(p, s)` ou `NUMERIC(p, s)` | liste de décimaux à s décimales, sans arrondi ; `DECIMAL(p, 0)`, jusqu'à 18 chiffres, donne des entiers |
| des textes | liste de chaînes de caractères |
| des dates SQL de type `DATE` | liste de dates |
| des horodatages SQL de type `TIMESTAMP`, quelle que soit leur précision | liste d'horodatages |
| des durées SQL de type `INTERVAL`, des heures de type `TIME` | liste de durées |
| une durée comptée en mois ou en années (`INTERVAL 2 MONTH`) | refusé : un mois n'a pas de longueur fixe |
| un horodatage avec fuseau (`TIMESTAMPTZ`) | refusé : la colonne est nommée ; `CAST(… AS TIMESTAMP)` ou `CAST(… AS VARCHAR)` la convertit |
| des booléens SQL | liste de booléens |
| `NULL` | valeur manquante |
| des données binaires, une valeur infinie | refusé : la colonne est nommée |

La comparaison `prix > 3 AS cher` produit un booléen, `year(jour)` un entier et `strftime(jour, '%Y')` du texte. Chaque colonne du résultat doit avoir un nom distinct. Employez `AS` pour distinguer deux colonnes homonymes.

**Les tables du document s'interrogent aussi.** Une requête voit, sous leur nom, les tables déjà déclarées — celle d'un CSV, celle d'un fichier Parquet, le résultat d'une autre requête. Sans base de données, on écrit `<Interroger>les tables { REQUÊTE }`.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit bilan une table telle que bilan = <Interroger>les tables {
	SELECT Classe, COUNT(*) AS effectif, COUNT(Note) AS notes, AVG(Note) AS moyenne,
		MIN("Né le") AS aîné
	FROM classe
	WHERE Externe
	GROUP BY Classe
}
<Dresser>un tableau de bilan
```

Dans la requête, les dates et les booléens gardent leurs types DuckDB `DATE` et `BOOLEAN`. Un nom de colonne contenant une espace s’écrit entre guillemets doubles, par exemple `"Né le"`. Avec une base de données, les tables du document s'ajoutent aux siennes, et une jointure les réunit. Si un même nom désigne une table de la base de données et une autre table du document, la requête est refusée : on renomme la table du document.

```docdg
soit remises une table telle que remises = <Lire>le fichier "DONNEES/remises.csv"
soit tarif une table telle que tarif = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT libelle, prix, remise, ROUND(prix * (1 - remise / 100.0), 2) AS net
	FROM produits
	JOIN remises ON remises.rayon = produits.rayon
	ORDER BY libelle
}
<Dresser>un tableau de tarif
```

**Une table du document s'interroge aussi en français.** Quand le sujet de `<Interroger>` est une table du document, la requête s'écrit avec le vocabulaire du cours de bases de données, dans l'ordre des clauses de SQL, et avec l'écriture de DocDG : virgule décimale, dates `jj/mm/aaaa`, variables du document par leur dièse. Une liste s'écrit comme une phrase, `nom, prénom et note` : la virgule sépare, « et » précède le dernier élément, et une condition qui contient « et » se met entre parenthèses ; le point-virgule reste celui des arguments d'une fonction, des ensembles et des intervalles. DocDG traduit la requête en SQL et la confie à DuckDB, avec les mêmes garanties : lecture seule, requête préparée, 5 secondes au plus.

| **Clause, dans cet ordre** | **SQL** | **Terme du cours** |
| --- | --- | --- |
| `avec a, b et c = expression` ; sans `avec`, toutes les colonnes | `SELECT a, b, expression AS c`, `SELECT *` | projection |
| `avec a, sans doublons`, `avec … et toutes les colonnes sauf d et e` | `SELECT DISTINCT a`, les autres colonnes | projection |
| `<Interroger>p = t {` | `FROM t AS p` | renommage |
| `joindre t2 sur condition`, `joindre t2 sur a et b` | `JOIN … ON …`, `JOIN … USING (a, b)` | jointure |
| `joindre à gauche`, `joindre à droite`, `joindre complètement`, `joindre naturellement t2` | `LEFT`, `RIGHT`, `FULL OUTER`, `NATURAL JOIN` | jointure externe, naturelle |
| `croiser m = t2` | `CROSS JOIN` | produit cartésien |
| `où condition` | `WHERE` | sélection |
| `regrouper par a et b` | `GROUP BY a, b` | agrégation |
| `dont condition`, sur la ligne de `regrouper par` ou sur la suivante | `HAVING` | sélection des groupes |
| `trier par a décroissant, puis par b` ; `…, les manquantes en premier` | `ORDER BY a DESC, b ASC`, `NULLS FIRST` | tri |
| `limiter à 3 lignes`, `à 1 ligne`, `aux lignes 11 à 20` | `LIMIT`, `OFFSET` | — |

```docdg
soit seuil ∈ 𝔻 tel que seuil = 12,5
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit bons une table telle que bons = <Interroger>classe {
	avec classe["Élève"], Note et pourcentage = Note ÷ 20 × 100
	où Note ⩾ #seuil et classe["Né le"] ∈ [01/01/2014, 31/12/2014]
	trier par Note décroissante, puis par Élève
}
<Dresser>un tableau de bons

soit bilan une table telle que bilan = <Interroger>classe {
	avec Classe, élèves = effectif(), notés = effectif(Note),
		médiane = médiane(Note) et externes = effectif(où Externe)
	regrouper par Classe dont élèves ⩾ 2
	trier par Classe
}
<Dresser>un tableau de bilan
```

**Un nom, d'abord, puis son emploi.** `c = expression` nomme une colonne calculée ; le nom s'emploie dans la suite de la liste et dans toutes les clauses qui suivent, sans recopier l'expression : DocDG la recopie dans le SQL, comme l'exige la norme. Un nom n'existe qu'après sa définition, et il ne reprend pas celui d'une colonne, majuscules comprises. Une table se nomme de même : après `p = releves`, elle ne se désigne plus que par `p`, `p["Jour"]`. Un nom d'agrégat sélectionne des groupes, dans `dont`, jamais des lignes.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit admis une table telle que admis = <Interroger>classe {
	avec Élève, Classe, Note et décision = si Note ⩾ 10 { "admis" } sinon { "ajourné" }
	où décision = "admis"
	trier par Note décroissante
}
<Dresser>un tableau d'admis
```

**Les conditions.** `=`, `≠`, `<`, `⩽`, `>`, `⩾` ; `et`, `ou`, `non` ; `x ∈ [a, b]` (`BETWEEN`), `x ∈ {"6A", "6B"}` (`IN`), `x ∈ t["col"]` (`IN (SELECT …)`, sur les valeurs présentes de la colonne), et `∉` pour leur contraire ; `x est manquante`, `x n'est pas manquante` (`IS NULL`) ; `nom commence par "Ma"`, `finit par "on"`, `contient "ar"`, `correspond au modèle "M_r%"`, qui comparent les caractères exactement, majuscules et accents compris ; `il existe une ligne k de t où …`, `il n'existe aucune ligne k de t où …` (`EXISTS`) ; `x > toutes les valeurs de t["col"]`, `x > l'une des valeurs de t["col"]`. Une valeur manquante rend la comparaison inconnue, et la ligne n'est pas retenue : `x ∈ t["col"]` et `x ∉ t["col"]` sont tous deux inconnus pour un `x` manquant. Sur une colonne vide, « toutes » est vrai et « l'une » est faux, comme en mathématiques.

**Les expressions.** `+`, `−`, `×`, `÷`, `%` ; `÷` rend toujours un décimal : `7 ÷ 2` vaut 3,5, et une division par zéro donne une valeur manquante. `+` met deux chaînes bout à bout, un nombre s'y écrivant avec sa virgule et une date en `jj/mm/aaaa` ; une date plus un entier avance d'autant de jours, et la différence de deux dates est un nombre de jours. Un horodatage s'écrit dans la requête comme dans le document, `Début ⩾ 14/07/2025 16:00`, et se compare à une date, qui vaut alors minuit. La différence de deux horodatages est une durée, `Fin − Début` ; une durée s'écrit `1:30` et s'ajoute à un horodatage, `Début + 1:30`. `si condition { a } sinon { b }` choisit une valeur, avec les accolades de `si` partout dans DocDG ; `selon la valeur de x { [0, 10[ { "insuffisant" } [10, 14[ { "assez bien" } sinon { "bien" } }` range une valeur dans ses cas, comme partout dans DocDG, une valeur manquante ne choisissant aucun cas ; `note1 à défaut note2 à défaut 0` prend la première valeur présente (`COALESCE`).

| **Fonctions** | **SQL** |
| --- | --- |
| `arrondi(x, 1)`, `abs(x)`, `racine(x)`, `partie entière(x)` | `ROUND`, `ABS`, `SQRT`, `FLOOR` |
| `longueur(s)`, `majuscule(s)`, `minuscule(s)`, `s[1 à 3]`, `remplacer(s, "a", "b")`, `élaguer(s)`, `indice de("a", s)` | `LENGTH`, `UPPER`, `LOWER`, `SUBSTR`, `REPLACE`, `TRIM`, `INSTR` |
| `année(d)`, `mois(d)`, `jour(d)`, `jour de la semaine(d)` — du lundi, 1, au dimanche, 7 — d'une date ou d'un horodatage | `strftime` |
| `heure(h)`, `minute(h)`, `seconde(h)` d'un horodatage ou d'une durée ; `date(h)` en donne le jour | `hour`, `minute`, `second`, `CAST(… AS DATE)` |
| `heures(d)`, `minutes(d)`, `secondes(d)`, `jours(d)` : une durée comptée dans une unité, en décimal | `epoch` |
| `entier(x)`, `décimal(x)`, `décimal(x, 2)` — exact, à 2 décimales —, `chaîne(x)`, `date(x)`, `horodatage(x)`, `durée(x)` | `CAST` |
| `effectif()`, `effectif(x)`, `effectif(où condition)`, `effectif(x sans doublons)` | `COUNT(*)`, `COUNT(x)`, `COUNT(*) FILTER (WHERE …)`, `COUNT(DISTINCT x)` |
| `somme`, `moyenne`, `médiane`, `min`, `max`, `variance`, `écart-type` | `SUM`, `AVG`, …, au sens de `<Calculer>` pour la variance |
| `énumération(nom, ", ")` | `GROUP_CONCAT` |

Les fonctions sont celles du langage du document, sous le même nom et avec les mêmes indices : `majuscule`, `élaguer`, `remplacer`, la tranche `s[1 à 3]`, bornes incluses, et `indice de("a", s)` comptent les caractères à partir de 1, comme `m[1]` — à partir de 0 quand l'entête porte `indice: 0;` ; une absence donne 0 (−1). Un nom composé conserve sa graphie française : `écart-type(Note)`, `jour de la semaine(Jour)`, comme `<table des matières>`. `écart type(Note)`, sans trait d’union, est refusé avec la forme attendue. Les agrégats écartent les valeurs manquantes. Un nom nu désigne une colonne, ou un nom donné dans `avec` ; une colonne dont le nom porte une espace, ou qui existe dans deux tables jointes, se qualifie : `classe["Né le"]`.

**Les calculs par fenêtre.** Un agrégat suivi de `par` calcule sur le groupe de chaque ligne sans regrouper les lignes ; dans les parenthèses, un ordre écrit comme dans `trier par` en fait un rang, un cumul ou une moyenne mobile : `moyenne(Note) par Classe`, `rang(Note décroissante) par Classe`, `numéro(Jour)`, `cumul(Pluie, Jour) par Station`, `précédente(x, Jour)`, `suivante(x, Jour)`, `moyenne mobile(x, 7, Jour)` — sept observations, et non sept jours de calendrier. Plusieurs groupes s'écrivent `par (a et b)`. À ordre égal, `numéro`, `précédente` et `suivante` départagent par l'ordre de lecture, et `cumul` donne la même valeur aux lignes ex æquo. Un calcul par fenêtre nommé sert ensuite dans `où` : les conditions reliées par « et » qui n'en parlent pas sélectionnent les lignes avant le calcul, les autres après ; une condition qui mêle les deux par « ou » est refusée.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit au_dessus une table telle que au_dessus = <Interroger>classe {
	avec Élève, Classe, Note, moyenne_classe = arrondi(moyenne(Note) par Classe, 2)
		et rang_dans_la_classe = rang(Note décroissante) par Classe
	où Note > moyenne_classe
	trier par Classe
}
<Dresser>un tableau d'au_dessus
```

**Les opérations sur des tables** s'écrivent comme en mathématiques, et chacune se lit comme au tableau : `a ∪ b` ou `a union b`, `a ∪ b avec les doublons`, `a ∩ b` ou `a inter b`, `a ∖ b` ou `a privée de b` portent sur deux tables de mêmes colonnes ; `a × b`, lu « a croix b », est le produit cartésien, dont les colonnes portent des noms distincts. Une opération sur des tables s'interroge comme une table : `<Interroger>u = (a ∪ b) { … }`. Dans une interrogation, `croiser m = t` écrit le produit cartésien, et `où` en fait une jointure : `joindre … sur …` en est la forme abrégée.

```docdg
soit classe une table telle que classe = <Lire>le fichier "DONNEES/classe.csv"
soit sixieme_a une table telle que sixieme_a = <Interroger>classe {
	avec Élève et Classe
	où Classe = "6A"
}
soit externes une table telle que externes = <Interroger>classe {
	avec Élève et Classe
	où Externe
}
soit les_deux une table telle que les_deux = sixieme_a ∩ externes
<Dresser>un tableau de les_deux
```

**Une table se définit par ses colonnes, et se modifie.** Une table définie par ses colonnes, chacune avec son type et ses contraintes, commence vide ; chaque écriture vérifie ses contraintes, et une commande fautive est annulée en entier : « modification annulée : … ». Les commandes d'écriture modifient la table du document à partir de leur ligne, comme `←` une variable ; le fichier et la base de données ne sont jamais écrits, et le résultat se garde par l'export. Une table déclarée avant une modification garde l'état qu'elle avait : c'est une valeur. Un tableau montre la table telle qu'elle est à la fin de son paragraphe : une ligne vide sépare l'avant de l'après.

Le type d'une colonne s'écrit avec son article : `un entier`, `un décimal`, `une chaîne de caractères`, `un décimal à 2 décimales` pour un décimal exact, `un booléen`, `une date`, `un horodatage` ou `une durée`.

| **Contrainte** | **SQL** |
| --- | --- |
| `id un entier, clé primaire` ; sur plusieurs colonnes, une ligne `clé primaire station et mois` | `PRIMARY KEY` |
| `obligatoire`, `unique` ; sur plusieurs colonnes, une ligne `unique a et b` | `NOT NULL`, `UNIQUE` |
| `par défaut faux` | `DEFAULT` |
| `à valeurs dans [0, 20]`, `à valeurs dans {"CP", "CE1"}` ; une ligne `contrainte début ⩽ fin` | `CHECK` |
| `clé étrangère vers parents["id"]`, suivie de `supprimée avec lui` ou `mise à manquante avec lui` | `REFERENCES`, `ON DELETE CASCADE`, `ON DELETE SET NULL` |

| **Commande** | **SQL** |
| --- | --- |
| `<Insérer>dans t avec a, b et c {`, puis une ligne de valeurs par ligne, `1 ; "Léa" ; 15`, une place vide pour une valeur manquante | `INSERT INTO t (a, b, c) VALUES …` |
| `<Insérer>dans t { a = 1, b = "Léa" }`, chaque valeur nommée | `INSERT INTO … VALUES …` |
| `<Insérer>dans t, en remplaçant les lignes de même clé { … }`, `…, en ignorant les lignes de même clé` | `INSERT OR REPLACE`, `INSERT OR IGNORE` |
| `<Insérer>dans archive les lignes d'anciens` | `INSERT INTO … SELECT …` |
| `<Mettre à jour>t où condition { colonne ← valeur }`, `<Mettre à jour>toutes les lignes de t { … }` | `UPDATE … SET … WHERE …` |
| `<Supprimer>les lignes de t où condition`, `<Supprimer>toutes les lignes de t` | `DELETE FROM …` |
| `<Renommer>t["a"] en "b"`, `<Renommer>t en u` | `ALTER TABLE … RENAME` |
| `<Ajouter>à t c un décimal, par défaut 0`, `<Ajouter>à t c = expression` | `ALTER TABLE … ADD COLUMN`, puis `UPDATE` pour une colonne calculée |
| `<Retirer>t["c"]`, `<Supprimer>la table t` | `DROP COLUMN`, `DROP TABLE` |

Une mise à jour sans `où` est refusée : elle changerait toutes les lignes, ce qui s'écrit `toutes les lignes de t`. Une colonne ajoutée par une expression est calculée une fois, à sa ligne.

```docdg
soit parents une table définie par {
	id un entier, clé primaire
	nom une chaîne de caractères, obligatoire
}
soit enfants une table définie par {
	id un entier, clé primaire
	prénom une chaîne de caractères, obligatoire
	note un décimal, à valeurs dans [0, 20]
	redoublant un booléen, par défaut faux
	parent un entier, clé étrangère vers parents["id"], supprimée avec lui
}

<Insérer>dans parents avec id et nom {
	1, "Durand"
	2, "Petit"
}

<Insérer>dans enfants avec id, prénom, note et parent {
	10 ; "Léa" ; 15 ; 1
	11 ; "Jean" ; 9,5 ; 2
	12 ; "Zoé" ; ; 2
}

<Mettre à jour>enfants où note est manquante {
	note ← 12
	redoublant ← vrai
}

<Supprimer>les lignes de parents où id = 1

<Dresser>un tableau d'enfants
```

**Une vue** est une interrogation que DocDG recalcule chaque fois que ses tables changent, quand une table déclarée par une requête est calculée une fois, à sa ligne : `soit admis une vue telle que admis = <Interroger>enfants { … }`. Une vue ne se modifie pas : on modifie ses tables.

**Une table se définit par récurrence**, avec les mots des mathématiques : l'initialisation donne les premières lignes, l'hérédité s'applique à la table elle-même jusqu'à ce qu'elle n'ajoute plus de ligne (`WITH RECURSIVE … UNION`). Un calcul qui dépasse un million de lignes ou 5 secondes est interrompu, et aucune table partielle n'est gardée.

```docdg
soit personnes une table définie par {
	id un entier, clé primaire
	parent un entier
}

<Insérer>dans personnes avec id et parent {
	1,
	2, 1
	3, 2
}

soit moi ∈ ℤ tel que moi = 3
soit ascendants une table définie par récurrence {
	initialisation : <Interroger>personnes {
		avec id et parent
		où id = #moi
	}
	hérédité : <Interroger>a = ascendants {
		avec p["id"] et p["parent"]
		joindre p = personnes sur p["id"] = a["parent"]
	}
}
<Dresser>un tableau d'ascendants
```

**Ce qui est sans objet dans un document est refusé, avec sa raison** : les transactions (`BEGIN`, `COMMIT`, `ROLLBACK`), car un document s'exécute seul et n'écrit aucun fichier ; `GRANT` et `REVOKE`, car il n'a ni utilisateurs ni droits ; `CREATE INDEX`, car chaque interrogation travaille sur une copie en mémoire ; `PRAGMA`, `ATTACH`, `VACUUM`, réglages du moteur. Le SQL reste disponible pour le cours où il est l'objet d'étude : `<Interroger>les tables { … }` et `<Interroger>la base de données "…" { … }`, en lecture seule. Le tri suit l'ordre alphabétique français : « Émile » se range avant « Zoé ». `limiter` sans `trier par` est accepté, avec un avertissement en orange : les lignes retenues dépendraient de l'ordre de lecture.

| **Source** | **Message** |
| --- | --- |
| `<Interroger>classes {`, sans table `classes` | « classes » n'est pas une table du document |
| `<Lire>le fichier "notes_brutes.csv"`, sans précision | avertissement : la première ligne du fichier, « 1 ; Martin ; 12,5 », a le type des valeurs de ses colonnes, et elle est lue comme les noms des colonnes : si le fichier ne nomme pas ses colonnes, écrivez « avec les colonnes ("…", "…") » ; si ce sont bien leurs noms, « avec les noms de colonnes de la première ligne » |
| `… avec les colonnes ("id", "nom")`, pour trois champs | le fichier compte 3 champs par ligne, et « avec les colonnes (…) » donne 2 noms |
| `… avec les entêtes "id", "nom" et "note"` | le mot « entête » est réservé au tableau composé, et une famille s'écrit entre parenthèses : une table nomme ses colonnes — forme attendue : « avec les colonnes ("id", "nom", "note") » |
| `… avec les colonnes id, nom et note` | le mot « entête » est réservé au tableau composé, et une famille s'écrit entre parenthèses : une table nomme ses colonnes — forme attendue : « avec les colonnes ("id", "nom", "note") » |
| `table(prénoms, notes)`, de 4 et 3 éléments | prénoms a 4 éléments et notes 3 : les colonnes d'une table ont le même nombre de lignes |
| `table(A)`, `A` étant une matrice | une matrice ne nomme pas ses colonnes : nommez-les, « table(A) avec les colonnes (…) » |
| `avec nom ; prénom` | les éléments d'une liste se séparent par des virgules, et « et » précède le dernier : « a, b et c » |
| `avec Note × 2` | nommez la colonne calculée : « nom = Note × 2 » |
| `avec Note × 2 renommée double` | écrivez « nom = expression » dans « avec » : « double = Note × 2 » |
| `avec plus = double + 1 et double = Note × 2` | « double » est défini plus loin : déclarez cette colonne calculée avant de l'employer |
| `avec note = Note + 1` | « note » reprend le nom de la colonne « Note » : choisissez-en un autre |
| `<Interroger>c = classe {` puis `classe["Élève"]` | « classe » est nommée « c » dans cette requête : elle ne se désigne plus que par ce nom |
| `où moyenne(Note) > 10` | moyenne(…) résume un groupe : cette condition porte sur des groupes ; écrivez-la dans « dont », après « regrouper par » |
| `avec Élève et m = moyenne(Note)`, avec `regrouper par Classe` | « Élève » n'est ni une clé de regroupement ni un calcul agrégé |
| `dont élèves ⩾ 2`, sans `regrouper par` | « dont » sélectionne des groupes : il suit « regrouper par » |
| `où Note > moyenne_classe ou Classe = "6A"`, `moyenne_classe` étant calculée par fenêtre | … séparez la sélection des lignes et celle du calcul par fenêtre en deux interrogations |
| `joindre clients`, sans `sur` | précisez « sur … », ou écrivez « croiser clients » pour un produit cartésien |
| `Note > 12.5` | la virgule est décimale : écrivez 12,5 |
| `Né le = 2014-05-03` | une date s'écrit jj/mm/aaaa : écrivez 03/05/2014 au lieu de 2014-05-03 |
| `classe × classe` | « Élève » est une colonne des deux tables : le produit cartésien juxtapose des colonnes de noms distincts |
| `<Insérer>dans parents { id = 1, nom = "Martin" }`, la clé 1 existant | modification annulée : « id » ne prend pas deux fois la même valeur dans parents : c'est sa clé primaire ou une colonne unique |
| `note = 25`, la note étant à valeurs dans [0, 20] | modification annulée : la contrainte « note à valeurs dans [0, 20] » d'enfants n'est pas respectée |
| `<Mettre à jour>enfants { note ← 0 }` | modification annulée : « <Mettre à jour>enfants { … } » changerait toutes ses lignes : précisez « où … », ou … « toutes les lignes d'enfants » |
| `<Supprimer>la table parents`, que référence `enfants` | modification annulée : « parents » est référencée par enfants : supprimez d'abord cette table |
| `<Interroger>les tables { BEGIN }` | […] BEGIN est refusé : un document s'exécute de haut en bas, seul, et n'écrit aucun fichier |

**Le résultat suit ses sources.** La requête est rejouée dès que la base de données change, ou une table qu'elle nomme ; sinon son résultat est gardé, et le document ne l'attend pas. Une requête qui emploie `random()` ou la date du jour ne donne donc pas le même résultat d'une ouverture à l'autre.

**Une table se décrit et se croise.** Deux verbes remplissent une table à partir d'une autre : `<Décrire>` en dresse le profil, colonne par colonne ; `<Croiser>` en tire un tableau croisé. Comme `<Lire>` et `<Interroger>`, ils n'apparaissent que dans la déclaration d'une table ; le résultat se dresse, s'interroge et s'exporte comme toute table.

**Syntaxe :** `soit NOM une table telle que NOM = <Décrire>la table TABLE`

Le profil compte une ligne par colonne de la table décrite, et sept colonnes :

| **Colonne du profil** | **Ce qu'elle dit** |
| --- | --- |
| `colonne`, `type` | le nom de la colonne et son type : entier, décimal, décimal à n décimales, chaîne de caractères, date, horodatage, durée, booléen |
| `manquantes`, `distinctes` | le nombre de valeurs manquantes, et de valeurs différentes |
| `minimum`, `maximum` | la plus petite et la plus grande valeur ; pour des chaînes, la première et la dernière dans l'ordre alphabétique |
| `mode` | la valeur la plus fréquente, si une valeur revient au moins deux fois |

**Syntaxe :** `soit NOM une table telle que NOM = <Décrire>les nombres de la table TABLE`

Cette seconde forme ne retient que les colonnes de nombres et donne leurs indicateurs : `effectif`, le nombre de valeurs présentes, puis `moyenne`, `écart-type`, `minimum`, `médiane` et `maximum`. L'écart-type est σ, celui de `<Calculer>l'écart-type de la série …`. Ce sont des nombres : ils se trient, se comparent et se mettent en forme. La moyenne et l'écart-type y sont arrondis à quatre chiffres utiles, deux décimales au moins ; pour leur valeur exacte, on la demande à `<Calculer>`.

**Syntaxe :** `soit NOM une table telle que NOM = <Croiser>les colonnes "A" et "B" de la table TABLE`

Les valeurs de la colonne A donnent les lignes, celles de la colonne B les colonnes ; chaque case compte les lignes de la table qui portent ces deux valeurs. Un calcul remplace ce décompte, et `et les totaux` ajoute la ligne et la colonne de marge : `<Croiser>les colonnes "A" et "B" de la table TABLE avec la somme de "C" et les totaux`. Pour les effectifs avec leurs marges, on écrit `avec les totaux`.

| **Calcul** | **Case** | **Marge** |
| --- | --- | --- |
| `les effectifs`, par défaut | le nombre de lignes | `Total` |
| `la somme de "C"` | la somme de la colonne C, nombres ou durées | `Total` |
| `la moyenne de "C"`, `la médiane de "C"` | sur les valeurs de C, nombres ou durées | `Ensemble`, calculée sur toutes les valeurs de la ligne ou de la colonne |
| `le minimum de "C"`, `le maximum de "C"` | sur des nombres, des dates, des horodatages ou des durées | `Ensemble` |

```docdg
soit ventes une table telle que ventes = <Lire>la feuille "Ventes" du classeur "DONNEES/ventes.xlsx"

soit profil une table telle que profil = <Décrire>la table ventes
<Dresser>un tableau de profil

soit indicateurs une table telle que indicateurs = <Décrire>les nombres de la table ventes
<Dresser>un tableau d'indicateurs {
	toutes les colonnes avec 2 décimales
}

soit bilan une table telle que bilan = <Croiser>les colonnes "Rayon" et "Livré" de la table ventes avec la somme de "Quantité" et les totaux
<Dresser>un tableau de bilan
```

Une ligne dont l'une des deux valeurs croisées manque est écartée, et une valeur manquante de la colonne calculée n'entre pas dans le calcul : leur nombre est dit sous la déclaration. Une case sans aucune ligne vaut 0 pour les effectifs ; pour les autres calculs, c'est une valeur manquante. Les lignes et les colonnes se rangent dans l'ordre de leurs valeurs — alphabétique, sans tenir compte des accents, pour des chaînes. Une moyenne est arrondie à quatre chiffres utiles, deux décimales au moins ; pour choisir son nombre de décimales, on dresse le tableau avec la règle `toutes les colonnes avec 2 décimales`. La colonne B prend 50 valeurs distinctes au plus : au-delà, on la nomme en premier, pour la lire en lignes.

**Un modèle s'ajuste à une table.** `<Ajuster>` explique une colonne par d'autres et remplit une table : celle des coefficients de la régression. La régression linéaire explique une colonne de nombres ; la régression logistique, une colonne à deux modalités.

> **Deux régressions, deux usages.** `<Étudier>la régression multiple de la série … selon les séries …` (voir le [guide de la régression, de l'ACP et de l'ANOVA](docs/STATISTIQUES_MULTIVARIEES_S3.md)) rédige une étude : hypothèses, tableau des coefficients, diagnostics commentés, comme dans une copie. `<Ajuster>` remplit des tables, que la suite du document trie, croise, représente ou exporte, et admet des facteurs et la régression logistique. Sur les mêmes données, les deux donnent les mêmes coefficients.

**Syntaxe :** `soit NOM une table telle que NOM = <Ajuster>la régression linéaire de "Y" sur "A", "B" et "C" dans la table TABLE`

| **Demande** | **La table obtenue** |
| --- | --- |
| `la régression linéaire de "Y" sur …` | une ligne par terme : `terme`, `coefficient`, `erreur_type`, `t`, `p_valeur`, `borne_basse`, `borne_haute` |
| `la régression logistique de "Y" sur …` | les mêmes colonnes, avec `z` à la place de `t` |
| `les rapports de cotes de la régression logistique …` | une ligne par terme, sans la constante : `terme`, `rapport_de_cotes`, `borne_basse`, `borne_haute` |
| `la qualité de la régression …` | deux colonnes, `indicateur` et `valeur` : observations, R², R² ajusté, écart-type résiduel, F et sa p-valeur, AIC ; pour la logistique, l'effectif de la modalité étudiée, la log-vraisemblance, les déviances, le khi-deux du modèle, le pseudo-R² de McFadden et l'AIC |
| `les résidus de la régression …` | une ligne par ligne retenue : `ligne`, `observée`, `ajustée`, `résidu`, `résidu_standardisé`, `levier`, `cook` ; pour la logistique, `ligne`, `observée`, `prédite`, `probabilité`, `résidu` |

Une colonne explicative est un nombre, un booléen ou un texte. Un texte est un facteur : chacune de ses modalités reçoit son écart à la modalité de référence, la première dans l'ordre alphabétique, qui figure dans la table avec un coefficient nul. Une constante est toujours estimée. Un carré, un produit, un logarithme s'obtiennent par une requête, qui ajoute la colonne.

La régression logistique explique un booléen, ou une colonne de 0 et de 1. Pour toute autre colonne, la modalité étudiée se nomme : `la régression logistique de "Filière" = "Maths" sur …` oppose cette modalité à toutes les autres. Les résidus logistiques disent, pour chaque ligne, si elle porte la modalité étudiée (`observée`) et si le modèle la prédit (`prédite`, quand la probabilité atteint un demi) : `<Croiser>les colonnes "observée" et "prédite"` en dresse la matrice de confusion.

L'intervalle de confiance est à 95 % ; `, au niveau de confiance de 90 %`, après le nom de la table, le change.

```docdg
soit releves une table telle que releves = <Lire>le fichier "DONNEES/releves.csv"
soit complets une table telle que complets = <Interroger>releves {
	avec Neige, Minimale, Maximale et Pluie
	où Minimale n'est pas manquante et Maximale n'est pas manquante et Pluie n'est pas manquante
}

soit modele une table telle que modele = <Ajuster>la régression linéaire de "Maximale" sur "Minimale" et "Pluie" dans la table complets
<Dresser>un tableau de modele {
	toutes les colonnes avec 4 chiffres significatifs
}

soit qualite une table telle que qualite = <Ajuster>la qualité de la régression linéaire de "Maximale" sur "Minimale" et "Pluie" dans la table complets
<Dresser>un tableau de qualite {
	"valeur" avec 4 chiffres significatifs
}

soit flocons une table telle que flocons = <Ajuster>la régression logistique de "Neige" sur "Minimale" et "Pluie" dans la table complets
<Dresser>un tableau de flocons {
	toutes les colonnes avec 4 chiffres significatifs
}

soit cotes une table telle que cotes = <Ajuster>les rapports de cotes de la régression logistique de "Neige" sur "Minimale" et "Pluie" dans la table complets
<Dresser>un tableau de cotes {
	toutes les colonnes avec 3 chiffres significatifs
}

soit previsions une table telle que previsions = <Ajuster>les résidus de la régression logistique de "Neige" sur "Minimale" et "Pluie" dans la table complets
soit confusion une table telle que confusion = <Croiser>les colonnes "observée" et "prédite" de la table previsions avec les totaux
<Dresser>un tableau de confusion
```

Une ligne où manque la colonne expliquée ou une colonne explicative est écartée, et leur nombre est dit sous la déclaration. Une colonne explicative qui se déduit des autres est refusée, et nommée. Quand les colonnes explicatives séparent parfaitement les deux modalités, la régression logistique n'a pas de coefficients finis : DocDG le dit au lieu d'en inventer. `<Ajuster>f(x) = a*x + b aux données {…}` garde son sens : la courbe ajustée à des points.

**Une table s'exporte.** Le ruban **Fichier** montre, sous **Tables**, les tables du document : une pastille par table, avec son nombre de lignes. Un clic ouvre l'enregistrement ; l'extension choisit le format, `.parquet` par défaut ou `.arrow`. La table écrite est celle du document tel qu'il est au moment du clic, résultat d'une requête compris.

| **Type de la colonne** | **Dans le fichier** |
| --- | --- |
| liste d'entiers | entier sur 64 bits |
| liste de décimaux | flottant sur 64 bits |
| liste de décimaux à n décimales | décimal exact, avec sa précision et ses n décimales |
| liste de chaînes de caractères | texte UTF-8 |
| liste de booléens | booléen |
| liste de dates | date, au jour près |
| liste d'horodatages | horodatage sans fuseau, à la microseconde près |
| liste de durées | durée, à la microseconde près |
| valeur manquante | valeur nulle |

Le fichier Parquet est compressé (Snappy) ; le fichier Arrow est au format de fichier Arrow, celui que pandas nomme Feather. Polars et pandas les relisent tels quels, et `<Lire>` aussi : une table exportée puis relue est la même table.

**Une table s'exporte aussi en classeur Excel**, en choisissant l'extension `.xlsx` : une feuille au nom de la table, les entêtes en gras sur une ligne figée, les nombres, les dates, les horodatages, les durées et les booléens écrits comme tels — un horodatage et une durée y gardent leurs millisecondes, la précision d'un tableur ; une durée négative, qu'un tableur n'affiche pas, y est écrite en texte. Un tableur ne garde que quinze chiffres : un décimal exact plus long y est écrit en texte, pour ne rien perdre. Un texte qui commence par `=` reste un texte, jamais une formule. Le classeur est fait pour être ouvert dans un tableur ; pour un autre logiciel d'analyse, Parquet et Arrow gardent les types sans perte.

```python
import polars
ventes = polars.read_parquet("ventes.parquet")

import pandas
ventes = pandas.read_parquet("ventes.parquet")
```

**Toute faute est dite**, à la ligne de la déclaration ou de l'action :

| **Source** | **Message** |
| --- | --- |
| `<Lire>le fichier "absent.csv"` | le fichier « absent.csv » est introuvable dans le dossier du document |
| `<Lire>le fichier "notes.xlsx"` | `<Lire>` lit un fichier .csv, .arrow ou .parquet |
| `<Lire>le fichier "../notes.csv"` | « ../notes.csv » sort du dossier du document |
| `<Lire>le fichier notes.csv` | `<Lire>` nomme son fichier entre guillemets |
| `<Lire>la table clients de la base de données "magasin.duckdb"` | le nom d'une table est une chaîne de caractères : il s'écrit entre guillemets — « <Lire>la table "clients" de la base de données "…" » |
| `<Lire>` hors d'une déclaration de table | `<Lire>` remplit une table, dans sa déclaration |
| une ligne du CSV plus courte que l'entête | ligne 7 du fichier : 4 champs pour 5 colonnes |
| `la série classe["Age"]` | la table n'a pas de colonne « Age » ; ses colonnes : … |
| `la série classe["Élève"]` | la colonne « Élève » est une colonne de chaînes de caractères |
| une colonne où une cellule n'est pas un nombre | ligne 14 du fichier : « abs » n'est pas un nombre |
| `classe["Note"][1]` | une cellule se lit par sa colonne puis son rang : `classe["Note", 1]` |
| `<Lire>le fichier "magasin.duckdb"` | « magasin.duckdb » est une base de données : elle se lit par ses tables |
| `<Lire>la table "clientz" de la base de données "magasin.duckdb"` | la base de données n'a pas de table « clientz » ; ses tables : « clients », « commandes »… |
| `<Interroger>` hors d'une déclaration de table | `<Interroger>` remplit une table, dans sa déclaration |
| `FORM produits` en deuxième ligne | DuckDB signale l’erreur de syntaxe et DocDG indique la ligne de la requête. |
| `{ SELECT nom FROM clientz }` | DuckDB signale la table inconnue et DocDG énumère les tables disponibles. |
| `{ DELETE FROM clients }` | une requête ne fait que lire : elle commence par SELECT, ou par WITH … SELECT — DELETE est refusé : les tables du document se modifient en français |
| `WHERE ville = :ville`, sans variable `ville` | le paramètre « :ville » ne correspond à aucune variable du document : déclarez « ville » avant la requête |
| `{ SELECT 1 AS un; SELECT 2 AS deux }` | une requête porte une seule instruction : retirez ce qui suit le point-virgule |
| `{ SELECT a.id, b.id FROM … }` | deux colonnes portent le nom « id » […] distinguez-les par AS dans la requête |
| l'accolade fermante d'une requête oubliée | ce bloc n'est pas fermé : il manque son accolade fermante |
| une requête sans fin | la requête dépasse 5 secondes : elle est interrompue |
| un journal DuckDB en attente | Fermez proprement le logiciel qui écrit la base de données, puis relisez-la dans DocDG. |

```docdg refusé « est introuvable »
soit ventes une table telle que ventes = <Lire>le fichier "DONNEES/absent.csv"
```

```docdg refusé « mal écrite près de »
soit ventes une table telle que ventes = <Interroger>la base de données "DONNEES/magasin.duckdb" {
	SELECT rayon, prix AS tarif
	FORM produits
}
```

```docdg refusé « ne fait que lire »
soit ventes une table telle que ventes = <Interroger>la base de données "DONNEES/magasin.duckdb" { DELETE FROM commandes }
```

**Les bornes.** Un fichier CSV, Arrow ou Parquet chargé par `<Lire>` est limité à 32 Mio ; lu depuis une requête, il n’a pas cette borne. Un classeur Excel est limité à 32 Mio lui aussi, à 256 Mio une fois déplié, et une feuille à 20 millions de cases : au-delà, on nomme la plage utile. Une base de données DuckDB peut être plus volumineuse ; une base de données SQLite est reprise jusqu’à 256 Mio. Une requête travaille dans 512 Mio de mémoire, puis déborde sur le disque jusqu’à 4 Gio. Une requête dispose de 5 secondes d’exécution et renvoie au plus un million de lignes. Un tableau composé présente jusqu’à 1 000 lignes.

### **🎲 Probabilités conjointes et simulations**

Référence syntaxique et scientifique : [lois conjointes et simulations](docs/STATISTIQUES_PROBABILITES_S1.md).

Les statistiques et les probabilités disposent de deux recueils indépendants : `exemples/statistiques.txt` et `exemples/probabilites.txt`. Le recueil `statistiques-probabilites.txt`, plus ancien, reste disponible.

Une **loi conjointe** définit les valeurs de deux variables et une matrice de probabilités, avec une ligne pour chaque valeur de la première et une colonne pour chaque valeur de la seconde. Les marges sont calculées automatiquement et les conditionnements sont obtenus en divisant une colonne ou une ligne par sa probabilité marginale, si celle-ci est positive. Le contrôle d'indépendance porte sur toutes les cellules, pas seulement sur la covariance.

```docdg
<Dresser>la loi conjointe de X et Y {
    valeurs de X : (0, 1)
    valeurs de Y : (0, 1)
    probabilités : [0,1 ; 0,2 | 0,3 ; 0,4]
}
```

Les probabilités sont des nombres décimaux à virgule ou des fractions (`1/4`). Chaque valeur doit appartenir à `[0, 1]` et leur somme doit valoir 1, avec une tolérance de `10⁻⁹` pour les écritures décimales. Les modalités doivent être distinctes. Une probabilité conditionnelle dont le dénominateur est nul est signalée comme non définie, et non remplacée par zéro.

Une **simulation** s'écrit avec `<Étudier>`. Ses tirages changent à chaque ouverture du document et restent les mêmes tant qu'il est ouvert ; le bouton **Nouveau tirage** en tire d'autres. `avec la graine 42`, à la fin de la phrase, la rend reproductible : la même graine redonne exactement les mêmes réalisations, d'une ouverture et d'une machine à l'autre. Deux graphiques sont produits : fréquences observées et probabilités théoriques par classe ; moyenne cumulée et espérance théorique.

```docdg
<Étudier>la simulation de 10 000 tirages de la loi binomiale de paramètres 20 et 0,3
<Étudier>la simulation de 4000 tirages de la loi normale d'espérance 0 et d'écart-type 1
<Étudier>la simulation de 4000 tirages de la loi de Poisson de paramètre 3 avec la graine 99
<Étudier>la simulation de 2000 tirages de la loi uniforme sur [0, 1]
<Étudier>la simulation de 2000 tirages de la loi exponentielle de paramètre 2
<Étudier>l'estimation de π par Monte-Carlo avec 10 000 points
```

Le moteur calcule les échantillons en flux : les tirages ne sont pas conservés en mémoire. Il accepte de 2 à 100 000 réalisations par simulation, borne à cinq millions les épreuves binomiales élémentaires, limite la loi de Poisson à λ ⩽ 30 pour ce générateur exact et conserve 24 classes graphiques et au plus 101 points de convergence. La comparaison graphique porte sur des **probabilités par classe**, pas sur des densités en ordonnée ; les tirages dépassant le domaine affiché restent comptés dans les moments et sont signalés. La variance observée est descriptive (divisée par le nombre de réalisations).

Les résultats ne prouvent pas expérimentalement un théorème de convergence. Les lois, la normalisation et les domaines des paramètres restent des propriétés mathématiques distinctes des tirages.

### **🌳 Arbres de probabilités**

**Syntaxe :** chaque branche s'écrit `Étiquette probabilité`, ses
sous-branches entre accolades :

```docdg
<Construire>un arbre{
    Étiquette 0,5 {
        Sous-étiquette 0,4
    }
}
```

L'arbre se dessine horizontalement, la racine à gauche, et le produit du
chemin — P(A ∩ B) — s'imprime au bout de chaque feuille.

**Exemples :**

```docdg
<Construire>un arbre{
    A 0,3 {
        B 0,6
        !B 0,4
    }
    !A 0,7 {
        B 0,1
        !B 0,9
    }
}

<Construire>un arbre{
    A 1/3 {
        B 0,6
    }
    !A 2/3
}
```

**Règles :**

- `!` devant une étiquette = événement contraire
- Si une branche unique, le complément est ajouté automatiquement
- Une probabilité s'écrit en nombre — décimal (`0,3`) ou fraction (`1/32`) ; une branche illisible est refusée en nommant la forme

### **▭ Cadre, citation, filet**

Trois objets, **une seule famille d'adjectifs**. Le trait se dit en prose — sa
couleur, son dessin, son épaisseur — et les trois le partagent :

| objet | forme | ce qu'il dit |
| --- | --- | --- |
| `un cadre` | quatre côtés | un bloc détaché : consigne, exercice, encadré |
| `une citation` | un filet à gauche | la parole d'un autre |
| `un filet` | un trait, seul | ce qui sépare, ou souligne |

**Le trait :** `en tirets`, `en pointillés`, `double`, `sans bordure` — le
trait plein est le défaut. Son épaisseur suit le mot : `de 0,6 mm` — **la
virgule sépare les décimales ici comme dans les réglages**, et `0.6 mm` est
refusé en nommant la forme attendue. Sa couleur
se nomme comme partout : `bleu marine`, `vert forêt`.

**La largeur et la place :** `d'une largeur de 90 mm`, puis `au centre`,
`à gauche` ou `à droite` — les mots des alignements, sans en inventer. **Sans
largeur déclarée, l'objet prend toute la colonne** : c'est le comportement
d'un bloc, il n'y a rien à écrire pour l'obtenir.

```docdg
<Afficher>un filet bleu nuit de 0,35 mm, de largeur 110 mm au centre

<Afficher>une citation bleu nuit{
	Le gris d'un texte est ce qui reste quand on cesse de lire.
}

<Afficher>une citation avec un fond bleu clair et une bordure bleu canard{
	Un fond appelle une marge intérieure : la citation la prend d'elle-même.
}

<Afficher>un cadre de largeur 120 mm au centre avec une bordure bleu marine de 0,6 mm, un fond bleu Alice et des coins arrondis de 3 mm{
	Le corps du cadre est de la prose ordinaire : un titre s'y numérote et
	entre au sommaire comme ailleurs.
}
```

L'épaisseur appartient à la proposition qui la précède : elle se place **dans**
le groupe du filet ou de la bordure, avant la virgule qui ouvre la proposition
suivante. La largeur, elle, se dit où l'on veut — `de largeur 90 mm`,
`d'une largeur de 90 mm`, en millimètres ou en centimètres.

**Le fond :** `avec un fond bleu Alice` — le cadre et la citation le portent,
le filet non : un trait n'a pas de surface. **Un fond posé sur une citation lui
donne sa marge intérieure** ; sans fond, la citation garde son seul retrait de
gauche et ne bouge pas. Les `coins arrondis de 2 mm` suivent le fond, là où il
y en a un.

Les intensités se disent : `bleu clair`, `gris foncé`, `vert clair`,
`rouge foncé`, `jaune clair` — et les nuances nommées gardent leur nom,
`bleu canard`, `bleu Alice`, `vert menthe`, `gris perle`.

Le cadre garde ses clés propres — `un titre {…}`, le caractère `sécable`, les
séparateurs `---` — que les deux autres n'ont pas : un filet ne porte rien, une
citation ne se coupe pas en morceaux.

### **📏 Droite graduée**

**Syntaxe résolue (inéquation) :**

```docdg
<Représenter>graphiquement la droite graduée sur [-5, 5] {
	|x - 1/2| >= 5/2
}
```

**Syntaxe déclarée (ensemble donné) :**

```docdg
<Représenter>graphiquement la droite graduée sur [-5, 5], d'intervalle {[-2, 3[} et de points {-4}
```

**Symboles :** l'écriture française des intervalles — un crochet tourné vers l'intérieur inclut la borne, tourné vers l'extérieur l'exclut : `[-2, 3[`, `]-∞, 1]` ; `union` réunit deux intervalles.

---

<a id="lecriture-en-reglure"></a>

## **✒️ L'écriture en réglure**

`<Écrire>en réglure Seyès { … }` pose une **vraie réglure Seyès** — traits forts au pas de l'interligne, trois interlignes fins entre eux, carreaux verticaux, marge rouge — et y écrit **en cursive**. C'est la page de cahier de l'école élémentaire, au millimètre, à l'écran comme au PDF.

```docdg
<Écrire>en réglure Seyès{
	Léa mange une pomme, Lili un abricot et Murielle des fraises des bois.
	L'été est chaud, l'hiver est froid — mais l'automne est doux.

}
```

**La réglure se nomme.** `en réglure Seyès` donne les grands carreaux de l'école élémentaire, avec leurs interlignes fins et leur marge rouge. C'est la désignation du papier réglé, et c'est la seule annonce que la balise accepte.

```docdg
<Écrire>en réglure Seyès{
	Pose et effectue :
			47 × 6

}
```

**Une ligne de source est une ligne réglée** : ce qui est écrit sur une ligne s'écrit sur une ligne, et **une ligne vide est une ligne à remplir** — c'est ainsi qu'on prépare un modèle à recopier. **Une tabulation vaut un carreau** : trois tabulations rentrent de trois carreaux, ce qui pose les opérations en colonne sans compter les espaces.

Trois clés du bloc `document {…}` règlent le cahier : `seyès` nomme la cursive (seule la **Marelle** voyage avec le document ; une autre est cherchée sur le système ou lue dans un `.ttf` voisin), `hauteur` donne l'interligne en millimètres, `tabulation` la largeur du carreau. La taille de l'écriture s'en déduit : elle n'est pas à régler, elle est **imposée par la réglure**, montantes et jambages compris.

**Un objet ne se pose pas sur le cahier.** Un tableau, une figure, une image, un calcul : ces balises sont refusées dans le corps du bloc, et le message le dit. Une page réglée est faite de lignes à écrire ; ce qui n'est pas de l'écriture se compose hors du bloc, où la pleine mesure lui est acquise.

**Ce qui vit sur le cahier, ce sont les lignes, les styles et les mathématiques en ligne.** Un alignement (`<au centre>`), un style nommé (`<consigne>`), une mise en forme au fil de la ligne, et le mode mathématique entre `$` et `$` : une formule courte s'écrit sur la ligne réglée comme le reste.

Une fraction écrite entre `$` et `$` se compose **en style de texte** : à la taille de la phrase, comme le ferait LaTeX. Le style d'affichage — numérateur et dénominateur pleine taille — est réservé aux formules détachées. Sur la réglure, elle **pose sa barre sur le trait**, numérateur au-dessus et dénominateur dans le haut du carreau d'en dessous, **sans décaler la ligne suivante** : aucune ligne n'est réservée sous elle, et tout ce qui suit reste sur les traits. Dans une opération, les signes `+` et `=` se posent sur la barre, et un entier ou une lettre voisins se tiennent sur la ligne, comme au cahier : `$2/5 + 4 = 22/5$`. Il en va de même d'un exposant, d'un indice, d'un radical ou d'une somme en ligne.

```docdg
soit consigne un style défini par <rouge gras>

<Écrire>en réglure Seyès{
	<consigne>Le carré et le cube.
	On écrit $x^2$ pour le carré de $x$, et $x^3$ pour son cube.
	Pour $x = 3$ : $3^2 = 9$ et $3^3 = 27$.

}
```

**La police, la graisse, l'italique et la couleur se disent dans l'annonce**, avec les mots de style ordinaires — la cursive du document est le défaut, et c'est ainsi qu'on écrit en script sur la réglure :

```docdg
<Écrire>en réglure Seyès en ARIAL bleu nuit{
	Pose et effectue :
			47 × 6

}
```

**La taille et l'interligne, en revanche, ne se règlent pas** : ils se déduisent des carreaux, sans quoi l'écriture quitterait les lignes. `14 pt` ou `grand` dans l'annonce sont refusés, et le message le dit. Pour écrire plus grand, c'est `hauteur` qu'on change dans le bloc `document {…}` — la réglure grandit, et l'écriture avec elle.

**Un objet posé sur le cahier n'est pas écrit en cursive** : il reprend la police du document, comme partout ailleurs. Un tableau de variations reste un tableau de variations, sur la réglure comme en pleine page.

**Une réglure ne se pose pas dans une autre.** Une page de cahier n'a qu'une réglure, et le moteur refuse l'imbrication en le disant. C'est **la composition qui porte la réglure**, jamais l'inverse.

**Le cahier d'écolier, en paysage.** Une réglure posée dans une composition **remplit la composition entière** : la nappe réglée court sous toutes les colonnes, chacune avec sa marge rouge et ses carreaux, et le texte passe d'une colonne à la suivante sans quitter les lignes. C'est la double page du petit cahier — marge intérieure large, marge extérieure quasi nulle.

```docdg
document {
	orientation: paysage;
	marges: {15, 5, 15, 0};
	espacements: {0, 0, 0, 25};
}

<Composer>sur 2 colonnes {
<Écrire>en réglure Seyès{
	Lundi 8 septembre

	Mardi 9 septembre

}
}
```

La réglure doit être **le seul contenu de la composition**, sans rien avant ni après : une nappe réglée ne se partage pas avec des colonnes de texte imprimé. Un mélange est refusé, et le message le dit.

Le nombre de carreaux et de lignes n'est jamais à déclarer : **il se déduit** de la disposition, des quatre marges, des quatre espacements et du nombre de colonnes. Le moteur pose le plus grand nombre entier de carreaux et de lignes qui tienne dans la place et laisse le reliquat en blanc : aucun carreau, aucune ligne n'est jamais tronqué, quel que soit le réglage. `docs/CAHIERS.md` donne la règle et les réglages exacts du cahier A4, du petit cahier 17 × 22 et du cahier d'écolier en paysage.

La première partie de `exemples/seyes.txt` montre les usages de classe — phrases modèles, opérations posées, un dessin à légender, une étude de fonction posée sur les lignes — et la seconde la tenue du texte long sur la réglure et les compositions en colonnes.

## **⚗️ La physique-chimie**

Le corpus couvre la physique et la chimie du CE2 à l'agrégation :
751 énoncés et 215 démonstrations de physique-chimie, 234 grandeurs et 122 cadres
d'hypothèses, répartis en 102 domaines — le catalogue complet, par matière et par
niveau, est dans [Redaction.md](Redaction.md). Toutes ses relations sont vérifiées en
homogénéité (dimensions physiques). Depuis la 3.9, les sciences de l'ingénieur s'y
ajoutent, de la première au master 2.

**`<Vérifier>`** soumet au même contrôle une relation écrite dans le document.
Les symboles ne se devinent pas : ils se nomment après `avec`, par le nom que la
grandeur porte au corpus.

```docdg
<Vérifier>l'homogénéité de σ = E ε avec σ contrainte normale, E module d'Young, ε déformation
```

La relation s'écrit comme au tableau : le produit par juxtaposition (`m c^2`,
`mc²`) ou par `×` ; les lettres grecques telles quelles ou par leur
nom (`σ` ou `sigma`, `ℏ` ou `hbar`) ; `π` est un nombre. Le moteur répond par
la dimension commune aux deux membres, ou nomme l'endroit où l'égalité se rompt.

Deux verbes lui sont propres. **`<Équilibrer>`** ajuste les coefficients
stœchiométriques d'une équation de réaction — nombres entiers minimaux, ions et
électrons compris :

```docdg
<Équilibrer>CH4 + O2 -> CO2 + H2O
<Équilibrer>MnO4^- + Fe^2+ + H^+ -> Mn^2+ + Fe^3+ + H2O
```

**`<Propager>`** rédige la propagation des incertitudes sur un modèle : les
dérivées partielles, la formule de composition quadratique et l'application
numérique sortent complètes.

```docdg
<Propager>l'incertitude sur g = 4pi^2 L/T^2 avec u(L) = 0,001, u(T) = 0,01, L = 0,995, T = 2,004
```

Le détail est donné dans les guides par niveau : [Collège](College.md),
[Lycée](Lycee.md), [Licence](Licence.md), [Master et agrégation](MasterAgregation.md).

## **🕰️ La frise chronologique**

L'histoire entre en scène — et c'est une vraie frise, non une ligne du temps : un **bandeau** gradué, les **périodes dedans**, les **événements dehors** en cartouches reliés à leur date. Une ligne par événement : la date, deux-points, le titre, et, s'il éclaire, le détail **entre parenthèses** en fin de ligne.

```docdg
<Construire>la frise chronologique {
09/11/1989 : Chute du mur de Berlin
20/07/1969 : Premier pas sur la Lune (Neil Armstrong marche sur la Lune.)
12/07/1998 : Victoire en Coupe du monde (La France remporte sa première étoile.)
}
```

**Le bandeau se referme sur une grande pointe** : le temps ne s'arrête pas au bord de la feuille. La frise occupe **toute la largeur utile** de la page, portrait ou paysage.

**L'échelle du temps est graduée** en années rondes, le pas s'ajustant à l'étendue — de l'année au millénaire. Ses verticales descendent d'un bandeau à l'autre : ce qui tombe dans la même colonne est simultané.

Les cartouches **se rangent d'eux-mêmes dans l'ordre du temps**, quelle que soit la saisie, et **ne se chevauchent jamais** : ils se répartissent **de part et d'autre du bandeau**, en alternance le long du temps, et s'étagent sur autant de rangées qu'il faut de chaque côté, un trait de rappel reliant chacun à sa date. **Rien n'est jamais barré** : les traits se tracent tous avant les cartouches, qui sont opaques, et les verticales de la graduation s'interrompent devant chaque cartouche comme devant chaque bandeau — elles ne subsistent que dans les espaces libres, ce qui suffit à faire lire la colonne sans traverser ce qu'on regarde.

La date se lit en `AAAA`, `MM/AAAA` ou `JJ/MM/AAAA` ; **l'année négative est admise** — l'Antiquité s'écrit `-52 : Alésia` — et `vers` dit l'incertitude des sources sans gêner le placement : la date s'imprime toujours telle qu'elle s'est écrite.

**La frise s'annonce « la frise chronologique » et rien d'autre** : la description ne porte aucun complément, et le moteur refuse celui qu'on lui donnerait. La frise ne porte donc pas de titre — celui qui en veut un l'écrit lui-même, au-dessus ou en dessous, comme tout autre titre du document, et le place où sa page le demande :

```docdg
soit h2 un style défini par <gras au centre>

<h2>La Révolution française

<Construire>la frise chronologique {
14/07/1789 : Prise de la Bastille
21/09/1792 : Proclamation de la République
}
```

Un long détail se replie de lui-même sur deux ou trois lignes courtes. La parenthèse s'apparie depuis la fin de la ligne : une parenthèse *dans* la description ne trompe pas la lecture, et une ligne entièrement parenthésée reste un titre.

**Une période est un événement qui dure.** Ses deux dates s'écrivent `de 1914 à 1918`, `1789 - 1799`, `1914 -- 1918` ou `1914 — 1918`, au choix — le tiret simple demande seulement de respirer, pour ne pas se confondre avec le signe d'une année négative —, et elle occupe **l'intérieur du bandeau**, avec son nom, ses bornes et sa description si la place le permet. Les périodes qui se suivent se touchent sans se gêner ; celles qui se chevauchent se partagent la hauteur du bandeau ; celles qui sont trop étroites pour se nommer dedans se nomment dans un cartouche, dehors :

```docdg
<Construire>la frise chronologique {
de 1914 à 1918 : Grande Guerre (Le premier conflit mondial.)
1936 -- 1938 : Front populaire
11/11/1918 : Armistice
06/02/1934 : Crise du 6 février
}
```

**La frise multilinéaire** range ses événements par bandes nommées, qui partagent la même échelle du temps — ce qui met la simultanéité sous les yeux, et permet de confronter deux découpages concurrents :

```docdg
<Construire>la frise chronologique {
politique {
de 1914 à 1918 : Grande Guerre
06/02/1934 : Crise du 6 février
}
économie {
de 1929 à 1939 : Grande Dépression
24/10/1929 : Krach de Wall Street
}
}
```

Une bande porte son nom dans la marge, ses périodes dans son bandeau et ses cartouches de part et d'autre, dans sa couleur. Elle s'ouvre d'un nom suivi d'une accolade — `politique {` — et le deux-points se tolère : `Vie politique: {`. Ce qui est simultané se lit dans une même verticale : c'est ce qui rend une frise multilinéaire argumentative et non plus seulement descriptive.

Les chapitres de `exemples/histoire.txt` suivent les niveaux du programme. **Collège** : la frise linéaire simple et la frise par périodes — ordonner des événements, se repérer dans le temps. **Lycée** : la frise thématique et multilinéaire, et la périodisation des régimes français — articuler cause et effet, problématiser un découpage. **Enseignement supérieur** : les trois temps de Braudel en trois bandes d'échelles différentes, et deux périodisations concurrentes posées l'une sous l'autre — mettre en évidence la simultanéité, questionner la pertinence des découpages.

## **🗄️ Le corpus : le personnaliser, l'emprunter**

Le corpus est la bibliothèque d'énoncés et de démonstrations dans laquelle
`<Démontrer>` et `<Rappeler>` puisent. Depuis la 3.6, il ne se contente plus
d'être consulté : il s'amende.

### Ce que fait l'onglet Édition

**Consulter.** Deux listes déroulantes, la matière et le niveau, mènent à
l'entrée voulue. Un énoncé montre son texte, son genre, ses ancrages — le
niveau où il est exigible, et s'il y est admis ou démontré — ses prérequis et
ses symboles.

**Créer.** Un énoncé neuf se déclare comme les autres : un genre, un titre, un
texte, une matière, au moins un ancrage de niveau. Un prérequis se choisit
**par son titre**, jamais par son identifiant — vous écrivez « Nombre dérivé »,
docdg inscrit ce qu'il faut.

**Modifier.** Toute entrée, publiée ou personnelle, se reprend. La vôtre
remplace celle du corpus publié pour vos documents ; celle du corpus publié
reste intacte pour tout le monde.

**Masquer.** Rien ne se supprime du corpus publié — on le masque. L'entrée
cesse d'exister pour vos documents, et le masque se lève d'un retour en
arrière.

Chaque enregistrement est **contrôlé avant d'être accepté** : un prérequis
qui n'existe pas, une démonstration rattachée à un énoncé absent, une
définition qu'on prétendrait démontrer — docdg refuse et nomme la règle,
plutôt que d'accepter un corpus incohérent qu'un document révélerait plus
tard.

### Revenir en arrière

Le **journal** retient chaque opération avec sa date, son heure et son
libellé. Les deux flèches de l'onglet Édition s'y déplacent : **◀** défait,
**▶** refait, et le libellé affiché dit où vous êtes. On remonte aussi loin
qu'on veut, jusqu'à la personnalisation vide.

Rien n'est effacé en reculant. La seule opération irréversible est
d'**enregistrer** après avoir reculé : les opérations que vous aviez devant
vous tombent, et docdg vous demande confirmation en vous disant combien.

### Emprunter le corpus d'un établissement

La clé `corpus` du bloc `document` fait composer un document sur un **autre**
corpus que le vôtre — celui qu'un établissement ou un collègue a partagé :

```
document {
    niveau: première;
    corpus: "college.docdgc";
}
```

Le chemin s’écrit entre guillemets et se lit depuis le dossier du document, comme celui des images. La valeur `""` utilise le corpus habituel. Ce
corpus **remplace** entièrement celui de docdg : elle n'est pas fusionnée à
votre travail personnel, afin que le document rende exactement ce que son
auteur voyait. Si le fichier manque ou n'est pas lisible, docdg le dit et
compose sur son propre corpus plutôt que de s'arrêter.

### Où vivent vos fichiers

```
Documents/
    docdg/
        corpus-d1/
            personnel-d1.docdgp    votre travail
            journal-d1.docdgp      vos opérations, datées
```

Un dossier visible, deux fichiers ordinaires : pour les mettre à l'abri ou les
emporter sur un autre poste, copiez-les comme n'importe quel fichier. Ils sont
scellés — docdg seul les relit, ce qui garantit qu'aucune manipulation
extérieure ne les abîme à votre insu — et contrôlés au démarrage suivant.

Si vous veniez de la 4.0, vos fichiers `personnel.docdgp` et `journal.docdgp`
sont repris automatiquement au premier lancement, et laissés intacts à leur
place ([détails](docs/CORPUS_DUCKDB_D1.md#reprendre-un-profil-de-la-40)).

---

## **🗂️ Les exemples, par niveau**

Le dossier contient 30 documents, dont les deux parcours autonomes statistiques et probabilités, et un tableau de bord en format paysage. Les recueils pourvus d’une table des matières donnent accès à leurs chapitres depuis le rendu.

| Fichier | Parcours |
|---|---|
| [algebre.txt](exemples/algebre.txt) | Collège, Lycée, Enseignement supérieur, Approfondissements |
| [algo.txt](exemples/algo.txt) | Collège, Lycée, Enseignement supérieur — positions à partir de 0 (`indice: 0;`), comme en Python et en OCaml |
| [analyse.txt](exemples/analyse.txt) | Collège, Lycée, Enseignement supérieur |
| [basique.txt](exemples/basique.txt) | Bases : écriture et mise en forme, langage complet, **nuancier de 148 couleurs**, ponctuation des nombres, atelier interactif |
| [calcul.txt](exemples/calcul.txt) | Calcul élémentaire et nombres au collège |
| [chimie.txt](exemples/chimie.txt) | Collège, Lycée, Enseignement supérieur, Approfondissements |
| [demonstration.txt](exemples/demonstration.txt) | Démonstrations rédigées par l'auteur, Démonstrations automatiques : lycée, Démonstrations automatiques : supérieur |
| [donnees.txt](exemples/donnees.txt) | Analyse de données : fichier CSV, base de données DuckDB et classeur Excel, profil et tableau croisé, indicateurs, histogrammes, requêtes, jointures, dates, horodatages et durées, intervalle de confiance et test, régressions linéaire et logistique, sources du document |
| [tableau-de-bord.txt](exemples/tableau-de-bord.txt) | Tableau de bord d'analyste, deux pages en paysage : indicateurs clés, ventes mensuelles, canaux, objectifs par région, palmarès, tableaux croisés, ajustement et dispersion, tous recalculés depuis trois fichiers CSV |
| [sql.txt](exemples/sql.txt) | SQL sur des bases de données DuckDB et SQLite, déclarées ou définies par leur script, y compris celui d'un autre système : sélection, valeurs manquantes, jointures, regroupements, sous-requêtes, vues, fenêtres, puis statistiques sur le résultat d'une requête |
| [factorisation.txt](exemples/factorisation.txt) | Étude de fonctions au lycée, zéros, dérivées et tableaux de variations |
| [geometrie.txt](exemples/geometrie.txt) | École élémentaire, Collège, Lycée, Enseignement supérieur |
| [histoire.txt](exemples/histoire.txt) | École élémentaire, Collège, Lycée, Enseignement supérieur |
| [math.txt](exemples/math.txt) | Pythagore (quatrième), exponentielle (terminale), complétude (licence 1), groupes finis (master 2) |
| [mathlang.txt](exemples/mathlang.txt) | Mini-langage mathématique : **271 notations classées en 37 catégories** |
| [physique-chimie.txt](exemples/physique-chimie.txt) | Lycée, Enseignement supérieur |
| [physique.txt](exemples/physique.txt) | Collège, Lycée, Enseignement supérieur, Approfondissements |
| [publication1.txt](exemples/publication1.txt) | De la mesure du pendule simple |
| [publication2.txt](exemples/publication2.txt) | De la Bastille aux urnes |
| [publication3.txt](exemples/publication3.txt) | De la composition du texte courant |
| [publication4.txt](exemples/publication4.txt) | Points fixes attractifs et vitesse de convergence |
| [publication5.txt](exemples/publication5.txt) | De la division des ouvrages |
| [publication6.txt](exemples/publication6.txt) | Soutenance de la thèse de `publication4`, en format diapositive |
| [seyes.txt](exemples/seyes.txt) | Écriture en réglure Seyès et compositions en colonnes |
| [si.txt](exemples/si.txt) | Lycée, Classes préparatoires et supérieur, Approfondissements en sciences de l’ingénieur |
| [statistiques-probabilites.txt](exemples/statistiques-probabilites.txt) | Statistiques et probabilités du lycée au master, en un seul recueil (version antérieure aux deux suivants) |
| [statistiques.txt](exemples/statistiques.txt) | Parcours autonome : description, données tabulaires, estimation et tests |
| [probabilites.txt](exemples/probabilites.txt) | Parcours autonome : lois, lois conjointes, conditionnement et simulations reproductibles |
| [vitrine.txt](exemples/vitrine.txt) | Cap sur la bouée · 19 pages, du plan sur réglure Seyès à la décision sous contraintes. Matrices, saisies typées, probabilités et données. Tri, filtre et pagination en page 16. |

**Organisation des exemples :** les 29 fichiers publics regroupent les démonstrations thématiques du langage. Les réglages `document { … }` s'appliquent à chaque fichier entier ; les démonstrations nécessitant un niveau particulier utilisent une surcharge explicite.

Les exemples numérotés des versions antérieures (`algebre2`, `algebre3`, `demonstration4`…) sont réunis dans ces fichiers, un par thème. Seule la série `publication1` à `publication6` reste séparée, pour garder ses mises en page ; leurs saisies interactives sont préremplies là où une question bloquerait la lecture des chapitres suivants.

---

## **📄 Les documents complexes**

### **Exemple complet : Fiche d'exercices**

```docdg
document {
  marges: 20;
  taille: 12;
  précision: 2;
}

soit titre un style défini par <bleu marine gras 18 pt au centre>
soit sous-titre un style défini par <bleu marine gras 14 pt>
soit exercice un style défini par <bleu marine gras sous-section>
soit cadre-ex un style défini par <cadre avec une bordure bleu marine, un fond bleu Alice et des coins arrondis de 4 mm>
soit important un style défini par <gras rouge souligné>
soit indication un style défini par <italique bleu>

<Afficher>une grille avec un écart de 5 mm{
	<max>	<max>	<50 mm>
	<min>	titre	titre	logo
	<min>	info	info	logo

	titre : au centre {
		<titre>Fiche d'Exercices - Équations et Fonctions
	}
	logo : au centre {
		<Insérer>l'image "IMAGES/logo.png" avec une largeur de 40 mm
	}
	info : à gauche {
		Nom: _______________ Prénom: _______________

		Classe: _______ Date: ___________
	}
}

<table des matières>

<exercice>Exercice 1 : Équations du second degré

<Afficher>un cadre-ex{
  Résoudre :
  <Dresser>une liste numérotée{
    $x^2 - 5x + 6 = 0$
    $2x^2 - 8x = 0$
    $x^2 - 7 = 0$
  }
  <indication>Indice :</indication> Utilisez $x = (-b +- racine(b^2 - 4ac))/(2a)$.
}

<exercice>Exercice 2 : Géométrie

<Afficher>un cadre-ex{
  <Tracer>le triangle ABC rectangle en A, de côté AB 3 cm et de côté AC 4 cm, avec les marques
  
  Calculer :
  <Dresser>une liste numérotée{
    La longueur de l'hypoténuse BC = #{racine(3^2 + 4^2)} cm
    Le périmètre = #{3 + 4 + racine(3^2 + 4^2)} cm
    L'aire = #{3 × 4/2} cm²
  }
}

<exercice>Exercice 3 : Étude de fonction

<Afficher>un cadre-ex{
  <Soit>f une fonction définie par f(x) = x² − 4x + 3
  
  <Dresser>le tableau de variations de f
  <Représenter>graphiquement la fonction f pour x ∈ [-1, 5] et y ∈ [-2, 4], en bleu, avec 200 échantillons
}

<exercice>Exercice 4 : Statistiques

<Afficher>un cadre-ex{
  Notes : 12 (3x), 14 (12x), 16 (5x)
  
  <Représenter>graphiquement une statistique en barres avec les données {12: 3, 14: 12, 16: 5}
  
  Moyenne = #{ (12 × 3 + 14 × 12 + 16 × 5) / (3+12+5) }
}

```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| Rubrique | **Styles réutilisables** |
| Rubrique | **Entête** |
| Rubrique | **Table des matières** |
| Rubrique | **Exercices** |
| `<Représenter>graphiquement la fonction f pour x appartient à [-1, 5] et y à [-2, 4], en bleu, avec 200 échantillons` | Courbe |


---

## **🧭 Comprendre les erreurs et les cas particuliers**

Ce chapitre rassemble les points de détail qui, une fois compris, évitent la plupart des blocages. Il répond aux questions que se pose tout utilisateur dès son premier document un peu long.

### **🚦 Les messages d'erreur**

Une tentative d'instruction algorithmique mal formée reste de la prose, sans avertissement. Pour les erreurs d'utilisation, de calcul ou de balise, docdg donne un diagnostic **en français**, à l'emplacement concerné. Les erreurs les plus fréquentes :

| **Ce que vous écrivez** | **Message docdg** |
| --- | --- |
| `<Placer>le point A`, sans avoir posé A | le point A n'est pas déclaré — posez-le par `<Soit>A(x, y) un point`, ou placez-le par `<Placer>un point A(x, y)` |
| `<Représenter>graphiquement la fonction f`, sans `<Soit>f une fonction…` | la fonction f n'est pas déclarée — posez-la par `<Soit>f une fonction définie par f(x) = …` |
| `#n`, sans déclaration valide de `n` | La variable « n » n'a pas de déclaration valide avant cette utilisation. Elle est absente ou sa déclaration ne respecte pas la syntaxe de DocDG. |
| `<Afficher>un cadre {`, accolade jamais refermée | ce bloc n'est pas fermé : il manque son accolade fermante |
| `<Tracer>un carré ABCD, de côté 5`, unité manquante | longueur sans unité : écrivez « de côté 5 cm » ou « de côté 50 mm » — l'unité est obligatoire hors d'un repère |

Chaque ligne de ce tableau est rejouée par les essais du moteur : le message imprimé ici est celui que rend DocDG.

> **Pourquoi c'est important.** Des messages en français, qui nomment la cause et proposent la correction, sont ce qui distingue un outil pédagogique d'un compilateur. Tout message d'erreur qui ne serait pas en français est un cas non intercepté : signalez-le, il a vocation à être traduit.

### **🔭 La portée des `soit`**

Une déclaration `soit x ∈ ℤ tel que x = ...` est **visible depuis sa déclaration jusqu'à la fin du document**, y compris à l'intérieur des blocs (`<Afficher>un cadre`, boucles `pour`, conditions `si`) ouverts *après* elle. À l'inverse, une variable déclarée **à l'intérieur** d'un bloc ne vit que dans ce bloc :

```docdg
soit tva ∈ 𝔻 tel que tva = 0,2

<Afficher>un cadre{
  soit prix ∈ ℕ tel que prix = 100
  Total : #{prix(1 + tva)} €
}

```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `soit tva ∈ 𝔻 tel que tva = 0,2` | visible partout ensuite |
| `soit prix ∈ ℕ tel que prix = 100` | visible seulement dans ce cadre |
| Précision | Ici, tva existe encore ; prix, non. |


La variable d'une boucle (`pour n ∈ ⟦1, 5⟧`) ne vit que le temps de la boucle. Cette règle est celle qu'on attend naturellement : ce qu'on pose « en tête » sert partout, ce qu'on pose « dans un tiroir » reste dans le tiroir.

### **🔢 Calculs `#{...}` et virgule décimale**

Un calcul `#{...}` rend sa valeur **exacte**, écrite avec la **virgule décimale** et groupée par trois dès quatre chiffres, pour la partie entière, `7 654`, comme pour la partie décimale, `0,123 4` : un quotient qui tombe juste devient un décimal, les autres restent des fractions.

```docdg
#{5/2}
#{1/3}
#{3 × 4/2}
#{2^20}
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `#{5/2}` | → 2,5 |
| `#{1/3}` | → 1/3, une fraction exacte |
| `#{3 × 4/2}` | → 6 |
| `#{2^20}` | → 1 048 576 |

L'option `précision: 3;` de l'entête arrondit chaque résultat à trois décimales et les écrit toutes : 2,500 ; 0,333 ; 6,000.

**Un résultat dans une famille.** Le résultat `2,5` contient une virgule *sans espace après* : c'est la virgule décimale, jamais un séparateur (règle n°8). Inséré dans une famille, un résultat décimal impose le point-virgule entre tous ses éléments, et la famille s'écrit entre ses parenthèses :

```docdg
<Calculer>la moyenne de la série (#{5/2} ; #{7/2} ; 4)
```

**Repères sur les instructions de cet exemple** (ces indications sont hors du code docdg) :

| Écriture ou rubrique | Explication |
|---|---|
| `la série (#{5/2} ; #{7/2} ; 4)` | → la série (2,5 ; 3,5 ; 4), de moyenne 10/3 |


---

## **📚 Référence complète**

### **🎨 Référence des couleurs (148 disponibles)**

Une couleur, un nom : deux noms français pour la même teinte seraient un
doublet, et la liste n'en porte aucun. C'est la liste même du moteur : tout nom
qui y figure est accepté, et aucun autre.

#### L'accord des couleurs

docdg suit l'orthographe, sans tolérance : un document scolaire ne peut pas
enseigner une faute. Trois régimes, et trois seulement.

| Régime | Accord | Exemples |
|---|---|---|
| **L'adjectif simple** — ils sont 8 | genre **et** nombre | `bleu`, `bleue`, `bleus`, `bleues` |
| **L'adjectif en -e** — ils sont 6 | nombre seulement | `rouge`, `rouges` |
| **Tout le reste** — 134 | **invariable** | `bleu marine`, `orange`, `marron` |

Les 8 adjectifs simples : `noir`, `blanc`, `gris`, `cramoisi`, `bleu`, `vert`, `violet`, `brun`.

Les 6 adjectifs déjà terminés par -e : `beige`, `rouge`, `jaune`, `pourpre`, `mauve`, `rose`.

Sont **invariables**, et c'est la règle qui surprend le plus :

- **les couleurs composées** — *une bordure **bleu marine***, jamais « bleue
  marine » ; *des filets **vert foncé***, jamais « verts foncés ». L'adjectif
  de couleur composé ne s'accorde pas, quel que soit le nom qu'il qualifie ;
- **les noms de chose employés comme couleurs** — `orange`, `marron`,
  `turquoise`, `ivoire`, `or`, `argent`, `lavande`, `prune`, `chardon`,
  `biscuit`, `neige`, `lin`. *Des cadres **marron***, jamais « marrons ».
  Font exception, et s'accordent parce que l'usage en a fait de vrais
  adjectifs : `rose`, `mauve`, `pourpre`, `beige`.

Une forme fautive n'est pas rattrapée en silence : elle est **dite**, avec la
règle qu'elle enfreint.

```
<bleue marine>Titre     ⚠ « bleue marine » : un adjectif de couleur composé
                          est invariable — écrivez « bleu marine »
<vert sapin>Titre       ⚠ « vert sapin » : teinte inconnue
```

Auparavant, la première s'imprimait en bleu marine sans rien dire, et la
seconde en vert : le document mentait.

**Noirs, gris et blancs** (30)
```
noir, blanc, gris, gris clair, gris foncé, gris perle, gris anthracite, gris souris,
gris souris clair, gris souris foncé, gris ardoise, gris ardoise clair, gris tourterelle, argent,
blanc fumé, blanc antique, blanc fantôme, ivoire, neige, lin, coquillage, vieille dentelle,
blanc navajo, biscuit, blé, mocassin, soie de maïs, fouet de papaye, pêche duveteuse, beige
```

**Rouges** (14)
```
rouge, rouge clair, rouge foncé, rouge sang, rouge brique, rouge tomate, rouge indien,
rouge orangé, cramoisi, corail, corail clair, saumon, saumon foncé, rose brumeux
```

**Bleus** (36)
```
bleu, bleu clair, bleu foncé, bleu marine, bleu nuit, bleu ciel, bleu ciel profond, bleu roi,
bleu acier, bleu acier clair, bleu dodger, bleu canard, bleu Alice, bleu bleuet, bleu poudre,
bleu pâle, bleu ardoise, bleu ardoise foncé, bleu ardoise moyen, bleu moyen, bleu outremer, indigo,
lavande, lavande rosée, azur, cyan, cyan clair, cyan foncé, turquoise, turquoise clair,
turquoise foncé, turquoise moyen, aigue-marine, aigue-marine moyenne, sarcelle, cadet
```

**Verts** (24)
```
vert, vert clair, vert foncé, vert forêt, vert menthe, vert olive, vert olive terne,
vert olive clair, vert printemps, vert printemps moyen, vert de mer, vert de mer clair,
vert de mer foncé, vert de mer moyen, vert pâle, vert prairie, vert citron, vert lime,
vert chartreuse, vert jaune, vert jaune pâle, vert bouteille, vert d'eau, vert menthe glacée
```

**Jaunes et oranges** (15)
```
jaune, jaune clair, jaune foncé, jaune paille, jaune paille foncé, jaune citron, jaune vif, or,
verge d'or, verge d'or pâle, verge d'or claire, orange, orange foncé, orange sable,
orange mandarine
```

**Violets et magentas** (14)
```
violet, violet clair, violet foncé, violet moyen, violet bleu, pourpre, pourpre foncé, magenta,
magenta moyen, orchidée, orchidée foncée, chardon, prune, mauve
```

**Roses** (6)
```
rose, rose clair, rose vif, rose profond, rose ancien, rose fuchsia
```

**Marrons et terres** (9)
```
marron, brun, brun clair, brun foncé, brun chocolat, terre de Sienne, terre cuite, tan, bronze
```

### **Options de classe**

Toutes s'écrivent dans le bloc `document { }` en tête du fichier — voir [Le bloc document](#%EF%B8%8F-le-bloc-document) pour les explications et les exemples.

| **Option**   | **Type**           | **Défaut**  | **Description**                |
| ------------ | ------------------ | ----------- | ------------------------------ |
| `format`     | `A4`/`diapositive` | `A4`        | Format de la page — `diapositive` : page 16:9 de 297 mm sur 167 mm, une page par diapositive |
| `orientation`| `portrait`/`paysage` | `portrait` | Orientation de la page       |
| `marges`     | nombre ou 4 valeurs | `20`       | Marges externes (mm)           |
| `espacements`| nombre ou 4 valeurs | `2`        | Espacements internes (mm)      |
| `script`     | texte              | `Georgia`   | Police du texte imprimé        |
| `taille`     | nombre             | `11`        | Taille de base (pt)            |
| `interligne` | nombre             | `1,3`       | Coefficient d'interligne       |
| `tabulation` | nombre             | `8`         | Largeur tabulation (mm) — le carreau de la Seyès |
| `hauteur`    | nombre             | `8`         | Hauteur saut de ligne (mm) — l'interligne de la Seyès |
| `décalage`   | nombre             | `100`       | Décalage exposants/indices (%) |
| `précision`  | nombre             | `-1`        | Décimales pour arrondi         |

L'ancien bloc `page { }` n'existe plus : il est refusé en nommant `document { }`.

---

## **💡 Bonnes pratiques**

1. **Structurez** : Définissez vos styles en tête avec `soit`
2. **Factorisez** : Utilisez `soit` pour éviter la répétition
3. **Nommez clairement** : Utilisez des noms explicites
4. **Documentez** : Commentez les parties complexes
5. **Testez** : Vérifiez les calculs `#{...}`
6. **Organisez** : regroupez vos images dans un dossier de votre choix (`IMAGES`, `FIGURES`...), avec des noms clairs, et indiquez ce dossier à chaque insertion — docdg n'en cherche jamais un par défaut

## **🧮 Le calcul scientifique étendu**

Ce chapitre détaille tout ce que débloque le second moteur de calcul,
SymPy — le premier moteur, le moteur interne (sans rien à installer),
est présenté dans
[Poser et résoudre un système](#poser-et-résoudre-un-système) ; il
couvre l'arithmétique exacte, les systèmes linéaires et l'évaluation
numérique `#{...}`.

docdg confie automatiquement les calculs symboliques et numériques avancés
à SymPy, embarqué avec son propre Python — aucune option à activer, les phrases de calcul formel appellent le
moteur formel d'elles-mêmes. Chaque résultat s'affiche en notation
française, virgule décimale comprise.

### Le calcul formel (SymPy)

| Phrase | Effet |
|---|---|
| `<Factoriser>EXPR` | Factorisation |
| `<Développer>EXPR` ou `<Développer>et réduire EXPR` | Développement |
| `<Simplifier>EXPR` | Simplification |
| `<Décomposer>en éléments simples EXPR` | Éléments simples |
| `<Calculer>la forme canonique de EXPR` | Trinôme canonique |
| `<Résoudre>l'équation EXPR = EXPR` | Résolution dans ℝ |
| `<Résoudre>dans CC l'équation ...` | Domaine : `RR`, `CC`, `ZZ`, `NN`, `QQ` ou `les complexes`, `les entiers`... |
| `<Calculer>la somme de EXPR pour k de a à b` | Forme close de la somme |
| `<Calculer>le produit de EXPR pour k de a à b` | Forme close du produit |
| `<Calculer>la dérivée de f` / `<Calculer>la dérivée seconde de f` | Dérivées (fonction posée par `<Soit>`) |
| `<Calculer>une primitive de f` | Primitive |
| `<Déterminer>les zéros de f` | Ensemble des zéros |
| `<Calculer>la limite de f en a` (+ `à droite` / `à gauche`) | Limite ; sans côté, elle existe seulement si les deux côtés s'accordent |
| `<Calculer>le développement limité de f en a à l'ordre n` | DL avec reste de Landau |
| `<Calculer>les racines n-ièmes de z` | Racines complexes, ordinal en toutes lettres (`carrées`... `douzièmes`), `l'unité` admis pour 1 |
| `<Calculer>l'intégrale numérique de f entre a et b` | Valeur approchée |

### Les équations différentielles

La notation prime se lit telle quelle ; l'inconnue et sa variable se
déclarent au besoin :

```docdg
<Résoudre>l'équation différentielle y'' + 4y = 0
<Résoudre>l'équation différentielle N' = -0,12N, d'inconnue N(t)
```

Les équations aux dérivées partielles du premier ordre linéaire
s'écrivent en notation indicée (`u_x`, `u_y`, `u_xx`...) :

```
<Résoudre>l'équation aux dérivées partielles u_x + u_y = u
```

Au-delà du premier ordre, SymPy ne sait pas résoudre symboliquement et
docdg le dit en français.

### L'algèbre linéaire calculée

Une matrice posée par `<Soit>M une matrice définie par (...)` accepte, outre
`<Calculer>le déterminant de M` et `<Calculer>l'inverse de M` :

```
<Déterminer>les valeurs propres de M
<Diagonaliser>M
```

Les valeurs propres s'affichent avec leurs multiplicités ; la
diagonalisation donne P et D avec M = P D P⁻¹, ou explique pourquoi la
matrice n'est pas diagonalisable.

### Les équations différentielles, numériquement

Quand une équation différentielle n'a pas de solution exprimable — le
pendule pesant sans approximation des petits angles, le système de Lorenz,
une cinétique à plusieurs étapes —, `numériquement` la confie à
`scipy.integrate.solve_ivp`, embarqué : les valeurs affichées sont exactement
celles d'un TP Python. La méthode par défaut est celle de `solve_ivp`,
**RK45** (Dormand-Prince, Runge-Kutta 5(4) à pas adaptatif), avec ses
tolérances : relative 10⁻³, absolue 10⁻⁶.

```docdg
<Résoudre>numériquement l'équation différentielle θ'' + (g/L)sin(θ) = 0, avec g = 9,81, L = 0,5, θ(0) = 1 et θ'(0) = 0, sur [0, 10]
```

L'équation s'écrit sous forme explicite (`y'' = …`) ou implicite, pourvu
qu'elle soit affine en la dérivée d'ordre le plus élevé ; la multiplication
peut rester implicite (`2y`, `xy`, `k sin(x)`). Les paramètres se posent dans
la phrase (`avec k = 0,5`) ou reprennent les variables du document. Un
système du premier ordre s'écrit dans un bloc, une équation par ligne :

```docdg
<Résoudre>numériquement le système différentiel, avec k1 = 1, k2 = 0,5, a(0) = 1, b(0) = 0 et c(0) = 0, sur [0, 10] {
	a' = -k1 a
	b' = k1 a - k2 b
	c' = k2 b
}
```

Chaque composante est tracée en fonction du temps, avec sa légende.
`en traçant z en fonction de x` trace une trajectoire dans le plan des
inconnues, `le portrait de phase` celui de y' en fonction de y :

```docdg
<Résoudre>numériquement le système différentiel, avec x(0) = 1, y(0) = 1 et z(0) = 1, sur [0, 40], en traçant z en fonction de x, avec une tolérance relative de 10^(-8) et une tolérance absolue de 10^(-10) {
	x' = 10(y - x)
	y' = x(28 - z) - y
	z' = xy - 8/3 z
}
```

| Précision | Effet |
|---|---|
| `par la méthode de Radau` | Méthode de `solve_ivp` : `RK45` (défaut), `RK23`, `DOP853` (haute précision), `Radau`, `BDF` (problèmes raides), `LSODA` (choix automatique) |
| `d'inconnue N(x)` | Nomme l'inconnue et la variable (par défaut `t`) |
| `avec une tolérance relative de 10^(-8)`, `une tolérance absolue de 10^(-10)` | Resserre les tolérances (`rtol` et `atol` de `solve_ivp`) |
| `en traçant y en fonction de t` | Une seule composante en fonction du temps |
| `en rouge`, `en vert`… | Couleur de la première courbe |

Une solution qui explose (`y' = y^2`), une équation non affine en sa dérivée
la plus haute, une condition initiale manquante ou un paramètre non déclaré
donnent un message en français, jamais un tracé faux.

Un **problème raide** — une cinétique où coexistent des constantes de vitesse
d'ordres de grandeur très différents, comme celle de Robertson — épuise les
méthodes explicites : on choisit alors une méthode implicite.

```docdg
<Résoudre>numériquement le système différentiel, avec a(0) = 1, b(0) = 0 et c(0) = 0, sur [0, 40], par la méthode de Radau, avec une tolérance relative de 10^(-6) et une tolérance absolue de 10^(-10) {
	a' = -0,04a + 10^4 b c
	b' = 0,04a - 10^4 b c - 3 × 10^7 b^2
	c' = 3 × 10^7 b^2
}
```

Quand des conditions portent sur **les deux bouts** de l'intervalle, docdg
reconnaît un **problème aux limites** et le confie à
`scipy.integrate.solve_bvp` — profil de température, déformée d'une poutre,
chaînette ; il donne alors l'état aux deux extrémités, dont la pente
initiale que l'on cherche souvent :

```docdg
<Résoudre>numériquement l'équation différentielle θ'' = m^2 θ, d'inconnue θ(x), avec m = 3, θ(0) = 1 et θ'(1) = 0, sur [0, 1]
```

`jusqu'à ce que y = 0` arrête l'intégration à l'instant où la condition est
atteinte — temps de vol, apogée (`jusqu'à ce que y' = 0`), seuil d'une
concentration — et donne l'état du système à cet instant. Une condition déjà
satisfaite au départ n'est retenue qu'au retour :

```docdg
<Résoudre>numériquement l'équation différentielle y'' = -g, avec g = 9,81, y(0) = 0 et y'(0) = 20, sur [0, 10], jusqu'à ce que y = 0
```

Un paramètre collé à l'inconnue se détache de lui-même : `2λx'`, `kx`,
`ωθ'` se lisent 2·λ·x', k·x, ω·θ' dès que λ, k et ω sont déclarés. Chaque
exemple de discipline se clôt sur un chapitre de calcul numérique rédigé :
`physique.txt` (radioactivité, circuit RC, chute avec frottement, spectre
d'une note), `chimie.txt` (cinétique d'ordre 2), `physique.txt` (pendule,
oscillateur amorti, spectres, Bode, filtrage), `chimie.txt` (réactions
successives, cinétique raide) et `analyse.txt` (Van der Pol, Lotka-Volterra,
Lorenz).

### Les réponses temporelles et les lieux de transfert

À partir d'une fonction de transfert \(H(p)\), `scipy.signal` donne la
réponse à un échelon ou à une impulsion, et les lieux de Nyquist et de
Black-Nichols. La réponse indicielle relève ses caractéristiques normalisées :
valeur finale, premier dépassement, temps de montée de 10 % à 90 %, temps de
réponse à 5 % — calculés à la précision des formules du cours
(\(D_1 = e^{-\pi\xi/\sqrt{1-\xi^2}}\), \(t_{5\%} = \tau \ln 20\)).

```docdg
<Tracer>la réponse indicielle de H(p) = 1/(1 + 2ξp/ω0 + p^2/ω0^2), avec ξ = 0,2 et ω0 = 10
```

| Phrase | `scipy.signal` |
|---|---|
| `la réponse indicielle de H(p) = …` | `step`, avec la bande des 5 % et les caractéristiques |
| `la réponse impulsionnelle de H(p) = …` | `impulse` ; l'impulsion de Dirac d'un transfert non strictement propre est signalée |
| `le diagramme de Nyquist de T(p) = …` | lieu complet et symétrique, point critique \(-1\), marges ; recadré sur le point critique quand le module part à l'infini |
| `le diagramme de Black de T(p) = …` | gain en dB selon la phase, point critique \((-180° ; 0\ \text{dB})\), marges |
| `sur [0, 5]`, `entre 0,1 et 100 rad/s` | durée d'observation, plage de pulsations |

Les exemples `si.txt` (terminale), `si.txt` (PTSI, PT, licence) et
`si.txt` (master : structures, électronique) les mettent en situation.

### Le spectre d'un signal

`<Tracer>le spectre du signal …` échantillonne un signal, en calcule la
transformée de Fourier rapide par `scipy.fft.rfft` et trace son spectre
d'amplitude unilatéral ; les raies principales sont relevées, fréquence et
amplitude, avec la résolution et la fréquence de Nyquist.

```docdg
<Tracer>le spectre du signal s(t) = sin(2π·50t) + 0,5sin(2π·120t), échantillonné à 1000 Hz sur [0, 1], avec une fenêtre de Hann
```

| Précision | Effet |
|---|---|
| `échantillonné à 1000 Hz` (ou `à 2 kHz`) | Fréquence d'échantillonnage |
| `sur [0, 1]` | Durée d'observation : la résolution vaut 1/durée |
| `avec une fenêtre de Hann` | Pondération : rectangulaire (défaut), Hann, Hamming, Blackman, flattop ; l'amplitude est corrigée du gain de la fenêtre |
| `avec f = 50` | Paramètres du signal |
| `jusqu'à 500 Hz` | Borne du tracé (au plus la fréquence de Nyquist) |

Un signal carré montre ses harmoniques impaires en 4/(nπ) ; un signal
modulé en amplitude, sa porteuse et ses deux bandes latérales :

```docdg
<Tracer>le spectre du signal u(t) = (1 + m cos(2π fm t)) cos(2π fp t), échantillonné à 10 kHz sur [0 ; 0,5], avec m = 0,5, fm = 100, fp = 1000, jusqu'à 1500 Hz
```

### La géométrie algorithmique et la classification

Sur des points écrits entre accolades, `scipy.spatial` et `scipy.cluster`
calculent et tracent :

| Phrase | Méthode |
|---|---|
| `<Tracer>l'enveloppe convexe des points {(0, 0), (4, 0) …}` | `ConvexHull` : sommets, aire, périmètre |
| `<Tracer>la triangulation de Delaunay des points {…}` | `Delaunay` : \(2n - h - 2\) triangles |
| `<Tracer>le diagramme de Voronoï des points {…}` | `Voronoi`, cellules du bord tronquées au cadre |
| `<Calculer>les deux points les plus proches parmi les points {…}` | `pdist` sur les \(n(n-1)/2\) paires |
| `<Tracer>la classe du point (3, 3) par les 3 plus proches voisins parmi {(1, 1) A, (6, 6) B, …}` | `cKDTree` et vote ; `par le plus proche voisin` pour \(k = 1\) |
| `<Tracer>la classification en 3 groupes des points {…}` | k-moyennes (`kmeans2`, k-means++, graine fixe), centres et inertie |
| `<Tracer>le dendrogramme des points {…} en 3 groupes` | classification ascendante hiérarchique de Ward, coupe en groupes |

Les points sont numérotés \(P_1, P_2, …\) dans le texte comme sur la figure ;
des points alignés ou confondus sont signalés en français.

### SciPy dans docdg, en un coup d'œil

Les fichiers cités sont les **recueils publics consolidés** : leurs chapitres
regroupent plusieurs niveaux.

| Domaine | Ce que docdg en tire | Exemples |
|---|---|---|
| `integrate` | équations différentielles (6 méthodes, raides comprises), problèmes aux limites, événements, intégrales doubles et triples | `physique.txt`, `chimie.txt`, `analyse.txt`, `si.txt` |
| `fft`, `signal` | spectres, filtrage, Bode, réponses indicielle et impulsionnelle, Nyquist, Black | `physique.txt`, `si.txt` |
| `optimize`, `stats` | ajustement avec incertitudes, programmation linéaire, intervalles de confiance, tests | `physique-chimie.txt`, `algebre.txt`, `statistiques-probabilites.txt` |
| `interpolate` | splines, Lagrange, PCHIP, lissage, dérivée (titrage) | `chimie.txt`, `physique.txt`, `analyse.txt` |
| `linalg` | LU, QR, Cholesky, valeurs singulières, conditionnement, exponentielle, valeurs propres | `algebre.txt`, `si.txt` |
| `special`, `constants` | Bessel, polynômes orthogonaux, Γ, ζ, Airy, intégrales elliptiques, constantes CODATA | `analyse.txt`, `physique.txt`, `si.txt` |
| `spatial`, `cluster` | enveloppe convexe, Delaunay, Voronoï, plus proches voisins, k-moyennes, dendrogramme | `algo.txt`, `statistiques-probabilites.txt` |

### Les constantes physiques et les fonctions spéciales

`<Donner>la constante de Planck` donne la valeur CODATA 2022 de
`scipy.constants`, avec son unité et son statut : **exacte** pour les sept
constantes qui définissent le SI depuis 2019 (et celles qui s'en déduisent),
**mesurée** pour les autres, avec leur incertitude-type relative. Les chiffres
sont groupés par trois, à la française : \(c = 299\,792\,458\ \mathrm{m\,s^{-1}}\).

Vitesse de la lumière, constantes de Planck (et réduite), de Boltzmann,
d'Avogadro, charge élémentaire, constante de gravitation, masses de
l'électron, du proton et du neutron, permittivité et perméabilité du vide,
constantes des gaz parfaits, de Faraday, de Stefan-Boltzmann, de Rydberg,
de structure fine, de Wien, rayon et magnéton de Bohr, unité de masse
atomique, électron-volt, accélération normale de la pesanteur.

Les fonctions spéciales viennent de `scipy.special` :

| Phrase | Fonction |
|---|---|
| `<Tracer>les fonctions de Bessel J_0, J_1 et J_2 sur [0, 20]` | Bessel \(J_n\), \(Y_n\), modifiées \(I_n\), \(K_n\) |
| `<Calculer>les 5 premiers zéros de la fonction de Bessel J_0` | zéros \(j_{n,k}\) et \(y_{n,k}\) |
| `<Tracer>les polynômes de Legendre de degré 0 à 4 sur [-1, 1]` | Legendre, Hermite, Laguerre, Tchebychev |
| `<Calculer>la fonction Gamma en 0,5`, `la fonction zêta de Riemann en 2` | \(\Gamma\), \(\zeta\) ; `<Tracer>la fonction d'Airy Ai sur …` |
| `<Calculer>les intégrales elliptiques complètes de module 0,5` | \(K(k)\) et \(E(k)\) |
| `<Calculer>la période du pendule simple d'amplitude 2,5 rad` | \(T = 4\sqrt{L/g}\,K(\sin\theta_0/2)\), comparée à \(T_0\) |

### L'algèbre linéaire numérique

Sur une matrice déclarée par `<Soit>A une matrice définie par ( … )`, `scipy.linalg`
décompose, conditionne et exponentie ; les coefficients s'affichent en
fractions quand ils en sont, en décimales sinon. Le calcul exact (déterminant,
inverse, valeurs propres exactes, diagonalisation) reste à SymPy.

```docdg
<Soit>A une matrice définie par (
	0, 2, 1
	1, 1, 1
	2, 1, 3
)
<Calculer>la décomposition LU de A
```

| Phrase | `scipy.linalg` |
|---|---|
| `la décomposition LU de A` | `lu` : \(A = PLU\), pivot partiel |
| `la décomposition QR de A` | `qr` : \(Q\) orthogonale, \(R\) triangulaire |
| `la décomposition de Cholesky de A` | `cholesky` : \(A = LL^{\mathsf{T}}\), symétrie et définie-positivité vérifiées |
| `les valeurs singulières de A` | `svdvals`, rang numérique |
| `le conditionnement de A` | \(\kappa_2 = \sigma_{\max}/\sigma_{\min}\) et chiffres perdus |
| `l'exponentielle de A` | `expm` : \(e^{A}\), solution de \(X' = AX\) |
| `numériquement les valeurs propres de A` | `eigvals`, au-delà du degré 4 |

### Les intégrales multiples, numériquement

`<Calculer>l'intégrale double de …` calcule exactement, par SymPy ;
`<Calculer>numériquement l'intégrale double de …` (ou `triple`) confie le
calcul à `scipy.integrate.dblquad` ou `tplquad`, pour les intégrandes sans
primitive exprimable. La borne d'une variable peut dépendre des variables
précédentes : `[0, 1] × [0, x]` décrit le triangle \(0 \leqslant y \leqslant x \leqslant 1\).
Le disque (`sur le disque de rayon 2`) est reconnu, les variables se nomment
(`de f(u, v) = …`) et les paramètres se posent (`avec k = 4`).

```docdg
<Calculer>numériquement l'intégrale double de exp(-(x^2 + y^2)) sur [0, 1] × [0, x]
```

### Les intervalles de confiance et les tests statistiques

`<Calculer>l'intervalle de confiance …` et `<Effectuer>le test … ` confient
l'inférence à `scipy.stats`. Chaque test énonce \(H_0\) et \(H_1\), donne la
statistique, les degrés de liberté et la p-valeur, puis la décision au seuil
choisi (5 % par défaut) ; pour Student et le \(\chi^2\), la densité de la loi
montre la zone de rejet et la valeur observée.

```docdg
<Effectuer>le test de Student de l'hypothèse μ = 12 sur la série (12,3 ; 11,9 ; 12,6 ; 12,1 ; 12,8 ; 12,4 ; 12,2 ; 12,7), au seuil de 5 %
```

Une série s'écrit ou se nomme, comme dans les [indicateurs](#-indicateurs-dune-série) :

```docdg
soit mesures une liste de décimaux telle que mesures = (12,3 ; 11,9 ; 12,6 ; 12,1 ; 12,8 ; 12,4 ; 12,2 ; 12,7)
<Calculer>l'intervalle de confiance à 95 % de la moyenne de la série mesures
<Effectuer>le test de normalité de Shapiro-Wilk de la série mesures
```

| Phrase | Méthode de `scipy.stats` |
|---|---|
| `l'intervalle de confiance à 95 % de la moyenne de la série …` | Loi de Student |
| `l'intervalle de confiance à 95 % de la variance de la série …`, ou `de l'écart-type` | Loi du χ², pour des observations normales |
| `l'intervalle de confiance à 95 % de la proportion pour 42 succès sur 100` | Approximation normale et intervalle exact de Clopper-Pearson |
| `le test de Student de l'hypothèse μ = 12 sur la série …` | `ttest_1samp` |
| `le test de Student d'égalité des moyennes des séries … et …` | `ttest_ind` (Welch, variances inégales) |
| `… des séries appariées … et …` | `ttest_rel` |
| `le test du khi-deux d'adéquation des effectifs … à la loi uniforme` | `chisquare` ; ou `aux effectifs théoriques …` (de même total que les effectifs observés), `aux probabilités …` (de somme 1) |
| `le test du khi-deux d'indépendance du tableau {20, 30 \| 15, 25}` | `chi2_contingency` (Yates pour un tableau 2 × 2) |
| `le test de normalité de Shapiro-Wilk de la série …` | `shapiro` |
| `au seuil de 1 %`, `unilatéral à droite`, `à gauche` | Seuil et hypothèse alternative |

### L'interpolation et le lissage

`<Tracer>l'interpolation des données {…}` fait passer une courbe par des
mesures, par `scipy.interpolate`, et la trace avec les points mesurés.
`avec sa dérivée` ajoute la courbe dérivée et repère son extremum, c'est-à-dire
le point d'inflexion : l'équivalence d'un titrage pH-métrique.

```docdg
<Tracer>l'interpolation de pH en fonction de V des données ((0 ; 3) ; (2 ; 3,4) ; (4 ; 3,8) ; (6 ; 4,2) ; (8 ; 4,7) ; (9 ; 5,1) ; (9,5 ; 5,5) ; (10 ; 7) ; (10,5 ; 10,4) ; (11 ; 10,9) ; (12 ; 11,3) ; (14 ; 11,7) ; (16 ; 11,9)) par une spline cubique, avec sa dérivée
```

| Précision | Méthode de `scipy.interpolate` |
|---|---|
| `par une spline cubique` (défaut) | `CubicSpline`, conditions « not-a-knot » |
| `par une spline naturelle` | `CubicSpline`, dérivées secondes nulles aux bords |
| `par une interpolation linéaire` | affine par morceaux |
| `par le polynôme de Lagrange` | `BarycentricInterpolator` — le phénomène de Runge |
| `par une interpolation monotone` (ou `PCHIP`) | `PchipInterpolator`, sans dépassement entre deux mesures |
| `par une interpolation d'Akima` | `Akima1DInterpolator` |
| `par une spline de lissage` | `make_smoothing_spline`, lissage choisi par validation croisée |
| `de pH en fonction de V` | Nomme les grandeurs des axes |
| `en V = 10` (ou `en x = 1,5 ; 2,5`) | Valeurs de la courbe en ces points |

docdg n'extrapole pas : une valeur demandée hors de l'intervalle des mesures,
comme deux mesures de même abscisse, donne un message en français.

### La programmation linéaire

`<Résoudre>le programme linéaire : …` optimise une fonction linéaire sous des
contraintes linéaires par `scipy.optimize.linprog` (méthode HiGHS). docdg
donne l'optimum et le point où il est atteint — en valeur exacte quand elle
est rationnelle —, et, à deux variables, trace le polygone des contraintes,
la droite de niveau optimale et le sommet optimal.

```docdg
<Résoudre>le programme linéaire : maximiser z = 3x + 2y sous les contraintes x + y ⩽ 4, x + 3y ⩽ 6, x ⩾ 0 et y ⩾ 0
```

L'objectif se nomme (`z = …`) ou non ; les contraintes, séparées par des
virgules, `et` ou `;`, emploient `⩽`, `⩾`, `=` (ou `≤`, `≥`, au clavier `<=`, `>=`) ; les variables
indicées (`x1`, `x2`…) s'impriment en indice. Un programme sans solution ou
non borné est diagnostiqué en toutes lettres.

### Le filtrage et le diagramme de Bode

`<Tracer>le diagramme de Bode de H(p) = …` trace le gain en décibels et la
phase d'une fonction de transfert, sur une échelle logarithmique en pulsation,
par `scipy.signal.freqs`. docdg relève le gain statique, la ou les pulsations
de coupure à −3 dB (|H| = H(0)/√2), la résonance et, quand le gain franchit
0 dB, la pulsation de coupure à 0 dB et la marge de phase — celle d'une
boucle ouverte d'asservissement.

```docdg
<Tracer>le diagramme de Bode de H(p) = K/(1 + 2ξp/ω0 + p^2/ω0^2), avec K = 2, ξ = 0,2 et ω0 = 100
```

La plage de pulsations se choisit seule, deux décades de part et d'autre des
pôles et des zéros ; `entre 0,01 et 1000 rad/s` l'impose. La variable peut
s'appeler `p` ou `s`.

`<Tracer>le filtrage du signal …` conçoit un filtre numérique par
`scipy.signal` (sections du second ordre, la forme numériquement stable) et
l'applique au signal échantillonné ; le signal d'origine et le signal filtré
sont tracés ensemble.

```docdg
<Tracer>le filtrage du signal s(t) = sin(2π·5t) + 0,3sin(2π·120t), échantillonné à 1000 Hz sur [0, 1], par un passe-bas de Butterworth d'ordre 4 à 20 Hz, avec un bruit d'écart-type 0,2
```

| Précision | Effet |
|---|---|
| `par un passe-bas … à 20 Hz`, `passe-haut … à 50 Hz` | Filtre et fréquence de coupure |
| `par un passe-bande … entre 40 et 60 Hz`, `coupe-bande …` | Filtre à deux fréquences |
| `de Butterworth` (défaut), `de Tchebychev … à 1 dB d'ondulation` | Famille du filtre |
| `d'ordre 4` | Ordre (obligatoire) |
| par défaut | Filtrage aller-retour `sosfiltfilt`, sans déphasage — celui des TP |
| `en temps réel` | Filtrage causal `sosfilt`, retardé comme un filtre physique |
| `avec un bruit d'écart-type 0,2` | Bruit gaussien ajouté, tiré d'une graine fixe : le document est reproductible |

### Le calcul numérique (SymPy)

| Phrase | Effet |
|---|---|
| `<Résoudre>numériquement l'équation EXPR = EXPR sur [a, b]` | Racine numérique, cherchée à partir du milieu de l'intervalle — l'intervalle guide le point de départ |
| `<Calculer>la probabilité que X <= a pour la loi normale(μ, σ²)` | Probabilité ; opérateurs `<=`, `>=`, `=`, `<`, `>` |
| `<Calculer>le quantile d'ordre p de la loi ...` | Quantile |
| `<Calculer>l'espérance de la loi ...` / `<Calculer>l'écart-type de la loi ...` | Moments |
| `<Ajuster>f(x) = a exp(b x) aux données ((0 ; 1) ; (1 ; 2,7) ...)` | Moindres carrés non linéaires par `scipy.optimize.curve_fit` : chaque paramètre avec son incertitude-type u, tirée de la matrice de covariance, et le coefficient de détermination R² — le tout dans la balise, les données comprises |

Les lois reconnues : `normale(μ, σ²)` — le second paramètre est la variance, comme dans `X ∼ 𝒩(μ, σ²)` ; `d'espérance 0 et d'écart-type 2` nomme l'écart-type —, `binomiale(n, p)`,
`poisson(l)`, `uniforme(a, b)`, `exponentielle(l)` (paramètre λ, à la
française), `student(k)`, `khi-deux(k)`.

<a id="les-tournures-et-le-placement"></a>

## **🖋️ Les tournures et le placement**

### Les verbes d'objets

Chaque objet a son verbe, et l'objet porte son article : on **dresse** un
tableau, une liste ou un tableau de signes, on **affiche** un cadre, une
grille ou une matrice, on **construit** un graphe, un arbre ou une frise, on
**insère** une image.

```
<Dresser>un tableau { ... }
<Dresser>une liste à puces { ... }
<Insérer>l'image "IMAGES/photo.png" avec une largeur de 30 mm
<Dresser>le tableau de signes de f
```

### Six verbes à connaître

Six verbes complètent ceux des chapitres précédents ; les exemples livrés les
emploient :

| verbe | ce qu'il fait | forme |
| --- | --- | --- |
| `<Convertir>` | change d'unité, en respectant la dimension et les chiffres significatifs de la donnée | `<Convertir>90 km/h en m/s` |
| `<Effectuer>` | pose une opération et la déroule | `<Effectuer>la division euclidienne de 152 par 6` |
| `<Compléter>` | remplit ce qui manque, marqué `?` | `<Compléter>le tableau de proportionnalité {…}` |
| `<Exprimer>` | met en formule un énoncé en prose | `<Exprimer>le programme de calcul en fonction de x {…}` |
| `<Orthonormaliser>` | applique le procédé de Gram-Schmidt | `<Orthonormaliser>la famille u et v` |
| `<Trigonaliser>` | réduit une matrice à sa forme triangulaire | `<Trigonaliser>D` |

### Les tournures du supérieur

`<On pose>`, `<On considère>` et `<On note>` sont synonymes de `<Soit>`
et s'affichent avec leur verbe. `<Étudier>les variations de f` vaut le
tableau de variations.

### La factorisation des points

Les points se regroupent sous un article pluriel :
`<Soit>A(2, 3) et B(-1, 4) 2 points` — la forme « un point... et un
point... » est refusée avec un rappel de la règle.

### Les bornes naturelles

```docdg
<Soit>f une fonction définie par f(x) = exp(−x²)
<Représenter>graphiquement la fonction f sur [−2, 5], en ordonnée [0, 3], en bleu
<Représenter>graphiquement la droite graduée sur [−3, 4], d'intervalle {[−2, 3[} et de points {1}
```

### Les réglages en toutes lettres

`avec 200 échantillons`, `avec l'aire entre 0 et 1`,
`avec l'aire jusqu'à g`, `de 4 colonnes`, `de 2 lignes`,
`avec les bornes (0, 5, 10) et les effectifs (3, 7)`.

### Le placement en langage naturel

Dans les cellules et les zones, les codes deux lettres demeurent
(`mc`, `hg`...) et se doublent des mots : `en haut`, `au milieu`,
`en bas` pour la verticale ; `à gauche`, `au centre`, `à droite` pour
l'horizontale — combinables (`en haut, à gauche`). Hors cellule, un
paragraphe s'aligne par `<à gauche>`, `<au centre>`, `<à droite>`.

### Les zones de grille

Le plan se dessine dans le corps de la grille : une ligne de largeurs
au-dessus des colonnes, puis les lignes de la grille, dont chacune commence
par sa hauteur et nomme ses zones. Chaque zone se décrit ensuite par
`nom : placement, avec propriétés {contenu}`, les propriétés en toutes
lettres :

```
<max>	<max>	<40 mm>
<min>	titre	titre	logo
<15 cm>	corps	corps	logo

titre : en haut à gauche, avec une bordure bleu marine et un fond bleu Alice { ... }
corps : au centre { ... }
```

Au niveau de la grille, `bordures`, `une bordure <couleur>`,
`fond <couleur>` et `texte <couleur>` posent les défauts que chaque
zone peut surcharger. Une rangée de cadres côte à côte s'obtient par
`<Afficher>une rangée, écart de 5 mm{ ... }`.

### Les données nommées

Un dictionnaire se déclare une fois, sur une ligne ou une entrée
`"clé": valeur` par ligne, et se réutilise par son nom dans un diagramme — voir
[Les statistiques](#-les-statistiques) :

```docdg
soit sondage un dictionnaire de chaînes de caractères et d'entiers tel que sondage = {
	"Jeudi": 8 ;
	"Lundi": 5 ;
	"Mardi": 3
}

<Représenter>graphiquement une statistique en barres avec les données sondage et en disposition horizontale
```

---

## **🎓 Statistiques et probabilités du supérieur**

Six guides détaillent les commandes, leurs hypothèses d'application et leurs
limites. Leurs exemples figurent dans `exemples/statistiques.txt` et
`exemples/probabilites.txt`, et leurs modèles dans le ruban **Mathématiques**,
au niveau supérieur.

| Guide | Contenu |
|---|---|
| [Inférence statistique](docs/STATISTIQUES_INFERENCE_S2.md) | estimation, bootstrap, tests de proportions et de rangs |
| [Statistiques multivariées](docs/STATISTIQUES_MULTIVARIEES_S3.md) | régression linéaire multiple et diagnostics des résidus et des points influents, ACP centrée-réduite, analyse de variance à un facteur |
| [Markov, vraisemblance et séries chronologiques](docs/STATISTIQUES_PROBABILITES_S4.md) | chaînes de Markov finies, maximum de vraisemblance pour quatre lois, prévision de séries chronologiques |
| [Lois et description des séries](docs/LOIS_ET_DESCRIPTION_S5.md) | dix lois supplémentaires, dont la géométrique, la gamma et la loi de Cauchy ; rangs, dispersion relative, forme et concentration d'une série |
| [Tests et modèles](docs/TESTS_ET_MODELES_S6.md) | corrélation, comparaison de groupes, puissance, prévision avec intervalles |
| [Couples, Markov et estimation](docs/PROBABILITES_ESTIMATION_S7.md) | couples discrets, chaînes de Markov, fonctions génératrices et caractéristiques, estimation |

---

Les retours d'usage (erreurs constatées, tournures manquantes, besoins non
couverts) sont les bienvenus : docdg69@gmail.com.
