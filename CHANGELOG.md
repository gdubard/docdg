## 4.3 — DCL14 · 4314 · 20 décembre 2026

Le cache Typst persiste aussi pour les documents interactifs. L’identifiant d’archive et les empreintes du document, des ressources et des réponses conditionnent la reprise. La régénération du rendu conserve les réponses compatibles. Les tests de reprise utilisent des processus indépendants.

## 4.3 — DCL13 · 20 décembre 2026

Le champ reste modifiable pendant le rendu du refus. DocDG retrouve les réponses validées par document et permet de les effacer depuis Fichier.

## 4.3 — DCL12 · 20 décembre 2026

Dans les trois modes, le premier champ de saisie simple sans réponse reçoit le focus à l’ouverture. **Entrée** valide la réponse et ouvre le champ suivant dans l’ordre du document, même plusieurs pages plus loin. Une réponse vide ou refusée garde le champ ouvert. Une valeur provisoire ne compte jamais comme réponse.

Un changement de mode conserve la page, le champ actif et le texte en cours. **Échap** quitte le mode de présentation sans valider le champ. En mode normal, Échap laisse le champ en attente ouvert. Après la dernière réponse valide, le parcours s’arrête. On peut alors cliquer sur une réponse pour la modifier. Les listes, curseurs et boutons d’option possèdent déjà une valeur et restent en dehors du parcours automatique.

## 4.3 — DCL11 · 19 décembre 2026

Le focus suit les champs de la page courante en rendu étendu et en diaporama. Les réponses déjà validées sont conservées. Le test de la vitrine lit la pagination de la source et vérifie les variantes à deux et trois lignes.

## 4.3 — Tables interactives et espacement des boucles

La page 16 de « Cap sur la bouée » permet de trier, filtrer et parcourir les relevés de vent. Le PDF de référence contient les six relevés. Les boucles silencieuses ne créent plus de blancs à chaque tour.

## 4.3 — DCL10 révisée du 19 décembre 2026

La matrice identité rejoint Calcul matriciel → algèbre. Le catalogue et le manifeste conservent les 1 231 choix. Lors des modifications incrémentales, les bornes du suffixe commun respectent les deux chaînes UTF-8, y compris si deux symboles distincts partagent des octets de fin. Le script de vérification contrôle les deux régressions et les domaines des champs de la vitrine.

Le nouveau document « Cap sur la bouée » et son PDF de référence proposaient 18 pages en paysage. Le parcours de démonstration est décrit dans LIRE-DCL10.md.

## 4.3 — DCL10 du 19 décembre 2026

Les déclarations de matrices entre crochets et l’insertion de l’appartenance au curseur sont accessibles dans les conteneurs. Les palettes proposent les espaces de matrices et les indices complémentaires. Les indices multiples sont regroupés dans les formules. Le graphe de Markov adapte sa hauteur au dessin. Le contrôle des 272 formules de mathlang conserve les cinq comparaisons strictes sur les ensembles décorés.

## 4.3 — DCL8 du 19 décembre 2026

La lecture des ensembles en prose évite les copies successives des produits. La comparaison historique reconnaît les ensembles décorés isolés. Les tests partagent le même inventaire de 272 formules. Les 29 PDF sont actualisés. Comparer-Mac.command utilise un seul dossier Cargo. Voir LIRE-DCL8.md.

## 4.3 — Matrices en ligne, graphie des ensembles (19 décembre 2026, nuit)

**Les matrices et systèmes écrits dans une phrase ne se chevauchent plus.** Dans `algebre.txt`, section « Les décompositions LU et QR », les matrices P, L, U puis Q, R s'écrivent au fil d'un paragraphe de plusieurs lignes : Typst ne laisse à une formule en ligne que sa hauteur de texte, plus 0,7 fois l'interligne ; une matrice de trois rangées débordait donc sur les lignes voisines. Toute formule en ligne qui contient une matrice, un vecteur colonne, un système ou un coefficient binomial est maintenant composée avec les bords de ligne « bounds » : la ligne s'agrandit de la hauteur réelle de la formule. Les autres formules en ligne ne changent pas. L'écriture en grille Seyès n'est pas concernée. La règle (`maths::formule_haute`) est commune au rendu natif et au rendu historique, qui servent de témoins l'un à l'autre dans les qualifications A/B : appliquée au seul natif, elle faisait échouer quatre qualifications (matrices publiques, formules mathlang `C(n, k)` et vecteurs colonnes, déclarations pédagogiques). La fonction `formule_haute` vit dans `typst_natif.rs`, seul module de production concerné (`maths` et `sortie` n'existent qu'en test) ; `maths` la reprend par `pub(crate) use`. Tests : `moteur::tests::une_matrice_en_ligne_garde_toute_sa_hauteur` (natif et historique), `maths::tests::seules_les_formules_hautes_gardent_leur_hauteur_en_ligne`.

**Exemples repris tels que l'auteur les a réglés.** Les onze exemples retouchés à la main après la génération des PDF (marges, interlignes, sauts de page : `algebre`, `algo`, `analyse`, `basique`, `calcul`, `chimie`, `donnees`, `geometrie`, `math`, `physique`, `probabilites`) remplacent ceux de l'arborescence : leur pagination est celle de la recette. Les deux sauts que cette livraison avait ajoutés dans `algebre.txt` (3.9.2 et 4.1.3) cèdent donc la place aux siens.

**Un ensemble a la même graphie dans une phrase et dans une formule.** Écrit dans une phrase, ℝ restait en police de texte, avec un autre dessin que dans les formules ; seuls certains ensembles décorés (`ℕ*`) passaient en formule, d'où trois graphies dans une même énumération (`ℕ*, ℝ₊, ℝ*₊`). Comme en LaTeX, où l'on écrit `$\mathbb{R}$` même dans le texte, tout ensemble de nombres d'une phrase (ℕ, ℤ, 𝔻, ℚ, ℝ, ℂ, avec exposant, étoile, signe, indices Unicode `₊` et `₋`, ou exposant `ⁿ`) est désormais composé en formule. La notation est prise entière : `ℳ₂(ℚ)`, `ℳₙ,ₚ(ℝ)` (indice à virgule regroupé), `ℤ × ℚ`, `ℝ ∖ {1}`, `ℤ² → ℤ`, et une inclusion `⊂ ℤ` quand elle ne suit pas un nom d'une lettre (« A ⊂ ℤ » garde A dans le texte). Chaque morceau est d'abord relu par le lecteur de formules ; ce qui ne s'y lit pas reste du texte, si bien qu'une phrase ne peut pas devenir fautive. Le texte entre guillemets, les formules déjà délimitées et les calculs `#{…}` ne sont pas touchés. Test : `langage::superieur::tests::les_notations_ensemblistes_de_la_prose_se_composent_entieres`.

**Le corpus suit la même convention (relecture d'un confrère).** Huit formules de six démonstrations écrivaient l'étoile en exposant (`\mathbb{R}^*`, `\mathbb{N}^*`) : elles l'écrivent en indice, comme `ℝ*` partout ailleurs. La correction porte sur la base `corpus/corpus.duckdb` ; les catalogues publiés et le manifeste sont régénérés par `cargo run -p xtask -- catalogues`, sans quoi `xtask::catalogues::tests::les_catalogues_publies_sont_ceux_de_l_atelier` échoue. Le champ de vecteurs reconnaît aussi ses domaines écrits en Unicode (`de ℝ² dans ℝ²`).

**Exemples complétés (relecture d'un confrère).** `mathlang.txt` montre `ℕ*`, `ℝ*₊`, `ℝ*₋` et `ℝ*₊²` (son test de recueil compte désormais 272 formules) ; la factorielle récursive d'`algo.txt` et de `vitrine.txt` est définie sur ℕ, son domaine.

**Moins de copies dans la réécriture (relecture d'un confrère).** Les lignes inchangées de la source sont empruntées plutôt que copiées ; le traitement des blocs refusés, le contrôle des fonctions et les interpolations ne parcourent plus une ligne qui ne peut pas les concerner (sans marque de refus, sans `soit … (`, sans `#`) ; la copie de la sortie n'est faite qu'à la première correction. La recherche d'un tableau interactif s'arrête à la première demande (`tableau_interactif_demande`), et l'application lit une seule fois les plans de tableaux, sous le verrou du moteur. Les sorties des 29 exemples sont inchangées par ces optimisations.

## 4.3 — Contre-audit RC7 et régression de la première composition (17 décembre 2026, soir)

**Régression corrigée : la première composition d'`analyse.txt` était repassée à ~900 ms.** La limite par réponse posée l'après-midi sur le cache du calcul formel (256 Kio, R11) excluait du cache, et donc de l'amorce, les trajectoires des systèmes différentiels (jusqu'à 471 Kio) : l'amorce était passée de 458 à 456 paires, et chaque composition recalculait ces intégrations (170 à 330 ms chacune). La limite par réponse est portée à 4 Mio, sous le budget global de 32 Mio ; l'amorce est régénérée (458 paires) ; plus aucune requête n'atteint le calcul formel à la première composition des exemples. Une garde empêche le retour du défaut : `tests/amorce.rs` compose chaque exemple sans cache disque et échoue si une seule requête doit être calculée ; le banc `natif` rapporte `requetes_calculees`.

**Affinité décidée sans arrondi (contre-audit, A).** L'analyse des droites propageait des coefficients flottants : `(10000000000000000x + x − 10000000000000000x)x` voyait sa pente s'annuler par arrondi et passait pour une droite. Les coefficients sont désormais des rationnels exacts (les décimaux écrits le sont) ; une constante irrationnelle (π, e, fonction d'une constante) n'est jamais certifiée nulle, et un produit qui la multiplie par x est refusé. `(0,1x + 0,2x − 0,3x)x + 1`, identiquement égal à 1, est accepté.

**Plus de centre par défaut (contre-audit, B).** Un cercle dont le centre écrit ne se lit pas (`de centre (1, inconnu)`) était tracé à l'origine. Les coordonnées d'un point, d'un cercle ou d'un disque doivent être des nombres, le rayon un nombre strictement positif ; sinon la ligne est refusée avec son motif, et le tracé n'emploie jamais de valeur par défaut quand une parenthèse est écrite.

**Garde-fous de qualification (contre-audit, C).** L'audit distingue deux alertes identiques par leur numéro de ligne ; le plafond de l'archive du calcul formel se vérifie sous le verrou d'écriture ; le banc `natif` relève le pic mémoire de l'arbre de processus par échantillonnage, et `outils/mesurer_t5c.py` suit les ouvriers Python de l'application (`resume_arbre`).

## 4.3 — Audit RC7 (17 décembre 2026, après-midi)

**Une droite se reconnaît sur son écriture (R01).** `la droite y = …` vérifiait l'affinité sur cinq valeurs : `y = x(x − 1)(x + 3)(x − 2)(x − 7)`, nul en −3, 0, 1, 2 et 7, était tracé comme la droite y = 0. Le second membre est désormais analysé : nombres, x, sommes, produit par une constante, division par une constante non nulle, puissance d'exposant constant, fonction d'une constante. Tout le reste est refusé à sa ligne, avec son motif (« le second membre n'est pas affine en x… ») : `y = x/x`, `y = (x² − 1)/(x − 1)`, `y = a x + 1` avec un paramètre, `y = 2/(x − x)`. Aucun échantillonnage ne sert de preuve.

**Les régions ont leur sens et leur forme exacts (R02).** Le côté de la région se lisait par la présence du caractère `>` : `y ⩾ 2x` coloriait le mauvais demi-plan, et le polygone reliait des points ramenés aux bords, d'où une pente fausse. La relation est lue une fois (large ou stricte, au-dessus ou au-dessous, pour `>`, `≥`, `⩾`, `>=`, `<`, `≤`, `⩽`, `<=`), puis le rectangle du repère est découpé par la droite. Une droite écrite avec une inégalité, ou une région écrite avec `=`, est refusée.

**Plus d'omission silencieuse dans une figure (R03).** Un point du plan à trois coordonnées (`A(1, 2, 3)`), une parenthèse non refermée, une droite non affine disparaissaient de la figure sans message. Ils sont refusés à leur ligne, et la figure n'est pas tracée tant que la ligne n'est pas corrigée ; le centre d'un cercle ou d'un disque suit la même règle.

**Une fonction se définit par une autre.** Le calcul formel lisait `g(x)`, dans la définition d'une autre fonction, comme le produit g·x : `u(x) = g(x) + 1` avait pour dérivée « g », `w(x) = 3v(x)` « 3v ». Les définitions se lisent dans l'ordre de leurs dépendances, chaque fonction déjà définie étant substituée : u'(x) = 2x, et pour `c(x) = g(2x + 1)`, c'(x) = 8x + 4.

**La notation des hyperboliques suit la fonction calculée.** Elle se choisissait sur toutes les définitions du document : avec `g(x) = sh(x)` déclarée, la dérivée de `h(x) = sinh(x)` s'écrivait ch(x). Elle se lit maintenant sur la demande et sur les seules définitions qu'elle cite : h'(x) = cosh(x), g'(x) = ch(x).

**Valeurs exactes et hyperboliques dans le calcul.** `#{cos(0)}`, `#{exp(0)}` et `#{ln(e)}` s'affichaient tels quels ; ils valent 1, comme `#{ln(exp(2))}` vaut 2 ; une valeur irrationnelle garde sa forme exacte (`cos(2)`). `sh`, `ch`, `th` et `sinh`, `cosh`, `tanh` sont connus du langage de calcul, chacun gardant le nom écrit.

**Budget mémoire du calcul formel (R11).** Le cache des réponses était borné en nombre d'entrées seulement. Il l'est aussi en octets (32 Mio), une réponse de plus de 256 Kio n'est ni gardée ni archivée, l'archive disque se lit de façon bornée au démarrage et son poids est plafonné pendant la session (16 Mio).

**Audit strict et mesures (R07, R12).** `audit_sources` collecte toutes les alertes de chaque composition ; la variable `AUDIT_SANS_ALERTES`, qui pouvait compter « ok » une composition alertée, est retirée. `outils/auditer_sources.py` exige, pour chaque refus annoncé des manuels et pour l'alerte voulue de `vitrine.txt`, exactement une alerte portant son motif. Le banc `natif` rapporte la mémoire de l'arbre de processus, ouvriers Python compris, et le volume du cache de calcul.

**Recette sémantique (R08).** `tests/recette_semantique.rs` vérifie des valeurs et non des rendus : normale(0, 4) (P(X ⩽ 2) ≈ 0,841 3, variance 4, écart-type 2, densité en 0 ≈ 0,199 471), log-normale(0, 4) (espérance e², médiane 1), log(1000) = 3, ln(e) = 1, dérivée de log(x), mêmes valeurs pour sh et sinh, notation de la réponse, fonctions composées, groupement des chiffres, refus des figures fausses.

**Documents (R05, R06).** Le contrat du produit est rédigé par zones (calcul et code, formules `$…$`, SQL et textes) avec l'exception de `2 × i` quand une variable i est visible ; le groupement dès quatre chiffres est présenté comme un choix de docdg conforme au principe du BIPM, et non comme sa règle ; la matrice de `NOTATIONS_SUPERIEUR.md` est écrite par ses lignes. `docs/RECETTE_MAC_4_3.md` donne la recette à rejouer sur le Mac (R04, R10, R12) : suite, audit strict, régénération des 29 PDF avec leur manifeste, mesures du moteur et de l'application. `analyse.txt` gagne une région dans sa page « Droites d'un repère ».

## 4.3 — Avant publication (17 décembre 2026)

**Le coefficient se juxtapose, partout.** `*` est refusé dans toute ligne mathématique — calcul, commande, ligne d'un bloc de figure ou de système — avec la forme attendue : `<Calculer>3*x + 2*x` → `<Calculer>3x + 2x`, `la droite y = 2*x + 1` → `la droite y = 2x + 1`. Un coefficient numérique écrit avec `×` devant une lettre ou une parenthèse l'est aussi (`2 × x` → `2x`, `2 × (x + 1)` → `2(x + 1)`) ; `×` reste admis entre deux nombres (`3 × 4`), dans la notation scientifique (`6,6 × 10^-34`), devant un nom de plusieurs lettres (`2 × puissance`) et entre deux noms (`prix × quantité`). `**` est refusé aussi dans une ligne de commande (`<Calculer>2 ** 3` s'affichait « 2 × × 3 »). Une ligne refusée à l'intérieur d'un bloc mathématique (`<Tracer>`, `<Représenter>`, `<Résoudre>`, `<Étudier>`…) n'était pas visible : la figure se traçait sans elle, ou échouait sur « commande non prise en charge ». Le refus s'affiche maintenant à sa ligne, et le bloc n'est pas exécuté tant qu'elle n'est pas corrigée.

**Les droites d'un repère lisent toute équation affine.** `la droite y = …` ne comprenait que `mx + b` : `3 − x/2` ou `(x + 1)/2` faisaient échouer toute la figure. Le second membre est maintenant évalué par le moteur de calcul, et refusé s'il n'est pas affine. Même lecture pour `la région y ⩾ …`.

**Coordonnées décimales.** `le point A(2 ; 1,5)` était placé en (2, 1) dans une figure, et lu comme le point de l'espace (2, 1, 5) dans une déclaration ; les niveaux `{0,5 ; 1}` d'une carte de niveaux et le point d'un calcul de distance à un plan avaient le même défaut. Quand un point-virgule sépare les composantes, la virgule est décimale.

**Le signe moins des figures, dans tous les rendus.** Le rendu natif imprimait déjà `−2` aux graduations ; l'aperçu HTML, l'export HTML et le rendu de secours imprimaient `-2`. Le texte des figures passe désormais par la même conversion dans les deux chemins (un champ de saisie n'est pas touché).

**Une commande se cite comme l'auteur l'a écrite.** Le diagnostic d'une série mal écrite citait la forme interne, `<Calculer>la moyenne de la série {12 ; 15} et 3` ; il cite `(12, 15)`, dans l'aperçu, dans le PDF et dans le motif de repli.

**Exemples et documentation.** `analyse.txt` gagne une page « Droites d'un repère » (équations quelconques, point à coordonnée décimale, graduations négatives), ajoutée en fin de fichier pour ne décaler aucune ligne citée. Le README, le guide, NOUVEAUTES et `NOTATIONS_SUPERIEUR.md` énoncent la règle du coefficient juxtaposé et disent que `-` et `−` se tapent indifféremment.

## 4.3 — Audit de la RC6 (16 décembre 2026)

**Fonctions hyperboliques : deux notations admises, la française par défaut.** `sh(x)`, `ch(x)`, `th(x)` et leurs réciproques `argsh`, `argch`, `argth`, en usage dans l'enseignement supérieur français, sont la notation du bandeau et des exemples ; la notation internationale de la norme ISO 80000-2, `sinh(x)`, `cosh(x)`, `tanh(x)`, `arsinh(x)`, `arcosh(x)`, `artanh(x)`, est admise au même titre, dans une formule comme dans le calcul formel et le tracé. Un calcul répond dans la notation de la fonction calculée : la dérivée de `x sinh(x)` s'écrit avec `cosh`, celle de `x sh(x)` avec `ch` ; un résultat sans hyperbolique dans sa donnée (une primitive de `1/racine(x² + 1)`) s'écrit à la française. Seuls les noms informatiques `asinh`, `acosh`, `atanh` sont refusés, avec les deux formes admises. Le bandeau perd ses trois doublons « (notation française) » ; son manifeste est mis à jour.

**`log` est le logarithme décimal, `ln` le népérien.** Le calcul formel confondait les deux : `log(1000)` valait ln(1000), et la dérivée de `log(x)` était `1/x`. `log(1000)` vaut désormais 3, la dérivée de `log(x)` vaut `1/(x ln(10))`, et un résultat garde la notation de sa donnée ; le calcul complexe distingue aussi les deux logarithmes.

**Le second paramètre est la variance, dans toutes les lois.** `la variance de la loi normale(0, 4)` valait 16 (lecture « écart-type ») alors que `P(X ≤ 2)` pour la même loi lisait bien une variance de 4 : le module des lois lit désormais `normale(μ, σ²)` et `log-normale(μ, σ²)` partout — probabilités, quantiles, moments, simulations, fonctions caractéristiques, test de Kolmogorov-Smirnov. `d'espérance 0 et d'écart-type 2` nomme toujours l'écart-type. Le corpus (`loi_normale`, `loi_log_normale`) écrit la notation 𝒩(μ, σ²).

**Les nombres se groupent partout où ils s'affichent.** Un nombre écrit groupé par l'auteur, `12 000 €`, garde son groupement dans la légende d'une image, un titre ou un intitulé (il y était recollé en `12000`) et se soude par une espace fine insécable dans la prose ; une cellule suivie d'une unité (`12 501 €`) se groupe comme les autres ; les graduations des graphiques et des diagrammes statistiques (`1 500`), les abscisses écrites d'un nuage, les repères d'une boîte à moustaches, les coefficients d'une droite d'ajustement (`r = 0,955 4`) et l'écriture scientifique (`6,649 8 × 10⁻⁷`, au lieu de `6,6498e-7`) suivent la même règle. Restent d'un bloc les années : après `exercice`, `session`, `promotion`, `rentrée`, `campagne` ou `saison`, comme après `année`, et sur un axe gradué d'année en année.

**Refus dans le registre mathématique.** Les messages internes du calcul (« résultat pédagogique CAS », noms de classes SymPy, erreurs de bibliothèque en anglais) ne parviennent plus au lecteur : un résultat sans écriture dans le document le dit en français, un reste `O(…)` invite à fixer l'ordre du développement. Les erreurs courantes de DuckDB se disent en français (« la requête est mal écrite près de « FORM » », « la table « ventes » n'existe pas »). Une commande citée dans un diagnostic l'est sous sa forme canonique (`normale(0, 4)`, et non `normale(0 ; 4)`).

**Documentation.** Le README distingue `log` et `ln`, documente les deux notations hyperboliques, corrige ses coordonnées (`A(1, 2)`) et les messages de domaine cités (`[−3, 3]`, `⟦1, 20⟧`), et dit qu'un nombre écrit d'un bloc est admis ; `basique.txt` énonce la règle exacte du groupement des décimales ; `algo.txt` retire la virgule autour du type ; le tableau de bord explique ses arrondis indépendants ; la licence, la géométrie et l'analyse écrivent le produit sans astérisque (`3t`, `2pi`). Les guides S1 à S4 et la licence sont relus pour le ton : plus de noms de fonctions de bibliothèque ni de formules de cahier des charges. Le nom de l'axe des abscisses s'aligne à droite du graphique et n'est plus tronqué.

**Outils d'audit.** Un bloc ```` ```docdg refusé « motif » ```` vérifie que le refus porte bien son motif (`coherence.rs`, `auditer_sources.py`, qualification des manuels) ; l'extrait d'alerte se coupe sur une frontière de caractère ; le banc `natif` calcule la vraie médiane pour un nombre pair de mesures. Les comparaisons publiques de `qualification_publics_maths26.rs` repèrent leurs lignes par leur contenu et non plus par leur numéro : un exemple enrichi ne les décale plus (l'ajout des hyperboliques dans `analyse.txt` avait déplacé la plage 181-182).

**L'élision suit le h muet.** Une seule fonction décide de « de » ou « d' » pour tout le moteur (tableaux dressés, conteneurs, modifications de tables) : voyelle ou h muet → `d'hiver`, `d'heures` ; h aspiré → `de hauteurs`, `de haricots`, `de héros` (liste fermée de 82 radicaux, formes plurielles et féminines comprises). Le refus de `un tableau de hiver` donne `un tableau d'hiver`. `modification.rs` élidait devant tout h, `tableau.rs` devant aucun : les deux règles sont remplacées.

**DuckDB ne se compile plus qu'une fois.** `corpus` demande à DuckDB les mêmes fonctionnalités que le moteur, et le profil `release` donne aux scripts de construction les réglages de la compilation principale : Cargo unifie les deux compilations de `libduckdb-sys` (finding P03 de l'audit RC5).

**Documentation.** 29 exemples publics (et non 30 ou 31), bases de serveur : PostgreSQL, MySQL et MariaDB se joignent directement, SQL Server et Oracle s'exportent (ancre réparée), nombres groupés dans les manuels et dans `Redaction.md`, dont le générateur groupe désormais les totaux, premier document du guide écrit avec `<Calculer>2 + 3`, vocabulaire de développement retiré du guide, `card(E)` situé.

**La virgule d'un nombre reste dans sa formule.** Dans un passage à fond coloré (une correction, par exemple), la virgule décimale d'une formule recevait le fond du texte : `9,8` apparaissait coupé. La virgule décimale, la virgule séparatrice et le point-virgule s'écrivent désormais en Typst comme symboles mathématiques (`sym.comma`, `sym.semi`) et non comme texte ; hors surlignage, le rendu est identique au pixel près.

**Les notices bibliographiques ne groupent pas leurs nombres.** Une année, une page ou un tome ne sont pas des quantités : « Hartley et Marks, 2012, p. 1234 » ne devient plus « 2 012 ». La prose voisine continue de grouper ses quantités.

**Frappe au milieu d'un document à tirages.** La graine d'un segment qui tire dépend de son contenu et de son rang parmi les segments identiques, non plus de sa position : ajouter de la prose ne change plus aucun tirage, et le cache reprend tout ce qui suit. La frappe au milieu coûte ce que coûte la frappe en fin de document. Les tirages des documents à graine fixée changent une fois.

**Figures plus rapides.** Les nombres des figures (chemins SVG) s'écrivent par `utils/fixe.rs`, quatre fois plus vite et à l'identique de `{:.2}` ; l'amorce du calcul formel décode chaque longue réponse une seule fois. Une composition à froid d'`analyse.txt` demande 29 % d'instructions en moins.

**Essais.** L'amorce du calcul formel est régénérée ; les essais de données appellent `docdg_transpiler::de_table` au lieu de recopier la règle d'élision.

**Coloration de la source.** Le volet Source colore les verbes d'action (balise dont le premier mot commence par une majuscule) en bleu, les instructions de programmation en vert (toute ligne qui commence par `soit `, comme pour le moteur ; ouvertures de bloc `pour`, `tant que`, `si`, `sinon`, `répéter`, `faire`, `selon la valeur de` ; fermetures `} tant que`, `} jusqu'à ce que` ; `renvoyer` ; `←` ; affichages `#n` et `#{…}`, y compris dans une formule ; entête `document`), les balises de style en gris. La prose, les formules et les blocs SQL restent neutres ; la recherche passe devant. Un seul surligneur (`recherche_source.rs`) porte recherche et coloration, iced n'en acceptant qu'un ; l'analyse se fait ligne par ligne, sans état.

**Mesures portables.** Le banc `natif` lit la mémoire résidente et sa crête sous macOS (`ps`, `getrusage`) comme sous Linux (`/proc`).

**Banc d'audit.** `outils/auditer_sources.py` compose par le moteur les 29 exemples, les 298 blocs `docdg` des manuels et les 1 375 sources du bandeau (actions, mathématiques, programmation, styles, couleurs, titres), et signale toute alerte, tout refus inattendu et les dix compositions les plus longues.

## 4.3 — Tableaux consultables, transposition et décimaux exacts (RC5)

**Une seule phrase pour dresser une table.** `<Dresser>un tableau [insécable] [sélection] de T [avec options]`, selon le laboratoire des tables (`docs/laboratoire-tableaux.html`) : la sélection prend `des 20 premières lignes`, `des 20 dernières lignes` ou `des lignes 11 à 30`, une seule ligne étant la plage `des lignes 5 à 5` ; les options sont `20 lignes par page`, `tri`, `filtre`, puis les options d'un tableau écrit à la main (`avec une bordure bleu marine`). `de` s'élide devant un nom qui commence par une voyelle (`un tableau d'indicateurs`), et le refus donne la forme élidée. `insécable` se place après `un tableau`, comme pour un tableau écrit à la main. Ces écritures sont les seules : aucune forme antérieure n'est lue, ni convertie (`avec les données T`, `de 20 lignes`, `triable`, `filtrable`, `transposé`, `de la première ligne` sont refusés comme toute écriture inconnue, et le code qui les lisait est retiré).

**Une table se transforme dans sa déclaration.** `table(A) avec les colonnes ("x", "y", "z") et les lignes ("u", "v")` nomme les axes : les noms forment une famille, entre parenthèses, les crochets restant réservés aux intervalles et aux indices (règle du 1er décembre) ; `["x", "y"]` est refusé avec la forme attendue. `soit U la table transposée de T` transpose, sans rien préciser de plus : les types viennent de la déclaration ; entiers et décimaux deviennent des décimaux exacts, sans arrondi, et des colonnes sans type commun donnent des colonnes de valeurs écrites telles quelles, alignées à gauche. `<Dresser>` ne fait que présenter. Le mot « entête » est réservé au tableau composé : un fichier qui ne nomme pas ses colonnes se lit `avec les colonnes ("id", "nom", "note")`, et `avec les noms de colonnes de la première ligne` confirme des noms qui ont l'air de valeurs ; `avec les entêtes …` est refusé avec la forme attendue. Dans une requête, `écart type(…)`, sans trait d'union, est refusé au profit de `écart-type(…)`.

**Le tableau se consulte dans le Rendu.** Au survol, chaque entête porte une flèche de tri (clic : croissant, décroissant, ordre initial ; Maj + clic : critère ajouté) et une loupe de filtre (comparaisons, textes, `vrai`, `faux`, `vide`, `non vide`, appliqués 120 ms après la dernière frappe) ; les numéros de page se placent sous le tableau. La source ne change pas. Le PDF exporté reprend toutes les lignes sélectionnées, triées et filtrées, sans les commandes ni la pagination de consultation. Les tris travaillent sur des clés compactes (entiers `i64`, décimaux `i128` à échelle commune, rangs de textes normalisés) et une permutation de rangs ; les calculs remplacés sont annulés.

**Les décimaux restent exacts.** Moyenne, médiane, total d'une requête, d'une ligne de bilan ou d'un tableau croisé se calculent en entiers de précision arbitraire, sans passer par des flottants. Les nombres d'une colonne s'alignent sur la virgule par un complément invisible, sans zéro ajouté.

**Groupement des chiffres et énumérations.** Les chiffres se groupent par trois à partir de la virgule, selon la recommandation du BIPM : de droite à gauche pour la partie entière, de gauche à droite pour la partie décimale. Chaque partie s'écrit d'un bloc ou groupée ainsi : `12345` est accepté et composé `12 345` dans le Rendu, `3,14159` est composé `3,141 59` dans le texte, les formules, les tableaux et les valeurs calculées ; `3,14 159` est refusé avec la forme attendue `3,141 59`. La partie entière se groupe dès quatre chiffres, `7654` étant composé `7 654`, sauf une date : une variable, une colonne de table ou un intitulé qui nomme une année ou une date (`année`, `an`, `millésime`, `date`) garde `2026` d'un bloc. La partie décimale se groupe elle aussi dès quatre chiffres, `0,1234` étant composé `0,123 4`. Les nombres écrits dans la prose et dans les cases d'un tableau écrit à la main se groupent au rendu : `1234567,8901` est composé `1 234 567,890 1`, `-1234,5678` dans une case `−1 234,567 8` ; une année annoncée par `année`, `an`, `en` ou un mois (`en 2026`, `14 décembre 2026`), une date (`14/12/2026`, `2026-12-14`), une heure, une version (`1.2345`) et un numéro collé à des lettres (`A1234`) restent tels qu'ils sont écrits, comme les messages de diagnostic qui citent la source. Dans le texte composé, l'espace qui sépare deux tranches de chiffres est une espace insécable de largeur normale, plus lisible à l'écran et à l'impression que l'espace fine. Les colonnes de nombres d'un tableau dressé sur une table se groupent de même. La règle de mise en forme `le séparateur de milliers`, devenue sans objet, est refusée avec ce motif. Les phrases que le moteur écrit lui-même — résultats du calcul formel, des statistiques, de l'inférence et des démonstrations pas à pas — suivent la même règle que les formules : « 1 234 = 4 × 308 + 2 : le reste n'est pas nul, donc 1 234 n'est pas divisible par 4 », « r = −0,766 951 728 ». Une année (« an », « année », « date »), les instants d'une série chronologique et une graine restent d'un bloc, comme un nombre collé à des lettres (`H0`, `x2`) ou écrit en notation scientifique. Dans une énumération en toutes lettres terminée par « et », la règle de la virgule et du point-virgule s'applique comme dans une famille : `de côtés 3, 4 et 5`, `la moyenne de 12 ; 15,5 et 9` ; `12, 15,5 et 9` est refusé avec la forme attendue.

**Audit de la RC5.** La bibliothèque des démonstrations reconnaît désormais l'énoncé complet d'une fiche, tel que le catalogue de `Redaction.md` le donne en appel (43 appels sur 101 n'aboutissaient pas). La transposition de la source dans la forme interne (`desucre_et_compte`, `surface_et_compte`) est mémorisée par fil d'exécution : un document qui pose une question la calculait jusqu'à cinq fois par composition. `outils/fabriquer_runtime.py` lit la seule sortie standard de `rustc` : appelé depuis un script de construction, l'avertissement sur le jobserver se mêlait au chemin du sysroot. Les messages du moteur suivent la règle du point-virgule (`gamma(2, 3)`, `((0 ; 1) ; (1 ; 2,7) ; …)`). Le README, le guide, les nouveautés, les exemples et le bandeau suivent la grammaire des tableaux ; deux blocs du README sans étiquette `docdg` échappaient à la vérification des manuels.

**Performances et mémoire (14 décembre).** Mesures du banc `natif` en profil optimisé, avant → après, médianes de dix compositions : frappe en fin de document `basique.txt` 10,9 → 7,1 ms, `algo.txt` 14,7 → 10,6 ms, `physique.txt` 5,0 → 3,4 ms, `donnees.txt` 6,0 → 4,7 ms, `algebre.txt` 7,3 → 6,0 ms, `statistiques.txt` 3,7 → 2,5 ms, `tableau-de-bord.txt` 4,0 → 2,2 ms ; frappe au milieu de `basique.txt` 10,5 → 5,6 ms ; mémoire résidente au repos et en pointe réduite d'environ 3 Mio. La lecture de la ponctuation d'une ligne (`ponctuation::lit`, fonction pure) est mémorisée par fil d'exécution, en deux générations de 4 096 lignes : pendant la frappe, seules les lignes changées sont relues. Le décompte des accolades, la recherche des zones interpolées, des séries d'une balise, des remplacements de mots et des types se font sans copie quand la ligne ne contient pas ce qu'ils cherchent. Une condition se reconnaît en un seul parcours de l'expression au lieu de seize. Les réponses du calcul formel embarquées dans l'amorce au-delà de 2 Kio ne sont plus recopiées en mémoire : elles se décodent à la demande depuis le programme, et une ligne de l'archive identique à l'amorce n'est pas dédoublée. En développement et dans les essais, DuckDB se construit sans son mode de vérification (`[profile.dev.package.libduckdb-sys] debug = false`) : le délai de 5 secondes qui interrompait parfois l'essai `donnees::base` n'est plus atteint.

**Le Rendu ne montre plus le code du moteur de calcul.** Les phrases du calcul numérique citaient leurs fonctions Python : « Décomposition LU avec pivot partiel (scipy.linalg.lu) », « (scipy.linalg.qr, réflexions de Householder) », « (scipy.interpolate.BarycentricInterpolator) », « (CODATA 2022, scipy.constants) », « simplexe révisé (HiGHS) ». Elles ne nomment plus que la méthode : « Décomposition LU avec pivot partiel », « Décomposition QR (réflexions de Householder) », « polynôme d'interpolation de Lagrange (forme barycentrique) », « (CODATA 2022) », « méthode du simplexe révisé ». Les messages d'erreur disent « le moteur de calcul numérique » et « Expression non représentée dans l'arbre documentaire » au lieu de nommer SciPy ou SymPy. Le texte de `physique.txt` décrit la méthode de Runge-Kutta et la transformée de Fourier rapide sans citer de fonction. L'amorce du calcul formel est régénérée. L'essai `rendu_sans_bibliotheque` compose chaque exemple et refuse toute mention d'une bibliothèque Python (SciPy, NumPy, SymPy, mpmath, HiGHS, `solve_ivp`, `linalg`, `pip install`, Python) que la source elle-même n'écrit pas.

**Un moteur de calcul installé incomplet se réinstalle seul.** Le moteur de calcul embarqué se déballe une fois dans le dossier de l'application ; jusqu'ici, il était tenu pour prêt dès que son fichier témoin et son interpréteur existaient, si bien qu'un fichier perdu ensuite (nettoyage du disque, copie interrompue) faisait échouer chaque calcul qui en avait besoin : « No module named 'sympy.concrete.delta' » pour `<Calculer>le produit de k pour k de 1 à n`. Le témoin liste désormais chaque fichier déballé, et l'installation n'est tenue pour prête que s'ils sont tous présents (4 649 vérifiés en 6 ms) ; sinon elle est refaite au lancement. Un ancien témoin, qui ne portait que l'identifiant, déclenche une réinstallation unique. Si un module manque malgré tout en cours de séance, le message le dit et le témoin est retiré, pour que le lancement suivant réinstalle, mais seulement après avoir constaté qu'un fichier manque vraiment (essai `un_runtime_ampute_d_un_module_n_est_plus_pret`).

**La réparation du moteur de calcul n'efface plus une installation qu'un autre processus utilise.** La première version supprimait le dossier à réparer avant de le redéballer, et rangeait en passant tout autre dossier du même emplacement : un second processus (une autre série d'essais, l'application elle-même) y perdait aussitôt ses modules, et chaque échec en provoquait un autre (« No module named 'statistics' », « 'unittest' », « 'scipy.spatial' »…). Le moteur se déballe désormais à côté, dans un dossier temporaire, puis prend sa place sans jamais retirer une installation complète ; seules sont retirées les installations incomplètes de la même version, les dossiers d'installation abandonnés depuis un jour et les autres versions inutilisées depuis trente jours. Un « No module named » ne retire le témoin que si un fichier manque vraiment (essais `une_installation_complete_n_est_jamais_invalidee_ni_effacee`, `une_installation_abimee_se_reinstalle_a_cote_et_n_est_retiree_qu_ensuite`, `des_installations_simultanees_ne_s_effacent_pas`, `les_autres_versions_ne_partent_qu_apres_trente_jours`).

**Deux séries d'essais simultanées ne se gênent plus.** Les essais des tables écrivaient leurs bases DuckDB dans un dossier fixe (`target/tmp/exacts-…`) : lancés deux fois en même temps (depuis l'éditeur et le terminal), le second trouvait la base verrouillée par le premier (« Could not set lock on file … Conflicting lock is held »). Chaque série d'essais travaille désormais dans son propre dossier, `target/tmp/essais-<numéro du processus>/`, et efface au démarrage ceux de plus de six heures laissés par les séries précédentes (`transpiler/tests/commun/atelier.rs`, repris par `decimaux_exacts`, `requetes`, `classeurs`, `horodatages`, `arrow_d3`, `decrire_croiser`, `export_tables`, `durees`, `modeles`, `mise_en_forme` et `serveurs`).

**Une matrice entre crochets garde ses crochets à côté d'une saisie.** La transposition mémorisée ne rejouait pas les délimiteurs retenus : dans un document qui pose une question à domaine, `A = [[1, 2], [3, 4]]` s'affichait entre parenthèses. Les délimiteurs retenus pendant la transposition sont désormais consignés avec elle et rejoués quand elle est reprise (essai `une_matrice_entre_crochets_garde_ses_crochets_a_cote_d_une_saisie`).

## 4.3 — Saisies non bloquantes, valeurs provisoires et domaines réels

**Aucune saisie ne bloque.** Un champ sans réponse reçoit une valeur provisoire prise dans son type et son domaine — 1 quand il l'admet, sinon la valeur admise la plus proche, `…` pour une chaîne ou un caractère, `oui` pour 𝔹 —, et tout le document se compose dès l'ouverture. `EtatSaisie::Repondue` porte `provisoire` : la valeur provisoire s'écrit en gris, une réponse en bleu, et le PDF reprend l'écran à l'identique. `Engine::provisoires` et `Engine::genres_provisoires` donnent les valeurs et les types retenus au dernier rendu.

**Une valeur provisoire qui n'engendre pas d'erreur.** Quand une alerte du document dépend d'un champ sans réponse, `provisoires::recherche` recompose le document avec le moteur lui-même en changeant la valeur de ce champ, dans un ordre fixe, au plus huit fois, et retient la première combinaison qui retire ces alertes sans en ajouter. Le champ en cause se lit dans l'expression citée par l'alerte, puis, à défaut, dans sa ligne, à travers les déclarations, les réaffectations, les boucles et les conditions. La recherche est bornée par un nombre de compositions et non par une durée : à l'ouverture, le même document reçoit les mêmes valeurs sur toutes les machines. Elle couvre toutes les constructions du langage — `selon`, `tant que`, fonctions à bloc, actions, requêtes — et ne touche jamais une réponse du lecteur. Une recherche sans issue n'est pas recommencée tant que les alertes en cause restent les mêmes ; une valeur retenue est reprise d'une composition à l'autre, ce qui évite qu'elle saute pendant la frappe.

**Les champs se remplissent l'un après l'autre.** À l'ouverture, le premier champ sans réponse s'ouvre à la place de sa valeur provisoire, et la vue s'y place. Une première saisie part d'un champ vide, qui n'indique que le type attendu. Entrée valide la réponse tapée et ouvre le champ suivant — sur un champ vide, elle répond « Une réponse est attendue. » ; Échap garde la valeur provisoire et passe au suivant ; une réponse refusée par l'application ou par le moteur laisse le champ ouvert avec la raison, et l'ancienne valeur — provisoire ou non — reste en vigueur. Écrire dans la source arrête le parcours.

**Le refus s'écrit dans la page.** Le message d'un refus ne flotte plus sur l'aperçu : le moteur le reçoit avec la composition (`Engine::refus_de_champ`) et l'émission Typst l'écrit en rouge sur la ligne qui suit le champ (`SaisieDocumentaire::refus`). Ce qui vient en dessous se décale, rien n'est recouvert, et le PDF exporté n'en garde aucune trace. Le message demeure jusqu'à la validation suivante ou à Échap.

**Une réponse qui fait naître une erreur est refusée.** Après chaque composition, le moteur rattache les alertes du document aux champs dont elles dépendent (`Engine::champs_en_faute`, par le même graphe de dépendances que la recherche des valeurs provisoires). Si une réponse fait apparaître une alerte imputable à son champ, que la composition précédente n'avait pas, l'application la refuse sous le champ avec la raison (« « 2 » — 1/(x-2) : division par zéro… ») et rétablit l'ancienne valeur.

**Le diaporama ne change de page qu'au clavier.** Un clic ne fait plus avancer : il sert aux liens, aux valeurs et aux contrôles, et lève l'écran noir. En diaporama, ↓ et ↑ changent de diapositive (avec Espace, PageSuiv, PagePréc, Entrée et Retour arrière), → et ← n'ont plus d'effet ; en rendu étendu, ↓ et ↑ défilent à l'intérieur de la page lue et s'arrêtent à ses bords, comme Espace, PageSuiv, PagePréc, Début et Fin ; seules → et ← passent d'une page à l'autre. Tant qu'un champ ou un contrôle est ouvert, les touches lui reviennent, flèches et chiffres compris.

**Un quotient de logarithmes exact.** `ln(8)/ln(2)` vaut 3, `ln(1/4)/ln(2)` vaut −2, `ln(27)/ln(9)` vaut 1,5 et `log(1000)` vaut 3 : un logarithme d'un rationnel garde son argument exact, et le quotient de deux logarithmes de même base est rationnel dès que les deux arguments sont des puissances rationnelles d'un même nombre, ce que le moteur vérifie en entiers, sans approximation. `ln(1)` vaut 0. `ln(8)/ln(3)` garde sa forme.

**Un rationnel calculé s'écrit en fraction.** `#{1/(x − 2)}` donne la fraction 1/3 composée, comme le fait déjà un rationnel déclaré ; un entier reste un entier.

**La question d'une saisie garde sa ponctuation.** Le texte entre les accolades de `<Saisir>` est de la prose : sa virgule n'est plus lue comme un séparateur de liste (« Quelle est sa taille, en mètres ? » ne devient plus « taille ; en mètres »).

**« Soit tc » garde son espace.** Dans la déclaration d'une fonction au nom de plusieurs lettres, l'espace qui suit « Soit » est une vraie espace, de même largeur que devant un nom d'une lettre ; le PDF ne colle plus « Soittc ».

**Exemples.** `interactivite.txt` est retiré : `tableau-de-bord.txt` montre la liste déroulante, les boutons d'option et le curseur, `basique.txt` et `analyse.txt` le champ et les domaines réels. `algo.txt` pose une vraie question, l'âge du lecteur, au lieu d'un entier prérempli. `basique.txt` donne la valeur approchée du sinus avec `arrondi`.

**Le domaine d'une variable réelle.** `soit x ∈ ℝ ∖ {1} tel que x = 2`, `soit y ∈ ]−∞, −5[ tel que y = −6`, `soit z ∈ ]−3, −2[ ∪ ]2, 3[ tel que z = 2,5` s'écrivent en déclaration comme en saisie simple. Les bornes et les points retirés sont des réels exacts — entiers, décimaux, fractions, π, e, `√2`, `racine(2)` — et la comparaison est exacte. Le type `TypeVal::DomaineReel` suit la variable : il est vérifié à l'initialisation, à chaque saisie et à chaque réaffectation, et une réponse saisie est désormais rangée avec son type déclaré, si bien que `n ← −1` est aussi refusé après `soit n ∈ ℕ tel que n = <Saisir>{…}`. Dans un champ, `[a, b]` désigne les réels de a à b ; un intervalle d'entiers s'écrit `⟦a, b⟧`, et un curseur, une liste ou des boutons d'option gardent leurs crans. Un domaine vide ou mal formé est refusé à sa ligne, dans l'écriture de l'auteur.

**Messages.** Une faute à la réaffectation cite la ligne de l'auteur, `x ← 1`, et non la forme interne `soit x = 1` ; les accolades, chevrons, dièses et dollars d'un message s'affichent tels quels au lieu d'être remplacés par des apostrophes ou des guillemets.

**Bandeau.** Quatre modèles s'ajoutent : « réel d'un domaine » sous Déclarations → types simples, et les trois domaines sous Saisies → domaines et contrôles. Exemples : la section « Les domaines réels » de `basique.txt`, « Domaine de définition et valeur provisoire » dans `analyse.txt`.

**Contrôles non bloquants.** Une liste déroulante, des boutons d'option ou un curseur ne bloquent plus : ils partent de la première valeur de leur domaine — premier élément de l'ensemble dans l'ordre écrit, borne inférieure de l'intervalle, `oui` pour 𝔹. `reponses_effectives` complète ainsi les réponses absentes ou hors domaine, pour le chemin natif, le chemin historique et `Engine::tables` ; `SaisieDeclaree::par_defaut` donne cette valeur, `None` pour un champ. `par défaut` reste refusé à sa ligne, avec un message qui dit d'où vient la valeur de départ.

**Réglage sans validation.** Le bouton Valider du curseur disparaît : un clic sur la valeur en bleu ouvre le contrôle, chaque cran recompose aussitôt (au relâchement si le document dépasse 120 ms), et le relâchement referme le curseur pour ne laisser que la valeur retenue. Une valeur de départ se reprend d'un clic comme une réponse donnée.

**Déclarations calculées à plusieurs cas.** À droite du signe égal, `selon la valeur de x { … }` choisit une valeur parmi ses cas — valeur isolée, valeurs séparées par des virgules, intervalle fermé, demi-ouvert ou ouvert, combinaison par `ou`, `sinon` final —, et `si … sinon …` s'enchaîne par `sinon si` ou s'imbrique à toute profondeur. Seule la branche retenue est évaluée ; les autres sont vérifiées contre le type déclaré. Une forme mal construite est refusée à sa ligne avec la raison.

**Tableau de bord.** `exemples/tableau-de-bord.txt` s'affiche en entier dès l'ouverture : région, catégorie et période en listes déroulantes, canal, mesure des graphiques et page d'analyse en boutons d'option, nombre de magasins au palmarès et tolérance sous l'objectif au curseur. Trois pages : synthèse, objectifs et magasins avec deux graphiques, analyse détaillée facultative ; les phrases « À retenir » suivent les filtres.

## 4.3 — Audit de la RC4

L'audit prépublication de la RC4 et la suite donnée à chaque constat : [docs/AUDIT_RC4_4_3.md](docs/AUDIT_RC4_4_3.md). Pour la première fois, le moteur et l'application ont été compilés et leurs essais exécutés pendant l'audit.

**La loi normale, une seule lecture.** Le second paramètre est la variance partout : `X ∼ 𝒩(0, 4)`, `la loi normale(0, 4)` et `la loi normale de paramètres 0 et 4` dans une action, `$normale(0, 4)$` dans une formule désignent la même loi, d'écart-type 2. Les actions lisaient jusqu'ici l'écart-type, et la formule l'élevait au carré à l'affichage ; `$normale(mu, sigma^2)$` s'écrit désormais comme il s'affiche. `d'écart-type 2` et `de variance 4` nomment toujours leur paramètre.

**La ponctuation des formules produites par le moteur.** Le chemin natif applique la règle du langage aux formules que le moteur et le corpus composent : `PGCD(84, 60)`, `(x₀, y₀) = (3, −2)`, `]2, +∞[` ; le point-virgule ne reste qu'entre des décimaux. Le corpus (278 séparateurs dans 119 fiches) et la bibliothèque des démonstrations (31 intervalles et couples, 6 sommes, 12 produits `*`) sont récrits dans cette écriture ; les catalogues du corpus sont régénérés.

**Vocabulaire.** `dashboard.txt` devient `tableau-de-bord.txt`, sa table `kpi` devient `indicateurs`, et ses intitulés s'accordent d'une seule façon. *Entête* est masculin dans les exemples et le README ; « un inverse de matrice » ; `ℝ₊` dans le bandeau ; les deux rubans nomment de même « Probabilités et statistique » et « Arithmétique et algèbre ». `algebre.txt` ne place plus une matrice entre accolades.

**Bandeau.** Le modèle « tableau mis en forme » montre l'intitulé de colonne ; les 1 212 choix composent jusqu'à Typst sans alerte, et le manifeste est consigné.

**Reprise de la consolidation XV.** Les correctifs proposés dans `docs/CONSOLIDATION_XV.md` ont été compilés, essayés et repris un par un. Une récurrence se lit sans panique sur un caractère non ASCII ni débordement sur des rangs extrêmes, son ordre est borné à 256, et son message d'erreur cite toujours les premiers termes attendus. Le cache des suites est borné en octets (32 Mio, clés de 512 Kio au plus) et ne garde plus de repères pour une suite qu'il ne mémorise pas. Un intervalle d'entiers se parcourt sans être construit, et les quantificateurs, sommes, produits et compréhensions d'une même formule partagent un million d'itérations. Une colonne ne reçoit qu'un intitulé. La ponctuation des formules reconnaît les délimiteurs `\left]…\right[`. Le diaporama pèse chaque page et réserve la mémoire de ses rasterisations, la réservation étant bornée au budget pour qu'une très grande diapositive ne l'attende jamais. Le manifeste du bandeau qualifie ses identifiants par catégorie : douze modèles homonymes s'écrasaient et n'étaient pas vérifiés ; les 1 224 choix composent. Le tableau de bord calcule la part du web et la rentrée sur les montants bruts, dit que ses données sont fictives et que le nuage n'établit pas de causalité ; sa colonne brute s'appelle `ca_k`, `chiffre_k` restant le nom arrondi. Le banc mesure les médianes et 95ᵉ centiles et insère sa phrase entre deux paragraphes, hors de tout bloc. Le script d'archive publique ne retient que les fichiers suivis par Git.

**Mesure.** `bench/src/bin/natif.rs` mesure, exemple par exemple, la composition froide, chaude, après une frappe en fin et au milieu du document, et la mémoire résidente de crête. `bench/src/bin/exemples.rs` n'attend plus d'exemples disparus.

## 4.3 — RC4 : tableau de bord et reprise de la contre-proposition

**Tableau de bord.** `exemples/tableau-de-bord.txt` montre aux analystes de données ce que docdg compose depuis des fichiers bruts : deux pages en paysage, à la manière d'un rapport Power BI, lues dans trois fichiers CSV (1 152 lignes de ventes mensuelles, 8 magasins, 4 objectifs régionaux) que fabrique `outils/ecrire_tableau_de_bord.py`, à graine fixe. Six indicateurs en tuiles, ventes mensuelles en barres, répartition par canal, atteinte des objectifs par région avec seuils colorés, palmarès des magasins, tableaux croisés catégorie × canal et région × catégorie, part du web mois par mois, nuage avec ajustement, boîte à moustaches, et une synthèse dont chaque nombre est recalculé à l'ouverture. Le dossier compte 30 exemples ; le périmètre H4 aussi.

**Intitulé de colonne.** Un tableau dressé sur une table renomme ses entêtes sans toucher à la table : `"ca_k" intitulée "Chiffre (k€)"`, qui s'enchaîne aux autres règles — `"taux" intitulée "Marge" et en pourcentage` ; l'accord est libre, comme pour le tri.

**Suites.** La mémoire des termes ne vaut que pour une relation pure : une relation qui tire au hasard, directement ou par une fonction qu'elle appelle, se recalcule à chaque lecture. La clé de mémoire comprend le corps des fonctions citées, transitivement. Les rangs et bornes extrêmes sont comparés en 128 bits : `u(9 223 372 036 854 775 807)` et un domaine ⟦−9·10¹⁸, 9·10¹⁸⟧ sont refusés sans débordement.

**Exemples et essais.** La recherche dichotomique d'`algo.txt` garde l'intervalle semi-ouvert [g, d[, comme `bisect` en Python, et rend −1 sur une liste vide. L'essai des matrices d'`algo.txt` retrouve sa plage par le contenu, non par des numéros de ligne. Les deux anciens exemples `informatique.txt` et `ponctuation.txt` restent composés par `transpiler/tests/recettes_rc3`. `DOCDG_H4_SEULS=tableau-de-bord,algo` limite l'export des PDF de référence aux exemples nommés.

## 4.3 — Audit de la RC3

L'audit prépublication de la RC3 et la suite donnée à chaque constat : [docs/AUDIT_RC3_4_3.md](docs/AUDIT_RC3_4_3.md).

**ℤ² et ℤ × ℤ, un seul ensemble.** Comme en mathématiques, Eⁿ abrège E × … × E : un produit de facteurs identiques est la puissance correspondante, partout — déclaration, paramètre, valeur renvoyée, p-uplet homogène `(un entier, un entier)`. Ses éléments s'additionnent, se multiplient par un nombre et par une matrice, et s'affichent en colonne (on identifie 𝕂ⁿ à ℳₙ,₁(𝕂)). Un produit de facteurs distincts, `ℤ × ℚ`, désigne toujours des p-uplets.

**L'algèbre linéaire dans l'affichage.** `#{2v}`, `#{3v − v}`, `#{M v}`, `#{2M}`, `#{M M}` se calculent dans le texte comme dans une déclaration ; une opération qui ne s'applique pas à un conteneur le dit — « c est un p-uplet (entier, rationnel), et cette opération ne s'applique pas à ce type » — au lieu de déclarer la variable absente.

**Quantificateurs.** Le produit des domaines n'est plus construit : il se parcourt par un compteur d'indices, sans copie du domaine, et sa cardinalité est vérifiée avant le premier tour. `∃ x, y, z ∈ ⟦1, 1000⟧, …` est refusé aussitôt, sans allouer un milliard de triplets ; le court-circuit de ∃, ∀ et ∃! et la vérité sur un domaine vide sont conservés.

**Suites.** La relation se compile une fois en gabarit ; les termes se calculent en un passage, sur une fenêtre glissante, et se mémorisent au fil du document — u(1) … u(N) ne coûte plus O(N²) évaluations. Une valeur exacte qui dépasse 400 000 bits est refusée. Une suite déclarée par `<Soit>` se calcule aussi dans une déclaration, une réaffectation et une boucle, et `u(n)²` se lit dans la relation.

**Lois.** La loi binomiale exacte somme ses termes en entiers, par récurrence (ℬ(5000, 1/3) en quelques millisecondes au lieu de deux minutes), et au-delà de 5 000 épreuves passe à une sommation logarithmique ; les queues des lois à densité et de Poisson se calculent par la fonction de survie : P(N > 9) ne vaut plus 0. ℬ(n, 0) et ℬ(n, 1) sont des lois certaines ; 𝒩(μ, 0) et 𝒫(0) sont refusées par « le paramètre 0 doit être strictement positif ». `suivant la loi ℬ(10, 1/2)`, l'écriture du rendu, est lue.

**Reste dans une famille.** `(2, 17 % 5)` se lit : le `%` n'était plus traité comme un pourcentage qu'en fin de nombre, et la déclaration disparaissait sans message.

**Ponctuation.** La virgule de la commande LaTeX `\,` n'est plus prise pour un séparateur. Le refus de `[0 ; 5]` parle d'une variante intelligible que docdg ne retient pas, et non plus d'une habitude du lycée ; les manuels présentent la règle comme une convention de désambiguïsation propre au langage, et non comme une norme.

**Exemples.** `informatique.txt` rejoint `algo.txt`, qui compte désormais à partir de 0 (`indice: 0;`) de bout en bout ; `ponctuation.txt` devient le chapitre « Bases : la ponctuation des nombres » de `basique.txt`. Le dossier compte 29 exemples, tous pourvus d'un PDF de référence à réexporter.

**Cohérence.** `tests/coherence.rs` exécute chacun des 362 blocs `docdg` des manuels avec le moteur natif, depuis `exemples/` ou le préalable déclaré du manuel ; les annotations `refusé`, `suite` et `gabarit` disent ce qu'un bloc attend. Les écritures citées en ligne sont lues phrase par phrase et dans la colonne « forme attendue » des tableaux de correction : 1 093 lues, 372 exclues pour des motifs publiés (fragment elliptique, gabarit, bloc ouvert). L'essai a relevé cinq énoncés de `<Montrer>` mal ponctués, un contre-exemple du README qui n'en était plus un, et une déclaration de dictionnaire fautive.

**Bandeau.** Le manifeste `catalogues/bandeau/manifeste.json` consigne les 1 212 choix composés, avec l'empreinte de leur source ; tout écart fait échouer l'essai. Chaque insertion répétée compose ou se signale, sans erreur Typst.

**Mémoire de l'application.** Le cache Typst lit chaque fichier par un seul descripteur, borné à son maximum plus un octet ; une purge impossible est consignée et refuse la nouvelle entrée. L'historique compte aussi les états à refaire dans son budget, et n'en garde aucun plus lourd que le budget. Les tuiles préchargées tiennent dans 96 Mio. Le diaporama rasterise une page au plus à 36 Mio et ne prépare de pages voisines que dans un budget de 112 Mio, en lissant l'image sur un écran très dense.

**Publication.** `outils/archive_publique.py` fabrique, depuis un commit étiqueté, l'archive des sources sans `.git`, `.idea`, `target` ni dossiers d'audit, avec son empreinte et son manifeste.

## 4.3 — Audit de la RC2

L'audit prépublication de la RC2 et la suite donnée à chaque constat : [docs/AUDIT_RC2_4_3.md](docs/AUDIT_RC2_4_3.md).

**Qualification.** Les vérificateurs S3 à S7 ne comptent plus les exemples : ils exigent que l'index du README et le dossier `exemples/` concordent — l'index omettait `informatique.txt` et `ponctuation.txt`. La qualification H4 lit son périmètre figé, `tests/qualification_h4/perimetre.json`, les 29 exemples pourvus d'un PDF de référence. La recette D4 admet le pilote `rusqlite`, en vérifiant qu'il ne sert qu'à lire, dans les deux lecteurs autorisés.

**« Supérieur à ».** Refusé seul, il donne désormais ses deux lectures, `est strictement supérieur à` et `est supérieur ou égal à`, sans choisir : selon les conventions, il se lit ⩾ ou >. Le mode Corrige le laisse tel quel.

**Loi de probabilité.** Les paramètres d'une loi se séparent par une virgule, ou par un point-virgule entre décimaux ; le message qui exigeait le point-virgule est corrigé.

**Cohérence.** `tests/coherence.rs` compte ses sources famille par famille, lit les préalables des saisies, vérifie les écritures citées en ligne dans le texte des manuels et interdit les graphies retirées dans les trois familles du bandeau. Le README (positions à partir de 1, badge et annonce de la 4.3, grands entiers groupés, signature ad hoc), les guides S3 à S7 (séries entre parenthèses), `app/LISEZ-MOI.md`, `catalogues/README.md`, `tests/bases_sql/README.md`, `docs/SQL_FRANCAIS.md` et `docs/COMPILER.md` sont mis à jour.

**Cache Typst.** Plafonds appliqués à l'écriture comme à la lecture, 256 Mio par document, 2 Gio pour le cache entier, les entrées les plus anciennes cédant leur place.

**Empaquetage.** `linuxdeploy` et `appimagetool` sont épinglés par version et empreinte SHA-256 (`outils/outils-appimage.lock`). Les trois scripts passent la recette D4 sur le paquet produit et posent son bilan à côté du paquet. `DOCDG_TOURS=0` ne fait plus tomber le banc.

## 4.3 — La documentation et la cohérence

**Le guide réécrit** (`GUIDE_UTILISATEUR.md`). Il gagne cinq sections : « Une notion, une écriture canonique » — les quatre conditions d'une variante admise, la table des variantes, le refus avec la forme attendue, la commande `corriger` ; « Les trois couches d'un document » — la prose, la formule, le calcul, et ce qui se calcule avec l'écriture de la formule ; « La ponctuation des nombres » — lire, écrire, grouper, les refus, les deux écritures ambiguës et **le seul piège**, la famille d'un seul décimal ; « Les positions commencent à 1 » ; « Ce que docdg écrit autrement » — 𝔻, `renvoyer`, `%`, la liste entre parenthèses, la ponctuation, les positions, `←` et `=`, avec le tableau qui compare docdg à Python, OCaml, C, Scilab et Julia. La table « Une seule écriture par notion » suit le moteur : `cardinal de E`, `quotient de a par b`, `pgcd de a et b`, `⌊x⌋` et non `E(x)`. L'exemple `(q, r) = divise(17, 5)`, qui appelait une fonction jamais déclarée, devient `(q, r) = (quotient(17, 5), 17 % 5)`.

**Le manuel.** Le chapitre « Une notion, une écriture canonique » du langage algorithmique est réécrit : les trois règles, les variantes admises et leurs conditions, l'absence de variante de norme, les trois couches ; sa table garde la notation de docdg et ses lectures en toutes lettres, la comparaison avec les langages passant au guide (la liste d'OCaml s'y écrit enfin `[a; b]`). La règle n°8 énonce le groupement des chiffres et les deux écritures ambiguës. « Calculs `#{...}` et virgule décimale » disait que `#{1/3}` rend 0,333 et proposait `la série #{5/2} ; #{7/2} ; 4` sans parenthèses : le calcul rend la fraction exacte 1/3, l'option `précision` écrit toutes ses décimales (6,000), et la série s'écrit entre ses parenthèses. `docs/NOTATIONS_SUPERIEUR.md` énonce les variantes admises, la ponctuation des nombres et les trois couches parmi ses principes.

**La cohérence vérifiée par le moteur** (`tests/coherence.rs`). Un essai lit les 31 exemples, tous les blocs `docdg` des manuels, du guide et des documents de référence, les modèles des rubans Mathématiques et Programmation et toutes les saisies du ruban Actions, et exige zéro refus. Un second essai soumet au moteur vingt écritures fautives — point-virgule sans décimal, virgule là où un décimal impose le point-virgule, espacement, point décimal, groupement, boucle depuis 0, `mod`, `*`, `**`, `==`, point final, formule au point-virgule — et vérifie que chacune est refusée, que sa forme attendue est elle-même acceptée et que le mode Corrige produit une source acceptée. Le moteur expose pour cela `refus_de_la_source` et `forme_attendue`.

**Corrections du moteur révélées par la vérification.** `#{b et faux}`, `#{b ou faux}` rendaient « n'est pas calculable » : une conjonction de booléens se calcule dans une interpolation comme dans une condition, et `#{n et 2}` reste refusé. `pgcd de a et b` et `ppcm de a et b` se calculent, sans article comme `reste de a par b` et `cardinal de E`. Un message d'erreur cite l'expression dans l'écriture de l'utilisateur, `divise(17, 5)`, et non dans l'écriture interne, `divise(17 ; 5)` ; une ligne de calcul non reconnue, rendue comme du texte, garde de même sa ponctuation.

**Nettoyage.** La sonde `transpiler/examples/sonde_audit.rs` est retirée. `docs/SQL_FRANCAIS.md` groupe la tolérance `0,000 001`.

## 4.3 — Suites et variables aléatoires

**Les suites récurrentes** (`langage/suites.rs`). `<Soit>u une suite définie par u(0) = 1 et u(n+1) = 2u(n) + 1` s'écrit aussi avec ses indices, `<Soit>(uₙ) une suite définie par u₀ = 1 et uₙ₊₁ = 2uₙ + 1`, ou au clavier, `u_0`, `u_(n+1)`. Le rang commence où le premier terme le fixe (`v(1) = 2` : la suite commence au rang 1, et `v(0)` est refusé avec ce motif) ; une relation qui remonte de plusieurs rangs demande autant de termes initiaux consécutifs — `F(n+2) = F(n+1) + F(n)` en demande deux. Un terme se lit dans le calcul, `#{u(10)}`, `#{u₁₀}`, `#{u_(n+1)}`, exactement et par itération : `F₁₀₀` vaut 354 224 848 179 261 915 075. `<Calculer>les 8 premiers termes de F` suit l'ordre et le premier rang déclarés.

**Les variables aléatoires** (`langage/aleatoires.rs`). `soit X ∼ ℬ(20 ; 0,3)` — `~` au clavier — ou `soit X une variable aléatoire qui suit la loi binomiale de paramètres 20 et 0,3` déclare une variable ; `<Soit>X ∼ ℬ(20 ; 0,3)` l'affiche, « Soit X une variable aléatoire suivant la loi binomiale ℬ(20 ; 0,3) ». Les lois : Bernoulli `ℬ(p)`, binomiale `ℬ(n, p)`, géométrique `𝒢(p)`, Poisson `𝒫(λ)`, uniforme discrète `𝒰(⟦a, b⟧)`, normale `𝒩(μ, σ²)` (le second paramètre est la variance), exponentielle `ℰ(λ)`, uniforme continue `𝒰([a, b])` ; un paramètre se nomme, `ℬ(20, p)`. Dans le calcul : `P(X = k)`, `P(X ≤ k)`, `P(X > k)`, `P(a < X ≤ b)`, `P(X ≠ k)`, `E(X)`, `V(X)`, `σ(X)`, et en toutes lettres `l'espérance de X`, `la variance de X`, `l'écart-type de X`, `la probabilité que X ≥ 3`. Une loi discrète à paramètres rationnels rend une valeur exacte (`P(G = 2) = 5/36` pour 𝒢(1/6)) ; une loi à densité et la loi de Poisson rendent une valeur approchée à la précision du document, quatre décimales par défaut ; une probabilité minuscule garde ses chiffres significatifs au lieu de s'arrondir à 0. Un paramètre hors de son domaine est refusé : « le paramètre 1,3 est une probabilité, entre 0 et 1 ». Une fonction du document nommée P, E ou V reste une fonction : seule une variable aléatoire déclarée déclenche la probabilité.

**Corrections.** Un nombre interpolé par `#{…}` se groupe par trois dans le rendu de référence comme dans le rendu natif : `#{2^17 − 1}` rend 131 071, non 131071. `<Calculer>les 5 premiers termes de u` rendait six termes, de u₀ à u₅ ; il en rend cinq, de u₀ à u₄. `<Trigonaliser>T` et `<Diagonaliser>D` écrivaient `T = PTP⁻¹`, `D = PDP⁻¹` : la matrice réduite prend une autre lettre quand la matrice porte déjà la sienne, `T = PUP⁻¹`, `D = PΔP⁻¹`. L'exemple « L'algèbre de la matrice carrée » d'`algebre.txt` affiche l'inverse qu'il calcule, et le produit qui le vérifie.

**Le bandeau.** 680 modèles (671) : les structures gagnent la catégorie « suites et variables aléatoires » — suite récurrente, suite écrite avec ses indices, récurrence d'ordre 2, suite commençant au rang 1, variable binomiale, espérance, variance et écart-type, loi en toutes lettres, loi normale, variable affichée.

**Exemples.** `algebre.txt` prolonge « Suite par récurrence » : termes lus dans le calcul, une suite écrite avec ses indices qui commence au rang 1, la suite de Fibonacci. `probabilites.txt` gagne « Variables aléatoires déclarées ». Nouvel essai : `tests/suites_aleatoires.rs`.

## 4.3 — Le calcul reprend l'écriture des formules

**Une écriture calculable est celle de la formule** (`langage/formules.rs`). La somme et le produit indexés (`∑(k = 1, n) k²`, `∏(k ∈ E) k`, `la somme des k² pour k de 1 à n`), les quantificateurs (`∀ x ∈ E, P`, `∃`, `∃!`, `pour tout`, `il existe … tel que`), l'implication et l'équivalence (`⇒`, `⇔`, `implique`, `équivaut à`, `si et seulement si`), la divisibilité (`a ∣ b`, `a ∤ b`, `a divise b`), la partie entière (`⌊x⌋`, `⌈x⌉`, `la partie entière de x`) et l'ensemble en compréhension (`{x ∈ E | P}`, `{x ∈ E tel que P}`, `{f(x) | x ∈ E}`, `{f(x) pour x ∈ E}`) se calculent dans `#{…}`, dans une condition `si`/`tant que` et dans la valeur d'une déclaration ou d'une fonction. Le calcul est exact ; le domaine doit être fini, et un domaine infini (ℝ, ℕ…) est refusé avec son motif. `#{{x ∈ E | x > 2}}` ouvre un calcul : la double accolade n'y est plus lue comme une accolade littérale.

**Les parties usuelles se saisissent.** `soit h ∈ ℝ*₊ tel que h = <Saisir>{…}` : un entier, un décimal, un rationnel ou un réel se restreint à ℤ*, ℝ₊, ℝ*₊… et la réponse hors de la partie est refusée.

**Corrections.** Une variable de boucle d'une fonction (`pour m ∈ ⟦2, n⟧`) est masquée, dans le corps, par une variable du document de même nom : le calcul lisait la valeur du document. Elle la masque désormais, comme un paramètre. Une appartenance à un ensemble écrit, `c % 10 ∈ {0, 1, 4}`, ne portait que sur le dernier mot avant `∈` ; elle porte sur toute l'expression. Un point-virgule entre les bornes de `⟦a, b⟧` ne fait plus d'une parenthèse englobante une famille. `#{non (…)}` rend vrai ou faux. Les signes ≠, ≤, ≥, ⩽, ⩾ qui parviennent tels quels à l'évaluation d'une condition y sont lus.

**Le bandeau.** 671 modèles (664) : les instructions gagnent la catégorie « notations des formules » — somme et produit indexés, pour tout, il existe, ensemble en compréhension, implication, partie entière.

**Exemples.** `algo.txt` gagne « Calculer avec l'écriture des formules » (test de primalité, crible en compréhension) et sa section « Écrire un résultat sur une ligne » rend de nouveau les nombres premiers ; `algebre.txt`, la même section en approfondissement. « La table ci-dessus liste ceux de 84 — huit en tout » devient « douze en tout ».

## 4.3 — Les variantes admises

**Une écriture canonique, des variantes lues** (`langage/variantes.rs`). La règle « une notion, une écriture » vise ce que docdg écrit : le bandeau, les exemples, les messages et les lignes corrigées n'emploient que la forme canonique. Le lecteur admet en plus, sans message et sans correction, les variantes d'usage du tableau et du pseudo-code français : `si c alors {`, `pour … faire {`, `tant que c faire {` ; `retourner x` pour `renvoyer x` (`retourne` reste refusé) ; `card(E)` pour le cardinal ; la congruence `a ≡ b (mod n)` et `a congru à b modulo n` à côté de `a ≡ b [n]` ; la déliaison sur une puissance, `soit (x, y) ∈ ℝ² tel que (x, y) = u`. `cargo xtask corriger` ne récrit pas une variante.

**La congruence dans le calcul.** `a ≡ b [n]` se lit dans toute condition — `si`, `sinon si`, `tant que`, combinée par `et`, `ou`, `non`, `∧`, `∨` — et dans une interpolation, où elle rend vrai ou faux.

**Les matrices entre crochets.** `A = [[1, 2], [3, 4]]` et le bloc `A = [` … `]` déclarent une matrice du calcul ; le délimiteur écrit se garde au rendu, dans les deux moteurs, pour la matrice nommée — un produit ou une somme reprend les parenthèses. Un indice, `A[2, 1]`, se lit comme avant.

**Corrections.** Un entier interpolé de plus de quatre chiffres se groupe par trois dans la prose comme dans les formules : `#population` rend 2 175 601, non 2175601. Deux avertissements de compilation sans la fonctionnalité `reference-historique` disparaissent. Dans le corps d'une fonction, un `sinon si … {` écrit sur sa propre ligne, après l'accolade du `si`, était lu comme une définition par morceaux et rendait « instruction non comprise » ; il prolonge le `si`, comme hors d'une fonction. Une comparaison interpolée, `#{a ≤ b}`, rend vrai ou faux au lieu d'un calcul impossible. Les en-têtes de boucle et de condition écrits dans un tableau dressé suivent les mêmes variantes qu'ailleurs.

**Le bandeau.** 664 modèles (663) : les conditionnelles gagnent « si … congru à … modulo … ».

**Exemples.** `algo.txt` gagne « Les variantes du pseudo-code », avec la congruence et la déliaison d'un couple ; `algebre.txt`, « Matrices entre crochets ». Les deux mentions des positions à partir de 0 qui restaient dans `algo.txt` sont corrigées.

## 4.3 — Les dimensions nommées

**`ℳₙ(ℝ)`, `ℳₙ,ₚ(ℝ)`, `ℝⁿ`** (`langage/dimensions.rs`). Dans une déclaration comme dans une signature, une dimension s'écrit par un nom, en indice ou en exposant, ou au clavier : `M_n(RR)`, `M_(n, p)(RR)`, `RR^n`. Un nom non déclaré est lié par la valeur — dans une signature, à chaque appel, par la valeur reçue, et il se lit dans le corps : `soit trace : ℳₙ(ℝ) → ℝ, A ↦ { … pour i ∈ ⟦1, n⟧ … }`. Un nom déjà déclaré est contrôlé : « A a 2 lignes ; ℳₙ(ℝ) en demande n = 3 ». Un nom répété impose l'égalité : « ℳₙ(ℝ) attend une matrice carrée ; A est de taille 2 × 3 », « la matrice M a 3 colonnes et le vecteur x 4 coordonnées : p ne peut valoir les deux ». Une dimension liée se lit et ne se modifie pas. Le type de la valeur renvoyée, `ℝⁿ`, est contrôlé avec les dimensions liées par les arguments. Nouvel essai : `tests/dimensions.rs` ; `exemples/algebre.txt` gagne la section « Nommer les dimensions », et le bandeau de programmation deux modèles, « dimension nommée » et « fonction sur ℳₙ(ℝ) ».

**Les parties usuelles des ensembles de nombres.** `ℕ*`, `ℤ*`, `ℚ*`, `ℝ*`, `ℝ₊`, `ℝ₋`, `ℝ*₊`, `ℝ*₋` se déclarent comme leurs ensembles, `soit n ∈ ℕ* tel que n = 3`, et dans les signatures, `ℝ*₊ → ℝ*₊` ; la restriction est contrôlée à la déclaration, à chaque argument et à la valeur renvoyée : « 0 n'appartient pas à ℕ* : il faut un nombre non nul ». Elles s'écrivaient sans effet jusqu'ici : la ligne restait du texte.

## 4.3 — Les positions commencent à 1

**Une seule origine pour toutes les positions** (`langage/positions.rs`). Listes, vecteurs, chaînes, p-uplets, matrices, cellules de table, tranches, `insérer`, `supprimer`, `indice de`, la prose des matrices (`la ligne 1 de M`, `la sous-matrice de M des lignes 1 à 2 et des colonnes 2 à 3`) et les positions du SQL français (`s[a à b]`, `indice de`) comptent à partir de 1, comme au tableau et comme SQL. `indice de` rend 0 pour un élément absent, dans le document comme dans une requête.

**`indice: 0;`** dans l'en-tête déclare l'usage du cours d'informatique : toutes les positions du document partent de 0, `indice de` rend −1 pour un absent, et les messages suivent. L'origine est lue dans l'en-tête avant toute autre lecture ; l'application l'offre dans les réglages du document. Nouvel exemple : `exemples/informatique.txt`.

**Les écritures nouvelles.** `A[i]` rend la ligne `i` d'une matrice, `A[i][j]` se lit, `A[1 à 2, 2 à 3]` découpe une sous-matrice ; une lecture se chaîne, `T[2][3]`. Les bornes d'une boucle et les indices peuvent appeler `longueur`.

**Les refus.** `v[0]` (« les indices commencent à 1 »), un indice négatif (« le dernier élément s'écrit `v[longueur(v)]` »), `pour i ∈ ⟦0, longueur(v) − 1⟧` avec sa ligne corrigée, `v[2:4]` et `A[:, j]`. Un dépassement nomme l'étendue : « l'indice 7 dépasse la longueur de notes : ses indices vont de 1 à 5 ». Une position fautive est dite là où elle s'écrit, même dans l'argument d'une fonction : `ajouter(r, a[0])` rend « a[0] — les indices commencent à 1 », et non plus un refus de type.

**Les messages cités en surface.** Une ligne ou une écriture citée dans un message d'erreur suit la ponctuation de la source, et non la forme interne : la « forme attendue » d'un refus, la ligne d'un calcul refusé, le domaine d'une saisie (« « 25 » n'est pas dans ⟦1, 20⟧ »), la série mal écrite. Les coordonnées d'un point ou d'un vecteur s'écrivent `A(1,\, 1)` en LaTeX, `A(1,5\ ;\ 2)` dès qu'une coordonnée est décimale, dans le moteur comme dans le calcul formel.

## 4.3 — La ponctuation des nombres

**La virgule sépare, le point-virgule ne sépare que des décimaux.** La virgule est le séparateur décimal, selon les conventions typographiques scientifiques, collé aux chiffres, et la virgule suivie d'une espace sépare les éléments d'une famille, d'un intervalle, d'un indice, d'un appel : `(12, 15, 9)`, `[0, 5]`, `A[i, j]`, `pgcd(84, 60)`. Le point-virgule, entouré d'espaces, ne sert qu'entre des nombres décimaux, et il sépare alors toute l'écriture : `(12 ; 15,5 ; 9)`. La règle est contrôlée par une passe dédiée (`langage/ponctuation.rs`), avant toute autre lecture, dans le calcul, les formules, les balises, les rangées d'une matrice, les cas de `selon`, les tables, les insertions et les requêtes en français ; chaque faute est refusée à sa ligne, avec la ligne corrigée, et `[0 ; 5]` reçoit un message qui nomme l'écriture du lycée.

**Une famille s'écrit entre ses délimiteurs.** `la série 12 ; 15 ; 9` est refusée au profit de `la série (12, 15, 9)` ; une famille écrite en fin de balise reste une donnée de la phrase et n'ouvre pas de corps.

**Le groupement des chiffres.** Une partie de plus de quatre chiffres se groupe par trois à partir de la virgule, dans la source comme au rendu : `12 345,6`, `3,141 59` ; `2026` et `0,8901` ne se groupent pas. Le rendu pose une espace fine insécable.

**Le rendu et les messages suivent la règle** : familles, intervalles, coordonnées, noms de types (`p-uplet (entier, entier)`), lignes corrigées, valeurs des saisies. Les deux moteurs de rendu écrivent la même chose, au pixel près : un couple d'entiers produit par une démonstration pas à pas (`PGCD(84, 60)`, `(x₀, y₀) = (4, −2)`) prend la virgule dans le rendu natif comme dans le rendu de référence, le groupement par trois ne s'applique qu'à partir de cinq chiffres dans le calcul formel comme dans le moteur (`6,6743 × 10⁻¹¹`, `2,404 825 6`, `1000`), et une virgule entre deux indices (`j₀,₁`) n'est jamais lue comme décimale. Dans l'éditeur, le crochet ouvrant qui ferme un intervalle (`[0, 1[`) ne pose plus de crochet fermant.

**L'en-tête du document.** Le point-virgule y termine un réglage, comme en CSS ; les quatre valeurs de `marges` et d'`espacements` se séparent comme partout : `{25, 20, 25, 20}`.

**Corriger.** `cargo xtask corriger --ponctuation` récrit la ponctuation d'un document, d'un manuel ou d'un lot sans toucher au reste ; les exemples, les manuels, le bandeau et les essais ont été récrits ainsi, et un nouvel exemple, `exemples/ponctuation.txt`, montre la règle en situation.

**Corrections.** Une réaffectation écrite dans le bloc d'un `si` tenu sur une ligne, `si x > grand { grand ← x }`, était lue comme la valeur renvoyée par la fonction ; elle est exécutée.

## 4.3 — Audit de la RC1 : une notion, une écriture, jusqu'au bout

**« Supérieur » se lit au sens large.** En mathématiques, « x est supérieur à y » signifie x ⩾ y ; le moteur le lisait x > y. Les écritures `est supérieur à` et `est inférieur à`, sans « strictement » ni « ou égal », sont refusées à leur ligne, avec la forme `est strictement supérieur à` pour ligne corrigée ; `est strictement supérieur à` et `est strictement inférieur à` sont reconnues, à côté de `est supérieur ou égal à`. Le manuel l'explique sous le tableau des comparateurs.

**Une primitive, une écriture.** Le manuel posait la règle « une notion, une écriture » et décrivait, trois paragraphes plus loin, « trois écritures au choix » : la forme prépositionnelle `dans notes insérer(0 ; 20)`, la forme directe `notes contient(15)`, `contient(15 ; notes)` et `est vide(p)` sont désormais refusées, avec la ligne corrigée — `insérer(notes ; 0 ; 20)`, `15 ∈ notes`, `p est vide`. L'appartenance `x ∈ v`, `x ∉ v`, `x appartient à v` et l'inclusion `A ⊂ B` se calculent aussi dans `#{…}` et dans la valeur d'un booléen.

**`tant que c {` et `répéter`.** `tant que c faire {`, que le manuel disait « facultatif mais recommandé », est refusé : l'accolade ouvre le bloc, comme après `si` et `pour`, et `faire` n'ouvre que la boucle à test final. `répète`, l'impératif, est refusé au profit de `répéter`.

**Les lois finies s'écrivent en familles.** `valeurs : [1 ; 2 ; 3]` se lisait comme un intervalle. Les valeurs et les probabilités d'une loi, d'un couple ou d'une loi finie s'écrivent `(1 ; 2 ; 3)` et `(1/6 ; 1/3 ; 1/2)` ; la forme entre crochets est refusée avec la ligne corrigée, sauf pour la matrice d'une loi conjointe, dont les lignes se séparent par `|`.

**Les inégalités du corpus.** `\leq` et `\geq` s'affichaient ≤ et ≥ ; ils s'affichent ⩽ et ⩾, comme les formules du document. `\leqslant` et `\geqslant` sont reconnus. Le symbole `⊊` s'écrit `A inclus strictement dans B`.

**Le bandeau.** 660 modèles (637). Le ruban Programmation gagne les catégories **ensembles** (dix modèles : ensemble, ensemble vide, réunion, intersection, différence, cardinal, appartenance, inclusion, ajouter et retirer, parcours), **domaines et contrôles** (champ sur un intervalle, curseur, curseur d'entiers, liste déroulante, boutons d'option) et **déclarer par l'ensemble** (`ℝ³`, `ℚ²`, `ℳ₂,₃(ℚ)`, `ℳ₂(ℤ)`, `ℤ × ℚ`, `⊂ ℤ`), et les boucles `répéter … jusqu'à ce que` et `faire … tant que`. Les matrices s'y nomment en capitales, comme au tableau ; « entier relatif » devient « entier » ; `contient` et la forme prépositionnelle disparaissent ; les séries s'écrivent entre parenthèses, les points entre parenthèses, `π` à la place de `pi`. Dans les formules, « plafond » devient « partie entière par excès », l'inclusion « large » — ⊆, convention anglo-saxonne — fait place à l'inclusion stricte ⊊ et au produit cartésien.

**Documentation.** `NOUVEAUTES.md` décrivait encore la 4.2 ; il présente la 4.3 et la table des écritures refusées. Le manuel, le guide de démarrage et le guide de l'interface passent à la 4.3. Les guides S5, S6 et S7 écrivaient encore les séries, les points et les matrices entre accolades, que la 4.3 refuse : ils sont réécrits. Le tableau des types gagne l'horodatage et la durée ; `un caractère` est présenté comme le type d'une saisie d'une seule lettre. La droite graduée se décrit avec l'écriture française des intervalles. Les vérificateurs Python des catalogues S3 à S7 comptaient encore 27 exemples.

**Exemples.** `algo.txt` : `extrema` réaffectait par `=` dans le corps d'une fonction, ce que le langage ne reconnaît pas ; il écrit `←`. Le tableau des primitives et celui des chaînes montrent la forme fonctionnelle et `∈` ; `inverser(devise)` affichait le résultat de `inverser("liberté")`. `interactivite.txt` écrit `a > 0` au lieu de `a plus de 0`.

**Performances.** Les lignes de prose sans signe du langage traversent la réécriture de surface sans être analysées.

Version 4.3.0.

## 4.3 — Mathématiques et algorithmique : une notion, une écriture

Un second audit a confronté chaque forme du langage aux deux lectures qu'elle doit soutenir, celle de l'enseignant de mathématiques et celle de l'enseignant d'informatique. La règle qui en sort est écrite dans le README, en tête du langage algorithmique : une notion qui existe en mathématiques s'écrit sous sa forme mathématique, et le type déclaré en donne la lecture algorithmique ; une notion propre à l'algorithmique garde sa forme algorithmique ; chaque notion garde sa version en toutes lettres. Une ambiguïté se lève par le typage, jamais par l'endroit du document où l'écriture paraît ; une écriture que le type ne tranche pas est refusée. La notation mathématique sert ainsi de base commune à un monde que les langages de programmation n'unifient pas ; un tableau la confronte à Python, OCaml et C.

**L'ensemble.** `soit E un ensemble d'entiers tel que E = {1 ; 2}`, ou `soit E ⊂ ℤ tel que …` ; `∅` pour l'ensemble vide, `{}` restant le dictionnaire vide. `∪`, `∩`, `∖`, `∈`, `∉`, `⊂`, `cardinal de E`, `ajouter(E ; x)` et `retirer(E ; x)` ; `pour x ∈ E` le parcourt. Un ensemble se présente dans l'ordre où ses éléments ont été écrits, puis ajoutés — règle de présentation commune aux parcours, à l'affichage et aux listes déroulantes d'une saisie, que l'égalité et l'inclusion ignorent. Un élément répété, des parenthèses autour d'un ensemble et `longueur(E)` sont refusés avec la forme attendue.

**Les conditions.** `x ∈ v`, `x ∉ v` et `x appartient à v` testent un élément dans un intervalle, un ensemble, une liste, une pile, une file, une chaîne de caractères ou les clés d'un dictionnaire, `n ∈ ℕ` l'appartenance d'un nombre à un ensemble de nombres ; `A ⊂ B` l'inclusion ; `v est vide` et `v n'est pas vide` la vacuité. `¬`, `∧`, `∨` s'écrivent à côté de `non`, `et`, `ou`. Une fonction à valeurs dans 𝔹 renvoie une condition : `c ↦ c est vide`.

**La boucle à test final.** `répéter { … } jusqu'à ce que c`, l'écriture du pseudo-code français, à côté de `faire { … } tant que c`, qui s'exécute désormais aussi dans un corps de fonction.

**Les opérateurs.** `×` est admis partout comme produit explicite (`prix × quantité`), la juxtaposition restant l'écriture des exemples ; `*` et `**` sont refusés, la puissance s'écrivant `^` ou en exposant ; `mod` est refusé au profit de `%` et de `reste de a par b`. `π` et `e` se calculent, un nom déclaré `e` l'emportant sur la constante ; un réel exact s'écrit sans parenthèses superflues (`2π`, `racine(2) + 1`). `i` n'est pas une constante prédéfinie, mais la marque de l'unité imaginaire, admise dans toute expression : `soit w ∈ ℂ tel que w = z + 3i`, `#{(1 + i)(1 - i)}`. Un nom déclaré `i` — variable, indice de boucle, paramètre — la masque dans sa portée, et un nombre suivi de `i` y est refusé à la source, avec le produit `2 × i` pour forme corrigée. `pi` est la transcription au clavier de `π`, comme `<=` et `>=` celle de `⩽` et `⩾`, signes de la typographie française que la documentation emploie désormais partout. `x appartient à ]0 ; 1[` lit enfin ses bornes ouvertes.

**ℤ² et ℤ × ℤ.** Une puissance `𝕂ⁿ` désigne partout les vecteurs, un produit `A × B` les p-uplets — dans une déclaration, un paramètre et une valeur renvoyée : `ℤ² → ℤ²` renvoie désormais un vecteur. Une fonction reçoit un seul élément de son ensemble de départ, que `(a, b) ↦` délie : `f(3 ; 5)` et `f(u)`, pour un vecteur ou un couple déclaré, l'appellent de même, et `c ↦ …` reçoit aussi `f(3 ; 5)`. Le diagnostic distingue l'arité de la fonction des composantes de son argument : « somme reçoit un élément à 2 composantes, que (a, b) délie : 3 ne se délie pas ». Les exemples écrivent `divise : ℤ × ℤ → ℤ × ℤ`.

**La virgule entre des noms, le point-virgule entre des valeurs.** `(a, b) ↦`, `soit q, r ∈ ℤ tels que (q, r) = divise(17 ; 5)` ; `(a ; b) ↦` et le motif `(q ; r)` sont refusés avec la ligne corrigée, et le motif doit nommer les variables déclarées, dans l'ordre. La déliaison s'applique aussi à un vecteur et à une liste. Un seul paramètre sur un domaine produit reçoit la valeur entière : un couple sur `ℤ × ℤ`, un vecteur sur `ℤ²` ; un couple écrit sur place prend le type du paramètre qui le reçoit.

**Ajouter et concaténer.** `ajouter(S ; x)` ajoute un élément, `+` concatène deux listes ; `S + (x)`, qu'un mathématicien lit S + x, est refusé avec la forme corrigée. Une famille d'un seul élément `(x)` est une liste là où le type l'attend. `#{l + (8 ; 13)}` et `#{u + u}` se calculent dans le texte.

**Corrections.** Un ensemble écrit dans une condition — `si E = {1 ; 2}`, `tant que n ∈ {1 ; 2}` — n'est plus pris pour l'accolade du bloc, dans le document comme dans un corps de fonction. La liste des fonctions de `#{…}` ne nomme plus que celles du calculateur, avec leurs arguments (`défaut(x)`, `excès(x)`, `arrondi(x ; d)`) ; la famille d'une liste s'écrit (x₀ ; … ; xₙ₋₁), puisque les indices partent de 0 ; la règle de nommage des primitives distingue le nom d'une grandeur, le verbe d'une transformation et l'indicatif d'une question. `algo.txt` gagne la règle d'écriture illustrée, l'ensemble, la boucle `répéter … jusqu'à ce que`, la déliaison d'un vecteur, les parcours de graphe écrits avec `n'est pas vide` et `∉` ; `algebre.txt` déclare un ensemble par `⊂ ℚ` et délie un vecteur en ses coordonnées.

## 4.3 — L'écriture du supérieur

Un audit du vocabulaire et de la syntaxe a aligné le langage sur l'écriture des enseignants-chercheurs en mathématiques. Chaque forme retirée est refusée à sa ligne, avec la ligne corrigée ; la forme en toutes lettres reste disponible partout où elle existait.

**Les listes entre parenthèses.** Une liste, un vecteur, une pile ou une file s'écrivent comme une famille finie : `soit notes une liste de décimaux telle que notes = (12 ; 15,5 ; 9)`, `()` pour la liste vide, `somme((1 ; 2 ; 3))` pour un argument écrit sur place. L'accolade reste celle des ensembles (`pour k ∈ {1 ; 3 ; 5}`, le domaine d'une saisie) et des dictionnaires (`{"Marche": 5 ; "Bus": 3}`). Une série écrite dans une balise suit la même règle : `<Calculer>la moyenne de la série (12 ; 15 ; 9)`, `les bornes (0 ; 5 ; 10)`, `les données ((1 ; 2) ; (2 ; 2,8))`. Une liste s'affiche entre parenthèses.

**Les matrices entre parenthèses ou entre crochets.** `<Soit>M une matrice définie par (` … `)` ou `[` … `]`, une rangée par ligne, ses coefficients séparés par le point-virgule ; sur une ligne, `M = ((2 ; 1) ; (1 ; 3))` ou `M = [[2 ; 1] ; [1 ; 3]]`. Le délimiteur écrit est celui du rendu. Une matrice de l'algorithmique s'écrit entre parenthèses, les crochets y désignant l'indice.

**Déclarer par l'ensemble.** `soit v ∈ ℝ⁴`, `soit u, v ∈ ℚ²` déclarent des vecteurs, `soit A ∈ ℳ₂,₃(ℚ)` (au clavier `ℳ_(2,3)(ℚ)`) et `soit B ∈ ℳ₂(ℤ)` des matrices, `soit c ∈ ℤ × ℚ` un couple, à côté des formes en toutes lettres `un vecteur de 4 réels`, `une matrice 2×3 de rationnels`, `(un entier ; un rationnel)`.

**Le produit par juxtaposition.** `2k`, `x exp(x)`, `2(a + b)`, `n(n + 1)(2n + 1)`, `A B`, `2A` ; `×` ne s'écrit qu'entre deux nombres en chiffres (`3 × 4`), `*` n'existe pas hors des formules. Le `×` du produit cartésien et des dimensions garde son sens ; `17 % 5` reste admis, à côté de `reste de 17 par 5`.

**Les comparaisons.** `==` et `!=` sont retirés, jusque dans les formules : l'égalité s'écrit `=` ou `vaut`, la différence `≠` ou `différent de` ; `≥`, `>=`, `au moins`, `≤`, `<=`, `au plus`, `plus de`, `moins de` restent.

**Un type, un nom.** `liste` (et non `tableau` ni `collection`), `chaîne de caractères` (et non `chaîne` ni `texte`), `entier` (et non `entier relatif`) ; 𝔹 est présenté comme l'ensemble {vrai ; faux} des valeurs de vérité, et un nombre hors de son ensemble est refusé au nom de « l'ensemble attendu ».

**`renvoyer` et `cardinal`.** Une fonction renvoie sa valeur par `renvoyer` ; `retourner` est refusé. `cardinal de E` et `cardinal(E)` donnent le cardinal d'un ensemble, ou celui de l'ensemble des valeurs d'une liste ; `longueur` reste celle d'une liste.

**Exemples, manuels et corpus.** Les 29 exemples, le README, le guide, les manuels, le classeur du bandeau et les essais sont réécrits dans ces formes ; `algo.txt` gagne « Écrire comme au tableau » et `algebre.txt` « Déclarer par l'ensemble ».

## 4.3 — Chantier 4 : l'interactivité dans le rendu et les tirages

**Le domaine d'une saisie et son contrôle.** `soit a ∈ [−3 ; 3] par pas de 0,5 tel que a = <Saisir>{Coefficient a ?}` : une saisie déclare son domaine — intervalle borné `[a ; b]` (bornes ouvertes permises) ou `⟦a ; b⟧`, ensemble fini de nombres ou de chaînes, 𝔹 —, et une réponse qui en sort est refusée par un message précis (« « 0,3 » n'est pas un cran de [−3 ; 3] par pas de 0,5. »). `par pas de` fixe le pas d'un intervalle ; sans lui, le pas est une unité du dernier chiffre des bornes. Les valeurs sont des décimaux exacts. Le contrôle se dit en prose, après `<Saisir>` et avant la question : sans rien, un champ, pour tout domaine ; `avec un curseur` pour un intervalle borné ; `avec une liste déroulante` (au plus 200 valeurs) ou `avec des boutons d'option` (au plus 10) pour un domaine fini. Un contrôle qui ne convient pas à son domaine est refusé à sa ligne.

**Tout se passe dans la page.** La première réponse bloque, comme toute saisie : `<Saisir>` attend toujours une réponse, et `par défaut` est refusé à sa ligne. La question présente son champ ou son contrôle. Ensuite, un clic sur la valeur en bleu le rouvre : la liste déroulante se déplie à la valeur même, le curseur et les boutons d'option s'ouvrent dessous. Le tableau, la courbe ou la requête qui en dépendent suivent le curseur en temps réel, ou au relâchement quand la dernière composition a dépassé 120 ms ; un choix referme la liste ou les boutons ; un second clic ou Échap referme le curseur. La source n'est pas touchée, la page ne bouge pas, et le PDF exporté reprend les valeurs affichées. La forme `un paramètre` et le panneau à droite du Rendu sont retirés.

**Une réponse textuelle entre dans les conditions.** `si prénom vaut "Émile"` et `selon la valeur de loi { … }` lisent désormais une chaîne répondue à `<Saisir>` ; elle n'était jusqu'ici qu'interpolée.

**`#a` dans une définition.** `<Soit>f : ℝ → ℝ, x ↦ #a x² + #b` remplace les noms par leurs valeurs et écrit les coefficients sous leur forme usuelle : $-x^2 + 4$ pour $a = −1$ et $b = 4$, $x^2 - 2$ pour $a = 1$ et $b = −2$, le terme de coefficient nul disparaissant ; ailleurs qu'en tête de terme, une valeur négative s'écrit entre parenthèses.

**Les tirages.** Sans graine écrite, les tirages — `aléatoire`, simulations, bootstrap, puissance par simulation, biais et risque quadratique — changent à chaque ouverture du document et restent les mêmes tant qu'il est ouvert : taper ou répondre à une question ne les refait pas, si bien qu'un corrigé est celui des exercices affichés. Le bouton **Nouveau tirage**, dans le ruban Document, en tire d'autres. `graine:` dans le bloc `document` et `avec la graine 42` dans une commande restent la façon de reproduire exactement un tirage ; elles ne sont plus exigées par les simulations. Un résultat tiré au hasard dit toujours la graine employée : l'écrire dans la commande reproduit ce tirage. Un document qui tire au hasard sans graine écrite n'est pas repris du cache à l'ouverture. L'essai qui exporte les PDF de référence tire avec la graine 2026, pour qu'un export se compare au précédent.

**L'amorce du calcul formel.** L'outil qui précalcule les réponses du calcul formel pour les exemples, les manuels et le corpus s'appelait `graine`, comme le réglage des tirages : il s'appelle `amorce` (`cargo run --release -p docdg-transpiler --bin amorce`, fichier `transpiler/src/python/amorce.jsonl`, essai `amorce`). Le mémo du calcul formel évince désormais les réponses les moins récemment servies, et non une réponse quelconque.

**Exemples.** `interactivite.txt`, nouveau, réunit le champ et les trois contrôles : une table des carrés et des cubes réglée au curseur, une parabole dont un coefficient se règle au curseur et l'autre se tape au champ, une loi choisie dans une liste déroulante, une requête DuckDB dont le seuil se tape au champ, un corrigé montré par des boutons d'option. Les autres exemples sont inchangés.

## 4.3 — Avant le chantier 4 : une réponse se reprend sans bloquer la suite

**La réponse reprise sur place.** Une réponse donnée à `<Saisir>` s'affiche en bleu ; un clic dessus ouvrait jusqu'ici la question de nouveau, en repliant le document jusqu'à elle. Désormais un champ s'ouvre à la place de la valeur, l'ancienne réponse sélectionnée, et rien ne se replie : le reste du document demeure affiché. Entrée valide la nouvelle réponse, qui met à jour tout ce qui en dépend — une table de `n` lignes se refait à `n` lignes —, sans déplacer la vue. Une réponse du mauvais type est refusée sous le champ, avant toute recomposition, et l'ancienne reste en vigueur ; Échap referme le champ sans rien changer. Le blocage ne vaut que pour la première réponse : les questions se posent dans l'ordre du document, et une question qu'une nouvelle réponse fait apparaître l'arrête, comme toujours. Une question en attente plus loin garde son champ pendant la reprise.

**Une réponse booléenne s'affiche telle qu'elle a été donnée.** Un booléen se répond `vrai`, `faux`, `oui`, `non`, `1` ou `0`, en majuscules comme en minuscules ; la réponse s'affiche telle que le lecteur l'a écrite — `oui` reste `oui`, `1` reste `1` —, en bleu comme dans `#nom`, et vaut 1 ou 0 dans les conditions. Une déclaration `soit b ∈ 𝔹 tel que b = 1` est admise de même ; un booléen déclaré dans la source s'affiche `vrai` ou `faux`. Le refus dit les six réponses admises.

**Fin de l'application.** Les connexions DuckDB préparées en fond à l'ouverture sont attendues avant la sortie : quitter pendant qu'elles s'ouvrent ne peut plus interrompre DuckDB en pleine initialisation. Les essais de l'application ne lancent plus ces préparations, qu'ils n'emploient pas.

**Exemple.** `exemples/basique.txt` se termine par une table des carrés dont le nombre de lignes est une réponse du lecteur.

## 4.3 — Chantier 2 : le format diapositive

**`format: diapositive;`** Le bloc `document {…}` gagne la clé `format`, `A4` par défaut ou `diapositive` : pages 16:9 de 297 mm sur 167 mm, la largeur d'une page A4 couchée, une page par diapositive. Mesures, figures et tableaux gardent leur échelle ; trois défauts changent pour la lecture à distance — taille 20 pt, marges 12 mm, interligne 1,2 —, et toute clé écrite l'emporte. `orientation` est refusée en format diapositive, qui est toujours en paysage ; un format inconnu est refusé et nommé.

**Un titre ouvre une diapositive.** Tout titre de niveau commence une nouvelle page, sauf s'il suit un autre titre ; `<page suivante>` ouvre une diapositive à la demande. Le PDF est identique au rendu, en pages 16:9.

**Le débordement, signalé à sa ligne, hors page.** Une diapositive trop pleine continue sur la suivante, sans rien perdre ni réduire. Dans l'onglet Saisie, la tête du volet Source dit « Une diapositive déborde : ligne N » — un clic sélectionne la ligne et cale le Rendu sur la diapositive de suite —, une marque rouge borde la ligne dans la marge, un liseré rouge entoure la diapositive de suite. Le rendu étendu, le diaporama et le PDF n'en montrent rien.

**Le ruban Document** propose le format ; passer en diapositive pose les défauts de la diapositive à la place de ceux de l'A4 restés intacts, et retire l'orientation.

**Exemple.** `exemples/publication6.txt` : la soutenance de la thèse de `publication4`, en huit diapositives. Les exemples sont au nombre de 28.

## 4.3 — Chantiers 1 et 3 : le rendu étendu et le diaporama

**Trois affichages.** Un document se montre dans l'onglet Saisie, en rendu étendu ou en diaporama. Aucun ne change la mise en page : les pages sont celles que Typst a composées, seule l'échelle varie, et le PDF ne dépend pas de l'affichage. Le format diapositive (chantier 2) reste à venir : le diaporama projette déjà tout document, page par page.

**Le rendu étendu.** F11, ⌃⌘F sous macOS ou le bouton **Étendu**, à droite du zoom : bandeau, rubans, commandes et Source disparaissent, la fenêtre passe en plein écran et les pages s'ajustent à la largeur de l'écran. Ce qui était en haut du Rendu y reste. Espace, PageSuiv et PagePréc avancent et reculent d'un écran, → et ← vont de page en page, Début et Fin aux extrémités. Échap ou F11 rend la saisie telle qu'elle était — zoom, volets, fenêtre —, le Rendu calé sur l'endroit atteint et la Source avec lui.

**Le diaporama.** F5 ou le bouton **Diaporama** depuis la première page, Maj+F5 depuis la page lue : chaque page est montrée seule, entière, sur fond noir. Flèches, Espace, PageSuiv et PagePréc, Entrée, clic ; Début et Fin ; un nombre puis Entrée pour une page ; B pour l'écran noir ; Échap pour revenir à l'affichage d'où l'on venait, calé sur la page quittée. Un clic sur un lien montre la page visée ; une question `<Saisir>` se remplit après un clic dans son champ. Le curseur disparaît après trois secondes d'immobilité ; la veille et l'économiseur d'écran sont suspendus. La page est rastérisée aux pixels réels de l'écran et posée sur leur grille ; la suivante et la précédente sont préparées d'avance.

**Le plein écran lié.** Quitter le plein écran par le système ramène à la saisie ; mettre la fenêtre en plein écran depuis la saisie ne change pas d'affichage ; une fenêtre déjà en plein écran le reste à la sortie.

**« Rendu ».** Le volet de droite et son bouton s'appellent **Rendu** ; « aperçu » ne désigne plus que le feuilletage d'une table. Les guides suivent.

**Grand écran.** À fort zoom, le Rendu ne perd plus de tuiles visibles quand il en faut plus de 72 : la limite ne s'applique qu'aux tuiles préparées d'avance.

**Le manuel.** Le dossier d'exemples compte 27 documents ; le manuel en annonçait encore 26 à un endroit.

## 4.2 — Audit après publication : « entête », « Source », « ruban », un script d'empaquetage par système

**« Entête » en un mot, partout.** Deux messages du moteur (`tableau : la ligne d'entête ne s'accorde pas avec les colonnes`, `le nombre d’entêtes diffère du nombre de colonnes`), le manuel, six guides, `exemples/publication3.txt` et une fiche du corpus écrivaient encore « en-tête ». `<Lire>le fichier "…" avec les en-têtes …`, que le moteur acceptait en silence, est refusé avec la forme retenue : « entêtes » s'écrit en un mot.

**Le bouton « Source ».** Le bouton qui affiche ou masque le volet Source s'appelait « Code » ; il porte le nom du volet. Le guide de l'interface nomme les deux commandes voisines telles qu'elles sont à l'écran : ⇄ inverse les volets, ⊟ change la disposition.

**« Ruban » pour les rubans.** Le guide de démarrage, les nouveautés et le manuel disaient « bandeau » pour les rubans d'insertion ; le bandeau est la ligne du haut de la fenêtre — logo, version, onglets, voyants —, et les sept rubans sont dessous. Styles est un ruban, non un onglet.

**Le corpus.** Trois fiches corrigées : « entête » (tableau à double entrée), « erreur-type » (bootstrap, comparaisons multiples), « p-valeur » (corrélation de Spearman). Les catalogues publiés sont régénérés.

**Le manuel dit ce que fait l'application.** L'enregistrement automatique suit la dernière frappe de 150 ms, et non d'une seconde. Le ruban Programmation est décrit avec sa zone Données. Les titres du guide de licence ne portent plus « DocDG 4.1 » ; la notice de l'application est celle de la 4.2.

**Un script d'empaquetage par système.** Le flux GitHub Actions `paquets` est retiré. `empaqueter-macos.command`, `empaqueter-windows.ps1` et `empaqueter-linux.sh` lisent la version dans `Cargo.toml`, fabriquent le Python privé, compilent avec `--locked` et posent à la racine `docdg-<version>-<système>-<architecture>` ; le script de Linux fabrique l'AppImage sous Fedora et dit la glibc qu'elle exige. Le guide de compilation est réécrit en conséquence.

**Contrôle de langue.** `cargo app lint` reconnaît aussi l'impératif des verbes des données (`<Lis>`, `<Interroge>`, `<Connecte>`…) et propose l'infinitif.

Rapport : `docs/AUDIT_APRES_4_2.md`.

## 4.2 — Audit de la RC1 : bandeau des données, vocabulaire, une seule lecture des tables

**Le bandeau propose la 4.2.** Le ruban Programmation gagne une zone **Données** — tables, bases de données, requêtes, analyse — où les modèles de tables et de requêtes de la zone Instructions rejoignent treize modèles nouveaux : feuille et plage d'un classeur, base de données déclarée, définie par son script, poursuivie par `<Exécuter>`, script d'un autre système, profil, indicateurs, tableau croisé, tableau mis en forme, régressions linéaire et logistique, sources du document. Sous Déclarations, une catégorie **dates et durées** porte la date et deux modèles nouveaux, l’horodatage et la durée ; les affectations et les tirages au sort se réunissent. 637 modèles, dont chacun se compose. « table d'une base » et « requête sur une base » deviennent « … d'une base de données ».

**« Modalité ».** La régression logistique explique une colonne à deux modalités et nomme la modalité étudiée ; un facteur a une modalité de référence. « Issue », mot des probabilités, ne désignait pas la valeur d'une colonne. L'indicateur « issues étudiées » devient « effectif de la modalité étudiée ».

**« Effectif ».** `<Décrire>les nombres de la table …` nomme `effectif` sa colonne du nombre de valeurs présentes, comme `effectif()` dans les requêtes, et comme le texte de l'exemple le disait déjà.

**Le corpus s'appelle le corpus.** Le manuel, l'exemple vitrine, le ruban Document (champ **Corpus**) et les messages du corpus ne disent plus « la base » pour le corpus ; une base de données SQLite reprise de la 4.0 est une « base de données ».

**Une seule lecture d'une grande table.** Une table de plus de quelques milliers de lignes est gardée sur disque, et chaque parcours la relit. `<Décrire>` la relisait une fois par colonne, la régression une fois par colonne citée : sur 300 000 lignes, le profil passe de 5,3 s à 1,6 s, la régression linéaire de 2,9 s à 1,2 s, la logistique de 4,0 s à 2,0 s.

**La régression ne forme plus sa matrice.** Les lignes du plan sont recalculées à la volée et la factorisation QR avance par blocs de 256 lignes : sur un million de lignes et 33 coefficients, la mémoire de la régression linéaire passe de 711 Mo à 277 Mo, celle de la logistique de 937 Mo à 446 Mo, pour des durées divisées par deux. Les valeurs restent celles de statsmodels à 2·10⁻⁸ près.

**Un script dans une transaction.** Les instructions d'une base de données définie par son script s'exécutent dans une transaction au lieu d'être validées une à une ; les `BEGIN`, `COMMIT` et `ROLLBACK` du script gardent leur sens. `<Exécuter>` part d'une copie de la base de données déjà bâtie au lieu de rejouer tout le script. Un script de 1 900 lignes passe de 3,8 s à 2,0 s, et son `<Exécuter>` de 7,4 s à 2,0 s.

**Deux régressions, deux usages.** Le manuel et le guide S3 renvoient l'une à l'autre : `<Étudier>la régression multiple …` rédige une étude, `<Ajuster>la régression linéaire …` remplit des tables.

**Documentation.** `NOUVEAUTES.md`, l'en-tête du manuel, le guide de démarrage et celui de l'interface passent à la 4.2 ; le guide de l'interface décrit la zone Données, l'export `.xlsx`, le bandeau d'accord et « Actualiser les bases de données ». Le guide D2 ne dit plus que DocDG ne joint aucun serveur. Les guides de référence perdent le numéro de version de leur titre. Version 4.2.0. La feuille de route clôt la 4.2 au chantier 7 : la composition sans interface est abandonnée.

## 4.2 — RC1 : « base de données » en toutes lettres, classeurs Excel, horodatages, durées, décimaux exacts, bases de données déclarées

**Un seul terme : « base de données ».** `<Lire>la table "clients" de la base de données "magasin.duckdb"` et `<Interroger>la base de données "magasin.duckdb" { … }` sont les seules formes admises. L’ancienne écriture, `de la base "…"`, est refusée avec un message qui donne la forme complète : un document de la 4.1 qui l’emploie est à corriger.

**Un classeur Excel se lit par ses feuilles.** `<Lire>la feuille "Ventes" du classeur "ventes.xlsx"` charge une feuille dans une table ; `<Lire>la plage "B3:C6" de la feuille "Bilan" du classeur "ventes.xlsx"` isole un tableau dans une feuille habillée. Une formule donne son dernier résultat, une cellule en erreur une valeur manquante. Les classeurs `.xls`, `.xlsb` et `.ods` s’enregistrent d’abord en `.xlsx`.

**Une table s’exporte en `.xlsx`**, à côté de Parquet et d’Arrow, depuis **Fichier → Tables**.

**Une table se décrit et se croise.** `soit profil une table telle que profil = <Décrire>la table ventes` dresse le profil de chaque colonne : type, valeurs manquantes et distinctes, minimum, maximum, mode ; `<Décrire>les nombres de la table ventes` donne les indicateurs des colonnes de nombres : effectif, moyenne, écart-type, minimum, médiane, maximum. Deux tables de sept colonnes, parce qu'une seule de onze ne tenait pas dans la page. `<Croiser>les colonnes "Rayon" et "Mois" de la table ventes avec la somme de "Montant" et les totaux` remplit un tableau croisé ; les effectifs par défaut, la somme, la moyenne, la médiane, le minimum ou le maximum sur demande.

**Un tableau se met en forme dans son corps.** Sous `<Dresser>un tableau avec les données ventes {`, une règle par ligne : `"Prix" en euros`, `"Part" en pourcentage`, `"Note" avec 1 décimale`, `"Effectif" avec le séparateur de milliers`, `"Poids" avec l'unité "kg"`, `"Note" en rouge sous 10`, `le total de "Montant"`, `la moyenne de "Note"`. La table garde ses valeurs exactes.

**L'horodatage, sixième type.** Une date suivie d'une heure — `14/07/2025 08:30`, `2025-07-14 08:30:15` — est un horodatage, sans fuseau et à la microseconde près : `soit h un horodatage tel que h = 14/07/2025 08:30`, `une liste d'horodatages`, `instant un horodatage` dans une table définie. Il est reconnu dans un fichier CSV, un classeur, un fichier Arrow ou Parquet, une base de données DuckDB ou SQLite, et gardé à l'export. Dans une requête en français : `heure(h)`, `minute(h)`, `seconde(h)`, `date(h)`, `horodatage(x)`, et le littéral `Début ⩾ 14/07/2025 16:00`. Une colonne lue jusqu'ici comme des chaînes `2026-03-01 08:30:00` devient une colonne d'horodatages. Un horodatage avec fuseau reste une chaîne.

**La durée, septième type.** La différence de deux horodatages est une durée : `Fin − Début`. Elle s'écrit `1:30`, avec les secondes s'il y en a (`0:02:15,5`), se déclare (`soit d une durée telle que d = 1:30`), s'ajoute à un horodatage ou à une date, se multiplie par un nombre, se résume par `somme`, `moyenne`, `médiane`, `min`, `max`, et se compte par `heures(d)`, `minutes(d)`, `secondes(d)`, `jours(d)`. Une heure seule, `08:30`, est une durée depuis minuit. Les colonnes `TIME` et `INTERVAL` d'une base de données, refusées jusqu'ici, sont lues ; une durée comptée en mois est refusée.

**Le décimal exact.** Une colonne `DECIMAL(p, s)` d'une base de données, ou `Decimal` d'un fichier Parquet ou Arrow, garde toutes ses décimales au lieu de passer par un flottant ; une table définie la déclare par `montant un décimal à 2 décimales`. `somme`, `min`, `max`, `+`, `−`, `×` et `arrondi` restent exacts ; `décimal(x ; 2)` convertit. Un tableau l'écrit avec toutes ses décimales et le totalise sans valeur approchée. Le résultat d'une requête SQL sur des `DECIMAL` s'affiche donc `12,50`, et non plus `12,5`.

**Deux corrections.** `soit d une date telle que d = min(dates)`, sur une liste qui porte une valeur manquante, répond par le motif réel au lieu de « n'est pas une date ». Une date-heure de classeur garde ses millisecondes.

**Une base de données se déclare.** `soit ecole une base de données telle que ecole = <Connecter>la base de données SQLite "ecole.sqlite"` ; ses tables se lisent ensuite par son nom — `<Lire>la table "eleves" de la base de données ecole` —, une requête s'adresse à elle — `<Interroger>ecole { SELECT … }` —, et `<Lire>les tables de la base de données ecole` rend sa structure : table, colonne, type, obligatoire, clé. Les systèmes sont `DuckDB` et `SQLite` ; les serveurs sont reconnus et annoncés comme à venir. La forme de la 4.1 reste valide. `exemples/sql.txt` reçoit la section « Une base de données déclarée ».

**Un modèle s'ajuste à une table.** `<Ajuster>la régression linéaire de "Y" sur "A" et "B" dans la table t` remplit la table des coefficients : erreur-type, statistique, p-valeur, intervalle de confiance. `la régression logistique` explique une colonne à deux modalités ; `les rapports de cotes de la régression logistique …` les donne avec leur intervalle. `la qualité de la régression …` et `les résidus de la régression …` donnent les indicateurs et les résidus, avec levier et distance de Cook. Une colonne de textes est un facteur. Les résultats sont recoupés avec statsmodels.

**Un tableau s'écrit en chiffres significatifs.** `"p_valeur" avec 3 chiffres significatifs` arrête les décimales au troisième chiffre qui compte, sans zéro final.

**Un document dit d'où viennent ses données.** `<Lire>les sources du document` donne la table de ce que le document a lu — fichiers, classeurs, bases de données, serveurs — avec, pour chacun, son nombre de lignes, les seize premiers caractères de son empreinte SHA-256 et sa date. Un serveur y figure par son fichier `.connexion`, jamais par son adresse.

**Corrigé : le défilement synchronisé sur un tableau de données.** Les lignes d'un tableau dressé depuis une table étaient rattachées aux lignes de la source qui suivent le `<Dresser>` ; elles le sont à la ligne qui le dresse.

**Une base de données se définit par son script.** `soit club une base de données telle que club = <Connecter>la base de données DuckDB {`, le script sur les lignes suivantes, puis `}` : la base de données est bâtie à chaque composition, sans fichier ni serveur, et se lit par `<Lire>` et `<Interroger>` comme un fichier. Le script s'exécute dans une base verrouillée, qui ne lit ni n'écrit aucun fichier ; ses fautes sont dites à leur ligne. `<Exécuter>sur la base de données club {` y enchaîne des instructions d'écriture : il n'affiche rien, la suite du document lit la base de données changée, une faute annule le bloc ; il est refusé sur un fichier et sur un serveur. **Un script écrit pour MySQL, MariaDB, PostgreSQL, SQL Server, Oracle ou SQLite est traduit** : `<Connecter>la base de données MySQL {` — types, numérotation automatique, noms entre accents graves ou crochets, `GO`, `TOP`, `LIMIT a, b` ; clés étrangères, index et réglages sont laissés de côté, déclencheurs et procédures refusés à leur ligne. Un bloc de script ou d'instructions se ferme par « } » seule sur sa ligne.

**Un serveur se joint par un fichier de connexion.** `<Connecter>la base de données PostgreSQL "ecole.connexion"`, de même pour MySQL et MariaDB : le fichier `.connexion` dit le serveur, la base de données, le compte et, s'il s'agit d'un compte de TP partagé, le mot de passe ; le document n'en porte rien. `<Lire>la table …`, `<Lire>les tables …` et `<Interroger>ecole { … }` passent alors par le serveur, la requête dans son dialecte. Lecture seule, une instruction à la fois, 30 secondes et un million de lignes au plus, connexion chiffrée et vérifiée par défaut, accord demandé à la première connexion. Dans l'application, la demande paraît en bandeau au-dessus du document, sans interrompre la frappe : « Autoriser » ou « Refuser », champ masqué pour un mot de passe absent du fichier, et « Actualiser les bases de données » dans l'intercalaire Fichier. Une lecture sur un serveur n'entre dans aucun cache de l'aperçu ni dans le cache écrit sur disque. Fonctionnalité `connexions` du transpileur, activée par l'application. Les exemples reçoivent un modèle, `exemples/DONNEES/modele.connexion`, et la section « Une base de données sur un serveur » de `exemples/sql.txt`.

**L'exemple `donnees.txt` s'enrichit** : un classeur, le profil d'une table et ses indicateurs, un tableau croisé, un tableau mis en forme, des horodatages et des durées (`DONNEES/alertes.csv`), des montants exacts.

**Feuille de route des données** : `docs/FEUILLE_DE_ROUTE_DONNEES.md`.

## 4.1 — Audit de la RC10 : refus des objets inconnus, statistiques du supérieur, requêtes

**Un objet inconnu après `<Afficher>` ou `<Dresser>` est refusé.** `<Afficher>un cadr { … }` et le modèle « une page de titre » du bandeau étaient acceptés sans avertissement, et leur contenu composé comme un simple groupe : la page de titre n’existait pas. Le moteur répond maintenant par un diagnostic nommant l’objet ; la page de titre renvoie à sa composition (styles, image, saut de page). Le modèle fautif est retiré du bandeau (622 modèles).

**Une simulation d’un seul tirage.** `<Étudier>la simulation de 1 tirage de la loi de Cauchy(0 ; 1) avec la graine 42` était refusée alors que la borne documentée est 1 ; « 1 tirage » est lu et l’accord du pluriel est respecté dans le résumé.

**Variance et écart-type corrigés dans les requêtes.** `variance corrigée(x)` et `écart-type corrigé(x)` (diviseur n−1) rejoignent `variance(x)` et `écart-type(x)` (diviseur n) dans `<Interroger>`, avec les mêmes mots que les estimateurs de `<Calculer>` ; ils sont manquants avec moins de deux valeurs.

**Un seul mot par notion.** « Variance empirique » remplace « variance descriptive », qui ne se dit pas dans le supérieur ; « erreur-type » est écrit partout avec son trait d’union.

**Vérificateurs de catalogue.** Le compteur d’objets Actions du vérificateur S7 suit le bandeau (356), et le vérificateur des lois de S5 contrôle « 1 tirage » : accepté, au singulier ; zéro tirage : refusé. Le guide S1 ne justifie plus par une impossibilité mathématique le minimum de deux tirages, qui est un choix de conception.

**Documentation.** Le délai de l’enregistrement automatique n’est plus donné pour une seconde (il est de 150 ms), la promesse d’annexes et d’index « à venir » est retirée du sommaire, un doublon et une phrase égarée de `SQL_FRANCAIS.md` sont supprimés, la conséquence de la double précision sur l’égalité de décimaux dans une requête est dite avec sa parade, et les rapports de chantier de la racine sont rangés dans `docs/historique/`.

## 4.1 — Fin de l’audit croisé : bandeau, nombres lus, décimaux exacts, inéquations

Tout ce que l’audit croisé du 22 novembre laissait ouvert est corrigé, et l’application a été compilée et testée avec ces corrections. La recherche systématique qui a suivi a trouvé d’autres réponses fausses sans alerte, corrigées elles aussi.

**Un nombre écrit avec ses milliers garde sa valeur.** `<Calculer>30 % de 4 000` rendait 1,2 : la lecture s’arrêtait à l’espace. Rejoué sur les modèles du bandeau, « 4 000 » était lu autrement que « 4000 » dans 136 essais sur 399. La lecture se fait désormais en un seul endroit, pour toutes les commandes, avec l’espace ordinaire, l’insécable ou la fine ; un titre, un texte entre guillemets et le corps d’un cadre ou d’un tableau ne sont pas touchés. Une condition de table et la largeur d’une image les lisent aussi : `où Absences > 4 000`, « avec une largeur de 1 200 mm » (lue 1 mm). Rejoué après correction, l’essai ne trouve plus aucun écart.

**Deux nombres accolés ne se multiplient plus en silence.** `<Calculer>4000 000 - 458` rendait −458, `<Calculer>12 34 + 1` rendait 409 et `<Développer>(x + 4000 000)(x - 1)` rendait x² − x : deux nombres séparés par une espace, hors des tranches de trois chiffres, étaient lus comme un produit. La commande est refusée avec les deux écritures possibles : « le nombre s’écrit « 4 000 000 », le produit « 4000 × 000 » ». Un produit par juxtaposition d’un nombre et d’une lettre, `2 x`, se lit comme avant.

**Géométrie et conversions.** `<Convertir>125 m en km` rendait 0,12 km et `<Convertir>3 g en kg` rendait 0 kg : une conversion est maintenant une égalité exacte (0,125 km, 0,003 kg, 0,000000001 m³). Une mesure reprend ses données sans les arrondir, et un résultat sans π s’écrit exactement : le pavé de 0,5 × 0,25 × 0,125 mesure 0,015625. Les longueurs décimales sont lues : « avec AB = 1,5 et BC = 2 » était lu AB = 1, et le triangle de côtés 1,5, 2 et 2,5 était déclaré non rectangle. Les nombres d’une mesure ou d’une conversion s’écrivent par tranches de trois chiffres.

**Décimaux exacts.** Un décimal saisi est un nombre exact : le calcul reste formel, et un résultat décimal reprend l’écriture décimale des données. `<Résoudre>l'équation 2x + 1 = 7,5` donne 3,25, la dérivée de 0,5x² − 2x + 1,5 s’écrit x − 2 au lieu de x − 2,0, les zéros s’écrivent {1 ; 3} au lieu de {1,0 ; 3,0}. Un résultat qui n’est pas décimal garde sa forme exacte : dans `exemples/physique-chimie.txt`, la bille retombe à t = 200/49, au lieu de 4,08163265306122. Le PGCD et la division euclidienne de 7,5 et 60 sont refusés.

**Inéquations.** `<Résoudre>l'inéquation 2x - 4 > 0` rendait l’ensemble vide. Une inéquation à une inconnue se résout dans ℝ et rend ses solutions en intervalles, doubles inégalités comprises ; une inéquation périodique est refusée. Le bandeau en propose deux modèles et compte 623 insertions. `x²` et `(x + 1)³` se lisent dans toutes les commandes.

**Écritures du supérieur.** `<Calculer>M^3`, `M³` et `M^(-1)` valent « la puissance 3 de M » et l’inverse. Une suite se déclare aussi avec ses indices, `u_0 = 1 et u_(n+1) = 2u_n + 1`. Une loi qui reçoit trop ou trop peu de paramètres le dit (« la loi de Poisson attend un paramètre numérique : elle en reçoit 2 »). « si le reste de k par 2 vaut 0 » explique que l’opération s’écrit sans article. Les comptes d’une simulation s’écrivent « 10 000 tirages ».

**La sauvegarde ne tronque plus jamais un document.** Quand le fichier provisoire ne pouvait être créé ou renommé, l’enregistrement se rabattait sur une écriture directe, qui pouvait tronquer l’original si elle s’interrompait. Ce repli est supprimé : en cas d’échec, le fichier garde sa version précédente, l’alerte le dit, et le texte reste dans l’éditeur pour un nouvel essai ou « Enregistrer sous ». L’export PDF passe par le même remplacement atomique.

**Le banc des trajets d’aperçu mesure vraiment.** Lancé par `cargo test --release -p docdg mesure_trajet -- --ignored --nocapture`, il prenait l’option `--ignored` pour un filtre de nom d’exemple, n’en mesurait aucun et se déclarait réussi. Le filtre ne se lit plus qu’après `docdg --mesure` (ou dans `DOCDG_MESURE`), et un banc qui ne mesure aucun exemple échoue en nommant le filtre.

**Bandeau et application.** Une couleur choisie par la recherche entoure la sélection au lieu de la remplacer. « sans numéro » attend un niveau de titre. Un préalable n’est plus omis quand la déclaration se trouve dans un bloc refermé. La palette porte ⊄. Le filtre Type du Corpus propose les genres que le Corpus contient, et les catégories de démonstrations pour les démonstrations. Quand un titre est aussi la clé d’une autre fiche, le titre exact l’emporte. Les ressources d’aperçu qu’un document n’emploie plus sont retirées du cache. L’enregistrement automatique part 150 ms après la dernière frappe, au lieu de 900 ms, et l’historique d’annulation est borné à 64 Mio de texte.

**Corpus, libellés, données.** L’énoncé « Loi des grands nombres » porte ses hypothèses. « Non-existence », « pyramide à base carrée de côté 4 cm », l’indépendance et la formule de Bayes avec leurs hypothèses. Une colonne SQLite qui mêle texte et binaire garde toutes ses valeurs.

**Démarrage du calcul et CSV.** Une demande seule n’appelle plus qu’un processus de calcul, au lieu d’un par cœur jusqu’à quatre. Les sous-modules de SciPy se chargent quand aucune demande n’attend : sur la machine de mesure (Linux, 2 cœurs), le calcul formel est prêt en 1,5 s au lieu de 2,1 s, et le premier calcul statistique arrive au même moment qu’avant. La lecture d’un CSV n’alloue plus par ligne ni par décimal : le découpage d’un million de lignes passe de 770 ms à 235 ms, la lecture de deux millions de décimaux de 280 ms à 150 ms.

**Les voyants des bibliothèques s’allument dès que le calcul est prêt, sur tous les systèmes.** Ils attendaient jusqu’ici l’annonce spontanée que l’ouvrier Python n’émet qu’après le préchargement des sous-modules de SciPy ; sous Windows, où ce préchargement est long (fichiers analysés à la première ouverture, priorité abaissée), ils restaient rouges alors que les calculs fonctionnaient. Le moteur demande désormais leurs versions à chaque ouvrier qui démarre (`{"op": "versions"}`, réponse immédiate) ; l’annonce de fin de préchargement ne sert plus qu’à corriger l’état si un sous-module manque. Test : `les_voyants_s_allument_des_que_le_premier_ouvrier_repond`.

**Compilation sans avertissement, sous Windows comme ailleurs.** Le test des liens symboliques de l’export de tables est réservé aux systèmes Unix, et un test portable vérifie que l’export remplace un fichier existant sur toutes les plateformes ; la variable `reglages` n’est plus mutable que là où elle doit l’être ; dans la copie de `wgpu-hal`, l’incrément sans effet du registre CBV (DirectX 12) est retiré et la durée de vie de `get_without_egl_lock` (OpenGL, Linux) est écrite. Le bilan du corpus n’est plus affiché comme un avertissement de Cargo : il ne paraît que s’il reste des démonstrations à rédiger.

**Voyants : orange pendant le chargement, rouge pour une bibliothèque absente.** Le rouge signalait jusqu’ici une attente ordinaire et le gris une vraie absence ; l’orange marque désormais l’attente (document en composition, bibliothèque en chargement), le vert la disponibilité et le rouge le seul vrai défaut.

**Graine du calcul signée à nouveau.** La signature de `graine.jsonl` suit le texte de `cas.py` ; elle est recalculée (`docdg-cas-8c6df28adc3e2da1`) et les 445 paires sont inchangées.

**Le logo de docdg dans la barre de titre et la barre des tâches.** La fenêtre porte désormais l’icône de docdg (`app/icones/docdg_fenetre.png`, 256 px), au lieu de l’icône générique du système, sous Linux et Windows ; l’AppImage reprend la même image.

**Documentation publique.** Le manuel, le guide de démarrage et les guides de `docs/` s’adressent aux enseignants et aux chercheurs : plus de commandes de compilation ni de tests, plus de codes de chantier, plus de liens vers des documents internes. `NOUVEAUTES.md` présente la 4.1 aux utilisateurs ; le manuel montre l’emplacement réel des fichiers du corpus (`Documents/docdg/corpus-d1`) ; les données des exemples du SQL en français sont livrées dans `exemples/DONNEES/SQL`.

Les 26 PDF de `references-pdf/` sont réexportés, `probabilites.pdf` et `statistiques.pdf` compris. 2 177 tests réussissent, dont les 344 de l’application et 23 tests d’exactitude à valeur affirmée. [Rectificatif de l’audit](docs/AUDIT_RC1_4_1.md#rectificatif-du-23-novembre-2026)

## 4.1 — Après l’audit croisé de la RC1 : exactitude des résultats, patrons, sauvegarde

Ces corrections répondent à l’audit de prépublication du 22 novembre 2026, dont chaque constat repris ici a été reproduit par le moteur complet avant d’être corrigé. Toutes portaient sur des réponses fausses composées sans alerte.

**Analyse.** Une limite demandée sans côté se prend dans le domaine de la fonction et n’est donnée que si les deux côtés s’accordent : pour 1/x en 0, docdg écrit les deux limites et conclut que la limite n’existe pas. Un équivalent garde le terme dominant dans la variable locale (x − 1 en 1, x¹² en 0) et il est vérifié par la limite du quotient. Un développement limité n’est écrit que s’il existe. La nature d’une série ou d’une intégrale impropre distingue la convergence établie, la divergence établie et le calcul non concluant : l’absence de somme ou de primitive en forme close ne fait plus conclure à la divergence. Les points critiques gardent leurs familles de solutions et se classent par le signe des valeurs propres de la hessienne, en toute dimension ; « cas douteux » devient « la hessienne ne permet pas de conclure ».

**Probabilités et statistique.** Une probabilité de loi normale n’est plus jamais négative : des bornes dans le désordre donnent un événement impossible, de probabilité 0, un écart-type négatif ou nul est refusé, et « 1 000 » se lit mille. L’intervalle de confiance porte sur la grandeur demandée : la variance et l’écart-type ont leur intervalle par la loi du χ², la médiane renvoie au rééchantillonnage. Le khi-deux d’adéquation refuse un effectif négatif ou fractionnaire, des probabilités qui ne somment pas à 1 et des effectifs théoriques d’un autre total. Une série constante reçoit un refus en français au lieu de « réponse illisible du moteur SciPy ». La phrase de décision écrit « 12,4 » et « 1 000 000 » au lieu de `12{,}4` et d’une puissance de dix en LaTeX. Une loi nommée en prose avec « écart-type » est comprise des transformées.

**Géométrie.** Un patron qui tient dans la page s’imprime en vraie grandeur et le dit ; un patron trop grand est réduit et porte son échelle. Le carré du patron d’un cube de 3 cm mesure 30 mm, au lieu de 24. Une dimension en millimètres ou en décimètres est convertie, au lieu d’être lue comme des centimètres. L’équateur de la sphère reste dans sa silhouette.

**Sauvegarde.** Nouveau et Ouvrir ne quittent plus un document dont l’écriture échoue : le texte reste à l’écran avec l’alerte, et « Enregistrer sous » le met à l’abri. Le résultat tardif d’une écriture ne touche que son document.

Treize tests d’intégration (`tests/exactitude.rs`), six tests unitaires du moteur et deux de l’application affirment désormais ces valeurs. [Rectificatif de l’audit](docs/AUDIT_RC1_4_1.md#rectificatif-du-23-novembre-2026)

## 4.1 — Audit de la RC1 : loi normale, frappe longue, langue du supérieur

Une loi normale dont l’espérance ou l’écart-type est décimal, négatif ou fractionnaire est désormais lue en entier : « la loi normale d’espérance 0,5 et d’écart-type 1,5 » était calculée comme 𝒩(0 ; 1²), sans alerte. Le résultat reste exact (`erf`) avec des paramètres décimaux, et « la probabilité que −1 ⩽ X ⩽ 1 pour la loi normale d’espérance 0 et d’écart-type 1 » donne la même rédaction que « la probabilité d’être entre −1 et 1 ».

La préparation d’un document ne croît plus avec le carré de sa longueur : un texte de 1,7 Mo se prépare en 1,6 s au lieu de 13,6 s sur la machine de mesure. Le cache de segments est borné à 128 Mio et élague les entrées les moins récemment lues : 1 600 frappes dans un tableau de 400 lignes occupent 164 Mio au lieu de 2,9 Gio. L’empreinte de l’environnement est calculée une fois par état partagé.

Le moteur comprend « le cube d’arête 3 cm », « la sphère de rayon 3 cm » et les autres solides nommés, « le centile d’ordre 90 », « le coefficient d’asymétrie », « le coefficient d’aplatissement », les milliers groupés (« 10 000 tirages »), `<Étudier>les variations de f` et `<Effectuer>l’analyse en composantes principales`. `<Insérer>dans t { … }` n’est plus pris pour une image. Une demande adressée au mauvais verbe reçoit la forme corrigée (« cette demande s’écrit « <Déterminer>… » »), et aucune erreur de bibliothèque ne paraît plus en anglais.

Le manuel, les guides, les exemples et le bandeau emploient ces formes ; quatre blocs du manuel qui s’imprimaient tels quels sont corrigés. Le bandeau comptait alors 621 modèles, tous exécutés sans alerte (623 depuis l’entrée précédente). [Rapport d’audit](docs/AUDIT_RC1_4_1.md)

## 4.1 — Fiches personnelles du Corpus sans moteur de base de données

Les fiches personnelles et leur historique ne passent plus par une instance DuckDB : DocDG les garde en mémoire telles qu’il les compose et les scelle directement dans `personnel-d1.docdgp` et `journal-d1.docdgp`. Sur la machine de mesure, enregistrer une fiche puis relire le Corpus passe de 192 ms à 25 ms, masquer une fiche de 165 ms à 13 ms. La liste du panneau Corpus, qui ouvrait une base par ligne affichée, passe de 9,5 s à 2 ms pour 400 fiches. Un profil écrit par une version antérieure se lit tel quel et se réécrit au format courant à la première édition ; l’historique est conservé. `corpus/corpus.duckdb` reste la base de travail du projet. [Guide du Corpus](docs/CORPUS_DUCKDB_D1.md#fichiers-et-contrôles).

## 4.1 — Exporter une base d’un autre système vers DuckDB

Le guide des données explique comment apporter à DocDG une base tenue par PostgreSQL, MySQL, MariaDB, SQL Server, Oracle ou Access : copie directe par le client DuckDB quand une extension existe, un CSV par table sinon, sans jamais écrire de mot de passe dans le document ni dans son dossier. DocDG reste sans connexion : il lit le fichier `.duckdb` obtenu. [Apporter une base d’un autre système](docs/DONNEES_DUCKDB_D2.md#apporter-une-base-dun-autre-système).

## 4.1 — Connexions DuckDB reprises d’une requête à l’autre, atelier préparé au lancement

Chaque dossier de document garde ses connexions DuckDB ouvertes et les reprend d’une requête à l’autre, y compris pour les modifications de tables (`<Insérer>`, `<Mettre à jour>`, `<Supprimer>`) : les fonctions françaises n’y sont installées qu’une fois, la vue qui présente une table du document à SQL reste en place tant que cette table ne change pas, l’instruction qui analyse les requêtes est préparée une fois. Lancé avec un document, DocDG prépare l’atelier DuckDB pendant que l’interface démarre. Sur `exemples/donnees.txt`, le premier rendu passe de 250 ms à 190 ms sur la machine de mesure (Linux, 2 cœurs), et à 155 ms quand l’atelier a été préparé au lancement.

Trois apports viennent de la révision D4 R4. Les statistiques et les graphiques parcourent les colonnes numériques Arrow lot par lot, sans rechercher le type de la colonne à chaque valeur. Un document qui tire au sort sans graine n’est plus repris du cache à la réouverture : ses tirages sont refaits. Le banc `mesurer_apercu_donnees` mesure le premier rendu, la répétition, l’édition d’un texte et le rendu sans cache de segments. [Guide des données](docs/DONNEES_DUCKDB_D2.md) · [Bancs](docs/MIGRATION_ET_RECETTE_D4.md#reproduire-les-contrôles-des-sources).

## 4.1 — DuckDB à plein régime : un atelier par dossier, fichiers lus depuis SQL, bases SQLite, corpus sans moteur

Une seule instance DuckDB sert désormais toutes les requêtes d’un dossier de document, au lieu d’une instance neuve par `<Interroger>` : les tables du document y sont versées une fois, l’analyse de chaque requête est gardée en mémoire, les modifications de tables (`<Insérer>`, `<Mettre à jour>`, `<Supprimer>`) ne sont rejouées que si leurs données changent. Sur `exemples/donnees.txt`, le premier rendu passe de 880 ms à 240 ms et les suivants de 210 ms à 11 ms sur la machine de mesure (Linux, 2 cœurs). L’application prépare l’atelier dès l’ouverture du document.

Une requête lit elle-même les fichiers CSV, Parquet et JSON du dossier du document (`FROM 'ventes.parquet'`, `read_csv('notes.csv', decimal_separator = ',')`, `read_csv('mois_*.csv')`) et les joint aux tables de la base et du document ; la forme `<Interroger>les fichiers { … }` s’ajoute à `<Interroger>les tables { … }`. L’accès est verrouillé dans DuckDB même : le moteur ne lit que ce dossier. Au-delà de 512 Mio de mémoire, tris, jointures et regroupements débordent sur le disque, jusqu’à 4 Gio.

Les bases SQLite (`.db`, `.sqlite`) se lisent et s’interrogent directement, sans convertisseur : leurs tables sont versées dans DuckDB à la première requête. Les personnalisations du Corpus écrites avec la 4.0 sont reprises au premier lancement, sans outil Python. Le Corpus publié s’ouvre par un index binaire scellé fabriqué à la compilation : 9 ms au lieu de 341 ms, sans lancer de moteur de base de données.

« La loi exponentielle de moyenne 2 » et « la loi normale d’espérance 0 et de variance 4 » se lisent selon le nom de leurs paramètres et non selon leur rang. [Guide des données](docs/DONNEES_DUCKDB_D2.md) · [Guide du Corpus](docs/CORPUS_DUCKDB_D1.md).

## 4.1 — Correctif D4 R3 pour Metal et les statistiques

Le rendu Metal d’Iced utilise désormais `block2` pour les rappels du GPU. Les deux adaptations de `metal` et `wgpu-hal` sont livrées avec DocDG. Le bandeau, les exemples et les manuels emploient « écart-type » et « écarts-types ». Les commandes déjà rédigées avec « écart type » restent lisibles. [Vérifications et essai sur Mac](docs/historique/RAPPORT_DOCDG_4_1_D4_R3.md).

## 4.1 — Correctif D4 R1 pour la compilation sur Mac

La fabrication du Python scientifique reconnaît l’éditeur de liens de la chaîne Rust active et peut récupérer une copie privée vérifiée sur Mac. Les tests signalent immédiatement une fabrication incomplète. Le contrôle pédagogique du pendule indique désormais quelle expression manque et affiche le diagnostic de calcul associé. [Reprendre l’essai sur Mac](docs/MIGRATION_ET_RECETTE_D4.md#essayer-la-version-41-sur-mac).

## 4.1 — Migration des données et qualification sur trois systèmes

Les bases DuckDB de plus de 32 Mio peuvent être interrogées directement. Le convertisseur des anciennes données de cours fonctionne en dehors de DocDG. Les bancs du Corpus et des données analytiques enregistrent les latences et la mémoire utilisée. La recette du paquet extrait contrôle le Corpus, le calcul scientifique privé et le premier PDF. [Guide D4](docs/MIGRATION_ET_RECETTE_D4.md).

## 4.1 — Lecture et statistiques par lots Arrow

Dans le ruban Fichier, chaque table dispose d’un aperçu paginé. Le moteur lit les plages de lignes demandées, calcule les principaux indicateurs descriptifs par lots et écrit progressivement les fichiers Arrow et Parquet. [Guide D3](docs/DONNEES_ARROW_D3.md).

## 4.1 — Requêtes de données avec DuckDB

DuckDB exécute les interrogations en SQL et en français. Les tables du document conservent leurs dates, leurs booléens et leurs valeurs manquantes. Le bandeau et les exemples emploient des bases natives `.duckdb`. La page bilingue de la vitrine compare les résultats des deux syntaxes sur les mêmes mesures. [Guide D2](docs/DONNEES_DUCKDB_D2.md).

## 4.1 — Première étape de la migration vers DuckDB

Le chantier D1 porte sur le Corpus publié, l’édition des fiches, les personnalisations et leur journal. L’atelier se trouve dans `corpus/corpus.duckdb`. [Essai et migration des personnalisations](docs/CORPUS_DUCKDB_D1.md).

## 4.1 — Corpus hybride de statistiques et probabilités

Le corpus réunit 1 674 énoncés et 608 démonstrations. Les comparaisons de Tukey et l’intervalle de prévision en régression rejoignent les fiches de cours. Sept fiches explicitent les lois géométrique, bêta, de Weibull, log-normale et de Cauchy ainsi que les intervalles de Wilson et de Clopper-Pearson. Les recueils relient ces définitions aux calculs de DocDG. [Titres et niveaux](Redaction.md) · [Note de travail commune](docs/NOTE_HYBRIDE_DOCDG27.md).

## 4.1 — Corpus de statistiques et probabilités après S7 R3

Le corpus embarqué s’enrichit de 59 énoncés et de 6 démonstrations. Les deux recueils spécialisés se terminent par un chapitre de cours qui appelle les fiches par leur titre. Les énoncés précisent notamment les conventions des lois, la droite de Henry, l’ACP, l’indice de Gini et les conditions d’emploi du bootstrap. [Exemples d’appels](docs/PROBABILITES_ESTIMATION_S7.md#appeler-le-cours-depuis-un-document).

## 4.1 — Correctif S7 R1

Le bandeau réunit les objets des groupes qui partagent le même verbe dans une catégorie après filtrage par matière et par niveau. Les sélections de plus de 17 objets se parcourent par pages. Les contrôles documentaires de l’estimation et des transformées vérifient la typographie affichée. [Bilan du correctif](docs/historique/RAPPORT_CORRECTIF_S7_R1_DOCDG_4_1.md).

## 4.1 — Chantier S7

Couples discrets, atteinte et absorption des chaînes finies, graphe pondéré, fonctions génératrices et caractéristiques, méthode des moments, risque quadratique et quatre intervalles bootstrap. Dix-huit insertions accompagnent les deux recueils. La queue normale et le diagnostic de qualification S5 ont également été revus. [Guide S7](docs/PROBABILITES_ESTIMATION_S7.md).

## 4.1 — Chantier S6

Tests de corrélation et de distribution, Fisher pour les variances, Welch et comparaisons multiples, différence de proportions, puissance et calcul d’effectif, régression et prévision chronologique avec intervalles. Dix-sept insertions du bandeau et un TD de prévision des ventes accompagnent ces commandes. [Guide S6](docs/TESTS_ET_MODELES_S6.md).

## 4.1 — Chantier S5

Dix lois de probabilité et neuf modèles de statistique descriptive rejoignent le bandeau. Les deux recueils présentent les 22 nouvelles insertions. Le contrôle du catalogue intègre les groupes ajoutés depuis S3. La commande d’intervalle bootstrap de la médiane respecte désormais le niveau écrit après « confiance bootstrap à ». [Commandes et conventions](docs/LOIS_ET_DESCRIPTION_S5.md).

## 4.1 — Chantier S4

- Chaînes de Markov finies, classes, périodes, lois stationnaires et loi à un rang choisi. L’ancienne commande d’état stable tient compte des classes fermées multiples.
- Estimation par maximum de vraisemblance sous quatre lois, avec traitement des maxima à la frontière.
- Tendance, effets saisonniers additifs, corrélogramme et prévisions sur une série régulièrement espacée.
- Trois modèles du bandeau pour le supérieur, deux recueils enrichis et un exemple de calendrier trimestriel sur fichier.

## 4.1 — Chantier S2 (inférence)

- Estimateurs de moyenne et dispersion, variance corrigée et erreur-type.
- Intervalle de Wilson, intervalle bootstrap percentile de la médiane.
- Test binomial exact, comparaison de deux proportions (z ou Fisher selon les effectifs).
- Tests de Mann–Whitney et Wilcoxon avec diagnostics et rappel des hypothèses.
- Moteur SciPy existant, six modèles supplémentaires du bandeau, exemples et guide.

## 4.1.0 — Audit avant publication : une chaîne se cite, une notion s'écrit d'une seule façon (20 novembre 2026)

Audit détaillé de la 4.1, croisé avec l'audit indépendant d'un relecteur. Le
compte rendu complet est dans `docs/AUDIT_PUBLICATION_4_1.md`.

**Une chaîne de caractères s'écrit entre guillemets, la prose ne s'écrit pas.**
Toute valeur de programmation qui est un texte se cite ; le texte qui s'affiche,
comme dans un traitement de texte, reste nu, `#variable` comprise.

```text
soit nom une chaîne de caractères telle que nom = "Durand"
Le nom de cet élève est #nom.
soit statut une chaîne de caractères telle que statut = si marié { "marié" } sinon { "célibataire" }
soit d un dictionnaire de chaînes de caractères et d'entiers tel que d = {"CE1": 24 ; "CE2": 25}
<Représenter>graphiquement une statistique en camembert avec les données {"Marche": 5 ; "Bus": 3}
<Insérer>l'image "IMAGES/chat.png" avec une largeur de 30 mm
soit clients une table telle que clients = <Lire>la table "clients" de la base "magasin.db"
<Renommer>classe["Note"] en "Moyenne"
```

- Un mot nu là où une chaîne est attendue (déclaration, réaffectation, élément
  d'une liste, d'une pile, d'une file ou d'un p-uplet, branche d'un `si`) est
  refusé avec la forme corrigée ; il était jusqu'ici pris pour du texte.
- Une clé de dictionnaire, une clé textuelle des données d'un diagramme, le
  chemin d'une image (balise et frise), le nom d'une table lue dans une base et
  le nouvel entête de `<Renommer>` se citent. Une clé numérique reste un nombre.
- `d[clé]` lit par une variable textuelle déclarée, `d["clé"]` par un littéral ;
  un nom inconnu est refusé au lieu d'être pris pour une clé.
- La barre `|` ne sépare plus les paires d'un diagramme : le point-virgule, comme
  dans tout dictionnaire.

**Une notion, une écriture, dans le document comme dans les requêtes.**

- La valeur choisie par une condition s'écrit `si … { a } sinon { b }` dans une
  requête comme dans le langage : la forme `si … alors … sinon …` est refusée.
- Les fonctions des requêtes prennent les noms du langage : `majuscule`,
  `minuscule`, `élaguer`, `remplacer`, la tranche `s[a à b]` et
  `indice de(x ; s)`, comptés à partir de 0 comme `m[0]` ; les noms composés
  gardent leurs espaces : `écart type`, `moyenne mobile`, `partie entière`,
  `jour de la semaine`. Les anciens noms (`majuscules`, `rogné`, `extrait`,
  `position`, `écart_type`…) sont refusés avec le bon.
- `remplacer(texte ; motif ; remplaçant)` rejoint les primitives du langage.
- `l'écart type de v` est compris dans la grammaire vectorielle, comme dans
  `<Calculer>`.
- `soit h1 un style tel que h1 = <…>` ne déclare plus de style : seule la forme
  `soit h1 un style défini par <…>` subsiste, tests compris.
- Une liste de couples se sépare par le point-virgule :
  `{(1 ; 2) ; (3 ; 4,5)}`, dans les exemples, le manuel et le bandeau.
- `d'une largeur de` est la seule tournure de la largeur d'un filet dans le
  manuel, les exemples et le bandeau.

**Exactitude.** Un histogramme à classes d'amplitudes inégales se dessine en
densité : l'aire, non la hauteur, est proportionnelle à l'effectif, et l'axe le
dit.

**Le bandeau.** Il propose désormais tout ce que le langage sait faire sur les
listes et les chaînes : `insérer`, `supprimer`, `majuscule`, `minuscule`,
`sans accents`, `élaguer`, `compacter`, `remplacer`, la lettre et la tranche,
`joindre`, `découper`, `code`, `caractère`, `texte`, `nombre`, `quotient`,
`reste`, `aléatoire`. La zone Instructions se range en cinq catégories : listes,
chaînes, valeurs, tables, requêtes. Le modèle « ajouter » emploie `ajouter`, le
modèle « caractère » en double des déclarations disparaît (il reste dans
Saisies), les espaces de tête des modèles de calcul et la barre `|` des barres
sont retirées.

**Performances et mémoire.**

- Un fichier de données lu est partagé, et non plus recopié, entre la lecture et
  le suivi des dépendances ; un Parquet n'est plus copié avant son décodage. Le
  pic d'un fichier de 32 Mo passe de trois tampons à un seul.
- L'empreinte d'un fichier est calculée une fois par lecture. Le fichier reste
  relu à chaque composition : ses octets, non sa taille ni sa date, disent s'il a
  changé, comme pour les images.
- Les vues se recalculent dans l'ordre de leurs dépendances.

**Diagnostics.** Le refus d'une déclaration ou d'une image cite la ligne telle
qu'elle a été écrite, et non sa forme interne. Un message d'alerte ne subit plus
la césure : une citation comme « Durand » ne se coupe pas.

## 4.1.0 — Des entêtes pour un fichier, une table pour un conteneur (20 novembre 2026)

Deux façons nouvelles d'obtenir une table, décrites par la section H de
`docs/SQL_FRANCAIS.md` (exemples 32 à 40, tests Q20 à Q25) et rejouées par
`tests/sql_francais.rs`.

```text
soit notes une table telle que notes = <Lire>le fichier "notes_brutes.csv" avec les entêtes "id", "nom" et "note"
soit carnet une table telle que carnet = table(prénoms ; notes)
soit modes une table telle que modes = table(trajets) avec les entêtes "mode" et "élèves"
```

- **`avec les entêtes "a", "b" et "c"`** donne ses entêtes à un fichier CSV qui
  n'en a pas : la première ligne reste une ligne de données. Auparavant, elle
  était toujours prise pour des noms, et un fichier sans entêtes perdait sa
  première ligne sans rien dire. Un entête est un texte, entre guillemets,
  droits ou français.
- **`avec les entêtes de la première ligne`** dit que des entêtes qui ont l'air
  de valeurs, comme `école;2024;2025`, sont bien des entêtes.
- **La lecture obéit à l'écriture, jamais à une estimation.** Les types ne
  servent qu'au diagnostic : une première ligne lue comme des entêtes alors
  qu'elle a le type des valeurs de ses colonnes, ou l'inverse, donne un
  avertissement en orange, et la table est lue telle que l'écriture le dit.
- **`table(…)`** convertit un conteneur en table du document : des listes de
  même longueur (une colonne par liste, nommée comme sa variable), un
  dictionnaire de listes (une colonne par clé), un dictionnaire de valeurs
  (colonnes `clé` et `valeur`), une matrice ou une liste de p-uplets (entêtes
  obligatoires).
- **Le contrat de conversion** : les types viennent de la déclaration ; un
  conteneur vide donne une table vide et typée ; une valeur manquante reste
  manquante ; l'ordre est celui de l'écriture ; aucune forme n'est devinée —
  une liste de listes est refusée, avec les deux déclarations possibles.
- `avec les colonnes …` et des entêtes sans guillemets sont refusés, avec la
  forme attendue, réécrite à partir de ce qui a été saisi.
- Le manuel et trois modèles du classeur (fichier sans entêtes, table de
  listes, table d'un dictionnaire) suivent.

## 4.1.0 — La grammaire française, gelée (19 novembre 2026)

Le SQL en français suit désormais une grammaire figée, une notion par mot, que
décrit le document de référence `docs/SQL_FRANCAIS.md` : 31 exemples,
leurs données, leur SQL et leurs résultats, une variante fautive par exemple,
et des tests complémentaires. Tous sont rejoués par `tests/sql_francais.rs`.

```text
soit bilan une table telle que bilan = <Interroger>classe {
	avec Classe, élèves = effectif() et médiane = médiane(Note)
	où Externe
	regrouper par Classe dont élèves ⩾ 2
	trier par Classe
}
```

- **Les mots gelés** : `avec`, `où`, `regrouper par`, `dont`, `joindre … sur`,
  `croiser`, `trier par`, `limiter à`, `sans doublons` et `nom = expression`.
  Sans `avec`, toutes les colonnes sont gardées ; `toutes les colonnes sauf a
  et b` ferme la liste.
- **Un nom s'écrit d'abord** : `moyenne = (note1 + note2) ÷ 2`, `<Interroger>p
  = releves {`, `joindre b = releves sur …`. Un nom s'emploie dans la suite de
  la liste, y compris dans un agrégat ou un calcul par fenêtre, et dans toutes
  les clauses qui suivent ; DocDG recopie l'expression dans le SQL, qui reste
  standard. Un nom défini plus loin, ou qui reprend une colonne, est refusé.
- **Les jointures** : `joindre t sur condition`, `joindre t sur a et b`
  (`USING`), `joindre naturellement t`, `croiser m = t` (`CROSS JOIN`). Une
  jointure sans `sur` est refusée, avec renvoi à `croiser`.
- **Le tri** : `trier par Note décroissante, puis par nom, les manquantes en
  premier` ; **la limite** : `limiter à 3 lignes`, `à 1 ligne`, `aux lignes
  11 à 20`. `limiter` sans tri est averti en orange.
- **Les calculs par fenêtre** : `moyenne(Note) par Classe`, `par (a et b)`,
  `rang(Note décroissante)`, `numéro(Jour)`, `cumul(Pluie ; Jour)`,
  `moyenne_mobile(x ; 7 ; Jour)`. À ordre égal, `numéro`, `précédente` et
  `suivante` départagent par l'ordre de lecture ; `cumul` donne la même valeur
  aux ex æquo.
- **`où` se partage autour d'un calcul par fenêtre** : les conditions reliées
  par « et » qui n'en parlent pas sélectionnent les lignes avant le calcul, les
  autres après. Une condition qui mêle les deux par « ou » est refusée.
  Auparavant, tout le `où` s'appliquait après le calcul.
- **La logique à trois valeurs** : `x ∈ t["col"]` porte sur les valeurs
  présentes de la colonne, et un `x` manquant rend `∈` comme `∉` inconnus ;
  `toutes les valeurs de` et `l'une des valeurs de` ignorent les valeurs
  manquantes, et valent vrai et faux sur une colonne vide. Une colonne calculée
  par une condition est une colonne de booléens.
- **Les tests de texte sont exacts** : `commence par`, `finit par`, `contient`
  et `correspond au modèle` distinguent majuscules et accents.
- **`il existe une ligne k de t où …`** nomme la ligne, comme « il existe un
  élément x de E tel que … ».
- **Les commandes** : `<Insérer>dans t avec a, b et c {`, une ligne de valeurs
  par ligne, une place vide pour une valeur manquante ; `<Mettre à jour>t où …
  { … }`, une mise à jour sans `où` étant refusée ; `<Renommer>t["a"] en b`,
  `<Renommer>t en u` ; `<Ajouter>à t c un décimal, par défaut 0`, `<Ajouter>à t
  c = expression` ; `<Retirer>t["c"]`. Une commande fautive est annulée en
  entier : « modification annulée : … ».
- **La récurrence** s'interrompt au-delà d'un million de lignes ou de 5
  secondes, sans garder de table partielle.
- **Les anciennes formes** — `renommée`, `sélectionner les lignes où`,
  `sélectionner les groupes où`, `ordre décroissant de`, `limiter aux 3
  premières lignes`, `joindre … selon` — sont refusées avec la forme nouvelle.
- `exemples/donnees.txt`, le manuel et les modèles du classeur sont écrits dans
  la grammaire gelée.

## 4.1.0 — Interroger en français (19 novembre 2026)

Une table du document s'interroge en français, avec le vocabulaire du cours de
bases de données et l'ordre des clauses de SQL :

```text
soit bilan une table telle que bilan = <Interroger>classe {
	avec Classe, effectif() renommée élèves et médiane(Note) renommée médiane
	sélectionner les lignes où Externe
	regrouper par Classe
	sélectionner les groupes où élèves ⩾ 2
	trier par ordre croissant de Classe
}
```

- **Une liste de colonnes s'écrit comme une phrase** : `avec nom, prénom et
  (note1 + note2) ÷ 2 renommée moyenne`, `regrouper par Classe et Sexe`,
  `clé primaire station et mois`. La virgule sépare, « et » précède la
  dernière ; une condition qui contient « et » se met entre parenthèses. Le
  point-virgule reste celui des arguments, des ensembles et des intervalles.
- **Les clauses** : `avec` ou `avec les colonnes` (et `…, sans doublons`,
  `toutes les colonnes`, `toutes les colonnes de p`), `joindre`, `joindre à gauche`, `à droite`,
  `complètement`, `naturellement`, `… selon condition` ou `… selon les colonnes
  communes a et b`, `sélectionner les lignes où`, `regrouper par`, `sélectionner
  les groupes où`, `trier par ordre croissant de` / `décroissant de`, `les
  valeurs manquantes en premier`, `limiter aux n premières lignes`.
- **Le renommage se dit `renommée`**, le mot du cours (ρ), pour une colonne
  comme pour une table : `expression renommée moyenne`, `<Interroger>releves
  renommée p {`. « sous le nom » est refusé, avec la forme nouvelle.
- **Les noms donnés s'emploient comme en SQL** : une table renommée ne se
  désigne plus que par son nouveau nom ; une colonne renommée se désigne par
  son nom dans toutes les clauses qui suivent la projection, comme dans
  SQLite, et un calcul par fenêtre renommé sert même à sélectionner les
  lignes. Un nom d'agrégat ne sélectionne pas de lignes ; un nouveau nom ne
  reprend pas celui d'une colonne, majuscules comprises.
- **L'écriture de DocDG** : virgule décimale, dates `jj/mm/aaaa`, `≠ ⩽ ⩾`,
  `∈ [a ; b]`, `∈ {a ; b}`, `∈ t["col"]`, `est manquante`, variables `#seuil`.
- **Les conditions** : `commence par`, `finit par`, `contient`, `correspond au
  modèle` (`LIKE`), `il existe une ligne de t où …`, `il n'existe aucune ligne
  de t où …` (`EXISTS`), `toutes les valeurs de` et `l'une des valeurs de`
  (`ALL`, `ANY`).
- **Les expressions** : `si … alors … sinon`, `selon la valeur de x { … }`
  (`CASE`, une valeur manquante restant manquante), `a à défaut b`
  (`COALESCE`), `+` qui met des chaînes bout à bout, une date plus des jours,
  la différence de deux dates ; `entier`, `décimal`, `chaîne`, `date`
  (`CAST`) ; `racine`, `partie_entière`, `majuscules`, `minuscules`,
  `extrait`, `remplacé`, `rogné`, `position`, `jour_de_la_semaine`.
- **Les agrégats** `effectif`, `somme`, `moyenne`, `médiane`, `min`, `max`,
  `variance`, `écart_type`, `énumération`, `effectif(où condition)`,
  `effectif(x sans doublons)` ; `médiane`, `variance` et `écart_type` sont
  ceux de `<Calculer>`.
- **Les calculs par fenêtre** : un agrégat suivi de `par` (`PARTITION BY`),
  `numéro`, `rang`, `cumul`, `précédente`, `suivante`, `moyenne_mobile`, avec
  un `ordre croissant de …`.
- **Les opérations sur des tables** : `∪` (`union`), `∪ … avec les doublons`,
  `∩` (`inter`), `∖` (`privée de`), et le produit cartésien `×`, lu « croix »
  ; une opération sur des tables s'interroge comme une table.
- **Les règles de SQL**, dites en français à la ligne de la déclaration : ordre
  des clauses, nom de projection absent de sa propre projection, agrégat
  interdit dans une sélection de lignes, colonne projetée ni regroupée ni
  agrégée, colonne ambiguë à qualifier, table renommée désignée par son seul
  nouveau nom.
- **Le tri** suit l'ordre alphabétique français, accents compris.
- **Une table se définit par ses colonnes** : `soit élèves une table définie par
  { id un entier, clé primaire … }`, avec `obligatoire`, `unique`, `par
  défaut`, `à valeurs dans [0 ; 20]`, `contrainte …`, `clé étrangère vers
  parents["id"]`, `supprimée avec lui`, `mise à manquante avec lui`.
- **Les tables du document se modifient** : `<Insérer>dans t { … }` (et `en
  remplaçant` ou `en ignorant les lignes de même clé`, `<Insérer>dans t les
  lignes de u`), `<Mettre à jour>les lignes de t où … { colonne ← valeur }`,
  `<Supprimer>les lignes de t où …`, `<Supprimer>la table t`, `<Renommer>la
  colonne a de t en b`, `<Renommer>la table t en u`, `<Ajouter>à t la colonne
  c, un décimal, par défaut 0`, `<Retirer>la colonne c de t`. Chaque écriture
  vérifie les contraintes et dit laquelle est violée ; une suppression suit les
  clés étrangères en cascade. Le fichier et la base ne sont jamais écrits.
- **Une vue** (`soit v une vue telle que v = <Interroger>t { … }`) se recalcule
  chaque fois que ses tables changent ; **une table définie par récurrence**
  (`initialisation : …`, `hérédité : …`) traduit `WITH RECURSIVE`.
- **Le SQL sans objet dans un document** — transactions, `GRANT`, `REVOKE`,
  `CREATE INDEX`, `PRAGMA`, `ATTACH`, `VACUUM` — est refusé avec sa raison ;
  une écriture en SQL renvoie à la commande française.
- **La traduction** produit une requête SQLite, exécutée comme les autres : en
  lecture seule, préparée, interrompue après 5 secondes.
- `exemples/donnees.txt` interroge ses tables en français, calcule par
  fenêtres et par cas, combine des sélections, définit et modifie une table, et
  garde une vue ; une requête SQL sur la base y montre que les deux formes
  coexistent. Les tableaux et les figures
  de l'exemple sont identiques à ceux de la version SQL.
- Une apostrophe d'élision (« d'altitude », « n'est pas ») n'ouvre plus de
  chaîne dans un bloc de requête.
- Une cellule décimale s'écrit avec 15 chiffres significatifs au plus, comme
  dans un tableur : une somme vaut « 19833,92 », et non « 19833,920000000002 ».
- Le vrai signe moins des figures vaut aussi devant π, une lettre grecque, √ et
  ∞ : « −π/6 » sur les graduations trigonométriques, et non « -π/6 ».

## 4.1.0 — Les fichiers anglophones (19 novembre 2026)

Un CSV exporté par un tableur anglophone se lit sans option, comme un CSV
français ; la table s'écrit toujours à la française.

- **Booléens** : `oui`, `non`, `yes` et `no` rejoignent `vrai`, `faux`,
  `true` et `false`, en minuscules comme en majuscules. Les lettres seules
  (`Y`, `N`, `T`, `F`) restent du texte : elles sont aussi des codes.
- **Dates à l'américaine** : `07/14/2026` se lit 14 juillet 2026 quand la
  colonne le prouve — un deuxième nombre supérieur à 12 au moins une fois,
  jamais au premier. Sinon la lecture reste jour, mois, année. Une colonne
  qui mêle les deux ordres reste du texte. Les dates `2026-07-14` étaient déjà
  lues.
- **Milliers à virgule** : dans un fichier dont la virgule sépare les champs,
  `"1,234.5"` se lit 1 234,5.
- **Indicatrices** : une colonne de `0` et de `1` reste une colonne d'entiers,
  dont la somme est un effectif ; elle n'est pas convertie en booléens.

## 4.1.0 — L'écriture des nombres dans les résultats (19 novembre 2026)

L'audit de `exemples/donnees.txt` et de son PDF a relevé quatre écarts dans la
façon d'écrire un nombre juste. Ils sont corrigés pour tout document.

**« = » ou « ≈ » : la valeur décide.** L'intervalle de confiance et les tests
de Student écrivaient « x̄ = 26,74 » pour une moyenne arrondie, alors que la
moyenne d'une série écrit « x̄ ≈ 11,2118 ». La moyenne et la fréquence
observée prennent « = » quand leur écriture est exacte, « ≈ » quand elle est
arrondie. Sous un nuage ajusté, l'équation et le coefficient de corrélation
gardent le signe « = » et la légende dit qu'ils sont arrondis : « y = x + 0,95 ;
r = 0,995 (arrondis) », mais « y = −x ; r = −1 ». Le signe « ≈ » n'est pas
employé dans une figure : la police Gelasio embarquée ne le porte pas, et
toute la légende passait alors dans une police de repli.

**Le signe moins d'une figure est celui du texte.** Les graduations et les
légendes d'une figure calculée portaient un trait d'union (« -10,3 ») là où le
texte et les tableaux portent le signe moins (« −10,3 »). Toute figure calculée
passe par le même point avant d'entrer dans le document, et y prend le vrai
signe.

**Une colonne décimale s'aligne.** Un tableau dressé sur une table écrivait
« 12,45 ; 10,9 ; 8,75 » : il écrit « 12,45 ; 10,90 ; 8,75 », chaque colonne de
décimaux prenant le plus grand nombre de décimales de ses lignes dressées. Une
colonne d'entiers, une cellule vide et une colonne non arrondie (plus de six
décimales) restent telles quelles.

**Un rang s'écrit en exposant.** « 1085ᵉ » employait un caractère absent de la
police du texte, composé dans une police de repli ; le rang se compose en
exposant véritable, et le premier s'écrit « 1ʳᵉ valeur ».

**Un texte de figure ne passe plus dans la police cursive.** La police Gelasio
embarquée ne porte ni les indices (« P₁ », « u₀ », « J₀ »), ni les lettres
grecques, ni « ≈ » ou « ∩ ». Dans une figure, un texte qui en contenait était
composé tout entier dans la police de repli que Typst choisissait : Marelle, la
cursive, pour les indices — dans `algo`, `analyse`, `si` et
`statistiques-probabilites`. Un tel texte passe désormais entier dans
Libertinus Serif ; un texte que sa police couvre ne change pas.

`cargo run -p xtask` compile désormais avec `--locked`, comme le workflow
`paquets`.

## 4.1.0 — Un exemple d'analyse de données (18 novembre 2026)

**`exemples/donnees.txt`, vingt-quatrième exemple.** Six stations, un an de
relevés quotidiens : le document lit un fichier CSV de 2 190 lignes et une base
SQLite, décrit une série, choisit, regroupe et joint par des requêtes, ajuste
une droite, borne une période par des dates, puis estime et teste. Ses données
— `exemples/DONNEES/releves.csv` et `meteo.db` — sont fictives ;
`outils/ecrire_donnees_exemple.py` les écrit, toujours les mêmes.

Écrire cet exemple sur un vrai fichier a montré cinq défauts du moteur. Ils
sont corrigés pour toute série, non pour celle-là.

**Une longue série s'abrège.** La moyenne d'une colonne de 2 170 valeurs
écrivait ses 2 170 termes dans une fraction, la médiane ses 2 170 valeurs
rangées. Au-delà de douze termes, une somme s'écrit par ses trois premiers
termes et le dernier ; au-delà de quarante valeurs, une série rangée de même.
Le calcul porte toujours sur toutes les valeurs.

**Un terme négatif se met entre parenthèses.** La moyenne de `3 ; -2 ; 5`
s'écrivait `3 + -2 + 5` ; elle s'écrit `3 + (−2) + 5`. Le premier terme reste
nu.

**L'histogramme compte une série.** Il ne lisait que des bornes et des
effectifs déjà comptés. `avec les données notes` compte la série par classes
de même amplitude, leur nombre suivant la règle de Sturges ; `avec les bornes
{…} et les données notes` la compte dans les classes choisies. Une valeur hors
des bornes est refusée, avec l'étendue de la série.

**Le nuage tient les grands fichiers et les valeurs négatives.** Une ordonnée
négative sortait du cadre : l'axe se gradue désormais de part et d'autre de
zéro. Chaque point écrivait son abscisse sous l'axe, illisible au-delà d'une
douzaine : l'axe est alors gradué régulièrement. La droite d'ajustement ne
dépasse plus le cadre, et s'écrit sous la figure avec le coefficient de
corrélation : « Droite d'ajustement : y = x + 0,95 ; r = 0,995 ».

**Les barres portent les valeurs négatives.** Une barre négative n'était pas
tracée, sans un mot. Debout, elle descend sous la ligne de zéro ; couchée, elle
est refusée, et le refus dit de retirer `en disposition horizontale`.

Une figure sans valeur négative, de douze abscisses au plus et sans
ajustement sort trait pour trait comme avant. Le nuage ajusté gagne une
ligne : `statistiques-probabilites.pdf` est refait, et `donnees.pdf` le
rejoint dans `references-pdf/`, tous deux exportés par l'essai qui compose
les exemples.

**Compte des exemples.** Les essais, le manuel, le guide de démarrage, le
guide de compilation et le catalogue disent 24 exemples ; la graine est
régénérée.

## 4.1.0 — Chantier 6 : clôture (18 novembre 2026)

Dernier des six chantiers. La 4.1 fait entrer des données dans la source : un
type `table`, `<Lire>` pour un fichier CSV, Arrow ou Parquet et pour une table
de base SQLite, `<Interroger>` pour une requête, un type `date`, des valeurs
manquantes écartées et décomptées, l'export d'une table en Parquet ou en Arrow.
Les entrées des chantiers 1 à 5, plus bas, en donnent le détail.

**Le bandeau propose ce que la 4.1 apporte.** Le ruban Programmation reçoit
huit modèles : sous Déclarations, types simples, la `date` ; sous Instructions,
une catégorie **tables** — table d'un fichier, table d'une base, colonne,
cellule — et une catégorie **requêtes** — sur une base, sur les tables du
document, à paramètre. Le ruban Actions reçoit, sous `<Dresser>`, « un tableau
sur une table », qui pose la lecture de la table si le document ne l'a pas.
Les chemins `DOSSIER/fichier.csv` et `DOSSIER/base.db` sont à remplacer, comme
`DOSSIER/fichier.png` pour une image. Les essais du bandeau composent ces
modèles sur les données de `exemples/DONNEES/` et n'admettent toujours aucune
alerte.

**La première question d'un document reçoit le curseur.** À l'ouverture, le
focus rendu à la source avec un léger retard pouvait reprendre celui que la
première question venait de recevoir : il fallait cliquer dans la zone de
saisie. Ce renfort s'abstient désormais quand une question vient d'être
servie.

**La boîte à moustaches ne superpose plus ses repères.** Quand deux repères
sont confondus — un minimum égal au premier quartile —, ils partagent une
étiquette : « min = Q1 ». Quand ils sont voisins sans être égaux, leurs
étiquettes s'écartent et un trait fin les relie à leur graduation. Une boîte
dont les repères sont espacés sort trait pour trait comme avant.

**La graine des calculs couvre les documents qui lisent un fichier.** L'outil
qui l'écrit ne posait pas le dossier du document : l'exemple de statistiques et
les blocs du manuel qui lisent un fichier ou une base étaient rendus par le
repli du moteur et restaient hors de la graine. Elle est régénérée : 366 paires,
aucun repli.

**Deux compilations simultanées ne cassent plus la fabrication du Python
privé.** Une compilation `release` dans le terminal pendant que l'éditeur
vérifiait le projet échouait par « No such file or directory :
runtime.tar.gz.partiel » : les deux fabrications écrivaient le même fichier
provisoire, et la première à finir l'emportait sous la seconde. Un verrou par
cible les met désormais à la suite ; la seconde attend, puis constate que le
runtime est à jour. Chaque fichier a son nom provisoire propre et se met en
place d'un seul geste, la recette en dernier : une fabrication interrompue ne
passe jamais pour terminée, et le runtime précédent reste valide jusqu'à ce que
le nouveau soit prêt. Le script ayant changé, chaque machine refabrique son
runtime une fois.

**Version.** Les cinq caisses, le paquet macOS, le workflow `paquets` et les
noms de fichiers du guide de compilation passent à 4.1.0 ; le manuel, le guide
de démarrage et le guide de l'interface disent 4.1.

**PDF de référence.** `basique`, `algo`, `algebre`, `publication3` et
`statistiques-probabilites` sont ceux de la 4.1. Ce dernier est à réexporter
une fois : la boîte à moustaches de sa page 8 a changé.

## 4.1.0 — Chantier 5 : l'export des tables, et trois points tranchés (18 novembre 2026)

Cinquième des six chantiers de la 4.1. Une table du document sort en Parquet ou
en Arrow par le ruban Fichier. Les trois points laissés à décider au chantier 4
sont tranchés et mis en œuvre.

**Une table s'exporte.** Le ruban **Fichier** reçoit un groupe **Tables** : une
pastille par table du document, avec son nombre de lignes. Un clic rejoue le
document, puis ouvre l'enregistrement de cette table ; l'extension choisit le
format, `.parquet` par défaut ou `.arrow`. Le chemin du dernier fichier écrit
s'affiche sous les pastilles, une erreur en rouge. Les cinq types d'une table
sortent tels quels — entier et flottant sur 64 bits, texte UTF-8, booléen, date
au jour près — et une valeur manquante sort nulle. Le Parquet est compressé en
Snappy ; l'Arrow est au format de fichier Arrow (Feather), sans compression.

**Une table exportée puis relue est la même table.** Cinq tables — CSV aux cinq
types, colonne mêlée, table d'une base, résultat de requête, résultat sans
ligne — sont écrites dans les deux formats, relues par `<Lire>` et comparées :
même résumé, mêmes cellules. Polars 2.1 et pandas 3.1 relisent les dix fichiers
avec les types attendus et les mêmes valeurs (`outils/relire_tables_exportees.py`).

**Un paramètre reçoit une variable du document.** Dans une requête, `:seuil`
prend la valeur de la variable `seuil` — nombre, chaîne, booléen ou date. La
valeur est liée à la requête préparée, jamais recopiée dans son texte ; elle
entre dans la clé du cache. Un paramètre sans variable, une liste pour valeur,
les formes `?`, `?1` et `@nom` sont refusés, chacun avec son message.

**Le tableau des messages d'erreur du manuel dit vrai.** Une ligne sur cinq
rendait le message annoncé. Le moteur est relevé là où il se taisait ou
répondait « commande non prise en charge », et le manuel imprime désormais les
messages du moteur :

- `<Placer>le point A`, A non posé : « le point A n'est pas déclaré — posez-le
  par `<Soit>A(x ; y) un point`, ou placez-le par `<Placer>un point A(x ; y)` » ;
- `<Représenter>graphiquement la fonction g`, g non posée : « la fonction g
  n'est pas déclarée — posez-la par `<Soit>g une fonction définie par g(x) = …` » ;
- une longueur sans unité hors d'un repère — `de côté 5`, `de rayon 3`,
  `AB = 5`, `d'arête 3` — est refusée : « longueur sans unité : écrivez
  « de côté 5 cm » ou « de côté 50 mm » — l'unité est obligatoire hors d'un
  repère ». Le manuel l'exigeait à quatre endroits ; le moteur traçait la
  figure en centimètres sans rien dire ;
- un bloc jamais refermé est dit de même par la voie de référence.

Un essai relit le tableau dans le manuel et rejoue chaque ligne par les deux
voies : le manuel et le moteur ne peuvent plus diverger sans qu'il échoue.

**« Ligne » partout où l'on comptait des « rangées ».** Pour la ligne d'un
tableau, d'une grille et d'une matrice, le manuel, quatre exemples, le guide et
onze messages du moteur disent « ligne », comme le fait l'enseignement
supérieur pour une matrice et la typographie pour un tableau. Le mot-clé
`<Afficher>une rangée` — des cadres côte à côte — est inchangé : les documents
publiés l'emploient.

**Un essai de l'application rétabli.** La suite entière de l'application, qui
n'avait pas été rejouée aux chantiers 2 à 4, échouait sur un cas depuis le
chantier 2 : la variance d'une série d'effectif total nul, que la 4.0 imprimait
« NaN » et que la 4.1 refuse. Le cas quitte la liste des sources acceptées et
reçoit son propre essai de refus.

**Le Python privé se fabrique aussi là où Python n'a pas ses autorités de
certification.** Sur macOS, le Python de python.org n'en a aucune tant que son
« Install Certificates.command » n'a pas été lancé : le téléchargement du
Python autonome échouait (`CERTIFICATE_VERIFY_FAILED`), la compilation de
publication s'arrêtait, et les essais qui calculent avec NumPy échouaient sur
« No module named 'numpy' ». `outils/fabriquer_runtime.py` reprend désormais le
téléchargement avec les autorités du système (`/etc/ssl/cert.pem` sur macOS),
puis celles de `certifi` s'il est installé. La vérification TLS n'est jamais
désactivée ; `DOCDG_CA_BUNDLE` et `SSL_CERT_FILE` gardent la priorité. Le script
ayant changé, chaque machine refabrique son runtime une fois.

**Fichiers.** Nouveaux : `transpiler/src/donnees/ecriture.rs`,
`transpiler/tests/export_tables.rs`, `transpiler/tests/messages_du_manuel.rs`,
`outils/relire_tables_exportees.py`. Modifiés : `outils/fabriquer_runtime.py`,
`transpiler/src/lib.rs`,
`natif.rs`, `natif_figures.rs`, `document.rs`, `donnees/{mod,base,lecture}.rs`,
`langage/{conteneurs,superieur}.rs`, `layout/{rendu,structures}.rs`,
`maths/{geometrie,trace}.rs`, `transpiler/tests/requetes.rs`,
`app/src/{main,moteur,fichier,vues,qualification_pedagogie_08}.rs`,
`README.md`, `GUIDE_UTILISATEUR.md`, `docs/INTERFACE.md`, `docs/AUDIT_4_1.md`,
`exemples/{basique,algo,algebre,publication3}.txt`.

## 4.1.0 — Chantier 4 : `<Interroger>` et les bases SQLite (18 novembre 2026)

Quatrième des six chantiers de la 4.1. Une base SQLite entre dans le document :
`<Lire>` en charge une table, `<Interroger>` range dans une table le résultat
d'une requête. La requête garde la syntaxe de SQL ; elle ne fait que lire.

**`<Lire>` charge une table d'une base.** `soit clients une table telle que
clients = <Lire>la table clients de la base "magasin.db"` : la base (`.db`,
`.sqlite`, `.sqlite3`) se range à côté du document, comme un CSV. Une vue se lit
comme une table ; un nom qui porte une espace s'écrit entre guillemets. Une
table absente est refusée avec la liste des tables de la base ; `<Lire>le
fichier "magasin.db"` est refusé avec la forme attendue.

**`<Interroger>` remplit une table par une requête.** `soit ventes une table
telle que ventes = <Interroger>la base "magasin.db" { SELECT … }`, sur une ligne
ou sur plusieurs. La requête est confiée telle quelle à SQLite 3.54 : mots-clés
de SQL, point décimal, chaînes entre apostrophes, commentaires. Le résultat
s'emploie comme toute table : colonnes, cellules, tableau dressé, diagrammes,
indicateurs, intervalles et tests.

**Les tables du document s'interrogent.** Une requête voit sous leur nom les
tables déjà déclarées — CSV, Arrow, Parquet, résultat d'une autre requête — et
les joint à celles de la base. Sans base : `<Interroger>les tables { SELECT … }`.
Les booléens et les dates d'une table font l'aller et le retour. Un nom qui
désigne à la fois une table de la base et une autre table du document est
refusé ; la table lue dans cette même base ne l'est pas.

**La requête ne fait que lire.** La base est chargée en mémoire à partir de ses
octets, en lecture seule : son fichier n'est jamais ouvert en écriture, aucun
journal n'est créé à côté de lui. Un autorisateur n'admet que la lecture :
`INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ATTACH`, `PRAGMA`, `VACUUM`
sont refusés. Une requête porte une seule instruction, sans paramètre. Elle est
interrompue après 5 secondes ; son résultat tient en un million de lignes.

**Chaque colonne du résultat reçoit le type de ses valeurs** : entiers,
décimaux, chaînes ; dates quand tous les textes sont de la forme `2026-07-14` ;
booléens pour les 0 et 1 d'une colonne déclarée `BOOLEAN` ; `NULL` devient une
valeur manquante. Les données binaires et les valeurs infinies sont refusées,
la colonne nommée ; deux colonnes de même nom aussi, avec le remède (`AS`).

**Toute faute est dite.** Une faute de SQL rend le message de SQLite, puis sa
ligne dans la requête et le texte de cette ligne ; une table inconnue, la liste
des tables à lire ; une accolade oubliée, un texte après l'accolade, une requête
vide, `<Interroger>` hors d'une déclaration de table ou vers un autre type : un
message chacun. Le document continue après la faute.

**Le résultat suit ses sources.** Il est gardé sous l'empreinte de la base, de
la requête et des tables qu'elle nomme : la requête n'est rejouée que si l'une
d'elles change. Un refus est gardé de même — une requête interrompue ne fige
pas l'aperçu à chaque frappe.

**Une base en journal d'écriture (WAL) se lit.** Fermée, elle est chargée ;
ouverte par un autre logiciel, journal non vide, elle est refusée avec la
marche à suivre, plutôt que lue sans ses dernières écritures.

**« Ligne » remplace « rangée »** dans tout ce que le chantier 3 a livré :
`avec les 20 premières lignes de classe`, « table de 5 lignes », les messages,
le manuel. « Rangée » ne disait pas s'il s'agissait de lignes ou de colonnes.

**`rusqlite` passe de 0.31 à 0.43** pour tout l'espace de travail (SQLite 3.54.1
embarqué). Le corpus y gagne la désérialisation sûre : le seul bloc `unsafe` de
`corpus/src/scellement.rs` disparaît. La base embarquée du corpus, descellée,
est identique octet pour octet à celle de la 4.0.

**Vérification.** 75 bancs, 1 490 essais, aucun échec. `tests/requetes.rs` : neuf
essais par les deux voies, dont un banc de conformité de 32 requêtes — toutes
les instructions du lycée et du premier cycle — comparées cellule à cellule aux
résultats du SQLite de Python. 186 blocs du manuel rendus ;
`exemples/statistiques-probabilites.txt` gagne une section lue dans
`exemples/DONNEES/magasin.db`.

**Fichiers.** Nouveaux : `transpiler/src/donnees/base.rs`,
`transpiler/tests/requetes.rs`, `transpiler/tests/donnees/magasin.db`,
`banc_requetes.txt` et `remises.csv`, `exemples/DONNEES/magasin.db` et
`remises.csv`, `outils/ecrire_base_essai.py`, `outils/ecrire_banc_requetes.py`.
Modifiés : `transpiler/src/donnees/{mod,lecture,colonnes,date}.rs`,
`transpiler/src/langage/{conteneurs,superieur,commandes}.rs`,
`corpus/src/{scellement,edition,journal,lib}.rs`, `corpus/build.rs`, les deux
`Cargo.toml`, `README.md`, `CLUF.md`, `docs/AUDIT_4_1.md`.

## 4.1.0 — Chantier 3 : la table et `<Lire>` (18 novembre 2026)

Troisième des six chantiers de la 4.1. Un fichier de données entre dans le
document : `<Lire>` le charge dans une **table**, stockée au format Apache
Arrow, dont les colonnes s'emploient dans les actions existantes.

**`<Lire>` charge un fichier dans une table.** `soit classe une table telle que
classe = <Lire>le fichier "classe.csv"` : un CSV, un fichier Arrow (`.arrow`,
`.feather`, `.ipc`) ou Parquet (`.parquet`). Le fichier se range à côté du
document ou dans un de ses sous-dossiers, comme une image, et il est relu dès
qu'il change. `<Lire>` n'apparaît que dans la déclaration d'une table ; employé
seul, il est refusé avec la forme attendue.

**Le CSV se lit tel qu'un tableur français l'exporte.** Séparateur reconnu
— point-virgule, tabulation ou virgule —, virgule décimale, milliers séparés
par une espace, encodage UTF-8, Windows-1252 ou UTF-16. Chaque colonne reçoit
le type de ses cellules : entiers, décimaux, dates, booléens, chaînes. Un code
à zéro initial, `01000`, reste une chaîne.

**Polars et pandas écrivent, DocDG relit.** Les fichiers Arrow et Parquet de
Polars (`write_ipc`, `write_parquet`) et de pandas (`to_feather`, `to_parquet`)
sont relus avec leurs types, quelle que soit leur compression : zstd, snappy,
lz4, gzip, brotli. Entiers de toute largeur, décimaux simples ou doubles,
catégories, dates et horodatages à minuit sont ramenés aux types de DocDG ; une
colonne de listes est refusée, et nommée.

**Une colonne est une série.** `classe["Note"]` se nomme dans les sept
indicateurs, les intervalles de confiance, les tests et les diagrammes. Une
table de deux colonnes donne ses paires aux barres et au camembert, ses points
au nuage. `classe["Élève" ; 2]` lit une cellule, par sa colonne puis son rang ;
`longueur(classe)` compte les lignes ; `#classe` résume la table.

**Les valeurs manquantes sont écartées, et leur nombre est dit.** Une cellule
vide, `NA`, `NaN`, une valeur nulle d'Arrow : la réponse d'un calcul se termine
par « Une valeur manquante est écartée : le calcul porte sur 4 valeurs. », un
diagramme le note sous sa figure. Pour deux séries, la ligne est écartée dès
qu'une de ses valeurs manque. Ce qui ne peut pas le dire le refuse : `somme`,
`min`, `max`, une boucle, un calcul sur une cellule manquante.

**Un tableau se dresse sur une table** : `<Dresser>un tableau avec les données
classe`, ou `avec les 20 premières lignes de classe`. Le tableau se coupe
d'une page à l'autre et répète son entête ; le texte d'une cellule reste du
texte, quoi qu'il contienne.

**Le type `date`** se déclare — `14/07/2026`, `2026-07-14`, `14 juillet 2026` —,
se compare dans une condition, se trie, se parcourt, et s'affiche à la
française.

**Toute faute est dite, à sa ligne** : fichier introuvable, extension inconnue,
chemin qui sort du dossier du document, ligne plus courte que l'entête,
colonne absente — avec la liste des colonnes —, colonne de chaînes employée
comme série. Une colonne où une cellule n'est pas un nombre dit la ligne du
fichier : « ligne 14 du fichier : « abs » n'est pas un nombre ».

**Reporté au chantier 4 : la table d'une base.** `<Lire>la table clients de la
base "magasin.db"` demande de charger la base en mémoire à partir de ses
octets ; `rusqlite` ne le permet sans code `unsafe` que dans sa version
courante, dont la montée ouvre le chantier 4. La lecture d'une table de base y
sera livrée avec `<Interroger>`.

**Dépendances.** Le transpileur prend `arrow-array`, `arrow-schema`,
`arrow-cast`, `arrow-select`, `arrow-ipc`, `parquet` — sans ses fonctions par
défaut — et `bytes` : 33 caisses de plus au verrou, sous licences Apache 2.0,
MIT ou BSD. Le CLUF les nomme.

**Corrigé au passage.** `cargo test -p docdg-transpiler`, sans la fonction
`reference-historique`, ne compilait pas : le banc `langue_du_superieur`
n'était pas déclaré avec sa fonction requise, et celui du chantier 2,
`series_statistiques`, ne l'était pas non plus. Les deux le sont.

Le manuel compte 180 blocs vérifiés, contre 174. Deux bancs portent le
chantier : `tests/donnees.rs`, douze essais joués par les deux voies de rendu,
et les essais unitaires du module `donnees`.

## 4.1.0 — Chantier 2 : les séries nommées (18 novembre 2026)

Deuxième des six chantiers de la 4.1. Toute action statistique lit désormais sa
série par un lecteur unique, en valeurs typées : c'est par lui qu'une colonne de
table entrera au chantier 3. Les onze défauts relevés au chantier 1 sont
corrigés, et quatre autres trouvés en chemin.

**Une liste déclarée se nomme à la place de ses valeurs.** `<Calculer>la moyenne
de la série notes`, et de même la médiane, l'étendue, les quartiles, la
variance, l'écart type, la covariance, les intervalles de confiance et les
tests. Le nom peut être une expression de liste — `trier(notes)`,
`notes[0 à 2]` —, un dictionnaire donne ses valeurs, et une série pondérée
nomme ses valeurs comme ses effectifs.

**Chaque valeur d'une série est une expression.** `la série 1/3 ; 2/3` était lue
comme quatre nombres, 1 ; 3 ; 2 ; 3 : elle vaut désormais ses deux fractions.
Une racine, une variable déclarée, un calcul y sont admis.

**La médiane, les quartiles et l'étendue d'une série pondérée sont justes.** Les
valeurs et les effectifs étaient lus comme une seule série de six nombres : la
médiane de `8 ; 12 ; 15` d'effectifs `2 ; 5 ; 3` rendait 6,5 au lieu de 12, les
quartiles 3 et 12 au lieu de 12 et 15, l'étendue 13 au lieu de 7. La réponse
pose les effectifs cumulés croissants ; la médiane et les quartiles demandent
des effectifs entiers.

**Une valeur arrondie n'est plus annoncée par un signe égal.** La moyenne de
`16 ; 0 ; 0` s'écrit `16/3 ≈ 5,3333`, et non `= 5,3333` ; la variance et la
covariance suivent la même règle.

**Les données d'un diagramme sont un dictionnaire.** `{Marche: 5 ; Bus: 3}`
traçait une seule barre de hauteur 53 ; le point-virgule sépare désormais les
entrées, comme partout, et la barre `|` reste lue. Un dictionnaire déclaré sur
une ligne, ou portant deux entrées sur une ligne, est lu : le diagramme prend
ses données dans le conteneur typé, et non plus dans le texte de la déclaration.

**Un nuage se trace sur deux listes** : `avec les abscisses jours et les
ordonnées ventes`. La boîte à moustaches et l'histogramme lisent aussi des
listes déclarées ; les bornes et les effectifs d'un histogramme se donnent dans
l'ordre que l'on veut.

**Une option se dit avant ou après les données** : `… avec les données {…} et
en disposition horizontale`, `… et avec ajustement`, étaient refusés.

**Toute faute est dite, à sa ligne.** `la série 12, 15` était lue comme deux
valeurs sans rien dire : le message demande le point-virgule et écrit la forme
attendue. Un type de diagramme inconnu traçait des barres : il est refusé, et le
refus nomme les cinq types. Une série inconnue, une liste de textes, des
effectifs en nombre différent des valeurs, des séries de covariance inégales,
un histogramme dont bornes et effectifs ne s'accordent pas, un camembert de
total nul : chacun a son message, là où le moteur répondait « commande non prise
en charge » ou traçait une figure fausse.

**La légende d'un camembert arrondit ses parts au dixième** : « 37,3 % », et non
« 37,3494 % ».

**Ce qui change pour un document existant.** Une série suivie d'un texte que le
moteur ignorait — `la série 12 ; 15 ; 9 arrondie au dixième` — est maintenant
refusée, avec son message.

**Les valeurs manquantes sont reportées au chantier 3.** Une liste docdg ne peut
pas en contenir : elles n'ont de source qu'avec `<Lire>`. Leur décompte sera
livré avec la table, plutôt qu'un code sans emploi dès ce chantier.

Le manuel compte 174 blocs vérifiés, contre 169. Un banc neuf,
`tests/series_statistiques.rs`, joue douze essais par les deux voies de rendu.

## 4.1.0 — Chantier 1 : le manuel des statistiques (17 novembre 2026)

Premier des six chantiers de la 4.1, dont l'objet est de faire entrer des
données — fichiers, bases — dans un document. Le plan, les décisions et les
mesures sont dans [docs/AUDIT_4_1.md](docs/AUDIT_4_1.md). Ce chantier ne touche
pas au moteur : il remet le manuel en accord avec lui.

**Le chapitre des statistiques dit ce que le moteur lit.** Il décrivait une
syntaxe abandonnée, `TYPE données:DONNÉES`, que ni les exemples ni le bandeau
n'employaient ; la forme nommée `données:sondage` et le mot `horizontal`
n'étaient pas lus. La syntaxe est celle de la prose : `<Représenter>graphiquement
une statistique en barres avec les données {…}`, le type précédé de `en`, les
données fermant la phrase, les options `en disposition horizontale` et `avec
ajustement` placées avant elles. Un tableau donne les cinq types et la forme de
leurs données.

**Les indicateurs d'une série entrent au manuel.** Moyenne, médiane, étendue,
quartiles, variance, écart type et covariance étaient calculés par le moteur et
employés par les exemples sans y être décrits. Leurs exemples sont rendus par
`tests/readme.rs`, comme tout bloc du manuel : le manuel compte 169 blocs
vérifiés, contre 166.

**« Table de données » ne désigne plus un dictionnaire.** Le mot `table` est
réservé au conteneur que la 4.1 introduit ; le manuel dit « dictionnaire » ou
« liste » là où il s'agit d'eux.

**Un message d'erreur qui n'existait pas est retiré du manuel**, celui de la
virgule dans une liste numérique. Le moteur lit `12, 15` comme deux valeurs et
`12,15` comme une seule, sans rien dire : ce défaut et dix autres, relevés en
essayant chaque forme, sont consignés dans l'audit et ouvrent le chantier 2.

## 4.0.0 — Confirmation de fermeture et cache unique (16 novembre 2026)

**Fermer la fenêtre demande de nouveau confirmation.** La question s'était
perdue au fil des versions. La croix écrit ce qui restait à enregistrer, puis
ouvre « Quitter DocDG ? » dans la fenêtre même, sans dialogue du système :
« Quitter » ou Entrée ferme, « Annuler », Échap ou un clic à côté revient au
document, et une seconde croix ferme sans attendre. Tant que la question est
posée, la source ne reçoit aucune frappe. Le panneau avertit de ce qui serait
perdu, et de cela seulement : un document qui n'a jamais reçu de fichier —
le bouton devient « Quitter sans enregistrer » — ou un enregistrement
automatique qui a échoué. Sous macOS, ⌘Q quitte toujours sans question.

**Le cache de réouverture n'a plus qu'un emplacement.** Le Typst d'un document
était écrit à côté de lui (`cours.typ`), ses empreintes et ses ressources dans
le dossier de données de l'utilisateur : deux endroits pour un seul cache, et
le fichier voisin ne servait à rien sans l'autre moitié. Tout est maintenant
dans le cache privé (`DocDG/cache-typst` du dossier de données) ; DocDG n'écrit
plus rien à côté des documents, et un `.typ` personnel n'est ni lu ni touché.
Le cache ne garde que les 256 documents les plus récemment composés ; il
grandissait sans limite.

Les fichiers `.typ` déjà écrits à côté de vos documents par les moutures
précédentes ne sont plus lus ni modifiés. Ils commencent par la ligne
« // Cache DocDG généré automatiquement » et peuvent être supprimés.

## 4.0.0 — Ouverture d'un document et lecture des formules (16 novembre 2026)

Deux écarts de vitesse avec la mouture parallèle de la 4.0, mesurés puis
comblés ; le second est poussé plus loin qu'elle. Le détail des mesures est
dans [docs/AUDIT_FINAL_4_0.md](docs/AUDIT_FINAL_4_0.md), section 6.

**La lecture des formules.** À chaque position d'une formule, le lecteur
cherchait chaque nom de fonction connu dans tout le reste de la formule, pour
ne retenir que l'appel placé là. Il ne lit plus que l'appel qui commence à la
position courante : même résultat, sans le parcours. Le premier rendu d'un
document chargé en formules en est deux à trois fois plus court — moteur à
froid, `demonstration` passe de 90 à 30 ms, `math` de 40 à 15 ms, `mathlang`
de 21 à 8 ms. Le rendu à chaud et la frappe ne changent pas. Correctif repris de la
mouture parallèle.

**L'ouverture d'un document.**

- Un document rouvert dont le cache est valide est composé d'un seul tenant :
  la première page n'est plus esquissée avant lui, ce qui ajoutait une
  composition et un affichage pour un document prêt l'instant d'après. Au-delà
  de 256 Kio de texte Typst — une quarantaine de pages denses —, la première
  page reste montrée d'abord.
- L'ouverture est un seul travail de fond — lecture du cache, première page
  s'il y a lieu, document entier — qui ne repasse plus par l'interface entre
  ses étapes. Il part dès que le fichier est lu, au lancement comme par
  « Ouvrir » : il s'exécute pendant que la fenêtre se crée et que la source se
  met en page, au lieu d'attendre son tour derrière elles.
- À conditions égales (deux cœurs, rendu logiciel), le voyant Document de
  `demonstration` rouvert passe de 750–790 ms à 460–490 ms, là où la mouture
  parallèle affiche 590–735 ms ; à la première ouverture, de 1,3 s pour elle à
  0,8 s. Ces durées ne valent que par comparaison : sur une machine de
  bureau, elles sont plusieurs fois plus courtes.

## 4.0.0 — Audit final avant publication (16 novembre 2026)

Le détail est dans [docs/AUDIT_FINAL_4_0.md](docs/AUDIT_FINAL_4_0.md).

**Windows.** L'application ne se compilait plus sous Windows : le banc
`docdg --mesure` appelait `getrusage`, que ce système n'a pas. La mémoire de
crête se lit maintenant par l'appel propre à chaque système. Le cache de
calcul, qui cherchait `HOME`, n'était jamais écrit sous Windows : il va dans
le dossier de cache de l'utilisateur sur les trois systèmes.

**Le document de l'utilisateur.**

- Fermer la fenêtre, ouvrir un autre document, « Nouveau » et « Enregistrer
  sous » écrivent d'abord la frappe encore en attente : elle était perdue si
  le geste suivait la frappe de moins de 900 ms.
- L'enregistrement remplace le fichier d'un seul geste, et deux écritures ne
  peuvent plus se croiser : un disque plein ou une coupure laisse la version
  précédente intacte.
- Un fichier enregistré avec une marque d'ordre des octets (Bloc-notes de
  Windows) perdait son bloc `document { }`, imprimé comme du texte. La marque
  est retirée ; l'UTF-16 et l'ANSI de Windows sont lus, au lieu d'un refus
  muet ; les fins de ligne de Windows sont normalisées. Un fichier illisible
  est signalé.
- Une source aux accents décomposés (copier-coller depuis un PDF) n'était plus
  comprise — « définie » cessait d'être reconnu. Le moteur lit la forme
  canonique.

**Robustesse.**

- En compilation de développement, trente à quarante cadres imbriqués, ou
  cinquante exposants emboîtés, faisaient déborder la pile et fermaient
  l'application avant que le garde-fou des soixante-quatre niveaux ne joue.
  L'interprétation des structures et la lecture des formules tiennent
  maintenant sur une pile extensible, comme la récursion des fonctions, quel
  que soit le fil d'exécution.
- Une formule aux parenthèses imbriquées par centaines occupait le moteur
  pendant des minutes avant d'être refusée ; elle l'est d'emblée.
- Une boucle `tant que` sans fin était arrêtée après 2 000 tours sans rien
  dire, et la suite du document se calculait sur une valeur fausse. Elle
  reçoit le même avis que la boucle `pour`.
- `<Convertir>` refuse une température inférieure au zéro absolu, au lieu
  d'écrire un nombre négatif de kelvins.

**Les réglages du document.** Une marge, une taille ou un interligne négatifs
remplaçaient tout l'aperçu par « invariant documentaire : TailleNonValide ».
Chaque réglage est contrôlé à sa lecture et refusé à sa ligne, le document
restant composé : orientation (`portrait` ou `paysage`), marges, espacements,
taille, interligne, tabulation, hauteur, décalage, précision (de −1 à 15),
numérotation, et le niveau, dont une faute de frappe changeait sans le dire
ce que le corpus admet ou démontre. La largeur d'une piste de grille ou de
tableau doit être strictement positive.

**Les messages.** Les refus qui parlaient la langue du chantier (« trajet
historique entier », « compatibilité non qualifiée », « hors couverture
native ») disent ce qu'il faut écrire. Les erreurs du modèle de document ont
une phrase en français, et une expression vide ou illisible passée au calcul
formel n'affiche plus l'erreur brute de Python.

**L'intitulé d'un énoncé.** « Théorème 2 (Central limite) », « Théorème 1
(Spectral) », « Propriété 1 (Colligatives) » : le genre n'est plus retiré du
titre que devant un complément de nom — « Théorème de Pythagore » donne
toujours « (Pythagore) », « Théorème spectral » reste entier.

**Le corpus.** Les 76 énoncés du parcours de sciences de l'ingénieur étaient
des intitulés de programme sans phrase, tous classés « propriété », et
portaient, comme leurs 26 démonstrations, des notes de travail (« à relire
avant diffusion », « version de travail »). Ils sont rédigés, classés par
genre et par domaine ; les démonstrations sont relues et corrigées (variable
de Laplace, « la analyse spectrale », matrices diagonales mal désignées,
renvois à un document absent, marques de Markdown) ; cinq sont rattachées à
l'énoncé qu'elles démontrent. Les totaux ne changent pas : 1 606 énoncés,
602 démonstrations. Les catalogues sont régénérés.

**Empaquetage et documentation.** Le paquet macOS annonçait la version 3.4.0 ;
`Info.plist` porte la 4.0 et un test l'y tient. `docs/COMPILER.md`,
`catalogues/README.md`, `app/LISEZ-MOI.md`, `docs/REGLES-CORPUS.md` et le
README ne renvoient plus à des scripts ou à des fichiers absents ; le CLUF
décrit ce que l'application écrit réellement sur la machine. Le code est
formaté par `cargo fmt`.

## 4.0.0 — Fermeture automatique et langue du supérieur (15 novembre 2026)

**L'éditeur referme ce qu'il ouvre.** `(`, `[` et `{` posent leur fermant et
laissent le curseur entre les deux ; la frappe du fermant déjà présent passe
par-dessus ; le retour arrière entre une paire vide efface les deux ; Entrée
entre `{` et `}` ouvre le bloc sur une ligne indentée ; une sélection est
entourée. Les intervalles ouverts à la française restent saisissables tels
quels : `]a ; b[` et `[a ; b[`.

**Les seize points laissés en suspens par l'audit sont tranchés**, chacun pour
la forme que l'enseignant du supérieur écrit au tableau. Une ancienne écriture
n'est jamais lue de travers : elle donne, à sa ligne, la forme attendue.

- **Soient.** La balise `<Soit>` reste invariable dans la source ; la phrase
  imprimée s'accorde — « Soient A et B deux points de coordonnées
  respectives… », « Soient f et g deux fonctions définies par… ».
- **Homogénéité.** La relation s'écrit comme au tableau : produit par
  juxtaposition (`E = m c^2`, `E = mc²`), par `×` ou par `*` ; lettres
  grecques telles quelles ou par leur nom (`σ` ou `sigma`, `ℏ` ou `hbar`) ;
  `π` est un nombre ; les décimaux et les exposants en chef sont lus.
- **Tolérances.** « avec une tolérance relative de 10^(-8) et une tolérance
  absolue de 10^(-10) » remplace `rtol = 1e-8, atol = 1e-10`.
- **Surfaces et lignes de niveau.** `z = xy`, `z = 2xy`, `z = cos(x) cos(y)`
  sont lus comme dans un système différentiel.
- **Classes.** Les membres se déclarent comme partout : `abscisse ∈ ℝ`,
  `titulaire une chaîne de caractères`, `gauche un Arbre` ; une méthode est
  une fonction — `soit translaté : ℝ² → un Point, (dx, dy) ↦ …`, ou, sans
  argument, `soit norme une fonction à valeurs dans ℝ définie par
  norme() = …`. L'écriture de la 3.9 (`abscisse: un réel`,
  `soit norme(): un réel = …`) reste du texte.
- **Verbes.** Une constante se donne (`<Donner>la constante de Planck`), un
  test s'effectue (`<Effectuer>le test de Student …`) ; on calcule *une*
  primitive (`<Calculer>une primitive de w`).
- **Un mot par notion**, à côté de son symbole : `normale(0 ; 1)`,
  `cardinal(A)`, `argsh`, `argch`, `argth`, `|x|` ou `valeur absolue(x)`,
  `non P`, `x appartient à E` et `x appartenant à E`, `non parallèle`,
  `différent de`, `sur 2 colonnes`. `!=`, `<=` et `>=` restent : ce sont les
  saisies au clavier de ≠, ⩽ et ⩾.
- **Rendus.** `milieu(A; B)` donne « milieu de [AB] » ; `cos(x)^2` ne porte
  plus de blanc ; une intégrale au dénominateur reste entière ; les matrices
  sont entre parenthèses, ℙ, 𝔼, Var et le d de la différentielle sont droits
  dans les résultats comme dans la notation ; « L'original de F » et
  ℒ⁻¹{F} ; un résultat numérique porte les chiffres significatifs de ses
  données.
- **Exemples.** Plus de LaTeX dans `publication3` et `algo` ; exposants
  composés entre parenthèses (`10^(-3)`, `Fe^(2+)`).

Trois défauts corrigés en chemin : `argsh(x)` s'affichait mais se calculait
de travers ; un résultat en argsh ne pouvait pas s'afficher ; `cardinal(A)`,
documenté, sortait en lettres italiques.

## 4.0.0 — Version hybride : ouverture, frappe et diagnostics (15 novembre 2026)

Réunion de deux lignées de la 4.0 : la reconnaissance stricte de la prose,
le cache `.typ` voisin, l'aperçu tolérant et l'annulation par document d'un
côté ; l'ouverture, la frappe et deux diagnostics de l'autre.

- Les polices du système ne sont plus lues à chaque lancement : elles ne le
  sont que lorsqu'un document nomme une police que DocDG n'embarque pas.
- À la réouverture, la première page est de nouveau montrée d'abord ; le
  document repris du cache suit, sans que le moteur soit exécuté sur lui.
- Le délai avant recomposition, fixé à 110 ms après la dernière frappe, suit
  le coût de la dernière composition, entre 30 et 110 ms.
- `DOCDG_PROFIL=1` écrit la chronologie du lancement, étape par étape ;
  `docdg --mesure` commence par le coût de chaque étape du lancement.
- Une déclaration complète terminée par un point (`soit n ∈ ℕ tel que
  n = 7.`) est signalée à sa ligne, avec l'invitation à retirer le point.
- Un bloc dont l'accolade fermante manque est signalé à sa ligne d'ouverture,
  pour une instruction (`pour … {`) comme pour une action (`<Afficher>un
  cadre {`) ; son contenu reste lisible.
- Le message d'une réaffectation refusée cite la ligne avec sa flèche
  (`n ← n + 1`). Une division par zéro dans `<Calculer>` le dit en français.
- Les fichiers Rust ne portent plus de commentaires ; le code mort signalé à
  la compilation est retiré.

## 4.0.0 — Reconnaissance algorithmique et prose (15 novembre 2026)

- Une tentative de déclaration ou de contrôle mal formée est affichée comme
  du texte, sans avertissement et sans exécuter une partie de l'instruction.
  Le premier mot en minuscule ne suffit plus à déclencher l'interpréteur.
- L'utilisation d'un nom sans déclaration valide est signalée à son emplacement ;
  le message rappelle l'absence possible de déclaration ou une syntaxe non conforme.
  Les symboles mathématiques entre dollars restent de la notation libre.
- La reconnaissance conserve les contrôles de valeur et de calcul des instructions
  conformes, ainsi que la poursuite de l'aperçu après une erreur locale.
- L'annulation d'une composition appartient à son instance de DocDG : deux
  instances, ou deux tests parallèles, ne peuvent plus s'annuler mutuellement.
- Le cache Typst voisin et les diagnostics locaux de la livraison précédente
  sont conservés. Le guide et le contrat de typage décrivent le nouveau comportement.

## 4.0.0 — Réouverture et diagnostics locaux (15 novembre 2026)

- Cache Typst voisin du source, avec validation des empreintes et préservation
  des fichiers Typst personnels ; repli sur le cache privé si nécessaire.
- Lecture du cache avant l'esquisse et la composition par chapitres. Les
  documents assemblés conservent leur émission complète pour la réouverture.
- Une émission unique suffit si la composition par chapitres est refusée.
  Les compositions périmées en attente sont écartées avant leur exécution.
- Les ressources de polices documentaires sont désormais reprises par le cache.
- Recherche d'accolade hors des formules sans allocation de chaîne temporaire ;
  calcul SHA-256 sans recopier intégralement le contenu à contrôler.
- Aperçu tolérant après un refus : diagnostic dans la zone concernée et poursuite
  des unités valides. Les contrôles stricts restent disponibles pour qualification.
- Aperçu de secours lisible en cas d'échec de composition ; suppression du
  bandeau rouge documentaire au-dessus des pages. Les résultats provisoires ne
  deviennent pas des caches valides.

## 4.0.0 — Audit de la Release Candidate 3 : exactitude des formules, prose des exemples (12 novembre 2026)

**Une fraction garde son dénominateur entier.** `(PP(B sachant A) PP(A))/PP(B)`
composait ℙ seul sous la barre et « (B) » dehors ; `lambda^k / factorielle(k)`
donnait (λᵏ/k)!. Un appel, une norme, une valeur absolue, une factorielle sont
désormais des atomes entiers des deux côtés de la barre, et un nom collé à sa
parenthèse est une application : `1/f(x)`, `u(n+1)/u(n)`, `n!/(k!(n−k)!)`.
Les frontières « courtes » héritées de l'ancien lecteur sont retirées de
`bord_fraction`, avec les attentes de tests qui les figeaient.

**Les ensembles gardent leurs accolades.** `{7 ; 1 ; 5}`, `RR privé de {1}`,
`x appartient à {0 ; 1}` se composent avec leurs accolades ; `^t{A}` et
`a/{b+c}` restent des groupements.

**La typographie des formules.** Point-virgule espacé des deux côtés, partout
(`[0 ; 1]`, `f(x ; y)`, `u(3 ; 5)`) ; plus d'espace avant la virgule ;
`intervalle entier(1; n)` donne ⟦1 ; n⟧ ; `a congru à b modulo n` donne
a ≡ b [n], comme le dit le README ; `repère(O; i; j)` donne (O ; i, j) ;
`f rond g` reprend l'espacement d'un opérateur ; la norme perd ses blancs
intérieurs ; `normale(0; 1)` donne 𝒩(0, 1).

**Les résultats parlent la langue du supérieur.** Une primitive rend `arctan`,
`arcsin`, `arccos` (`cas.py` : la graine est à refaire). Un radical ou π
interpolé dans la prose se compose (√30, et non « racine(30) »). Une quantité
et son unité sont séparées d'une espace fine dans les conversions, les masses
molaires et les constantes ; « 25 °C » remplace « 25° C ».

**Les exemples.** Formes `<Action>`complément partout (cadres, listes, tableaux,
images, lois en prose : « la loi de Poisson de paramètre 1,5 ») ; plus aucun
accent grave de Markdown ; `<page suivante h2>` rétabli dans `geometrie.txt` ;
écritures informatiques retirées (`[-2, 3)`, `[100, 400, …]`, `0.25`, `1e-6`,
`sqrt`, produits à astérisque) ; textes périmés corrigés ; sous-sections de la
vitrine sans numéro. Aucun nombre de lignes ne change. `references-pdf/` porte
leurs PDF du 13 novembre.

**Le bandeau et l'application.** Huit modèles de `classeur.json` perdent leur
astérisque ou leur `abs(`. Les deux bancs
`qualification_annotations_publics08`, scellés sur un état antérieur des
sources publiques, sont marqués `#[ignore]`.

**Le second audit, indépendant.** Un audit extérieur du 13 novembre a
reproduit des défauts que le premier n'avait pas vus ; ceux qui suivent sont
corrigés.

- *Justesse du cache.* L'empreinte d'une fonction ne retenait que son nom et
  son corps : après permutation des paramètres ou changement du type de
  retour, le résultat restait celui d'avant. Elle porte maintenant toute la
  signature. Les ancres d'un document assemblé par chapitres sont recalculées
  depuis la table de lignes courante, la composition restant réemployée.
- *Boucles.* `pour k ∈ ]0 ; 3[` parcourt 1 et 2 : l'ouverture de chaque borne
  est respectée, pas décimal ou négatif compris. Une borne nommée négative
  (`⟦a ; 2⟧`) n'est plus refusée ; la variable d'une boucle dont une borne est
  un nom ou un calcul est un entier relatif.
- *Chaînes.* Une chaîne entre guillemets droits ou français n'est plus
  réécrite par les passes de normalisation (`«2 ÷ 3»` reste `2 ÷ 3`).
- *Factorisation.* `dans les complexes`, `dans les réels`, `dans les
  rationnels`, `dans les entiers` sont reconnus comme `dans C[X]`… ; ℤ[X] est
  annoncé comme tel ; dans ℝ[X] et ℂ[X] la factorisation est complète quand
  les racines s'écrivent par radicaux (`x² − 2` donne `(x − √2)(x + √2)`).
- *Notation.* `2pi`, `4pi^2`, `theta''` se composent 2π, 4π², θ″ ; une
  signature se lit avec ou sans espaces autour des flèches ; `ℝ⁰` n'est plus
  pris pour ℝ.
- *Bandeau.* Changer un réglage ne réécrit plus que sa ligne : les unités
  (`18 pt`, `5 mm`, `80%`), `césure: faux` et les clés que l'interface ne
  connaît pas sont conservés. Un préalable n'est inséré que s'il manque avant
  le curseur, nom par nom et genre par genre. Le choix d'une démonstration
  parmi plusieurs transmet son niveau. Le bouton ⁿ√ insère `racine[n](x)`.
- *Manuel et corpus.* Six passages normatifs du README corrigés ; trois fiches
  du corpus rectifiées (moindres carrés, chaîne gaussienne, Born-Oppenheimer),
  catalogues régénérés.

**L'audit de suivi.** Il confirme ces corrections et en borne la portée ;
ses constats sont repris.

- *Chaînes.* `∈`, `→` et `↦` ne modifient plus une valeur littérale : les
  passes travaillent sur un texte dont les chaînes sont masquées.
- *Boucles.* Un pas négatif nommé donne le même parcours que sa valeur
  (`⟦1 ; 3⟧ par pas de p`, p = −1 : 3, 2, 1) ; le type de la variable se
  déduit des valeurs des bornes et du pas, décimales nommées comprises.
- *Factorisation.* Coefficients algébriques admis (`x² − √2`) ; un facteur
  resté réductible est signalé par une phrase au lieu d'être passé sous
  silence.
- *Bandeau.* Les réglages lisent tous les blocs `document` et modifient la
  dernière occurrence d'une clé ; un préalable n'ajoute que l'objet manquant,
  sans redéfinir ceux qui existent ; le niveau de toute démonstration choisie
  est transmis.
- *Cache.* Les ressources d'un document (polices, images) entrent dans la clé
  des chapitres assemblés.
- *Manuel et corpus.* Quatre formulations reprises ; hypothèses complétées
  dans trois fiches (Bayes, convergence dominée, inégalité de la moyenne).
- *Livraison.* La graine est régénérée ; `references-pdf/LISEZ-MOI.md` nomme
  les deux PDF antérieurs aux corrections.

**Le suivi de `docdg2.zip`.** Dernières réserves reprises : le diagnostic
d'une factorisation incomplète ne prétend plus rien sur les racines et les
coefficients transcendants sont admis (`x² − π`) ; un intervalle d'entiers
`⟦a ; b⟧` refuse des bornes décimales ; une liste de nombres portant un
radical ou π se compose en formule ; les 602 choix de démonstration, appelés
avec leur niveau, sont tous rendus sans admission ; deux exemples du manuel
passent à la forme canonique.

**L'avis de publication.** Le dernier audit extérieur est favorable.
`references-pdf/` porte les 23 PDF d'un même export final, graine de calcul
régénérée sur la machine de l'auteur. Une coquille est corrigée dans
`exemples/seyes.txt` (« XXI<sup>e</sup> siècle ») et `seyes.pdf` est
réexporté.

**Une ligne mal formée est du texte.** Une ligne qui commence par un
mot-clé en minuscule sans avoir la forme de l'instruction est imprimée telle
quelle, sans alerte et sans arrêter le document ; rien ne s'affiche au-dessus
de la page. L'erreur vient à l'emploi : `#n` écrit sans déclaration valable
affiche à sa place que `n` n'a pas de déclaration valide. Une accolade dans
une formule (`$x_{n}$`) n'est plus prise pour l'ouverture d'un bloc, et une
phrase en « si » sans bloc garde ses signes.

**Les formules du corpus sur leur ligne.** Une formule que la fiche écrit
seule sur sa ligne, après la phrase qui l'annonce, garde sa ligne au lieu
d'être remise dans la phrase ; la suite de la phrase, en minuscule, se
poursuit après elle. Une formule trop longue ne laisse plus la
phrase précédente étirée sur toute la largeur de la page. 613 lignes dans
344 textes ; parmi les exemples, `chimie`, `math` et `physique` changent et
leurs PDF sont à réexporter.

**La minuscule déclare, la majuscule commence une phrase.** Remarque d'un
relecteur : un paragraphe qui commence par « soit » en minuscule suivi d'une
formule est lu comme une déclaration. C'est la règle n° 9, et elle n'est pas
assouplie : `soit`, `pour`, `si`, `sinon`, `tant que`, `faire` en minuscule en
tête de ligne sont des mots-clés ; « Soit », « Pour », « Si » commencent une
phrase et sortent intacts ; au milieu d'une phrase, « soit » reste la
conjonction. Le manuel dit la règle dans les deux sens.
`selon la valeur de …` sans accolade ne disparaît plus en emportant la
ligne suivante. Dans le corpus, les éléments de liste qui se
suivaient étaient collés bout à bout dans huit démonstrations de sciences de
l'ingénieur : chacun retrouve sa ligne. Un test compose désormais les
2 208 énoncés et démonstrations et échoue si l'un d'eux est refusé ou porte
un diagnostic.

Reste ouvert : l'ordonnancement des compositions, le verrou de raster et les
budgets mémoire, à mesurer sur la machine cible avant d'y toucher.

**Les bancs natif contre historique.** La référence historique portait les
défauts corrigés ; les bancs le disent désormais. 32 formules de
`mathlang.txt`, quatre cas de `comparaisons_ab_des_notations_scientifiques` et
douze cas de `declarations_pedagogiques…` sont déclarés « notations
corrigées » : leur écart de peinture avec l'historique n'est plus une erreur,
tout le reste demeure comparé strictement. Le test des conversions Celsius,
qui affirmait l'ancien rendu, contrôle maintenant le rendu natif seul, et
`conversion.rs` gagne deux tests d'émission (espace fine, « 25 °C »).

Le détail, les vérifications faites et celles qui restent à faire sont dans
[docs/AUDIT_RC3.md](docs/AUDIT_RC3.md).

## 4.0.0 — Audit de pré-publication : langue du supérieur, bandeau, corpus, cache (11 novembre 2026)

**Une consigne s'écrit avec les symboles du supérieur.** `<Calculer>la limite de f
en +∞`, `<Résoudre>dans ℤ l'équation 3x = 7`, `<Résoudre>dans ℂ …`,
`<Factoriser>X² + 1 dans ℚ[X]`, `pour x ∈ [a ; b] et y ∈ [c ; d]` sont lus comme
leurs écritures `+infini`, `ZZ`, `CC`, `Q[X]`, `dans`. Auparavant `+∞` et `ℚ[X]`
faisaient échouer le document, et `dans ℤ` était ignoré sans alerte : l'équation
se résolvait dans ℝ.

**Les tournures de l'usage.** `<Décomposer>360 en produit de facteurs premiers`
donne la décomposition (les mots étaient lus comme des variables) ;
`<Développer>et réduire …` remplace l'impératif « et réduis », refusé avec la
forme à l'infinitif ; `<Insérer>l'image … avec une largeur de 60 mm` suit la
règle d'or `<Action>`complément ; le repère s'écrit `(O ; i, j)`, comme au
tableau, dans `<Soit>` comme dans `<Représenter>` ; une balise qui commence par
l'objet nu (`<un cadre …>`) est refusée avec la forme attendue au lieu d'être
imprimée telle quelle.

**Les lois se nomment en prose.** « la loi de Poisson de paramètre 4 », « la loi
binomiale de paramètres 20 et 0,05 », « la loi de Student à 8 degrés de
liberté », « la loi uniforme sur [0 ; 2] ». Un moment exact s'écrit avec `=`,
`≈` restant réservé aux valeurs approchées. `$normale(mu; sigma)$` est reconnu.

**Le corpus se compose en entier.** 92 énoncés et démonstrations faisaient
échouer le document qui les appelait. Le lecteur de notation lit désormais les
arguments TeX nus (`\tfrac12`, `\pmod p`, `\sqrt2`), les bras et les kets, les
matrices `\begin{pmatrix}` et leurs variantes, `\begin{cases}`, `\boxed`,
`\underbrace`, `\xrightarrow`, `\not`, `\Re`, `\Im`, un `\text{…}` de plusieurs
mots, les structures `(E,+)`, la demi-droite `[AC)`, l'exposant antéposé
`{}^t M`. Une ligne de prose qui commence par « pour tout » n'est plus prise
pour une boucle. Six démonstrations sont retouchées dans la base.

**Le bandeau.** Six choix produisaient un rendu fautif sans alerte (saisie,
tableaux de signes et de variations de trois fonctions, `<Montrer>que`,
décomposition, extremums sous contrainte) ; vingt objets changent de domaine ;
deux doublons disparaissent ; les modèles s'écrivent avec ℤ, ℂ, ℚ[X], +∞, ∈,
« une primitive » ; Programmation reçoit `sinon si`, `selon la valeur de`, le
p-uplet, la pile, la file et l'instance de classe. Le test du bandeau compose
chaque choix jusqu'à Typst, styles et titres compris, et repère les échecs
silencieux.

**Le cache de segments sert dès le deuxième rendu.** L'empreinte du corpus par
défaut changeait à son chargement paresseux : le deuxième rendu d'un document
qui appelle le corpus recalculait tout, et un énoncé modifié dans l'onglet
Édition pouvait être resservi dans son ancienne rédaction. L'empreinte ne change
plus qu'au rafraîchissement du corpus.

**Le moteur de calcul patiente.** La première demande attend l'ouvrier Python
tant qu'il démarre, au lieu d'abandonner au bout de trente secondes.

**Valeurs exactes, valeurs approchées.** Une conversion garde les chiffres
significatifs de sa donnée et s'écrit avec `≈` quand elle est arrondie
(`13,6 eV ≈ 2,18 × 10⁻¹⁸ J`), avec `=` quand elle est exacte
(`90 km/h = 25 m/s`). Une masse molaire est donnée à la précision des masses
atomiques (`M(H₂O) = 18,015 g·mol⁻¹`). Une conique sans coefficient décimal est
étudiée en fractions et en radicaux (`A = 1/9`, `c = √5`). `≤` et `≥` se
composent `⩽` et `⩾` partout. La règle est dans `docs/NOTATIONS_SUPERIEUR.md`.

**Les catalogues du corpus se régénèrent.** `cargo app catalogues` réécrit
`catalogues/corpus/` depuis `corpus/corpus.db` : CSV, JSON, manifeste et quatre
documents par matière. Ces documents ne se composaient plus (ils portaient des
commentaires en `%`) ; ils appellent maintenant chaque entrée par son titre.
`cargo test -p xtask` vérifie que les catalogues publiés sont ceux de l'atelier.

**Une erreur en aval cite le refus qui la cause.** Quand une déclaration est
refusée puis qu'une consigne s'appuie sur elle, le document s'arrêtait sur la
seule conséquence (« Le système s n'a pas été déclaré »). Le message donne
maintenant la ligne refusée et sa forme corrigée, puis la conséquence :
« ligne 98 : … le type suit le nom sans virgule : « <Soit>s un système défini
par { » — d'où, ligne 102 : Le système s n'a pas été déclaré. » Le p-uplet
écrit entre virgules est refusé sur place avec sa forme corrigée, au lieu d'un
message sur une variable de boucle.

**Une réponse ne renvoie plus au début du document.** Après une réponse
refusée (« 17,9 » pour un entier), ou après la dernière réponse d'un document,
l'aperçu se recadrait sur la ligne du curseur de la source — la première ligne
tant qu'on n'a pas cliqué dans la source. Une réponse refusée laisse désormais
l'aperçu sur la question, le champ gardant la main et le refus s'affichant
dessous ; une réponse acceptée laisse l'aperçu où elle a été donnée.

**Les tableaux scientifiques ne se collent plus.** Un tableau de signes, de
variations ou d'avancement s'espace comme un tableau ordinaire : un interligne
au-dessus et au-dessous. Les tableaux d'une consigne au pluriel (`<Dresser>les
tableaux de signes de f, g et h`) ne se touchent plus, et il n'y a plus besoin
d'une ligne vide avant un tableau.

**L'ensemble vide s'écrit ∅.** `<Déterminer>les zéros de f` écrivait
`f(x) = 0 ⟺ x ∈ {∅}` quand f ne s'annule pas ; la rédaction est maintenant
`x ∈ ∅`.

**La première page s'affiche avant le document entier.** À l'ouverture d'un
fichier, DocDG compose d'abord la source jusqu'au premier `<page suivante>`,
affiche cette page, puis compose le document entier. Sur les 23 exemples, la
première page arrive en 8 à 16 ms au lieu de 40 à 330 ms ; le temps du document
entier ne change pas. L'esquisse est abandonnée au moindre doute : question en
attente, table des matières sur la première page, bloc ouvert, ou première page
qui pèse plus du quart du document. `DOCDG_SANS_ESQUISSE=1` la désactive, et
`docdg --mesure` en donne le temps dans une colonne `esquisse`.

**Une réponse recompose aussitôt.** Valider une réponse, ou y répondre de
nouveau, n'attend plus les 110 ms réservés à la frappe.

**Les exemples sont remis en page.** Seize exemples reçoivent une nouvelle
mise en page de l'auteur (sauts de page, marges, interligne), et
`references-pdf/` porte leurs PDF du 12 novembre. Une masse molaire suit de
nouveau le réglage `précision` du document (`précision: 2` donne
`2 × 1,01 + 16,00 ≈ 18,02`).

**Le nombre se rend en toutes lettres.** Une déclaration groupée garde son
nombre en chiffres dans la source et le rend en lettres : `<Soit>f, g et h
3 fonctions définies par …` donne « Soit f, g et h trois fonctions définies
par … », `<Soit>u(1;0;1) et v(0;1;1) 2 vecteurs` donne « Soit u et v deux
vecteurs de coordonnées … ». Le rendu écrivait « les fonctions », « les
vecteurs », « les points ».

**Les exécutables se fabriquent sur GitHub.** Le workflow `paquets`
(`.github/workflows/paquets.yml`) se lance à la main et produit le binaire
universel macOS, l'exécutable Windows et l'AppImage Linux.
`outils/fabriquer_runtime.py`, que `transpiler/build.rs` appelle, fabrique le
Python privé de chaque cible : CPython 3.13.18, mpmath 1.3.0, SymPy 1.14.0,
NumPy 2.5.3 et SciPy 1.18.1.

Le rapport complet est dans `docs/AUDIT_4_0.md`.

## 4.0.0 — Clôture : message de `<Montrer>`, document de typage (11 novembre 2026)

**Le message d'une démonstration inconnue cite des titres lisibles.** Quand une
démonstration n'est ni calculable ni en bibliothèque, docdg propose des énoncés
proches ; leurs titres étaient cités avec leurs délimiteurs de formule, « tend
vers $+infini$ ». Ils sont désormais lisibles : « tend vers +∞ ».

`docs/TYPAGE_OBLIGATOIRE.md` décrit les ensembles parcourus comme le moteur les
lit : hiérarchie numérique, pas d'élément répété, chaînes entre guillemets.

## 4.0.0 — Opérateurs déclarés, vecteurs par combinaison, noms résolus par le moteur (11 novembre 2026)

**Un opérateur se déclare.** `soit rg un opérateur` inscrit une notation dans le
moteur : dans les formules, `rg` est composé en droit avec l'espacement d'un
opérateur, `$rg(A)$` comme `$rg A$`. Le nom compte au moins deux lettres. Les
opérateurs usuels — `rang`, `noyau`, `image`, `trace`, `déterminant`, `dim`,
`pgcd`, `card` — restent connus sans déclaration.

**Un vecteur se pose par combinaison.** `<Soit>u un vecteur tel que u = 2i + 3j`,
`<Soit>w un vecteur tel que w = 2u − 3v`, ou `w = k u` avec un coefficient
nommé : les coordonnées sont calculées à partir des vecteurs déjà posés, ceux du
repère compris, et le vecteur sert ensuite comme tout autre. Un nom qui n'est ni
un vecteur ni un nombre, ou des vecteurs de dimensions différentes, sont
signalés.

**Le moteur résout le nom d'un intervalle et d'un cercle.** Dans une commande,
le nom n'est plus remplacé par la réécriture d'après une liste de tournures :
le moteur le résout depuis l'objet, mot entier, où qu'il soit cité — `sur I`,
`dans I`, et désormais `<Tracer>dans un repère où l'abscisse appartient à I et
l'ordonnée à I`. La réécriture ne garde que ce qu'elle traduit avant
l'exécution : le domaine d'une fonction et les conditions `x ∈ I`.

Le bandeau gagne « un vecteur par combinaison » et « un opérateur » : 660 choix,
tous composés par le test.

## 4.0.0 — Récursion réglable ; repère, intervalle et cercle deviennent des objets (11 novembre 2026)

**La profondeur de récursion se règle.** Elle vaut 500 par défaut et se règle de
10 à 100 000, par la clé `récursion` du bloc `document` ou par le champ
Récursion de l'onglet Document. Le message de dépassement cite la limite en
vigueur et la façon de la relever.

**Le repère est un objet du moteur.** Sa déclaration inscrit son origine comme
point et ses vecteurs de base comme vecteurs : `<Calculer>la norme de i` donne la
longueur déclarée, `<Calculer>le produit scalaire de i et j` donne 0. La distance
d'un point à un plan suit les longueurs du repère orthogonal — le dénominateur
devient √(a²/‖i‖² + b²/‖j‖² + c²/‖k‖²), y compris dans la formule affichée. Les
figures en héritent : `<Tracer>dans un repère où…` prend les proportions du
repère déclaré, et une figure « orthonormée » dans un repère déclaré orthogonal
est refusée. La norme de la phrase du repère est composée sans espaces parasites.

**L'intervalle et le cercle sont des objets contrôlés.** Ils rejoignent
l'environnement du moteur avec leur définition : les bornes d'un intervalle se
suivent dans l'ordre croissant et ne le laissent pas vide ; le centre d'un cercle
est un point déjà posé, son rayon est strictement positif. Chaque manquement a
son message.

**Un en-tête refusé emporte son bloc.** Après le refus de
`pour prenom ∈ {Léa ; Hugo} {`, le corps de la boucle et son accolade restaient
affichés comme du texte. Le bloc d'une structure refusée — `pour`, `si`,
`tant que` — disparaît avec elle.

La graine du CAS est régénérée.

## 4.0.0 — Suites d'une relecture : chaînes, ensembles, récursion, morceaux, repère orthogonal (11 novembre 2026)

**Une chaîne s'écrit entre guillemets.** `pour prenom ∈ {"Léa" ; "Hugo"}` :
la forme entre guillemets affichait des caractères parasites, et un mot nu était
évalué comme une expression — `{Léa ; Hugo}` échouait dès qu'une variable `Hugo`
existait. Les guillemets sont désormais lus, un élément d'une boucle typée chaîne
n'est plus jamais évalué, et un mot nu est refusé avec la forme corrigée.

**Un ensemble n'a pas d'élément répété.** `pour k ∈ {1 ; 3 ; 3 ; 5}` est refusé :
pour parcourir des répétitions, on déclare une liste. L'ordre d'écriture reste
l'ordre de parcours, par convention.

**Récursion.** La limite passe de 200 à 10 000 appels imbriqués — une somme
récursive jusqu'à 300 était refusée à tort — et le message ne préjuge plus de la
cause : « limite de récursion atteinte (10 000 appels imbriqués) : vérifiez la
condition d'arrêt ». Le budget d'un million de tours par boucle est inchangé.

**Morceaux contradictoires, dès la déclaration.** Deux morceaux qui donnent deux
valeurs au même point n'étaient signalés qu'à l'appel en ce point. La fonction
est désormais évaluée, à sa déclaration, aux bornes écrites dans ses conditions :
`1 si x ≥ 0`, `2 si x ≤ 0` est signalé en x = 0. C'est une erreur démontrée ;
docdg ne prétend pas pour autant avoir vérifié le reste du domaine.

**Repère orthogonal.** Le refus en bloc était excessif. Avec les longueurs des
vecteurs de base — `<Soit>(O ; i ; j) un repère orthogonal du plan tel que
‖i‖ = 2 et ‖j‖ = 1` —, la norme, le produit scalaire, l'angle et le projeté
orthogonal se calculent, chaque terme pondéré par le carré de la longueur de son
axe, y compris dans le calcul affiché : ‖u‖ = √(3² × 2² + 4²) = 2√13. Sans
longueurs, le refus dit lesquelles déclarer ; dans un repère quelconque, il dit
qu'il faudrait aussi les angles des vecteurs de base. La graine du CAS est
régénérée.

## 4.0.0 — Le repère se déclare ; suite explicite, polynôme, intervalle et cercle (10 novembre 2026)

**Le repère devient un objet déclaré, et sa nature compte.** Le repère
n'existait que comme cadre de figure (`<Tracer>dans un repère où…`). Il se
déclare désormais nom puis type : `<Soit>(O ; i ; j) un repère orthonormé du
plan`, `<Soit>(O ; i ; j ; k) un repère orthonormé de l'espace`, ou
`orthogonal`, ou sans adjectif pour un repère quelconque. La phrase est composée
avec ses vecteurs. Surtout, la nature déclarée garde les calculs : la norme, la
distance, le produit scalaire, l'angle et le projeté orthogonal ne se calculent
par les coordonnées que dans un repère orthonormé, et `<Calculer>la norme de u`
est refusé, avec sa raison, si le repère déclaré ne l'est pas. Sans repère
déclaré, rien ne change. Le nombre de vecteurs est contrôlé contre l'espace.

**Quatre déclarations que le bandeau proposait sans que le moteur les
réalise.** Une suite explicite et un polynôme se posent comme une fonction —
`<Soit>v une suite définie par v(n) = (n + 1) / (2n + 3)`, `<Soit>P un polynôme
défini par P(X) = X³ − 2X + 1` —, s'affichent sous leur vrai nom (« Soit (vₙ)
la suite définie par… », « Soit P le polynôme défini par… ») et se calculent :
`#{v(3)}` donne 4/9, `#{P(2)}` donne 5. Un intervalle et un cercle reçoivent un
nom que les commandes suivantes comprennent : `<Soit>I un intervalle tel que
I = [0 ; 1]`, puis `une fonction de I dans ℝ` ; `<Soit>C un cercle de centre A
et de rayon 3`, puis `<Tracer>le cercle C`. Chacune a son refus, avec la forme
attendue. Le complexe n'est pas rétabli : un nombre se déclare par
`soit z ∈ ℂ tel que z = 1 + i`. Le bandeau retrouve six objets, dont le repère
du plan et celui de l'espace : 658 choix, tous composés par le test.

## 4.0.0 — Audit du bandeau : chaque choix compose (10 novembre 2026)

**Tout choix du bandeau est composé par le moteur, et un test le garde.** Un
modèle inséré d'un clic pouvait aboutir à une alerte : `<Montrer>que f est
croissante…` n'avait pas de corps. L'audit a composé les 659 insertions du
bandeau — actions, mathématiques, programmation, couleurs — avec leur préalable :
613 composaient, 46 échouaient, toutes parmi les actions. Trente-neuf sont
corrigées d'après les exemples du dépôt : blocs munis de leurs accolades
(`<Tracer>dans un repère… { }`, `<Étudier>le second degré { }`, programmes de
calcul, tableau de proportionnalité), données bien formées (statistiques en
barres, camembert, histogramme, nuage, boîte à moustaches ; arbre de
probabilité), bon verbe (les polynômes caractéristique et minimal se demandent
par `<Calculer>`), exemples valides (rosace à 8 pétales, `E = m * c^2`, matrice
stochastique), préalables complets (fonctions, vecteurs, points, plans, droites),
balise d'image à attributs. Sept sont retirées, que le moteur ne réalise pas :
six `<Soit>` — suite explicite, cercle, repère, intervalle, complexe, polynôme —
et `<Afficher>le type d'une variable`. Le bandeau compte 652 choix, tous
composés par le test `chaque_choix_du_bandeau_compose_sans_alerte` ; un second
test compose chacun des 106 symboles en phrase et en formule.

**Un défaut du moteur trouvé par l'audit.** L'équation d'un plan n'acceptait que
le tiret : `<Soit>P un plan d'équation 2x + y − z = 3`, écrit avec le signe moins
typographique, n'était pas comprise, et la commande qui suivait répondait « non
prise en charge ». Le signe moins est désormais lu comme partout ailleurs.

Les motifs des préalables ne citent plus `Soient`, verbe disparu.

## 4.0.0 — Les rubans en cascade adoptent la présentation de la maquette A (10 novembre 2026)

**Une seule présentation pour les trois rubans en cascade.** typst36 avait
repris de la maquette A son étage de domaines, mais pas son habillage, et les
seules Actions en profitaient. Actions, Mathématiques et Programmation suivent
désormais le même modèle : chaque étage dans un cadre arrondi titré, chaque choix
sous la forme d'une pastille bordée à liseré coloré, avec son effectif en gris,
et des rangées qui passent à la ligne au lieu de défiler. Le liseré dit l'étage
(bleu ciel, vert, or) ; les domaines des actions et leurs objets gardent la
couleur de leur domaine, la même sous tous les verbes. La logique des cascades —
messages, insertions, filtres de matière et de niveau — est inchangée.

## 4.0.0 — Le bandeau des actions gagne un étage de domaines (10 novembre 2026)

**Plus de défilement horizontal dans les actions.** Dix verbes sur trente-sept
débordaient de leur rangée d'objets — `<Calculer>` en comptait 76, `<Tracer>` 33,
`<Soit>` 29. Chaque objet du classeur porte désormais un champ `domaine`, parmi
douze domaines communs à tous les verbes : nombres et calcul, grandeurs et
mesures, géométrie plane, géométrie de l'espace, fonctions et analyse, analyse
vectorielle, algèbre linéaire, arithmétique et algèbre, probabilités et
statistique, physique et chimie, rédaction et corpus, mise en page. Au-delà de
dix objets, un étage de domaines s'intercale entre le verbe et ses objets ; les
vingt-sept autres verbes gardent leur rangée unique. La rangée la plus chargée
compte dix-sept objets, et les rangées des domaines et des objets passent à la
ligne au lieu de défiler. Le domaine est une donnée du classeur, non un calcul de
l'interface : un objet ajouté plus tard choisit le sien une fois pour toutes.
Trois tests le gardent : tout objet a un domaine connu, l'étage couvre tout le
verbe et n'apparaît qu'au-delà de dix objets, aucune rangée ne dépasse dix-sept.

## 4.0.0 — Les deux-points d'un dictionnaire et d'un objet suivent la typographie française (10 novembre 2026)

**`Marche : 5`, et non plus `Marche: 5`.** L'affichage d'un dictionnaire et
d'un objet collait les deux-points à la clé ou à l'attribut, alors que docdg
espace déjà le point-virgule (`{1 ; 2 ; 3}`). Une espace insécable précède
désormais les deux-points : `{Marche : 5 ; Bus : 10}`, `Point(abscisse : 3 ;
ordonnée : 4)`. La forme relisible interne, que le moteur relit, et le rendu
HTML historique conservé pour référence ne changent pas.

## 4.0.0 — Conteneurs : l'ordre des éléments et les clés de dictionnaire (10 novembre 2026)

**Un élément réaffecté suit l'ordre des lignes.** La coupure d'un paragraphe aux
instructions de premier niveau ne reconnaissait pas l'écriture d'un élément :
après `l[1] ← −3` ou `d["Bus"] ← 10`, un `#l` ou un `#d` écrit *avant* montrait
déjà la nouvelle valeur. Elle est désormais un point de coupure comme `x ← …`.

**Une clé de dictionnaire se retrouve, avec ou sans guillemets.** Les clés sont
rangées sans leurs guillemets, mais la lecture et l'écriture comparaient le
texte brut de l'indice : `d["Bus"] ← 10` ajoutait une nouvelle clé `"Bus"` au
lieu de modifier `Bus`, et `#{d["Bus"]}` ne la trouvait pas. Les deux passent
désormais par la même normalisation : une chaîne littérale perd ses guillemets,
une variable chaîne donne sa valeur (`d[mode]`). Rappel : les éléments d'une
liste se comptent à partir de 0 — `l[0]` est le premier.

## 4.0.0 — Une fonction se contrôle à sa définition (10 novembre 2026)

**Une fonction fautive se dit, même jamais appelée.** Le corps d'une fonction
n'était examiné qu'à l'appel : une fonction jamais appelée passait sans aucun
diagnostic, et le refus de `t = t + 1` restait enfoui dans un corps que personne
n'affichait. La réécriture contrôle désormais chaque fonction à sa définition,
avec les règles mêmes de l'exécuteur : le corps ne contient que des instructions
(`soit`, `←`, `si`, `pour`, `tant que`, `retourner`) ; toute variable réaffectée
est déclarée d'abord — paramètre, déclaration locale, variable de boucle ou nom
déclaré plus haut dans le document ; la fonction retourne une valeur. Une
fonction fautive est remplacée par ses diagnostics, chacun à sa ligne et sans
décaler les suivantes. Sur `t ← t + 1`, `t = t + 1`, `#t` sans `retourner`, les
quatre fautes sont dites.

## 4.0.0 — `=` déclare, `←` réaffecte ; les valeurs suivent l'ordre des lignes (10 novembre 2026)

**Le signe `=` est réservé à la déclaration.** Après `soit`, `=` donne sa
valeur à la variable (`soit n ∈ ℕ tel que n = 12`) ; partout ailleurs, la seule
réaffectation est la flèche des manuels d'algorithmique, `n ← 13`, y compris pour
un élément (`t[2] ← 5`). Hors d'une déclaration, `a = …` est une égalité du
texte : « a = #a et b = #b » comme « a = 3 et b = −5 » s'affichent, et `a`
n'est pas modifié. Dans le corps d'une fonction ou d'une classe, où la prose n'a
pas sa place, `t = t + 1` est refusé avec la forme `t ← t + 1`, et le refus
remonte proprement, sans balisage. Les blocs de données — un système, une
matrice, un littéral sur plusieurs lignes — gardent leurs équations : la
réécriture suit la pile des blocs ouverts et distingue données et instructions.
Les exemples, les manuels et le bandeau écrivaient déjà la flèche ; 85
réaffectations des tests d'intégration sont migrées.

**Les valeurs suivent l'ordre des lignes, même dans un paragraphe.** Un
paragraphe était préparé d'un bloc : ses affectations s'exécutaient toutes, puis
sa prose était interpolée avec les valeurs de fin — « A #a », écrit avant
`a ← a + 1`, montrait déjà la nouvelle valeur. Le segment est désormais coupé
avant chaque instruction de premier niveau (`soit`, `←`, `pour`, `si`,
`tant que`) précédée d'une interpolation, puis recollé par un simple retour à la
ligne : la mise en page est inchangée, le générateur aléatoire n'est réensemencé
qu'une fois, et les documents sans ce cas ne passent pas par la coupure.

**`COMPILER.md` décrit le linter réel.** Il présentait encore celui de la 3.9
(« article après le deux-points ») ; il dit maintenant que `cargo app lint`
demande son verdict au moteur, et donne la commande de secours
`cargo run -q -p xtask -- lint`.

## 4.0.0 — Une égalité dans le texte n'est pas une réaffectation ; l'alias `cargo app` (10 novembre 2026)

**« a = #a et b = #b » s'affiche.** Une ligne qui commençait par une variable
déclarée suivie de `=` était toujours prise pour une réaffectation, et une
phrase comme « a = #a et b = #b » échouait (« … n'est pas calculable »). Le
membre droit d'une réaffectation est une expression : il ne contient ni `#`,
l'interpolation du texte, ni un second `=` hors parenthèses. Une ligne qui en
contient est une phrase. La règle était écrite trois fois, différemment —
`ligne_affectation`, la réaffectation des conteneurs, la normalisation des
affectations, qui excluait déjà `#` mais pas le second `=` — ; elle n'existe
plus qu'une fois. `n = 13`, `n = n + 1`, `n ← n + 4` et `v = {3 ; 4}` restent
des réaffectations. Pour une égalité typographiée en mathématiques, `$a = #a$`.

**`cargo app` existe.** `COMPILER.md` documentait l'alias `cargo app` (vers le
crate `xtask`), mais `.cargo/config.toml` n'avait jamais été livré : la commande
était introuvable. Il est ajouté ; `cargo app lint` relit les 42 fichiers publiés
sans écart.

## 4.0.0 — Plus de « soient », corpus aux titres distincts, dépôt réduit aux documents normatifs (9 novembre 2026)

**Plus de « soient », ni mot-clé ni balise.** `soit` est invariable comme
`<Soit>` : plusieurs nombres se posent par `soit a, b ∈ ℤ tels que a = 3 et
b = −5` (les noms se séparent par une virgule ou par « et »), plusieurs
conteneurs par `soit u, v des vecteurs de 2 rationnels tels que u = {1 ; 2} et
v = {3 ; 4}`, une déstructuration par `soit q, r ∈ ℤ tels que (q ; r) =
divise(17 ; 5)`, un bloc par `soit { … }`, une variable par ligne. `soient` et
`soient { … }` sont refusés avec la forme corrigée. L'étape `soit{…}` d'une
démonstration reste une étape : dans un bloc `<Montrer>`, `<Démontrer>` ou
`démonstration … {`, elle n'ouvre jamais un bloc de déclarations. Seule
subsiste l'écriture interne `soient`, que produit la réécriture et que l'auteur
ne tape jamais.

**Deux démonstrations aux titres distincts.** Banach–Steinhaus et Liouville
portaient chacun deux rédactions de la même méthode sous un titre identique ; les
deux sont gardées, la plus spécifique prenant le sien (« … par le théorème de Baire
sur les fermés de niveau », « … par majoration de la dérivée sur des cercles de
rayon croissant »), dans la base et dans le catalogue exporté. Un test interdit
désormais deux titres identiques dans un même énoncé.

**Le dépôt ne garde que les documents normatifs.** Les rapports de chantier, les
états consolidés, les recettes, les journaux de correctifs, `BENCH.md`,
`HYBRIDE.md` et `PUBLICATION_3_9.md` sont retirés, comme `ETAT_FONCTIONNALITES.md`
et `QUALIFICATION_WINDOWS_LINUX.md`, qui décrivaient la 3.9 et sa chaîne WebView.
Restent `docs/` — `CAHIERS`, `CHAPITRES_COUSUS`, `COMPILER`, `INTERFACE`,
`NOTATIONS_SUPERIEUR`, `REGLES-CORPUS`, `REPLIS_NATIFS_4_0`, `RESERVES_POUR_4_1`,
`TYPAGE_OBLIGATOIRE` — et, à la racine, le README, les manuels, le guide, le
CLUF et les licences de fontes. Le contrat de test des annotations publiques
passe dans `docs/contrats/`. Deux liens du README étaient déjà morts
(`VIRTUALISATION_ET_TUILES.md`, `RAPPORT_CHANTIER_08_08.md`) ; ils sont retirés.
Le relevé des replis natifs est refait : 96 sources, aucune nouvelle, cinq
résolues ; la graine du calcul formel gagne la courbe de `x² − 4x + 3`.

**`cargo app lint` relit enfin du 4.0.** Il signalait 546 écarts sur des
déclarations valides, parce qu'il recopiait la grammaire de la 3.9 ; il
interroge maintenant le moteur lui-même (`controle_de_declaration`), et ne
vérifie plus les jeux de test, qui contiennent volontairement des formes
refusées et sont exécutés par la suite. Résultat : 0 écart sur les 42 fichiers
publiés.

## 4.0.0 — Soit invariable, gabarits de texte, prose « nom = … », audit avant publication (9 novembre 2026)

**« Soit » est invariable ; « <Soient> » n'existe plus.** Comme au tableau
(« Soit A et B deux points »), la balise `<Soit>` sert au singulier comme au
pluriel. `<Soient>` est refusé, ligne ou bloc, avec la forme corrigée ; la
phrase rendue dit « Soit A et B les points » dans les deux rendus, le
historique écrivant encore « Soient ». L'action « Soient » du bandeau est
retirée, comme ses dernières acceptations internes : une phrase de prose qui
commence par « Soient A et B… » n'est plus jamais lue comme une déclaration.

**Les gabarits à corps de texte fonctionnent.** Le README documentait
`soit bonjour{nom} = Bonjour #nom !` et `soit carre{x} = #{x^2}`, que le rendu
natif refusait par un message sur une « variable de boucle ». Ils s'enregistrent
désormais et s'appellent par `<bonjour{Jean}>` comme par `<bonjour Jean>` ; un
gabarit peut finir par un point.

**Un nom jamais déclaré ne se réaffecte pas.** « Moyenne = #{…} » est de la
prose, comme dans un texte mathématique ; la réaffectation d'une variable
déclarée reste une instruction.

**Audit avant publication.** Le balayage des exemples, des manuels, de la
documentation et des 561 modèles du bandeau ne trouve plus d'ancienne forme
enseignée ; il a corrigé le README (un bloc qui mêlait contre-exemple et
pseudo-commentaires `--`, docdg n'ayant pas de commentaire, et une phrase qui
présentait la déstructuration de la 3.9 comme la forme prévue). La base du
corpus est intègre : 1606 énoncés, 602 démonstrations, 234 grandeurs, 122
cadres, aucune référence orpheline, aucun doublon d'énoncé ou d'alias, aucun
défaut d'encodage. Deux énoncés (Banach–Steinhaus, Liouville) portent deux
rédactions de la même méthode sous un titre identique : question de contenu,
laissée à l'auteur. La liste d'attente du test des manuels est vide.

## 4.0.0 — Diagnostics en vocabulaire 4.0, morceaux contrôlés, reliquat de l'oracle soldé (9 novembre 2026)

**Une fonction mathématique par morceaux a une valeur en chaque point.** Pour
une fonction `<Soit>`, deux conditions vraies qui donnent des valeurs
différentes sont dites (« g n'est pas bien définie en x = 2 : les conditions
« x > 0 » et « x > 1 » sont vraies toutes deux et donnent 1 et 2 »), comme
l'absence de condition vraie sans `sinon` (« g n'est pas définie en x = 0 »),
au lieu du « il manque « retourner » » de l'algorithmique. Un raccord où deux
morceaux donnent la même valeur, comme |x| en 0, est admis. Les fonctions
algorithmiques gardent la règle de la première condition vraie.

**L'appartenance se teste dans toute condition.** `x ∈ [0 ; 1]` n'était jamais
traduit : la condition valait faux en silence, dans un `si`, un `tant que` ou un
morceau. Intervalles ouverts ou fermés et ensembles écrits sur place
(`n ∈ {2 ; 3}`) deviennent des comparaisons explicites.

**Les messages parlent 4.0.** Pas de point final après une déclaration (refus
uniforme, forme sans point dans le message) ; une déclaration `<Soit>` non
reconnue montre les formes attendues ; une valeur hors de son ensemble conseille
« déclarez-le dans ℤ, en écrivant « ∈ ℤ » », boucles comprises. Trois messages
de `conteneurs.rs` citaient encore la 3.9. Un test relit désormais chaque
exemple cité entre guillemets dans les messages de 37 fichiers, gabarits
instanciés, et exige que la grammaire l'accepte.

**La famille `soient`.** La déclaration multiple de la 3.9 (`soient a, b: des
entiers relatifs = 3 ; -5`) passait en silence ; elle est refusée avec sa forme
4.0, calculée. Plusieurs conteneurs se déclarent ensemble : `soient u, v des
vecteurs de 2 rationnels tels que u = {1 ; 2} et v = {3 ; 4}`. Un nombre de
valeurs différent du nombre de noms est dit (« 3 variables, 2 valeurs »). Le
bloc `soient { … }` est conservé, comme `<Soit>{ … }`, avec des lignes 4.0 ;
une ligne 3.9 y est refusée avec sa forme corrigée. Le modèle du bandeau, qui
insérait de la 3.9, est migré. `soit p des Point tel que …` est transmis au
moteur, qui dit qu'une instance de classe est singulière.

**Le contrat de typage est en 4.0.** `docs/TYPAGE_OBLIGATOIRE.md` est réécrit ;
chaque forme qu'il cite, admise ou refusée, a été vérifiée par le moteur.
`docs/BILAN_TYPAGE_3_9.md` porte un bandeau historique.

**Le reliquat de l'oracle est soldé.** Les treize échecs de la suite
d'intégration étaient des sources de tests en 3.9 et des attentes écrites avant
le vrai signe moins ; elles sont migrées sans changement d'intention. Les 69
binaires passent.

## 4.0.0 — La boucle sur un ensemble écrit sur place, droites et plans affichés (9 novembre 2026)

**`pour k ∈ {1 ; 3 ; 5}` se parcourt enfin.** Le README l'annonçait (« est
également admise ») ; le moteur la refusait. La variable prend le plus petit
ensemble qui contient toutes les valeurs, par la règle déjà appliquée à un
nombre déclaré : ℕ pour `{1 ; 3 ; 5}`, ℤ pour `{−1 ; 2}`, 𝔻 pour `{0,5 ; 1}`, ℚ
pour `{1/3 ; 2}`, une chaîne de caractères pour des mots (`{Léa ; Hugo ;
Anaïs}`). L'ordre écrit et les doublons sont conservés. Un ensemble vide, des
éléments mêlés (`{1 ; a}`) ou composés (`{{1 ; 2} ; {3}}`) sont refusés avec la
forme attendue. Une source inconnue (`pour x ∈ truc`) dit enfin qu'elle n'est
pas un conteneur et que le texte s'écrit entre guillemets, et un paramètre de
fonction se parcourt selon son type déclaré, piles et files comprises (« on ne
parcourt pas une pile : on la vide, en la dépilant »), avec restauration du
conteneur homonyme à la sortie de la fonction. L'exemple des prénoms d'`Ecole.md`
fonctionne.

**Trois tests avaient changé de sens à la migration.** `dans [a, b]` et `dans
[100, 400]` sont des listes de deux valeurs, que l'outil de migration avait
converties en intervalles ; `statistiques.rs` parcourait 301 valeurs au lieu de
deux. Ils sont rétablis avec la nouvelle écriture.

**Plans et droites sous leur vrai nom.** `<Soit>Q un plan d'équation …`
affichait « le plan 𝒫 », le nom étant écrit en dur ; la droite, elle, ne
s'affichait pas. Elle s'énonce maintenant « Soit la droite d passant par le
point de coordonnées (1 ; 0 ; 2) et de vecteur directeur de coordonnées (1 ; 1 ;
−1). », comme le plan « Soit le plan 𝒬 d'équation … ».

## 4.0.0 — Récursion sûre, appels des fonctions `<Soit>`, anciennes formes fermées (9 novembre 2026)

**La récursion ne plante plus l'application.** La borne de 200 appels
imbriqués existait ; ce qui manquait, c'était la pile : 200 niveaux dépassent
les 2 Mio d'une tâche `tokio` en débogage, et le dépassement abat le processus
sans appel possible. `appelle` s'exécute désormais sur une pile extensible
(`stacker`, déjà présent dans le verrou via Typst) : la récursion sans fin
rend « la récursion dépasse 200 appels imbriqués : chaque appel doit se
rapprocher du cas de base », et une récursion de 150 niveaux aboutit, quel que
soit le thread. Trois tests de la lib l'exercent sur une pile de 2 Mio.

**Une fonction `<Soit>` se calcule dans le texte.** `<Soit>f une fonction
définie par f(x) = x²` suivi de `#{f(3)}` affichait « … » : seules les
fonctions par morceaux étaient inscrites au registre d'appel. Toute fonction
signée l'est maintenant, dans les trois registres, avec des types tolérants
pour les domaines (`ℝ ∖ {2}`, `]−1/3 ; 1]`, `ℕ`) ; hors domaine, le message
est exact (« division par zéro : 1 ne se divise pas par 0 »).

**Anciennes formes fermées.** Le bloc `<Soit>{ … }` contrôle chaque ligne comme
une déclaration seule ; une ancienne forme, ou une déclaration qui ouvre sa
propre accolade, remplace le bloc par ses diagnostics sans décaler les lignes.
La quantité avant les noms (`<Soient>3 points A, B et C …`, `<Soit>deux droites
d et e …`) est refusée avec la forme corrigée calculée. Le README, son
`exemples/geometrie.txt` et deux tests, qui enseignaient ou figeaient ces
formes, sont migrés ; la prose du README, qui disait encore « le subjonctif
s'accorde » et `un point A(2;7)`, est corrigée.

**Un refus qui citait une ligne terminée par `{` faisait échouer tout le
document** (`<Soit>S, un système, défini par {` : « groupe de style non
terminé »). La ligne citée est désormais équilibrée.

**Trois formes de la 3.9 passaient encore en silence**, parce qu'elles sont la
forme *interne* que la réécriture produit elle-même : la signature typée
(`soit carre(x: un entier): un entier = …`, y compris sans argument), la
déstructuration typée (`soit (q: un entier ; r: un entier) = …`) et la
variable à p-uplet (`soit c: (un entier ; une chaîne) = …`). Elles sont refusées
avec la forme 4.0 calculée (« soit carre : ℤ → ℤ, x ↦ x * x », « soient q, r ∈ ℤ
tels que (q ; r) = … »), mais **seulement hors d'une classe** : les méthodes
(`soit cri(): une chaîne de caractères = …`) restent la syntaxe vivante de la
programmation objet, dont la grammaire fera l'objet d'un chantier propre. Le
bloc du README sur le p-uplet et cinq entrées de tests sont migrés.

**Les manuels sont exécutés.** `qualification_manuels` compose chaque bloc
`docdg` des huit manuels par le rendu natif de l'application — plus strict que
le test du README, qui passe par le rendu historique — et refuse toute alerte.
Un bloc ```` ```docdg refusé ```` déclare un contre-exemple volontaire, qui doit
alerter. Quatre blocs sont en attente, nommés avec leur motif : la boucle sur un
ensemble littéral (`Ecole.md`), les macros à corps de texte et la ligne de
prose `Moyenne = …` du README, que le rendu natif refuse alors que le manuel les
documente. Chacun doit continuer d'échouer, faute de quoi le test force à le
retirer de la liste.

## 4.0.0 — Droites, plans et champs de vecteurs, nom puis type (9 novembre 2026)

Les trois derniers objets déclarés à l'ancienne suivent le patron commun :
`<Soit>d une droite passant par …`, `<Soit>P un plan d'équation …`,
`<Soit>F un champ de vecteurs de ℝ³ dans ℝ³ défini par …` ; les anciennes
tournures déclaratives sont refusées avec la forme attendue, sans toucher aux
phrases libres (« Soit le plan muni d'un repère »). La droite se déclare
désormais dans le plan comme dans l'espace, par un point et un vecteur
directeur ou par deux points, nommés ou en coordonnées, le vecteur directeur
étant calculé : la droite par deux points que proposait le bandeau était
jusqu'ici refusée. Les motifs des préalables du bandeau suivent la nouvelle
grammaire, quel que soit le verbe : un préalable déjà déclaré (`<Soit>f une
fonction …`, `<Soit>f : ℝ → ℝ, …`, `<On pose>P un plan …`) n'est plus réinséré.
Migration : 29 lignes, ensembles `RR^3` récrits `ℝ³`.

## 4.0.0 — Qualification indépendante des empreintes de source (9 novembre 2026)

Le contrôle PDF de clôture tenait une réserve propre à `publication2`,
déclenchée par l'empreinte exacte de sa source : l'extraction de texte du PDF
restitue mal une ligature formée à cheval sur un point de césure
(« Suf­frage » lu « Suf­ff rage »). Toute édition de la source — ici le retrait
des virgules dans ses déclarations de styles — désarmait la réserve et faisait
échouer le contrôle sans défaut de rendu. La règle est désormais générale :
un fragment attendu portant une ligature césurée (`f­f`, `f­i`, `f­l`) est
remplacé par un autre fragment constant de la même source, et le
remplacement est consigné, quel que soit le document. Le détecteur de
déclarations du banc pédagogique lit la grammaire sans virgule (`2 points`,
`une fonction`) ; l'empreinte de sa source « trigonalisation » suit la
migration.

## 4.0.0 — Le type suit le nom sans virgule (9 novembre 2026)

On écrit « Soit f une fonction », « Soit n un entier tel que… », « Soient A,
B et C trois points » : le type est un attribut, non une apposition, et
l'usage ne l'entoure pas de virgules. Toutes les déclarations suivent
désormais cette écriture — variables (`soit prix un entier tel que prix =
150`), styles (`soit titre un style défini par <…>`), conteneurs, fonctions
(`<Soit>f une fonction définie par f(x) = x²`, `f et g 2 fonctions de ℝ dans ℝ
définies par …`), points et vecteurs (`<Soit>D(6 ; −1) un point`,
`<Soit>A(1 ; 1), B(5 ; 3) et C(2 ; 4) 3 points`), suites, systèmes, matrices.
Les seules virgules restantes séparent les noms entre eux. Une lecture
commune de la tête de déclaration — les noms, puis `un`, `une` ou un nombre
— sert à toutes ; la forme à virgules est refusée avec sa version corrigée
dans le message. Un n-uplet se type entre parenthèses (`soit c (un entier ;
une chaîne de caractères) tel que c = …`). Les synonymes de « Soit » (`<On
pose>`, `<On considère>`, `<On note>`) suivent la même grammaire.

Migration : 916 lignes — exemples, README, guide, manuels, référence
normative du typage, sources de tests et bandeau.

## 4.0.0 — Les objets se déclarent par apposition (9 novembre 2026)

Points, vecteurs, suites, systèmes et matrices suivent le patron des
fonctions : le nom, le type introduit par l'article — ou par le nombre en
chiffres, contrôlé —, puis le lien propre au type. Le point et le vecteur
ont deux formes : courte, coordonnées accolées aux noms comme pour un vecteur
(`<Soit>A(1 ; 1), B(5 ; 3) et C(2 ; 4), 3 points`, la tournure des énoncés,
sans répéter les noms), et longue (`<Soit>A, B et C, 3 points, de coordonnées
respectives …`). La suite est « définie par », le système « défini par » son
bloc, la matrice « définie par » son bloc ou, d'une ligne, « telle que M =
{{1 ; 2} ; {3 ; 4}} ». Genre, nombre, accord et lien fautifs sont refusés avec
la forme attendue, comme les anciennes tournures (`<Soient>les points A(…)`,
`<Soit>un point A(…)`, `<Soit>la matrice M {`). `<Soit>` reste invariable au
pluriel ; `<Soient>` est admis et rendu tel quel.

Une fonction algorithmique sans argument, hors des classes, se déclare par
son seul ensemble d'arrivée : `soit dé, une fonction à valeurs dans ℕ,
définie par dé() = …`. Le codomaine implicite du registre simplifié est ℝ.

Migration : 178 lignes de sources et de tests, et le bandeau, dont l'action
« Soient » disparaît au profit de « Soit ». Le banc pédagogique qualifie
nativement les déclarations groupées, que l'oracle historique écrit encore
« Soient » ; l'empreinte de sa source « trigonalisation » suit la migration.

## 4.0.0 — Une fonction se déclare par apposition (9 novembre 2026)

La déclaration d'une fonction suit désormais le patron de toute déclaration :
le nom, son type introduit par l'article, puis sa définition — « f, une
fonction, définie par f(x) = x² ». Trois registres, au choix de l'auteur :
simplifié (`t, une fonction, définie par t(x) = tan(x)`, ensembles implicites,
fonction de la variable réelle), rédigé (`f, une fonction de ℝ dans ℝ, définie
par f(x) = x²`, ensembles en mots), formel (`f : ℝ → ℝ, x ↦ x²`). Le simplifié
se rend en phrase (« Soit t la fonction définie par t(x) = tan(x). ») ; le
rédigé et le formel en tableau à trois colonnes, à gauche : la variable calée
sous l'ensemble de départ, ⟼ sous ⟶, l'image sous l'ensemble d'arrivée.
Plusieurs fonctions se déclarent avec leur nombre en chiffres, contrôlé
(`f et g, 2 fonctions, définies par …`) ; `<Soit>` est invariable, comme pour
poser les données d'un problème, `<Soient>` restant admis et rendu tel quel.
Le lien est « définie par » ; « telle que », le genre (« un fonction »), le
nombre et l'accord du participe fautifs sont refusés avec la forme attendue,
de même que les anciennes formes (`une fonction f(x) = …`, `la fonction f(x)
= …`, `la fonction f : ℝ → ℝ définie par …`). Une fonction algorithmique
(`soit`) donne toujours ses ensembles et se déclare une par ligne. Morceaux et
récursion valent dans les trois registres.

La migration repart des sources d'origine : les déclarations sans domaine
passent au registre simplifié, au lieu des domaines devinés ; « définie sur
D » devient le registre rédigé ; les déclarations formelles écrites par
l'auteur restent intactes. Bandeau (une entrée par registre, « deux
fonctions », préalables au nouveau motif), exemples, README, manuels et
sources de tests suivent.

## 4.0.0 — Le vocabulaire du supérieur, jusque dans le rendu (8 novembre 2026)

Le nouveau vocabulaire est le cœur de la 4.0 ; il restait pourtant invisible :
le bandeau insérait les formes 3.9 (`<Soit>une fonction f(x) = x^2 - 5x + 6`,
`2*x`, `RR^+`) et la couche de réécriture retraduisait `<Soit>h : ℝ → ℝ, x ↦ x²`
en « Soit h la fonction définie par h(x) = x² », perdant ensembles et flèche.

**La fonction se compose comme au tableau.** La signature est lue et gardée par
l'objet fonction ; formelle (`f : ℝ → ℝ, x ↦ x²`) ou rédigée (`la fonction f :
ℝ → ℝ définie par f(x) = x²`), la déclaration prend un seul rendu, hors texte,
à gauche : « Soit f : ℝ ⟶ ℝ », puis « x ⟼ x² », la variable sous l'ensemble
de départ et ⟼ sous ⟶. Un nom de plusieurs lettres se compose droit, jusque
dans ses appels ; les morceaux prennent l'accolade des cas, « si » et
« sinon » en colonne. Une définition par morceaux ou récursive se calcule
nativement (5! = 120), SymPy ne suivant pas une récursion utilisateur.
`<Soient>f : … et g : …` déclare au pluriel ; `#g(3 ; 4)` interpole un appel.

**Les ensembles décorés.** `ℝ²*+` comme `ℝ*+²` donnent ℝ avec 2 en exposant et
∗+ en indice, en prose comme entre dollars ; `ℕ*`, `ℝ*−`, `ℤ−` de même. Les
décorations se tapent sur la ligne de la lettre.

**Le calcul suit l'écriture.** Les exposants Unicode se calculent (`x² + y²`,
`7²`), sans toucher aux chaînes ; `soient a, b ∈ ℤ tels que a = 3 et b = −5`
déclare et contrôle chaque valeur ; `pour n ∈ ℕ, allant de 2 à −1 par pas
de −1` parcourt dans le sens écrit et signale la sortie de ℕ (il ne
produisait rien). Le vrai signe moins remplace le trait d'union devant un
nombre ou une lettre et entre deux opérandes numériques, jamais dans une
source LaTeX ni entre deux mots.

**Migration.** Les formes 3.9 de fonction sont refusées avec la forme du
supérieur en exemple. Bandeau (57 entrées, six modèles nouveaux : fonction
rédigée, par morceaux, récursive, formelle, algorithmique), exemples,
README, guide, manuels et sources de tests passent au 4.0 ; les domaines
reprennent ceux posés dans `analyse.txt`. Les comparaisons A/B avec
l'oracle historique cèdent, sur les seuls extraits qui déclarent une
fonction, à une qualification native de la forme canonique.

## 4.0.0 — Les tableaux s'alignent d'eux-mêmes (8 novembre 2026)

Dans le volet Source, un tableau se tapait à l'aveugle : dès qu'une donnée
dépassait un arrêt de tabulation, ses voisines décrochaient, et les rangées
de continuation sous une entête fusionnée ne tombaient plus sous leur
colonne. Le transpileur gagne `layout/alignement.rs` : il attribue à chaque
jeton sa colonne par les règles mêmes de `lire_tableau` (pistes, entêtes,
fusions `-` et `:`, profondeur des entêtes de rangée), puis pose des
tabulations élastiques sur les arrêts de l'éditeur, tous les huit
caractères comme cosmic-text. La grammaire admettant une ou plusieurs
tabulations, seule la présentation change, et un filet le garantit : le
tableau est relu avant et après, l'alignement est abandonné si la lecture
diffère. Les boucles gardent leur bloc, une rangée au crochet encore ouvert
reste telle quelle, la forme englobante multiligne est reconnue, les
tableaux de signes et d'avancement sont écartés, les fins de ligne Windows
conservées. L'éditeur s'en sert à la tabulation, au retour à la ligne, au
collage et à chaque insertion depuis le bandeau ; le curseur suit son
jeton, une tabulation finale le fait attendre sous la colonne suivante, et
un seul Cmd-Z annule la frappe et l'alignement. Le retour à la ligne
reprend le retrait de la ligne précédente, l'augmente après une accolade
ouvrante, et l'accolade fermante tapée sur une ligne vide le rend.
README et guide l'exposent ; le guide et la règle normative du README
écrivaient encore la réaffectation `n = 13` : c'est `n ← 13`.

## 4.0.0 — Audit de pré-publication (8 novembre 2026)

Deux régressions levées : le relevé des origines de segments excluait les
déclarations, privant la ligne d'une déclaration de son ancre de
défilement ; une occultation faisait porter sur la variance les assertions
de l'écart type. La forme ouverte `<Ajuster>… aux données {…}` retombe sur
le calcul : le corps est replié dans la description quand les lecteurs
spécialisés ont tous décliné, sur le trajet natif comme sur l'oracle.
« Avec des bordures » est refusé sur le tableau (les filets se tracent
d'office), la grille lit enfin la couleur de « des bordures orange ». La
graine du CAS, périmée depuis l'évolution de `cas.py`, ne se chargeait
plus : régénérée (364 paires). Deux échappements doublés corrigés dans le
corpus ; les 101 replis natifs restants consignés dans
`docs/REPLIS_NATIFS_4_0.md`. Le filet du volet Source n'est plus recouvert
par le fond de l'éditeur ; l'historique d'annulation passe en `VecDeque`.

## 4.0.0 — Le focus insiste, l'affichage se dénude (8 novembre 2026)

Le repli du bandeau fonctionnait mais le focus ne tenait pas : posé par
l'opération au moment du message, il pouvait être repris par la fin du
cycle du clic ou le retour d'un dialogue natif, et il fallait encore
cliquer dans la source. `focalise_source` pose désormais le focus deux
fois : immédiatement, puis par un second passage 60 ms plus tard
(`FocusSource`), hors de toute rafale d'événements. Tous les chemins —
insertions, Nouveau, Ouvrir, Enregistrer sous, Exporter — passent par
lui. Le curseur, lui, était déjà au bon endroit : `jeton::ecrit` le pose
à la fin de l'insertion, donc à la ligne suivante puisque chaque modèle
se termine par un saut de ligne. Et les affichages du classeur quittent
leurs crochets : « #x », « #a #b », « #x : #{d[x]} » — la forme nue est
celle des interpolations éprouvées du langage, et l'entrée « valeur »
historique s'y aligne. Le garde-fou des 81 modèles couvre la nouvelle
forme comme l'ancienne.

## 4.0.0 — Le bandeau rend la main après usage (8 novembre 2026)

Insérer depuis le bandeau ou choisir une action du menu laissait le
panneau déployé sur certains chemins et, surtout, ne rendait jamais le
focus : il fallait recliquer dans la source pour continuer à écrire.
L'éditeur reçoit un identifiant focalisable (`id_editeur`) et une
méthode unique, `rend_la_main_a_la_source`, referme le panneau, la
palette de symboles et la recherche, focalise l'éditeur et programme le
recadrage du curseur — un défilement annoncé, donc un écho pour la
synchronisation, jamais un geste. Elle est branchée sur toutes les
insertions (modèles, symboles, encadrement, validation de la recherche
syntaxique) ; les actions du menu Fichier focalisent l'éditeur à leur
retour : Nouveau et Ouvrir avec leurs retours en tête, Enregistrer sous
et Exporter à l'issue du dialogue, succès, échec ou abandon. La ligne
insérée revient ainsi sous le curseur dans la source, et l'aperçu la
recadre comme toujours par `garde_ligne_visible` à la composition
suivante. Les panneaux-formulaires (Document, Styles) restent ouverts :
on y enchaîne des réglages, pas des insertions.
Test : `une_insertion_referme_le_bandeau_et_programme_le_recadrage`.

## 4.0.0 — Le bandeau montre ce qu'il déclare (8 novembre 2026)

Le garde-fou a nommé son premier défaut, et il était antérieur à la
migration : « un caractère » n'a jamais été un type de valeur littérale
— c'est un type de saisie, le moteur le dit en toutes lettres dans
`conteneurs.rs` — et le bouton « soit e: un caractère = "A" » composait
déjà un refus en 3.9. L'entrée devient ce que le langage définit :
« soit e, un caractère, tel que e = <Saisir>{Quel caractère ?} ».
Ensuite, chaque insertion qui fait naître une variable la montre :
les déclarations, l'affectation groupée, la déliaison, les lois de
tirage et les vingt-quatre modèles de statistiques et d'algèbre
linéaire affichent leur(s) variable(s) par la forme prouvée « [#x] » ;
la boucle « pour k ∈ ⟦1 ; 10⟧ » et le « tant que » affichent k à chaque
tour ; le parcours quitte la liste pour le cas plus riche du
dictionnaire — « pour x ∈ d » avec « [#x] : [#{d[x]}] », clé puis
valeur. Les modèles à saisie n'affichent rien avant la réponse, à
dessein. Enfin le diagnostic d'une boucle non typée enseignait encore
la forme interdite par deux-points : il prescrit désormais
« pour k ∈ ⟦1 ; 10⟧ », « pour x ∈ ℝ, allant de a à b par pas de p » ou
« pour x ∈ conteneur », en accord avec le refus de
`langage/superieur.rs`.

## 4.0.0 — Le bandeau parle la notation du supérieur (8 novembre 2026)

Le moteur refusait désormais, à raison, ce que la saisie automatisée
insérait encore : les modèles du classeur dataient du typage 3.9 par
deux-points. Les 81 modèles de l'onglet Programmation et le préalable
« le type d'une variable » sont migrés vers la notation du supérieur,
dans les formes exactes que les tests de `langage/superieur.rs`
prouvent : ensembles par appartenance (« soit z ∈ ℤ tel que z = -7 »,
ℕ ℤ 𝔻 ℚ ℝ ℂ 𝔹, saisies comprises), autres types par apposition
(« soit nom, une chaîne de caractères, telle que nom = … », accord en
genre), styles par « défini par », fonctions par signature
(« soit la fonction carre : ℤ → ℤ définie par carre(x) = x × x » et
« soit divise : ℤ² → ℤ², (a, b) ↦ … »), déliaison par
« soient q, r ∈ ℤ tels que (q ; r) = … » — le p-uplet littéral est
admis à droite —, boucles par « pour k ∈ ⟦1 ; 10⟧ » et « pour x ∈ l »,
réaffectation par « ← », seul signe retenu, et conditions verbales
(« est égal à »). Restent en l'état, parce que le transpileur les
définit ainsi aujourd'hui : le bloc « soient { … } », « répéter … fois »
et les membres de classe (champs sans « soit », méthodes signées).
Le test `chaque_modele_de_programmation_compose_sans_refus` fait
désormais composer chacun des 81 modèles et refuse tout « ⚠ » dans
l'émission : le bandeau ne pourra plus se désaccorder du moteur en
silence.

## 4.0.0 — La page n'est remplacée qu'une fois sa texture montée (8 novembre 2026)

Les vidéos ont tranché : le sautillement n'était pas un défilement mais
une page blanche de une à deux trames, à l'arrivée de chaque raster.
Cause, documentée par Iced 0.14 lui-même : le pipeline wgpu ne téléverse
de façon synchrone que les images de moins de 2 Mio ; au-delà, un worker
asynchrone s'en charge et l'image n'est pas peinte tant qu'il n'a pas
fini. Nos vignettes de page font environ 11 Mo : chaque remplacement de
poignée laissait donc le fond blanc du conteneur pendant la montée.
Deux corrections. D'abord `image::allocate`, le remède officiel : la
nouvelle poignée est allouée avant d'être posée ; `VignetteAllouee` ne
remplace l'ancienne qu'une fois la texture garantie peignable, et
l'`Allocation` est conservée à côté de la poignée tant que la vignette
vit, ce qui la protège aussi de l'éviction du cache d'images. Ensuite le
raster porte l'empreinte de ses pixels (`Raster::pixels`) : quand une
page est re-rastérisée uniquement parce que ses spans ont glissé (la
quasi-totalité des 17/25 du profil), les pixels sont identiques — la
poignée existante est gardée telle quelle et rien n'est téléversé, pour
les vignettes comme pour les tuiles. La page reste couverte par la
vignette en place jusqu'à la bascule : plus de blanc à la frappe, et le
flux GPU tombe d'une quinzaine de pages par caractère à la seule page
réellement modifiée.
Test : `un_raster_identique_garde_sa_poignee_et_un_nouveau_attend_son_allocation`.

## 4.0.0 — Une notification de géométrie n'est pas un geste (8 novembre 2026)

Le saut à la frappe persistait : trois notifications de volet passaient
encore pour des gestes de l'utilisateur. D'abord le recadrage du curseur
(`montre_curseur`) défilait la source par un `scroll_to` nu, sans
s'annoncer ; en saisie, le curseur longe le bas de la fenêtre, le
recadrage partait donc à chaque caractère, et son atterrissage — reçu
sans attente — déclenchait la synchronisation de l'aperçu. Ensuite Iced
publie une notification à chaque relayout du volet : décalage immobile,
ou hauteur de contenu changée (reflux d'une recomposition, rangée
d'habillage gagnée ou perdue par la frappe dans l'éditeur) — rien n'y a
été défilé par personne. Trois corrections. Tout défilement programmé
passe par `programme_defilement` et se reconnaît comme écho : recadrage
du curseur, retours en tête de Nouveau et d'Ouvrir ; le `vers` nu
disparaît. Dans l'éditeur, la planification de composition précède le
recadrage, qui porte ainsi la révision courante au lieu d'être périmé
par elle. Enfin le verdict « geste » exige un décalage qui bouge
(au moins 0,5 px) à contenu stable (0,5 px près), première notification
exclue — le défilement lié à la molette et à la barre reste entier, et
le recadrage de la ligne éditée reste l'affaire de `garde_ligne_visible`.
Tests : `le_recadrage_du_curseur_s_annonce_et_son_echo_ne_resynchronise_pas`,
`un_relayout_du_source_ne_vaut_pas_un_geste_mais_un_defilement_si`,
`un_reflux_de_l_apercu_apres_composition_ne_tire_pas_la_source`.

## 4.0.0 — L'aperçu ne saute plus à la frappe (7 novembre 2026)

Le profil a désigné la cause : une boucle de rétroaction entre les deux
volets. Un défilement programmé atterrissait à un ou deux pixels de sa
cible (arrondi, butée) ; la réception prenait cet écart pour un geste de
l'utilisateur et faisait suivre l'autre volet, qui à son tour… — rafales
de petits défilements, et sauts d'une page entière près de la fin du
document, où la règle « bas de la source = bas de l'aperçu » basculait à
chaque reflux du texte. Deux corrections. `synchro::recoit_defilement` :
tant qu'un défilement programmé est en attente, toute position autre que
le départ est sa réponse (écho, même imprécis) ; seul un défilement sans
demande en attente est un geste de l'utilisateur. Et une composition ne
resynchronise plus l'aperçu sur la source : `garde_ligne_visible` ne
recadre l'aperçu que si la ligne éditée en sort (marge de 15 %), en la
plaçant au tiers haut. Test : `la_reponse_imprecise_a_un_defilement_programme_n_est_jamais_un_geste`.

## 4.0.0 — Graine sur le corpus publié, profil de l'aperçu (7 novembre 2026)

Le fabricant de graine tentait de desceller `corpus/corpus.db`, qui est
l'atelier en clair : « fichier scellé illisible ». Il lit désormais le
corpus publié, celui qu'embarque le binaire et que reçoivent les
utilisateurs, par la nouvelle `docdg_corpus::composants_publies()`.
Sous `DOCDG_PROFIL=1`, chaque composition rapporte le nombre de pages dont
l'empreinte a changé (donc re-rastérisées) et tout défilement de
synchronisation programmé sur l'aperçu, pour qualifier le saut visuel
signalé à la frappe.

## 4.0.0 — Phase 3 : le matériel d'avant le saut reste au chapitre précédent (7 novembre 2026)

La garde des bornes refusait toute ligne Typst rattachée à la ligne de
frontière k mais émise avant le saut faible — espacement des lignes vides
qui précèdent la frontière, que le découpeur de segments attribue à la
ligne suivante. Ce matériel se peint avant le saut, donc sur la dernière
page du chapitre précédent, où la découpe le laisse : la borne haute d'un
chapitre inclut désormais la frontière suivante. Le refus éventuel nomme
la ligne docdg, les bornes et le texte de la ligne fautive.

## 4.0.0 — Phase 3 : la coupe passe après le transpileur (7 novembre 2026)

Erreur d'architecture corrigée. Transpiler chaque chapitre séparément
perdait l'état documentaire du transpileur : le diagnostic l'a montré en
page 6, numéros de chapitres et de sections repartis à 1. Le moteur ne
coûte que quelques millisecondes sur le document entier ; ce qui coûte,
c'est Typst. Désormais le document est transpilé une fois, comme le
monolithe, et `typst_pont::decoupe_emission` découpe le Typst émis aux
frontières, retrouvées par la table des lignes de l'émetteur : numérotation
exacte par construction. Gardes : saut faible à chaque frontière, aucune
ligne hors frontières, ni note, ni sommaire, ni requête documentaire dans
le corps ; contrats recomptés par chapitre. Ancres relevées en lignes
globales, `ancres_des_structures` appliqué au document fusionné. Le test
A/B compare désormais toutes les pages. `compose_par_chapitres` prend la
source entière ; la garde d'entête devient sans objet et disparaît.

## 4.0.0 — Phase 3 : le chapitre autonome est la tranche exacte (7 novembre 2026)

Le diagnostic d'une ligne a localisé l'écart en page 0, c'est-à-dire dans
le chapitre 0, sans aucun recalage en jeu : la source du chapitre différait
de celle du monolithe. `source_autonome` normalisait `<page suivante hN>`
en `<hN>` ; or l'émetteur écrit pour la première forme un marqueur
d'origine de rupture et un saut faible — absents du chapitre normalisé.
La normalisation, inutile (un saut faible en tête de document est sans
effet), est retirée : un chapitre autonome est l'entête suivie de la
tranche exacte, et son émission est celle du monolithe au mot près. Le
test du découpeur devient `la_source_autonome_est_l_entete_et_la_tranche_exacte`.
Le test A/B, s'il échoue encore, rend en une ligne les bandes de pixels
divergents et la première ligne de source Typst où chapitre 0 et
monolithe se séparent.

## 4.0.0 — Phase 3 : pied de page par numbering et test au diagnostic d'une ligne (7 novembre 2026)

Le pied de page recalé est désormais rendu par
`numbering("1 / 1", counter(page).get().first(), total)` — le chemin de
code exact que `display("1 / 1", both: true)` emprunte en interne — au
lieu d'une concaténation de deux contenus dont le façonnage pouvait
dévier du monolithe. Et le test A/B ne déverse plus jamais les octets
d'une image : à l'écart, il rend une ligne — nombre de pixels différents
et zone exacte — qui localise immédiatement un pied de page ou une
frontière de chapitre.

## 4.0.0 — Phase 3 : l'émission technique devient monoligne (7 novembre 2026)

Le refus parlant a désigné le dernier verrou : « entête à corps non vide
(100 octets) » — la seconde moitié de la ligne des contrats, coupée par un
saut de ligne interne sans fonction entre ses deux métadonnées, n'était
plus classifiable comme préambule. Le saut devient un espace : une
instruction, une ligne, et la garde d'entête comme le point d'injection de
la couture reposent sur un préambule intégralement ligne à ligne. Le test
A/B gagne l'export PDF du document cousu, qui clôt la couture PDF de la
phase 4 par construction (même document fusionné).

## 4.0.0 — Phase 3 : l'émetteur réel, l'ancre physique et les refus parlants (7 novembre 2026)

Le pied de page partagé avait été extrait dans `sortie.rs` — qui est
l'oracle historique sous `#[cfg(test)]`, pas l'émetteur de production
(`typst_natif::emet`) : la release ne compilait pas. L'oracle est restitué
à l'octet près et `pied_de_page_numerote` vit désormais dans
`typst_natif`, utilisé par l'émission et par la couture. Cause du refus
persistant du test : les contrats de métadonnées étaient conditionnés à
`counter(page).get().first() == 1`, qu'aucune page d'un chapitre recalé
n'atteint jamais — les marqueurs manquaient, la couture échouait. La
condition dit maintenant ce qu'elle a toujours voulu dire : première page
physique, `here().page() == 1`, insensible aux recalages ; constante de
génération du cache bougée (`v4-ancre-page-physique`, invalidation propre
des caches disque existants, une fois). Enfin `compose_par_chapitres`
rend un motif de refus au lieu d'un silence : le test l'affiche à
l'échec, et `DOCDG_PROFIL=1` trace « couture refusée : … » dans
l'application.

## 4.0.0 — Phase 3 : la garde d'entête devient syntaxique (7 novembre 2026)

La garde « entête sans peinture » compilait l'entête seule et parcourait
les cadres : elle y voyait le pied de page « 1 / 1 » et refusait toute
couture, y compris celle du test A/B. Le mobilier de page n'est pas un
corps : il vient des `#set` du préambule et chaque chapitre le repeint à
l'identique. La garde est donc redéfinie sur notre propre émission —
`convertit` assemble préambule puis corps, rien après —, par
`typst_pont::corps_apres_preambule` : l'entête est admise si son Typst
émis est blanc après le préambule. Le détecteur de peinture
(`peint_quelque_chose`, `frame_peinte`, cache associé) est retiré.

## 4.0.0 — Chantier 4, phase 3 : la composition cousue en production (7 novembre 2026)

La couture quitte le banc : `typst_pont::compose_cousue` compose chaque
chapitre dans son propre passage du Monde, concatène les pages en un
`PagedDocument` unique et relève liens, destinations, champ et valeurs sur
le document fusionné ; `lance_composition` l'active dès 8 chapitres
(`DOCDG_COUSU`) quand les saisies sont vides, avec repli monolithique
intégral sur tout refus ou toute erreur. Les numéros de pages sont recalés
par injection en fin de préambule (`counter(page).update` et pied de page
au total littéral, fabriqué par `sortie::pied_de_page_numerote`, désormais
l'unique source du pied de page). Caches générationnels par empreinte :
segments (une édition ne recompose que son chapitre), pages par source
brute, relevés d'ancres partagés avec le monolithe. Gardes : entête qui
peint, saisies, valeurs, chapitre sans préambule → monolithe. Test
`la_couture_peint_identique_au_monolithe` : tailles, rasters pixel à pixel
(pieds de page compris) et ancres identiques entre les deux voies. Détail
du contrat dans docs/CHAPITRES_COUSUS.md.

## 4.0.0 — Langage : la réaffectation reste au seul signe « ← » (7 novembre 2026)

Question ouverte depuis l'audit, tranchée pour 4.0 : le signe « = » ne vaut
pas réaffectation et reste refusé avec le message dédié. « ← » demeure
l'unique forme. À revoir ultérieurement si l'usage le réclame.

## 4.0.0 — Chapitres cousus : la règle du titre sous accolade précisée (7 novembre 2026)

Deux tests du découpeur décrivaient la même syntaxe — un `<h1>` sous une
accolade ouverte — avec deux verdicts opposés. Le contrat tranche, dans le
sens de la peinture : un titre sous accolade appartient à son conteneur,
donc au chapitre courant, et n'est jamais une frontière ; à chaque frontière
la profondeur est nulle par construction, si bien qu'aucun objet ne peut
être à cheval. Le refus porte sur le déséquilibre lui-même (accolade jamais
refermée, ou fermée en trop). Le test `une_accolade_a_cheval_refuse_la_decoupe`
devient `un_titre_sous_accolade_reste_du_contenu_et_le_desequilibre_refuse`
et vérifie les quatre cas ; `docs/CHAPITRES_COUSUS.md` est aligné. Le banc
du jour via le découpeur de production : 240 pages, inc monolithe 119,4 ms,
inc d'un chapitre 1,1 ms — rapport 113,4×, crête 695 Mo.

## 4.0.0 — Correctif : `pub mod chapitres` sous la mauvaise garde (7 novembre 2026)

L'insertion de la phase 2 avait placé `pub mod chapitres;` entre
`#[cfg(feature = "qualification")]` et le `pub mod qualification;` que cet
attribut gardait : sous les features par défaut, `chapitres` était compilé
hors-jeu (E0432 sur le `pub use`) et `qualification` avait perdu sa garde.
L'ordre est rétabli dans `transpiler/src/lib.rs` — `chapitres` libre,
l'attribut rendu à `qualification` — sémantique d'origine restaurée à
l'identique.

## 4.0.0 — Cible de test de la lib du transpileur réparée (7 novembre 2026)

`default-members = ["app"]` fait que `cargo test` à la racine ne construit
que l'application : la cible de test de la lib `docdg-transpiler` n'avait
jamais été compilée seule, et `cargo test -p docdg-transpiler` a exposé des
tests historiques préexistants non gardés — exactement ce que la
qualification finale `--workspace --all-features` aurait rencontré.

Mise en conformité avec la convention du dépôt (`#[cfg(fixtures)]` pour les
captures historiques figées, comme côté app) : les tests à `include_str!`
de fixtures absentes de l'arborescence sont gardés par `#[cfg(fixtures)]`
— `natif.rs` (deux tests de continuation de titres et leur auxiliaire
`titres`), `natif_navigation.rs` (étiquette dupliquée),
`natif_saisies.rs` (quatre tests de saisies), `natif_structures.rs` (un
test de plan sous rangée et les deux modules entiers
`tests_colonnes_reglees_finales` et `tests_grilles_intrinseques_finales`).
Le module de tests diophantien, qui compare au calcul historique, passe
sous `#[cfg(all(test, feature = "reference-historique"))]` avec ses appels
`prose`/`bezout_tex` qualifiés `super::super::` pour compiler réellement
sous `--all-features`. Le test de moyenne pondérée de
`statistiques/local.rs` appelle un accesseur `historique()` qui n'existe
sur `EtudeGraphique` sous aucune configuration : il rejoint le tiroir
`#[cfg(fixtures)]` en attendant son accesseur — à trancher avant 4.1.
Variable inutilisée soulignée dans `statistiques/discrete.rs`. Les tests
vivants de ces modules restent actifs ; `cargo test -p docdg-transpiler`
compile et tourne désormais.

## 4.0.0 — Chantier gros documents 4/5, phase 2 : découpeur de production (7 novembre 2026)

Le banc a rendu son verdict (120 chapitres, 240 pages, M5) : incrémental
monolithe 102,2 ms contre 1,1 ms pour le chapitre seul — rapport **97×**,
crête mémoire 697 Mo. La phase 2 du contrat est donc implémentée.

**`docdg_transpiler::decoupe_chapitres`** (`transpiler/src/chapitres.rs`,
exporté par `lib.rs`). La frontière est la division de tête du niveau le
plus élevé présent dans le document — h0 si le document a des parties, h1
sinon — sous les deux formes `<hN>` et `<page suivante hN>`, reconnue hors
accolades seulement. `Decoupage` rend l'entête et les chapitres verbatim
(recouture = identité octet à octet) et `source_autonome(k)` fabrique le
document d'un chapitre : entête préfixée, `<page suivante hN>` normalisé en
`<hN>` en tête. Refus en `None` — repli monolithique, jamais une couture
fausse : accolade à cheval sur une frontière ou jamais refermée, document
sans division de tête, et toute déclaration globale (`soit`, `soient`,
`<Soit>`, `<Soient>`) hors accolades après la première frontière, la passe
de réutilisation n'existant pas encore. Sept tests dans le module
(identité, normalisation, frontière au niveau le plus élevé, h1 sous
accolade ignoré, refus d'accolade à cheval, refus de déclaration tardive,
déclaration d'entête admise).

Le banc (`mesure_trajet.rs`) utilise désormais ce découpeur de production
au lieu de sa copie locale, supprimée ; le test
`le_synthetique_se_decoupe_et_se_recoud_sans_perte` passe par lui et
vérifie en plus les sources autonomes. `docs/CHAPITRES_COUSUS.md` consigne
le verdict du banc et l'état des phases.

## 4.0.0 — Chantier gros documents 4/5, phase 1 : banc des chapitres cousus et règle de frontière (7 novembre 2026)

Le chantier s'ouvre comme décidé : par le banc et par le contrat, avant toute
ligne dans le produit.

**Banc synthétique** (`app/src/mesure_trajet.rs`).
`document_synthetique(chapitres)` engendre un polycopié de mise en page pure
— titres, sections, prose, formules en ligne — sans calcul formel ni corpus,
pour que la composition soit seule mesurée ;
`DOCDG_SYNTHESE=120 cargo run --release -- --mesure synthese` (ou tout filtre
contenant « synthese ») le compose d'abord en monolithe (moteur froid, typst
froid, incrémental d'une édition au chapitre médian, page0), puis chapitre
par chapitre via `chapitres_du_synthetique` — somme et maximum des
composes, incrémental du seul chapitre médian — et imprime le rapport
inc monolithe/chapitre ainsi que la crête mémoire du processus
(`getrusage`, dépendance `libc`). Le découpeur normalise
`<page suivante h1>` en `<h1>` en tête de chapitre ; le test
`le_synthetique_se_decoupe_et_se_recoud_sans_perte` verrouille
découpe ∘ recouture = identité. Le nombre de chapitres se règle par
`DOCDG_SYNTHESE` (120 par défaut ≈ 400 pages) ; sans cette variable ni
filtre, `--mesure` reste exactement ce qu'il était.

**Règle de frontière** (`docs/CHAPITRES_COUSUS.md`). Noir sur blanc : la
frontière est la division de tête `<h1>`/`<page suivante h1>`, saut de page
garanti, aucun objet à cheval (contrôle d'accolades, repli monolithique sinon),
environnement propagé par la passe légère ; recalage des pages par
`counter(page).update(décalage + 1)` injecté en préambule de chapitre — une
édition qui ne change pas la pagination du chapitre k ne recompose que k ;
couture des ancres, liens, tuiles et PDF par table des cumuls ; numérotation
des titres et renvois déjà résolus par docdg à l'émission, donc insensibles à
la découpe. Phases 2 à 5 (découpeur de production, composition cousue dans
`typst_pont`, recalage et PDF concaténé, parallélisation facultative) y sont
ordonnées, avec qualification A/B d'identité de peinture contre le monolithe
et seuil d'activation mesuré au banc.

## 4.0.0 — Chantier gros documents 3/5 : mimalloc et instantanés Arc<str> (7 novembre 2026)

**Allocateur.** mimalloc devient l'allocateur global de l'application et du
fabricant de graine (`#[global_allocator]` dans `app/src/main.rs` et
`transpiler/src/bin/graine.rs`, dépendance `mimalloc = "0.1.43"`). Le moteur
et l'émission Typst vivent de petites allocations de chaînes : gain attendu
de 5 à 15 % sur le trajet de frappe, sans toucher une ligne de logique —
`--mesure` avant/après fait foi.

**Instantané figé du source.** `Content::text()` d'iced reconstruisait la
chaîne entière à chaque appel, et elle était reconstruite plusieurs fois par
frappe : pour l'historique d'annulation, pour la position du curseur, pour la
géométrie des rangées, pour les comparaisons du cache. `Docdg::texte_fige()`
mémoïse désormais un `Arc<str>` invalidé aux deux seuls points de mutation du
contenu (`perform` d'une édition, `remplace_texte`), aux côtés du cache de
géométrie existant. L'historique d'annulation stocke des `Arc<str>` : pousser
un état devient un partage O(1) du même instantané au lieu d'une copie
intégrale — quatre cents états d'un document d'un mégaoctet ne pèsent plus
quatre cents mégaoctets. Convertis à l'instantané : sélection et curseur,
recherche et remplacement, encadrement, insertions, pose de style, réglages,
annuler/rétablir, comparaison du cache disque, géométrie des rangées.
`lance_composition` et la sauvegarde gardent une `String` possédée : le
premier la range dans l'`Instantane` du cache, la seconde part sur le disque
— une copie par composition débondée ou par enregistrement, pas par frappe.
`texte()` demeure pour ces usages et se sert du même instantané.

## 4.0.0 — Chantier gros documents 2/5 : ancres par empreinte et raster spéculatif (7 novembre 2026)

**Ancres par empreinte** (`app/src/typst_pont.rs`). Le calcul des ancres
balayait chaque cadre de chaque page à chaque composition. Il se scinde : un
relevé par page des minima (span, hauteur) — ce qui ne dépend que du contenu
de la page — mémoïsé sous son empreinte `hash128`, et la résolution
span → ligne du source courant, seule part refaite à chaque frappe. Le cache
est reconstruit à chaque composition sur les seules empreintes présentes :
borné par la pagination, insensible aux décalages d'octets en amont (les
spans survivent au reparse incrémental, leurs positions sont résolues à
chaud). Une édition au milieu d'un document de n pages ne retraverse plus que
les cadres des pages dont le contenu a changé. Sémantique inchangée au bit
près (même min lexicographique (page, hauteur)), test d'équivalence
froid/chaud/décalé ajouté.

**Raster spéculatif** (`app/src/apercu.rs`, `app/src/main.rs`).
`tuiles_requises` prend un paramètre de préchargement
(`PRECHARGEMENT_VUES = 1,0` : une hauteur d'écran au-dessus et au-dessous) ;
le tri visible-d'abord et le plafond inchangé de 72 tuiles garantissent que
la spéculation n'évince jamais une tuile visible et n'ajoute aucun octet au
pire cas. Les tuiles spéculatives ne consomment que la capacité restante
(`MAX_RASTERS_EN_COURS` après les visibles) : au repos, les abords se
remplissent ; à la frappe, l'époque les annule comme avant. En mode
vignettes, la fenêtre passe à deux écrans au-dessus et trois au-dessous, le
tri par distance au centre restant premier servi. Appels de qualification et
de mesure figés à préchargement nul pour garder leurs chiffres comparables ;
test du cap et de la non-éviction ajouté.

## 4.0.0 — Chantier gros documents 1/5 : archive de calcul précompilée (7 novembre 2026)

Le mécanisme de graine embarquée existait (`graine.jsonl`, signé par le moteur
de calcul, fusionné au cache disque) mais rien ne le fabriquait et il ignorait
le corpus — d'où les 1 690 ms du premier `vitrine.txt`. Nouveau binaire
`cargo run --release -p docdg-transpiler --bin graine` : il rend les 23
exemples, les blocs des manuels, puis les 1 606 énoncés et 602 démonstrations
du corpus (corps refondus comme par `<Démontrer>`, donc requêtes identiques à
l'octet près à celles de l'exécution), et exporte l'archive triée et signée
(`exporte_graine`, `paires_connues` exposés par la crate). Le premier rendu
d'une source livrée devient une lecture de table ; SymPy ne se paie plus que
pour les expressions propres à l'utilisateur. Protocole consigné dans
`docs/COMPILER.md` ; le test `graine.rs` continue de verrouiller la
correspondance graine-moteur. À exécuter sur la machine de fabrication avant
publication, et après toute modification de `cas.py` ou du corpus.

## 4.0.0 — Audit de publication du 7 novembre 2026

Lot issu de l'audit final sur trois axes : langage du supérieur, cohérence
moteur-documentation-exemples, performances et mémoire.

**Langage.** L'écriture de la version précédente est refusée en source, avec un
message qui rappelle la forme attendue : `soit x: un entier = 3` (toutes
déclarations à deux-points, styles compris), `pour i: un type de a à b` et
`retourne` sont rejetés au profit de `soit x ∈ ℤ tel que x = 3`,
`soit s, une chaîne de caractères, telle que s = …`,
`soit h0, un style, défini par <…>`, `pour k ∈ ⟦1 ; n⟧` et `retourner`
(`transpiler/src/langage/superieur.rs`). Les signatures fléchées et les
méthodes à parenthèses des classes sont inchangées. La réaffectation ne
s'écrit que par `←`, insérée depuis le ruban Symboles : la graphie ASCII `<-`
n'est pas introduite, `x <- 5` ne se distinguant pas de la comparaison
`x < -5`. Les exposants des signatures couvrent désormais tous les chiffres,
y compris composés (`ℝ⁷`, `ℝ¹²`), avec correction d'un ordre inversé.
La réaffectation par signe égal (`n = n + 1`) reste comprise par le moteur
mais ne figure plus dans la documentation ; son refus demandera une analyse
de portée et reste à trancher.

**Cohérence.** Le README, `GUIDE_UTILISATEUR.md` et `MasterAgregation.md`
sont migrés au langage 4.0 (déclarations ensemblistes, forme à virgule,
`défini par`, boucles `⟦ ⟧` et `allant de … par pas de …`, `retourner`,
`selon la valeur de` documenté, règle d'or corrigée : verbe d'action à
l'infinitif). Les messages du moteur citent les formes 4.0
(`tournures.rs`, `rendu.rs`, `fonctions.rs`). `<Ajuster>` passe à l'écriture
moderne dans `statistiques-probabilites.txt` ; `algo.txt` ne mentionne plus
que `retourner`. Les sources des tests actifs sont converties ; les modules
`cfg(fixtures)` et `audit_chantier_08`, qui comparent des captures
historiques figées, restent à l'identique par construction. `BENCH.md` est
purgé de ses chapitres navigateur, WebKit et `outils/` disparus. La base du
corpus est auditée : 1 606 énoncés, 602 démonstrations, totaux conformes à
`Redaction.md`, zéro orphelin, zéro cycle, monotonie des dépendances
respectée, ancrages élémentaires tous « admis ».

**Performances et mémoire.** Le plafond du cache de pages pleines passe de
160 à 64 Mo par page (`typst_pont.rs`) ; la recherche des polices nommées est
mémoïsée entre deux frappes. La restriction du calcul des ancres aux pages
dont l'empreinte change est différée après la 4.0 : gain mesuré marginal
(typ_inc ≤ 7 ms) contre un risque sur la synchronisation source-aperçu.

## 4.0.0 — Variante hybride du 2 novembre 2026

- Fusion ciblée des deux archives ; voir `HYBRIDE.md` pour les 9 optimisations supplémentaires, les tests et les réserves.
- Le paragraphe historique « plus aucune ligne de commentaire » ci-dessous décrit la variante de l’ami ; **il ne s’applique pas à cette version hybride**, qui conserve les commentaires.
- Maintien de la version qualifiée de `vitrine.txt` et des outils CI/Cargo.

## 4.0.0 — 2 novembre 2026

### Audit de l'archive iced + Typst (2 novembre 2026)

- Mémoire : le cache de mémoïsation de Typst est désormais purgé après chaque
  composition (`comemo::evict`), comme le fait typst-cli ; sans cela il
  grossissait à chaque frappe pendant toute la session. Le cache des images
  enregistrées pour Typst est vidé avant chaque rendu.
- Saisie : une composition devenue périmée pendant la transpilation est
  abandonnée avant d'entrer dans Typst, au lieu d'être menée jusqu'au bout
  puis jetée ; chaque formule n'est plus reconvertie de LaTeX en Typst à chaque
  frappe (mémoïsation par formule) ; les feuilles de style du moteur ne sont
  plus réanalysées ni leur cascade reconstruite tant qu'elles n'ont pas changé.
- Réglure Seyès : une ligne entièrement enveloppée par un style (`<justifié>`,
  `<au centre>`, `<italique>`…) voyait ses lignes repliées s'empiler sur la
  première, parce que le texte enveloppé recevait des bords « baseline » sans
  hauteur ; les bords des lignes réglées sont désormais absolus, calculés
  en points depuis la taille de la réglure, ce qui tient le pas quel que
  soit le corps du texte enveloppé ; un style posé sur toute la ligne est
  remonté sur la ligne elle-même, et son alignement (centré, justifié…) est
  appliqué, ce qui ne l'était pas.
- Interface : le bouton ⇄ permute les volets Source et Aperçu, comme le
  bouton « Inverser » de la maquette ; le bouton ⊟ bascule entre la
  disposition côte à côte et la disposition superposée.
- Corpus : les 143 champs des sciences de l'ingénieur qui employaient
  l'apostrophe droite emploient l'apostrophe typographique, comme les trois
  autres matières ; le catalogue de `catalogues/corpus/` est régénéré et son
  vérificateur passe de nouveau. Cette correction a révélé une dépendance
  tue : « si_parcours_preuve_l2_d3 » cite le théorème de l'énergie cinétique
  de physique sans le déclarer ; la mention est ajoutée. Le contrôle des
  dépendances tues ne distingue plus l'apostrophe droite de l'apostrophe
  typographique, pour qu'une telle citation ne puisse plus lui échapper.
- Dépôt : plus aucune ligne de commentaire dans les fichiers Rust ; plancher
  Rust unifié à 1.92 dans l'espace de travail ; workflow GitHub et dossier
  `.idea` retirés ; `README.md`, `BENCH.md` et `docs/COMPILER.md` ne
  mentionnent plus la vue web, KaTeX ni WebKitGTK, et la recette Linux
  n'exige plus GTK.

## 4.0.0 — 22 octobre 2026

### Interface native iced et composition Typst (21 octobre 2026)

- Version 4.0.0 : l'interface affiche la version de l'espace de travail,
  désormais 4.0.0 ; la notice Linux de la distribution ne réclame plus
  WebKitGTK ni GTK (dialogues de fichiers par le portail XDG).
- Chantier 5, première brique : la cursive Marelle, que le moteur embarque
  en woff2, est convertie en TrueType (`app/polices/marelle-400-normal.ttf`,
  métriques d'origine : ascendante 1,44 em, descendante 0,96 em) et chargée
  par Typst avec les autres polices.
- Chantier 5 — réglure Seyès et cahier : un bloc `docdg-lignes` se compose
  en Typst. La réglure (symbole SVG partagé ou SVG complet) devient le motif
  de fond du bloc, répété sur chaque fragment quand le passage se coupe ;
  le bloc prend la largeur de sa réglure. Le calage reprend le calcul CSS :
  bords du texte à pas/2 ± (ascendante − descendante)/2 em, interligne nul,
  métriques lues dans les `@font-face` du moteur ; la ligne de base tombe
  sur le trait fort. Chaque ligne porte une espace sans chasse qui lui donne
  la hauteur d'un pas, et une formule ne fait pas grandir sa ligne. Un
  cahier en colonnes (`data-colonnes` plus grand que le nombre de blocs)
  coule son bloc réglé de colonne en colonne ; une rangée flexible ordinaire
  devient une grille. `seyes` (9 pages) et `vitrine` (16 pages) retrouvent
  la pagination de leur référence : les 23 exemples ont désormais
  exactement le nombre de pages de leur PDF de référence.
- Cahier, enchaînements : deux blocs réglés consécutifs se touchent, comme
  en CSS (aucun espacement autour d'un bloc réglé) ; la réglure et la marge
  rouge restent continues quand le moteur ferme un bloc autour d'un titre.
  La cursive, qui n'a qu'une graisse, reçoit un gras simulé (contour de la
  couleur du texte) ; les titres `h1`–`h6` et les `th` pris en ligne
  retrouvent le gras par défaut du navigateur.
- Cadres : `margin: auto` centre le cadre comme objet sans centrer son
  contenu ; `text-align` n'aligne que le contenu. Dans une rangée étirée
  (`align-items: stretch`, valeur par défaut), la hauteur naturelle de
  chaque cellule est mesurée et les cadres en `height: 100%` prennent la
  hauteur de la plus haute : les cadres côte à côte sont égaux.
- Cahier, calculs en fraction : la règle d'écriture sur Seyès est tenue —
  la ligne est le sol. Une ligne de calcul en fraction est abaissée de la
  hauteur de son axe mathématique : chaque barre de fraction se pose sur la
  ligne, numérateur au-dessus, dénominateur au-dessous, et les signes
  (+, −, ×, :, =) se calent sur la barre, donc sur la ligne. Les nombres et
  les lettres isolés hors fraction (`2/5 + 4 = 22/5`, `3 + 1/2 = 7/2`) sont
  relevés d'autant et reposent sur la ligne ; les fractions, qu'elles
  s'écrivent `frac(…)` ou `a/b`, restent entières. Les `span`, `sup` et `sub` du
  cahier ne comptent plus dans la hauteur de ligne (`line-height: 0`) : un
  mot plus gros, tel un « XXI » en Times italique 24 pt, n'agrandit plus
  sa ligne.
- Portabilité des polices : sur macOS, les PDF embarquaient les véritables
  Georgia et Times New Roman du système au lieu de Gelasio et Tinos, et les
  figures comme les signes rares (∎, ⩽, ☐, π, √, Ω…) prenaient des polices
  propres à la machine. Désormais : Georgia, Times New Roman, Arial, Times,
  Helvetica, Courier et les familles génériques désignent toujours les
  polices jointes, dans le texte comme dans les figures SVG (familles
  réécrites, famille par défaut posée sur chaque figure) ; toute liste de
  polices se termine par une chaîne de repli embarquée (Libertinus Serif,
  New Computer Modern Math, DejaVu Sans Mono) ; les polices du système ne
  sont chargées que pour les familles que le document nomme et que DocDG
  n'embarque pas (correctif : la fonction qui relève ces familles n'était
  compilée que pour les tests, d'où l'échec de `cargo run -p xtask`). Les
  23 références n'embarquent plus que des polices de
  DocDG ; elles sont recomposées avec le code final (filet tireté compris),
  pagination inchangée.
- `sinon si` fonctionne enfin : le moteur exigeait une accolade juste après
  `sinon` et abandonnait sans rien dire la branche `sinon si cond {`, au
  niveau du document comme dans les corps de boucle (les corps de fonction
  la géraient déjà). La chaîne documentée dans le README est désormais
  réellement évaluée : seule la première branche vraie est retenue. Trois
  tests (`transpiler/tests/sinon_si.rs`) la couvrent, ainsi que la
  sémantique de `selon la valeur de`, qui se traduit maintenant en une
  vraie chaîne `si … } sinon si … } sinon { … }` ; les intervalles ouverts
  (`]10 ; 20]`, `[25 ; 30[`) deviennent des doubles comparaisons.
- Aperçu : les liens internes des pages composées — entrées du sommaire,
  renvois — sont cliquables ; un clic fait défiler l'aperçu jusqu'à la
  page et la hauteur de la cible, comme les repères.
- Chantier 7 — vocabulaire du supérieur (première livraison). Une couche
  de réécriture, `langage/superieur.rs`, traduit en tête du rendu, ligne
  pour ligne et sans changer la numérotation, l'écriture du guide
  « Vocabulaire et syntaxe DocDG 4.0 » vers les formes canoniques du
  moteur, qui restent acceptées :
  - déclarations `soit n ∈ ℕ tel que n = 7` (ℕ, ℤ, 𝔻, ℚ, ℝ, ℂ, 𝔹),
    `soit A, une matrice 2×2 de rationnels, telle que A = …`,
    `soit h0, un style, défini par <…>`,
    `soient q, r ∈ ℤ tels que (q ; r) = divise(17 ; 5)` ;
  - fonctions `soit f : ℤ² → ℤ, (a, b) ↦ corps` (types produits avec
    `×`, puissances ℝ², listes, chaînes, classes, retours multiples),
    `soit la fonction g : ℤ → ℤ définie par g(n) = …`, et les deux formes
    `<Soit>f : ℝ → ℝ, x ↦ …` / `<Soit>la fonction f définie par f(x) = …` ;
  - boucles `pour k ∈ ⟦a ; b⟧`, `pour x ∈ [a ; b] par pas de p` (un pas
    négatif part de la borne haute), `pour k ∈ 𝔻, allant de a à b`,
    `pour n ∈ [100, 400, 1600]`, et `pour x ∈ collection` dont le type
    d'élément est inféré des déclarations, des paramètres de fonction et
    des littéraux de chaîne ;
  - réaffectation `x ← expr` (membre indexé compris), `retourner`,
    comparateurs en toutes lettres (`est supérieur ou égal à`…) et
    symboliques (⩽, ⩾, ≠), opérateurs ×, −, ÷, y compris dans les
    interpolations `#{…}` ;
  - `selon la valeur de x { … }`, traduit en une suite de `si` exclusifs
    (valeurs, listes de valeurs, intervalles, `ou`, `sinon`).
  Les 23 exemples publics sont réécrits dans ce vocabulaire (empreintes et
  références 4.0 mises à jour) et se composent sans alerte nouvelle. Reste
  à faire : README, manuels et modèles du ruban dans la nouvelle écriture.
- Variantes de police absentes : quand un texte demande l'italique ou le gras
  dans une famille qui n'a pas cette variante (Comic Sans MS n'a pas
  d'italique, Marelle ni italique ni gras), DocDG la simule comme le faisait
  le navigateur — lettres inclinées de 12° pour l'italique, contour épaissi
  de la couleur du texte pour le gras — au lieu de retomber sans rien dire
  sur le romain. Les variantes réellement disponibles sont relevées une fois,
  sur les polices embarquées et sur celles du système.
- `geometrie.txt` : sauts de page déplacés par l'auteur ; empreinte et
  référence 4.0 mises à jour (35 pages).
- Chantier 4, dernier point — encadré sécable : quand un cadre déclaré
  `sécable` se coupe, son filet devient tireté au point de rupture, en bas
  du fragment qui s'interrompt comme en haut de celui qui reprend ; les
  côtés restent pleins, le titre ne se répète pas, et le vrai haut comme le
  vrai bas du cadre restent pleins, coins arrondis compris. Le tireté
  reprend l'épaisseur et la couleur du filet déclaré. Un cadre qui tient sur
  sa page, ou un cadre insécable, garde un filet entièrement plein.
- Chantier 6 — bascule 4.0 :
  - **Marelle d'origine.** L'application embarque le fichier TrueType des
    auteurs (version 1.005), octet pour octet, avec sa licence
    (`app/polices/OFL-Marelle.txt`, jointe aussi à chaque paquet sous
    `licences/`). Le WOFF2 du moteur est régénéré par simple compression de
    ce fichier : plus aucune métrique réécrite, la fonte distribuée sous le
    nom réservé « Marelle » est celle des auteurs. Le calage sur la réglure
    reste obtenu par la composition.
  - **Références PDF.** Les 23 PDF de référence sont désormais ceux de la
    4.0, composés par Typst ; chacun a le nombre de pages de son homologue
    3.9. Les originaux de la 3.9 sont conservés dans `references-pdf/3.9/`.
  - **Documentation.** Nouvelle notice de l'interface (`docs/INTERFACE.md`) :
    bandeau et pastilles, rubans, volets, saisies, cahier, export, ligne de
    commande. README (titre, version, compilation, témoins du moteur,
    installation), guide de démarrage, CLUF (composants tiers : Typst,
    tylax, iced, rfd, tokio, resvg et polices du compositeur ; aucune
    préférence conservée) et licences des polices mis à jour pour la 4.0.
  - **Ligne de commande.** `docdg --version` affiche `DocDG 4.0`.
  - **Paquets Windows et Linux.** Flux d'intégration continue
    `.github/workflows/qualification.yml` : sur Linux, Windows et macOS, il
    lance les tests de l'espace de travail, vérifie `--version`, les
    contrôles du dépôt, puis fabrique et publie le paquet du système.
    L'outil de distribution n'exige plus Node.js quand aucun test
    JavaScript n'existe.
- `basique.txt` : l'âge se saisit comme un entier naturel ; empreinte du
  manifeste mise à jour.
- Saisies : l'indication du champ porte son article indéfini (« un entier
  naturel », « un booléen », « une chaîne de caractères »…) ; le bouton
  « Reprendre les saisies » est retiré — un clic sur une valeur répondue
  repose la question, l'ancienne réponse déjà dans le champ.
- Version : l'interface affiche « 4.0 » (majeure.mineure lue dans Cargo) ;
  l'« À propos » de macOS dit « DocDG 4.0 » (`CFBundleName` et
  `CFBundleDisplayName` à DocDG, version courte 4.0, version de
  construction 4.0.0).
- Colonnes : le nombre se donne en chiffres (`<Composer>sur 2 colonnes`) dans
  les exemples, le ruban, le README, `docs/CAHIERS.md` et les messages du
  moteur ; l'écriture en lettres reste comprise. Les empreintes du manifeste
  sont mises à jour.

- L'application devient native : interface iced 0.14 sans vue web,
  composition, aperçu et PDF par Typst 0.15.1. La crate `app/` (paquet et
  exécutable `docdg`) est remplacée ; tao, wry, muda, tungstenite, le HTML/JS/CSS
  de l'interface et l'export par Chrome sont retirés. L'outil de mesure
  `bench/moteurs` et son analyseur `bench/moteurs.py`, propres à la vue web,
  disparaissent avec eux.
- Tests et outils dont l'objet était la vue web retirés : contrôles du calage,
  de la pagination JavaScript, du transport WebView et du CSS d'impression
  (`tests/colonnes_impression.py`, `composition_simple.py`,
  `ressources_compilation_chantier3.py`, `exports_chantier4.py`,
  `chantier4_performances.py`, `performance_chantier4.py`,
  `recette_pdf_chantier3.py`, et les tests web de `finalisation_v7`,
  `regression_v4`, `regression_v8`, `hybride_3_9`) ; outils Chromium/Playwright
  de `outils/` ; préparation des polices KaTeX (`outils/polices_compilation.rs`,
  `bench/build.rs`). Le test de marges du CSS (`page_options`) disparaît : la
  règle d'espacement vertical est désormais garantie côté Typst.
- Le contrôle des modèles du ruban (`mathematiques_ensembles_probabilites`) et
  l'audit des notations (`outils/auditer_chantier3.py`) lisent
  `app/donnees/classeur.json`.
- `xtask` écrit la version de l'espace de travail dans `Info.plist` (qui
  restait figé à 3.4.0) ; sous Linux, la fenêtre porte la classe `docdg`
  attendue par l'entrée de bureau.
- Classeur reconstruit : onglets Saisie et Édition, sept intercalaires,
  cascades Actions, Mathématiques et Programmation, panneaux Fichier, Document,
  Styles et Corpus, recherche universelle (⌘ K, flèches, Entrée). Données
  reprises de `classeur.js` dans `app/donnees/classeur.json`, désormais leur source unique.
- Aperçu paginé par Typst, rastérisé page par page à la demande ; export PDF
  par `typst-pdf`, sans navigateur.
- Défilement lié Source ↔ Aperçu, sans bouton, fondé sur les positions des
  lignes dans les pages composées.
- Une instruction insérée occupe toujours sa propre ligne.
- Onglet Édition : enregistrement, masquage et restauration par le journal en
  tâche de fond.
- Chantier 1, socle : le moteur 3.9 (calculs Python compris) tourne dans
  l'application ; son rendu est traduit en Typst (`sortie.rs`), formules
  comprises (`maths.rs`, via `tylax`). Les 23 exemples se composent et
  s'exportent en PDF ; les 2 584 formules distinctes qu'ils produisent se
  compilent toutes. Voyants réels des quatre bibliothèques Python.
- Socle, compléments : sommaire confié à Typst (numéros de page exacts),
  présentation de la 3.9 (entrées en noir, retraits par niveau), titres
  visibles séparés des titres de signets ; interligne CSS restitué exactement
  pour les lignes vides (vérifié par un test de mesure) ; pied de page « n / N ».
- Chantier 2, formules (en cours) : systèmes `aligned` et `alignedat` sous
  accolade alignés comme en LaTeX, accolade centrée et proportionnée ;
  `\pmod` avec son espace ; formules à 1,21 em comme KaTeX ; espacement des
  formules centrées équivalent au CSS de la 3.9, avec cumul des marges entre
  deux formules consécutives ; matrices composées en style texte comme KaTeX,
  en ligne comme en bloc ; marge de 5 pt entre délimiteur et contenu pour
  `\left( \begin{matrix} … \right)`, contenu serré pour `pmatrix`, `bmatrix`
  et variantes, comme amsmath ; barre d'augmentation de `\begin{array}{cc|c}` ;
  virgule décimale collée aux chiffres, y compris dans les matrices ; valeurs
  absolues (`|x|`, `\lvert x\rvert`) composées serrées ; `\mathscr` en ronde ;
  figures SVG à largeur sans unité lues en pixels. Sur les 23 exemples, 19 ont
  exactement le nombre de pages de leur PDF de référence.
- Cascade CSS (`app/src/cascade.rs`) : les feuilles que le moteur émet dans
  son rendu (environnements, corpus, figures, frises) et la partie
  « document » de la feuille 3.9 (`app/donnees/feuille_3_9.css`) sont
  appliquées comme dans un navigateur : sélecteurs de classes et de balises,
  combinateurs descendant et enfant, spécificité puis ordre, styles en ligne
  prioritaires, héritage des styles de texte. Les règles de figures sont
  injectées dans chaque SVG. Définitions et propriétés retrouvent leur
  titre en gras et leur énoncé en italique, les niveaux du corpus leur gris,
  les titres leur taille de la 3.9. Sur les 23 exemples, 20 ont désormais
  exactement le nombre de pages de leur PDF de référence.
- `tests/consolidation3_9.py` referme ses connexions SQLite.
- Chantier 3, tableaux : le convertisseur de tableaux suit désormais le CSS
  au lieu d'imposer une grille pleine largeur. Largeur ajustée ou pleine,
  cadre de la table, filets de rangée et bordures de cellule côté par côté
  (cellules fusionnées placées dans la grille), hauteurs de rangée,
  alignements horizontal et vertical, marges internes plus le demi-interligne
  du CSS, fonds et hachures, marges et centrage. Les tableaux de signes et de
  variations retrouvent leur forme de la 3.9 : largeur ajustée, filet après
  la première colonne, valeurs étagées en haut ou en bas, doubles barres.
  Les rangées d'entête (`thead`, `tab-entete`, rangées de `th`) se répètent
  en tête de chaque fragment ; un tableau n'est sécable que s'il est déclaré
  `secable`. Les formules ne sont jamais mises en gras, comme dans KaTeX.
- La cascade reconnaît `:first-child` et `:last-child`.
- Blocs : pleine largeur par défaut comme un `div`, bordures côté par côté,
  rayons de coin par angle, marges internes conservées même sans fond,
  centrage par `margin: auto` ; un encadré est insécable par défaut et
  sécable s'il est déclaré `secable`. Les bandeaux de titre des encadrés
  occupent toute la largeur.
- Interface : le bandeau supérieur ne porte plus de ligne de mesures
  détaillées. Une pastille « Document » (voyant rouge pendant le chargement
  ou la recomposition, vert quand l'aperçu est à jour) affiche le temps
  global de chargement, remis à zéro à chaque ouverture ; chaque
  bibliothèque de calcul a sa pastille arrondie avec son voyant. Le panneau
  Fichier montre, à la place d'« En cours », le chemin de la source et celui
  du dernier PDF exporté, les erreurs d'enregistrement ou d'export en rouge
  dans le groupe concerné.
- Un `<` qui n'ouvre pas de balise est du texte, comme en HTML5 : les
  formules `\(p < 0,05\)` des tests statistiques ne tronquent plus leur
  paragraphe ; les nœuds de texte adjacents sont fusionnés.
- Chantier 4, colonnes : un passage en colonnes (`column-count`) se compose
  en colonnes équilibrées, gouttière et filet (`column-rule`) compris, et se
  poursuit sur la page suivante s'il la dépasse.
- Tableaux : une cellule alignée en haut ou en bas (rangées de variations)
  mesure son contenu sur son encre et garde 0,3 em jusqu'au filet ; les
  grandes formules (fractions, radicaux, ±∞) ne touchent plus la bordure.
- Notation : `pgcd`, `PGCD`, `ppcm` et `PPCM` sont des opérateurs droits du
  mini-langage, comme Card, Vect ou Ker.
- Exemples : `publication3.txt` et `algo.txt` n'emploient plus la notation
  LaTeX brute `\(…\)` mais la notation native `$…$`, comme les 21 autres ;
  `publication3.txt` reprend l'interligne 1,7 et le saut de page avant le
  passage en colonnes. Les empreintes du manifeste sont mises à jour.
- Saisies interactives, bloquantes, à droite de la question comme dans la
  console d'un IDE : une question `<Saisir>` en attente est composée dans
  l'aperçu avec son champ ; la position exacte du champ dans la page est
  demandée à l'introspecteur de Typst, et un vrai champ de saisie, à la
  taille du document et au zoom, s'y superpose et prend le focus. Entrée
  transmet la réponse au moteur, qui la valide selon le type déclaré ; une
  réponse refusée est signalée en rouge sous le champ. Chaque nouvelle
  question est amenée en haut des deux volets ; « Reprendre les saisies »
  efface les réponses.
- Volets : Source et Aperçu forment une grille à séparateur déplaçable à la
  souris ; un seul bouton bascule la disposition, côte à côte (⇄) ou source
  au-dessus de l'aperçu (⇅), proportion conservée ; Code et Aperçu masquent
  l'un ou l'autre. L'inversion des volets est retirée.
- Saisies : une réponse vide est signalée (« Une réponse est attendue. ») ;
  un refus dit simplement ce qui ne va pas (« « 3,5 » n'est pas un entier
  naturel. »), avec l'écriture attendue quand elle compte (virgule
  décimale, 3/4, 2 + 3i, oui ou non, une seule lettre).
- Moteur : un élément produit par une ligne précise d'un segment porte son
  décalage dans le segment, converti en numéro de ligne absolu à
  l'assemblage (retiré quand les numéros de ligne ne sont pas demandés) ;
  les saisies, regroupées en un seul segment, ont désormais chacune leur
  ancre, et le défilement lié ne se décale plus sur un bloc de questions.
- Saisies : un clic sur une valeur répondue (en bleu) repose cette seule
  question, l'ancienne réponse déjà dans le champ ; les zones cliquables
  sont situées dans la page par deux repères Typst, au début et à la fin de
  la valeur.
- Rubans : Mathématiques compte cinq domaines d'au moins trois catégories
  (nombres et calcul ; algèbre et arithmétique : sommes et produits,
  arithmétique et dénombrement, algèbre linéaire ; analyse ; ensembles et
  logique ; probabilités et statistiques).
- Le test de césure de `publication3` vérifie qu'aucune coupure n'entre
  dans la formule du PGCD, quelle que soit son écriture.
- Images : les images que le moteur émet en ligne (`data:` PNG, JPEG, GIF,
  SVG, WebP, en base64) sont décodées, déposées dans un registre adressé
  par leur contenu et servies à Typst comme fichiers virtuels ; largeur et
  hauteur viennent des attributs ou du style. Les pictogrammes au fil du
  texte et les illustrations des exemples réapparaissent.
- Blocs en ligne : `figure` et `figcaption` sont des blocs ; un élément
  `inline` ou `inline-block` n'est jamais pris pour un bloc par son parent ;
  un `inline-block` qui contient des blocs devient une boîte en ligne à
  largeur ajustée au plus large de ses éléments (grille d'une colonne),
  alignée selon son `text-align` — une figure pose sa légende sous l'image.
- Césure : les coupures viennent du moteur, comme dans la 3.9 (règles
  françaises, longueurs minimales, noms propres, sigles et formules
  épargnés) ; Typst n'utilise plus que ces tirets conditionnels. Le réglage
  `césure` du document est respecté ; `demonstration` porte exactement les
  3 802 coupures possibles de sa référence.
- Lignes isolées : `veuves` et `orphelines` du document règlent l'évitement
  des lignes isolées en haut et en bas de page.
- Formules en ligne : une formule peut empiéter d'un quart d'interligne
  au-dessus de sa ligne, comme le permet la boîte de ligne CSS, sans jamais
  toucher la ligne précédente. `demonstration` retrouve ses 35 pages : sur
  les 23 exemples, 21 ont exactement le nombre de pages de leur PDF de
  référence (restent les deux documents Seyès).
- Espace de travail : l'application est le membre par défaut ;
  `cargo run --release exemples/analyse.txt` lance docdg (et non plus
  l'outil de mesure).
- Ouverture : le document s'ouvre en tête, curseur et volets compris, y
  compris quand il est passé en argument au lancement.
- Défilement lié : le titre caché qui alimente le sommaire et les signets
  est écrit sur une ligne Typst sans correspondance dans la source ; les
  entrées du sommaire ne captent plus l'ancre des titres, et les ancres
  suivent l'ordre du document (le décalage entre Source et Aperçu
  disparaît).
- Formules : les accolades de cas (`cases`) sont aérées comme dans
  amsmath (cadratin entre les colonnes, rangées espacées) ; `\iff` donne
  la longue double flèche ⟺.
- Rubans : Mathématiques s'organise en cinq domaines (nombres et calcul,
  analyse, algèbre, ensembles et logique, probabilités et statistiques),
  puis catégories, puis formules ; Programmation sépare les saisies et le
  calcul matriciel (statistiques, algèbre, géométrie, extraction) des
  déclarations. Aucun premier étage ne dépasse cinq entrées.
- Rust 1.92 ou plus requis pour l'application (Typst 0.15).

## 3.9.0 — mouture unique de publication (17 octobre 2026)

### Synchronisation monotone à vitesse continue (17 octobre 2026 — finition)

- Table d'attaches source/rendu en coordonnées réelles de `scrollTop`, à bornes
  exactes, supprimant le décalage dépendant de la hauteur des volets.
- Interpolation d'Hermite monotone **PCHIP / Fritsch–Carlson** et inversion par
  dichotomie de la même courbe : continuité de vitesse sans à-coups de pente,
  sans oscillation ni rétrogradation entre deux instructions.
- Échantillonnage du volet pilote **à chaque trame du geste** ; une seule mise
  à jour de son suiveur par trame, sans amortissement.
- Géométrie invalidée lors d'un redimensionnement tardif de l'aperçu,
  chargement d'image/police ; recherche repositionnée avec le miroir réel.
- Test navigateur étendu aux pentes, réversibilité sub-pixel, limites exactes,
  changements tardifs de hauteur et lignes repliées.
  Voir `CORRECTIF_SYNCHRONISATION_HERMITE_20261017.md`.

### Correctif de synchronisation du défilement Source ↔ Aperçu (17 octobre 2026)

- Correspondance sémantique **continue et réversible** fondée sur les
  `data-ligne` déjà produits par le transpileur, y compris entre deux
  blocs et de part et d’autre d’un saut de page. Suppression des sauts
  provoqués par l’arrondi à l’instruction la plus proche.
- Défilement du volet suiveur appliqué immédiatement lors du scroll du
  pilote, sans animation amortie de 65 ms et sans rattrapage en retard ;
  les mouvements générés sont identifiés pour éviter une boucle d’écho.
- Compensation du décalage de bordure/padding du champ Source ; cache de
  géométrie recalculé après re-composition, redimensionnement et zoom.
  Désactivation de l’ancrage de défilement automatique des deux volets.
- Recette Chromium autonome : `python3 outils/valider_synchronisation_scroll.py`
  (aller-retour, centaines de pas, changements de page, bornes, événements
  natifs et zoom). Ce test nécessite Playwright uniquement côté développement.


### Correctif de synchronisation des sauts et exemples utilisateur (17 octobre 2026)

- Suppression ou rétablissement d’un saut explicite (`<page suivante>`,
  `<page suivante h1>`, etc.) : la mise à jour de l'aperçu déclenche
  désormais une pagination globale, sans reprendre d'anciennes pages devenues
  incompatibles. Les autres modifications gardent leur composition incrémentale.
- Les 23 exemples publics sont remplacés **à l'identique** par les textes
  retouchés par l'auteur, afin de respecter ses choix de pagination et le rendu
  de ses PDF (15 fichiers différents de la précédente référence).
- Les 23 PDF fournis sont conservés *sans modification* sous `references-pdf/`
  pour faciliter la validation visuelle ; ils ne sont pas régénérés par les tests.
- Empreintes SHA-256 et assertions de tests anciennes relatives à trois sauts
  de la vitrine mises en conformité avec ces sources de référence. La décision
  antérieure de supprimer ces sauts est donc **annulée** par l'auteur.
- Nouveau test Chromium `outils/valider_suppression_sauts.py` intégré à la
  recette navigateur : suppression, ajout et conversion en titre simple.

### Correctif de cohérence après les tests macOS du 17 octobre

- `vitrine.txt` : suppression de trois sauts de page non souhaités avant
  « La grammaire vectorielle », « Les sciences de l’ingénieur » et
  « Algèbre », conformément aux contrats déjà présents dans les
  tests Python et Rust. Les autres divisions et sauts restent intacts.
- Le test de vitrine clarifie que la transition explicite demandée concerne
  les cinq premières rubriques. Empreinte de référence régénérée.
- Diagnostic macOS communiqué : 8/8 tests de typage des boucles, 21/21
  de numérotation et 9/9 de notation réussis ; deux échecs de vitrine
  identifiés. L’alerte physique de non-homogénéité est volontaire.

Cette entrée remplace les notes de prépublication des deux branches : la
numérotation des titres, le contrat des boucles, les correctifs de répétitions
et de sommaires, et les consolidations successives y sont réunis. Les entrées
antérieures au 14 octobre restent le journal du tronc commun.

### Langage

- **Le contrat « aucun commentaire » est tenu partout.** Le signe `%` est
  l'opérateur modulo et rien d'autre : les cinq troncatures implicites qui
  subsistaient dans l'analyse des expressions, des systèmes, de la géométrie
  et du bloc `document {…}` sont supprimées, et les 106 lignes du manuel et de
  `Licence.md` qui se servaient de `%` pour annoter du code docdg sont
  réécrites, les explications passant hors du code dans des tableaux Markdown.
- **La variable de boucle porte son type et son article**, sur bornes comme sur
  conteneur, dans le document comme dans un corps de fonction. La séquence
  entière est confrontée au type déclaré avant le premier tour : une sortie de
  ℕ ne laisse plus de rendu partiel. Les bornes illisibles et le pas nul sont
  dits ; la variable masquée par une boucle retrouve sa valeur à la sortie.
  `répéter … fois` engendre la forme typée.
- **Un titre est numéroté**, comme en LaTeX et dans l'usage du supérieur :
  l'absence d'option vaut la numérotation décimale hiérarchique, `num` reste
  admis comme mention explicite, et la locution `sans numéro` — l'analogue du
  `*` de LaTeX — est la seule manière d'en priver un titre. Un titre sans
  numéro garde son ancre et ne consomme aucun compteur. Les contradictions
  (`sans numéro` avec une forme, `sans numéro` hors d'une division) sont
  refusées, et `Num` et `NUM` n'existent pas. Voir
  `CONVENTION_TITRES_3_9.md`.
- Dans une réglure Seyès, le verbe d'un bloc est canonisé avant d'être
  reconnu : `<On pose>` et `<Prouver>` y sont traités comme `<Soit>` et
  `<Montrer>` au lieu d'échapper au contrôle.
- Un entier écrit à la française se calcule juste — `1 000`, `12 345`,
  `1 234 567` — avec l'espace ordinaire, insécable ou fine. Seuls des groupes
  de trois chiffres sont absorbés ; `2 3` reste deux opérandes.

### Corpus

- **Quatorze circularités rompues.** Le validateur ne contrôlait l'acyclicité
  que sur les dépendances d'énoncé ; les prérequis déclarés par les
  démonstrations y échappaient. Quatre démonstrations dépendaient de leur
  propre énoncé (Taylor-Lagrange, Cauchy-Lipschitz, convergence de Newton,
  projection sur un convexe de Hilbert) et dix boucles mêlaient les deux
  couches, dont Thalès et sa version vectorielle, Fejér et les séries de
  Fourier, Gronwall et Cauchy-Lipschitz. Le lien fautif est ramené au rang de
  mention. `detecter_cycles` fusionne les deux familles de prérequis : la
  compilation échoue si la situation revient.
- Deux de ces boucles tenaient à une dépendance posée à l'envers, et c'est
  elle qui est retournée : `produit_fractions` dépend de `inverse_definition`
  — l'inverse précède le produit de fractions — et `potentiel_electrostatique`
  dépend du caractère conservatif du champ, dont il découle.
- `methode_laplace_demo` citait deux fois `convergence_dominee` : le même lien
  à deux rangs, pas une dépendance nouvelle. Doublon supprimé — 1 902 liens de
  démonstration, zéro cycle.

### Typographie et composition

- **L'espace fine revient devant `;` et `:` dans le LaTeX produit.** Comme
  LaTeX ignore les espaces en mode mathématique, un couple composé
  `({} ; {})` sortait `(3;4)` : la prose française exige l'espace, y compris
  dans une formule.
- Un dictionnaire s'affiche comme il s'écrit — `{"Marche": 5 ; "Bus": 3}` —
  deux-points collé du côté informatique, point-virgule espacé du côté
  mathématique.
- Une feuille qui ne porte qu'un filet, un fond, un dégradé, une bordure ou
  une ombre n'est plus tenue pour vide : seules les feuilles réellement vides
  sont retirées, les numéros de page et le sommaire suivant la pagination
  réellement émise.
- Un titre suit son premier paragraphe lorsque celui-ci bascule entièrement en
  page suivante ; les sauts explicites priment, et les trente sauts de page
  devant les titres de section des recueils sont rétablis — une page commence
  par un titre.
- Une page de continuation de sommaire porte au moins deux entrées.
- Correctif de l'écran noir après une réponse `<Saisir>` : les feuilles sont
  conservées dans la scène incrémentale hors écran.

### Interface

- **Une saisie refusée nomme le type attendu** et non « une réponse » : « Une
  chaîne de caractères est attendue — par exemple Émile. », « Un booléen est
  attendu — vrai, oui, faux ou non. »
- Le classeur ne laisse plus de trou : `le type d'une variable` y figure comme
  dans le moteur, `sans numéro` rejoint les formes de numérotation avec
  « automatique (num) » par défaut, et le filet entre colonnes retrouve son
  nom — la gouttière n'est pas du vocabulaire docdg.

### Performance

- **Les corps de fonctions et de blocs ne sont plus redécoupés à chaque
  passage.** `execute_texte` décomposait le texte d'un corps en instructions à
  chaque appel de fonction, à chaque niveau de récursion et à chaque tour
  d'une conditionnelle logée dans une boucle. La décomposition est mémorisée
  par fil d'exécution, indexée sur le texte du corps et partagée par `Rc` ;
  elle n'a lieu qu'une fois par corps distinct et par document, est vidée au
  début de chaque rendu en même temps que le budget de boucles, et plafonnée à
  1 024 corps.

### Outillage et distribution

- La fabrication du runtime est sérialisée par un verrou de fichier (Windows,
  macOS, Linux) ; le fichier provisoire ne perd plus son extension.
- **Un nom dupliqué fait désormais échouer l'empaquetage** au lieu de passer
  en avertissement : `creer_distribution.py` refuse une archive dont deux
  entrées portent le même chemin, à l'écriture comme à la relecture. La
  fixture de `tests/qualification_multiplateforme.py`, qui fabrique
  délibérément un doublon pour vérifier qu'il est refusé, ne laisse plus
  échapper l'avertissement de `zipfile` qu'on prenait pour un défaut.
- Tests ajoutés : `boucles_typage`, `modulo_sans_commentaires`,
  `hierarchie_exemples`, `diagnostic_alertes_publics`, `numerotation`,
  `tests/consolidation3_9.py`, recette Chromium étendue aux filets, fonds et
  bordures.
- Les empreintes de `tests/reference_3_9.json` sont régénérées sur les 23
  exemples et les 40 fixtures de cette mouture.

### Recueils

- Vingt sections tautologiques supprimées dans huit recueils publics, les
  titres de notions promus d'un niveau et les vrais titres thématiques
  conservés ; les trente-cinq options `num` devenues inutiles sont retirées.

### Reste à qualifier nativement

La suite Cargo, le rendu mathématique, la pagination réelle et l'export
PDF/PNG n'ont pas pu être exécutés ici. Voir `PUBLICATION_3_9.md`.

## 3.9.0 — Stabilisation de la composition V9 (14 octobre 2026)

- Maintien anticipé des titres avec leur début de section, leurs cadres ou
  leurs figures, y compris dans la composition accélérée par lots.
- Les démonstrations ne laissent plus la mention « Démonstration. » seule en
  bas de page ; découpe par étapes conservée pour les preuves longues.
- Maintien des premières lignes des boucles et des introductions graphiques ;
  sauts de page explicites inchangés.
- Banc Chromium de 90 situations de pagination et non-régression des six
  saisies de `basique.txt` ; voir `docs/STABILISATION_COMPOSITION_V9.md`.

### Correctif de la composition interactive — V8 (14 octobre 2026)

- Correction de l’écran noir après une réponse `<Saisir>` : conservation des feuilles dans la scène incrémentale hors écran.
- Ajout des tests de régression du moteur de pagination et des six saisies de `basique.txt`.
- Graine scientifique V7 inchangée ; aucune modification de la syntaxe docdg ou de son moteur de calcul.

## Candidat hybride 3 — qualification du manuel (14 octobre 2026)

- Correction de **166 annotations `%` invalides** dans les blocs docdg du
  README (165 occurrences) et de `Licence.md` (une occurrence). Les exemples
  restent exécutables ; les notes explicatives sont déplacées **hors du code**
  dans des tableaux Markdown. Aucun calcul modulo ni pourcentage réel ne
  doit être supprimé.
- `transpiler/tests/manuels.rs` ne traite plus `%` comme un début de commentaire
  lorsqu'il extrait les clés de configuration.
- Contrôle transversal des blocs `docdg` dans les manuels ajouté à la recette
  Python. Le test Rust `readme.rs` affiche désormais les diagnostics concrets
  et ne dédouble plus le même avertissement.
- Le journal macOS du 14 octobre a révélé l'échec du test de documentation
  `chaque_bloc_du_manuel_rend_sans_erreur`, après de nombreux tests réussis.
  Relancer la qualification complète sur les trois OS avant toute publication.

## Candidat hybride 2 — 14 octobre 2026

- Base technique `docdgcl2` : tests de fermeture des dépendances du corpus,
  banc `ouverture`, jalons `DOCDG_CHRONO`, corrections éditoriales de la base.
- Contrat de langage confirmé : aucun commentaire dans docdg ; `%` est modulo.
  Suppression des troncatures implicites par `%` dans la lecture des réglages,
  les constructions multilignes et plusieurs commandes mathématiques.
- Tests de non-régression `%` et outil local de qualification consolidé.
- Les trois compilations restent natives (macOS / Windows 11 / Fedora).
- Contrôles Rust et fidélité des PDF **à exécuter** avant publication.

## Mouture hybride 3.9 — fusion des deux chantiers (14 octobre 2026)

Cette révision réunit les deux branches issues du 12 octobre : la poursuite du
chantier 4 (fiabilité avant publication, pagination navigateur) et le chantier
d'optimisation du moteur et du démarrage. Les deux ne se recouvraient nulle
part ; aucune modification n'a dû être arbitrée.

### Optimisations du moteur et du démarrage

- `corpus/` : la validation à chaque lancement ne repasse plus la totalité des
  1 606 énoncés et 602 démonstrations. Les contrôles coûteux — vérification de
  prose, résolution des symboles, balayage des corps de démonstration — se
  limitent à la portée réellement touchée par la personnalisation de
  l'enseignant. Tous les contrôles structurels (références pendantes,
  monotonie, cycles, doublons d'identifiant, de titre et d'alias) restent
  globaux et inchangés.
- `app/src/page.rs` : la page d'interface s'assemble en une seule passe sur un
  tampon pré-dimensionné. Le base64 des 36 polices s'écrit directement dans la
  sortie, les polices KaTeX se substituent en un balayage unique au lieu d'un
  `replace` par police, et les six marqueurs de `index.html` se remplissent
  d'un seul parcours au lieu de six copies intégrales de la page.
- `app/src/main.rs` : la charge envoyée à la vue web s'échappe et s'enrobe dans
  un seul tampon, au lieu de deux copies complètes du HTML par rendu.
- `transpiler/src/layout/rendu.rs` : la lecture d'une balise ne recopie plus la
  totalité du texte qui la suit lorsqu'il s'agit seulement d'en lire le verbe ;
  `subst_var` n'appelle le traitement des groupes de calcul que s'il y en a.
- `transpiler/src/layout/controle.rs` : substitution de variable précédée d'un
  test de présence, consommation de la source par `drain` au lieu d'une recopie
  par itération, remplacement des mots sans vecteur de caractères intermédiaire.
- `transpiler/src/utils/texte.rs`, `maths/geometrie.rs`, `python/pont.rs` :
  chemins rapides ASCII, balayage linéaire là où il était quadratique, archive
  des échanges Python tamponnée et vidée en fin de rendu.
- Nouveau banc `bench --bin ouverture` : coût du chargement du corpus et du
  premier rendu, hors interface. Jalons natifs sous `DOCDG_CHRONO`.

Aucun gain chiffré n'est revendiqué ici : les mesures d'origine ont été prises
sous Chromium et sur une seule machine. La comparaison qui fait foi est celle
du banc, relevée sur chaque système avant et après.

### Correctif de la portée réduite

La portée réduite, telle qu'elle arrivait, comparait un ensemble plat
d'identifiants aux seuls identifiants d'énoncés. Trois contrôles pouvaient être
sautés à tort : une grandeur ou un cadre supprimé ou redéfini laissait sans
vérification les énoncés qui le citent, une démonstration supprimée laissait son
énoncé porteur sans contrôle de couverture, et un titre d'énoncé modifié n'était
plus confronté aux démonstrations intactes.

La portée est désormais fermée par propagation : une démonstration touchée tire
son énoncé, un énoncé dont une grandeur citée ou un cadre d'hypothèse est touché
entre dans la portée, et les démonstrations rattachées à un énoncé examiné
suivent. La fusion enregistre en outre l'énoncé porteur d'une démonstration
retirée ou remplacée, seule étape qui connaisse encore ce lien. Le balayage des
dépendances tues travaille sur deux automates : les démonstrations examinées se
confrontent à tous les titres, les démonstrations intactes aux seuls titres
touchés. Quatre tests dans `corpus/tests/portee_surcouche.rs` ferment chaque cas
et vérifient qu'une démonstration sans rapport n'est pas rebalayée pour rien.

### Abandon des workflows, confirmé dans le code

Le workflow de qualification Windows/Linux est retiré, conformément à la règle
déjà énoncée dans `BENCH.md` : depuis la 3.9, chaque exécutable se compile sur
une machine du système visé. Les scripts de qualification
(`outils/qualifier_distribution_multiplateforme.py`,
`tests/qualification_multiplateforme.py`) sont conservés et font le même
travail en local. `docs/COMPILER.md` et `docs/QUALIFICATION_WINDOWS_LINUX.md`
sont réécrits en conséquence.

### Base du corpus

- Les indications de provenance introduites avec les sciences de l'ingénieur
  sont retirées de 102 notes (76 énoncés, 26 démonstrations) : la règle du
  corpus est qu'une entrée moissonnée ne porte ni ouvrage, ni fichier, ni ligne.
- Trois écarts typographiques corrigés : deux intervalles écrits en prose
  passent en notation mathématique avec l'espace française (`$]0 ; 1]$`,
  `$[0 ; 1]$`), et une abréviation « ex: » devient « par exemple ».
- Vérifications passées sans anomalie : aucune référence pendante, aucun cycle
  de prérequis, aucune rupture de monotonie (ni entre énoncés, ni en
  démonstration), aucune collision de titre ou d'alias, aucun ancrage
  « démontré » sans démonstration au niveau, aucun `$` non refermé.
- **Reste à traiter avant publication** : 164 entrées de sciences de
  l'ingénieur portent encore un marqueur de relecture (« Référentiel éditorial
  à relire avant diffusion », « Répartition à relire au regard des capacités
  par classe », « Relecture scientifique indispensable »), et 26 démonstrations
  ont un champ `methode` qui nomme une source au lieu d'une méthode. Ces
  marqueurs ne sont pas retirés : ils disent l'état réel du contenu, et seule
  une relecture scientifique peut les lever.

### Pagination

La marge de prédiction des lots passe de 0,9 à 1,0, en même temps qu'un lot
débordant conserve désormais les blocs qui tiennent au lieu d'être rejeté en
entier. La géométrie est mesurée après pose dans les deux cas : la pagination
produite est identique, seul le nombre de passes change.

## Qualification multiplateforme Windows / Linux — 14 octobre 2026

- Recettes de qualification distinctes pour Windows x64 (MSVC/WebView2) et Linux x64 (Ubuntu 22.04/WebKitGTK 4.1), conduites à la main sur une machine de chaque système.
- Vérification native du runtime CPython, des quatre modules scientifiques, du format de l'exécutable, du contenu de l'archive Python embarquée et de la distribution ZIP.
- Ajout d'une notice aux archives Linux : un binaire ZIP avec dépendances système n'est pas un AppImage.
- Documentation de qualification propre à chaque moteur WebView ; la pagination et le transpileur demeurent inchangés.
- Les compilations et essais réels sous Windows et Linux restent à effectuer sur les machines correspondantes.

### Chantier 4 — réutilisation locale sans repagination (13 octobre 2026)
- Conservation de la dernière composition réussie tant qu'une autre composition n'a pas abouti : les rendus annulés ne vident plus le cache des pages affichées.
- Pour une modification portant sur un seul paragraphe non scindé, essai de remplacement isolé sur une copie invisible de la page. La mise à jour n'est validée que si les positions et dimensions de tous les blocs de cette page restent inchangées ; sinon la pagination normale s'applique.
- Contrôles Chromium de l'équivalence avec le recalcul intégral, du repli en cas de débordement et de la conservation du cache après annulation.
- Comparaison indicative sur un même document de 18 pages : milieu 30,5 → 1,8 ms ; fin 15,3 → 1,9 ms (temps de pagination Chromium, non WebKit).
- Aucun changement du moteur Rust, des règles de césure ou du rythme d'attente entre trames.

- Chantier 4 (candidat WebKit) : placement par lots avec conservation du préfixe ajusté, motifs d'impossibilité de reprise, compteurs de lots et test de fidélité étendu. Aucun gain natif revendiqué avant mesure sur macOS.
## Chantier 4 — Optimisation candidate de la pagination native (13/10/2026)

- Profil WebKit réel sur `analyse.txt` (413 blocs, 32 pages) : première vue 1 789 ms, puis 1 033–1 064 ms ; pagination 1 001–1 027 ms après la première vue, dont 903–966 ms de calcul effectif. KaTeX n'est pas le goulet d'étranglement.
- Isolation des feuilles par `contain: size layout` uniquement en mode écran ; tailles A4 explicites préservées et CSS d'impression inchangé. Gain WebKit encore à confirmer sur macOS, aucun pourcentage supposé.
- En repagination partielle, mesure géométrique limitée aux blocs postérieurs aux pages reprises. Pas de modification des coupures, des numéros ni de la cadence entre trames.
- Nouveau profil natif : nombre de blocs initiaux communs et répartition du temps entre géométrie, lots, poses, réglages, lectures de hauteur, découpes et serrage ; aucune donnée source copiée.
- Suppression des commentaires `% Valeur fixe...` accolés aux déclarations dans `analyse.txt`, `algebre.txt`, `geometrie.txt`, `statistiques-probabilites.txt` ; les vrais opérateurs modulo restent intacts. Test anti-régression ajouté.
- Contrôles Chromium de recomposition partielle/intégrale sur 18 pages avec fractions, notes et sauts : pages et géométries inchangées. Validation chronométrique WebKit nécessaire avant adoption définitive.

## Chantier 4 — Correction de l’extraction du runtime (13/10/2026)

- Restauration de `extraire()` dans `outils/fabriquer_runtime.py` : la disparition de cette fonction provoquait un `NameError` après le téléchargement du runtime CPython, puis un échec NumPy et une compilation `release` impossible.
- Quatre nouveaux tests hors réseau : extraction de l’archive CPython, extraction de l’interpréteur de précompilation, fabrication synthétique de bout en bout, et rejet des chemins d’extraction dangereux.
- Diagnostic du build Rust corrigé : les certificats CA ne sont suggérés que lorsqu’il s’agit d’une erreur TLS ; aucun contournement de vérification HTTPS.
- Moteur Rust, pagination, interface et export PDF inchangés.

## Chantier 4 — Fiabilité du runtime scientifique (13/10/2026)

- Téléchargements du Python privé : prise en charge des autorités CA de confiance, préférence pour le `curl` système sous macOS, erreurs TLS et HTTP explicites ; vérification des SHA-256 maintenue.
- Compilation `release` : refus d'une distribution dont le runtime scientifique vérifié est absent ou périmé. Dérogation explicite réservée au développement (`DOCDG_SANS_RUNTIME`).
- Extraction : refus d'un runtime incomplet si son exécutable manque.
- Diagnostic et tests hors réseau : `outils/diagnostiquer_runtime_chantier4.py`, `tests/runtime_chantier4.py`.
- Aucun changement du moteur mathématique, du calage PDF ni du chemin de pagination ; le ralentissement de l'aperçu WebKit est à profiler séparément.

### Chantier 4 — Point 2 : stabilité de l'export PDF et contrôle PDF/PNG (13 octobre 2026)

- Refus explicite d'imprimer si le recalage des polices ou des réglures échoue ou dépasse son délai ; une exception n'est plus interprétée comme une réussite.
- Préservation du secours Chromium historique pour les seules erreurs de pilotage, sans passer outre une erreur de calage détectée.
- Banc de fidélité depuis l'HTML effectivement composé : copie d'impression, confirmation du calage, PDF, contrôle de pages/formats/boîtes de texte et PNG de trois pages représentatives.
- Tests d'échec volontaire du calage et tests unitaires du contrôle PDF ; protocole dans `docs/CHANTIER_4_EXPORTS.md`.
- Les PNG sont des images de contrôle issues du PDF, et non une nouvelle commande d'export native. Aucune modification du moteur mathématique ou de la repagination partielle.

### Chantier 4 — Fiabilisation du contrôle visuel (13 octobre 2026)

- Après un échec de comparaison des images sur macOS, stabilisation des deux onglets de validation (polices, trames, animations) et seconde capture avant diagnostic.
- Une différence persistante est contrôlée à la fois dans le DOM et dans la géométrie CSS. L'égalité des deux signale un écart de rasterisation entre onglets ; une différence de composition provoque toujours un échec et produit des diagnostics détaillés.
- Moteur de pagination, code Rust, corpus et exemples inchangés. La réussite native du nouveau contrôle reste à confirmer.

### Chantier 4 — Repagination partielle par préfixe stable (12 octobre 2026)

- Réutilisation des pages précédant la première modification, uniquement aux frontières séparant deux blocs complets et avec des options de page identiques.
- Repli sur la composition intégrale pour les modifications initiales, les blocs scindés aux frontières incertaines et les réglages de page modifiés.
- Conservation de la cadence de pagination stable et de l'annulation des rendus obsolètes.
- Le chronomètre de l'aperçu affiche maintenant le nombre de pages réutilisées dans son infobulle ; le profil JSON navigateur contient `pages_reprises`.
- Vérification navigateur sur un document de 18 pages avec fractions et sauts explicites : texte, numérotation, fractions et captures de pages identiques à la recomposition complète.
- Gains sur la page de test Chromium uniquement : modification terminale ~13–16 ms contre ~60–82 ms en composition complète, modification médiane ~25–26 ms contre ~65–71 ms. Mesure native WebKit restant à effectuer ; aucune amélioration générale n'est revendiquée à ce stade.

### Chantier 4 — retour à la cadence de pagination éprouvée (12 octobre 2026)

- La cadence adaptative de 14 ms est retirée après une régression de latence observée dans l'interface macOS.
- Le traitement du flux retrouve une attente après la première page puis toutes les quatre pages.
- L'isolation des scènes de rendu obsolètes et les outils de mesure du chantier 4 sont conservés.
- Aucune amélioration chiffrée n'est revendiquée pour cette révision : une future optimisation devra être vérifiée sous WebKit natif et comparée à la version de référence.

### Chantier 4 — essai de cadence adaptative, ensuite retiré (12 octobre 2026)

- Essai d’ordonnancement selon un budget de 14 ms, abandonné après la validation en interface macOS.
- Annulation isolée des compositions anciennes : une scène devenue obsolète ne détruit plus celle de la composition courante.
- Nouveaux tests d’intégration navigateur pour les modifications en début et fin de document, les sauts explicites et les annulations.
- Instrumentation des attentes de trame dans le rapport Chromium. Les règles de coupure, les calculs et les exemples ne changent pas.

### Chantier 4 — premier lot : qualification des performances (12 octobre 2026)

- Nouveau banc `profil_chantier4` : temps froids, séquentiels, chauds et incrémentaux avec P50/P95, mémoire RSS multiplateforme et premier rendu dans un nouveau processus.
- Rapport reproductible JSON/CSV et comparaison conditionnée à l'identité de la machine et des sources.
- Relevé facultatif du coût de l'arbre HTML, des mathématiques et de la pagination dans Chromium, avec vérification des pages effectivement composées.
- Correction du chargement du banc `moteurs` et des bancs mémoire sur macOS. Aucun changement sémantique du moteur mathématique.

### Chantier 3 — Validation contextuelle du rendu des fractions (12 octobre 2026)

- Le test d’intégration de la saisie réelle vérifie les quatre fractions dans le HTML composé, y compris `\dfrac{a}{b}` dans une ligne de comparaison, sans confondre ce résultat avec la traduction isolée en `\frac`.
- Le moteur, la vitrine et les exemples publics sont inchangés.

### Chantier 3 — Alignement des contrats sur les fractions composées (12 octobre 2026)

- Les attentes des contrats scientifiques reprennent la composition `\dfrac` déjà appliquée au traducteur, sans modifier le calcul ni l’associativité.
- La validation du rendu `a/b` sur la ligne d’essai conserve des fractions compactes dans les documents isolés et Seyès.

### Chantier 3 — Lisibilité des fractions imbriquées dans les PDF (12 octobre 2026)

- Diagnostic mesuré sur l’export natif : lettres à 9,32 pt dans une fraction simple,
  descendant à 6,65 pt dans certaines fractions imbriquées.
- `utils/notation.rs` compose uniquement les fractions imbriquées en `\dfrac`
  à tous leurs niveaux : plus de réduction typographique récursive ; le sens
  des divisions successives reste associatif à gauche.
- Les fractions simples restent en `\frac` pour préserver les paragraphes
  compacts, tableaux et écritures Seyès.
- Contrats Rust étendus à la saisie réelle `document.txt` ; recette PDF HTML
  et qualificateur de notation synchronisés.
- Rendu final de la WebView et compilation Rust de cette mouture encore à
  vérifier sur macOS.

### Chantier 3 — Recherche automatique des ressources embarquées (12 octobre 2026)

- Évite la dépendance à un chemin d’archive fictif dans `~/Downloads` : restauration sans argument par recherche locale bornée.
- Contrôle les empreintes SHA-256 des 32 ressources WOFF2 pour préserver l’identité typographique de la version précédente.
- Aucune modification du moteur Rust, des exemples publics et des fixtures scientifiques.

### Chantier 3 — Réparation de l’emballage et validation des ressources (12 octobre 2026)

- Révèle la cause de l’échec de `cargo run --release -p docdg` : 32 fichiers WOFF2 requis par `include_bytes!` omis dans l’archive de sources de la recette PDF.
- Centralise la préparation des 32 polices WOFF2 dans la compilation de `app` et `bench` ; téléchargement automatique depuis les versions publiques fixées de KaTeX et Fontsource lors d’une première compilation sans cache.
- Aucun changement au moteur Rust ; aucun remplacement de police ; reprise de la recette PDF uniquement après réparation et export réel.

# Journal des versions

Ce projet suit un versionnage simple : le premier chiffre marque un changement
de nature (ce qu'on peut faire avec docdg), le second une extension dans le
même esprit.

> **Règle en vigueur en 3.9 :** les déclarations de valeurs et de styles exigent toutes un type explicite avec article. Des entrées historiques de ce journal conservent des exemples anciens (`soit x = ...`, annotations sans article, etc.) pour retracer l'évolution ; **ils ne définissent pas la grammaire actuelle**. La référence normative est [docs/TYPAGE_OBLIGATOIRE.md](docs/TYPAGE_OBLIGATOIRE.md).

## 3.9 — contrats scientifiques de mathlang (chantier 3, étape 3)

Le recueil public `mathlang.txt` conserve ses 277 formules et 37 rubriques et
explicite les hypothèses mathématiques de 12 familles de cas : associativité des
fractions, complémentaires ensemblistes, indépendance des événements,
conditionnement et Bayes, borne de l'écart-type d'une fréquence, lois discrètes
et continues. Un manifeste de neuf contrats relie notations, diagnostics et
calculs exacts à un nouveau fichier de tests Rust, sans prétendre certifier le
rendu PDF. L'audit Python associé contrôle la présence des contrats, mais ne
remplace pas les tests Rust.

## 3.9 — cohérence des exemples regroupés (chantier 3)

Les manuels d'utilisation renvoient désormais aux **23 exemples publics consolidés**,
et non plus aux anciens fichiers numérotés de sciences et de statistiques.
Les exemples historiques numérotés ne subsistent que dans les fixtures de
non-régression explicitement identifiées comme telles.
`outils/auditer_chantier3.py` confronte les références des manuels aux noms
réellement présents, contrôle les 147 modèles de la palette et enregistre une
matrice CSV localisant les 277 formules de `mathlang.txt`.
Ces vérifications sont documentaires : elles ne remplacent ni les tests
Rust de calcul ni l'inspection du rendu PDF.

## 3.9 — les nombres retrouvent leurs ensembles

### Harmonisation des tests historiques de statistiques

Depuis le regroupement des fichiers publics, l’utilisateur ouvre **`exemples/statistiques-probabilites.txt`** ; le fichier numéroté n’est plus un exemple public. La fixture de régression `tests/fixtures/exemples-historiques/statistiques-probabilites3.txt` déclare désormais
`sondage` comme **un dictionnaire de chaînes de caractères et d'entiers** ;
les clés textuelles sont entre guillemets. La présentation en diagramme
horizontal réutilise ce dictionnaire sans déroger à l'obligation de typage.
Le contrôle des fichiers de référence signale les anciennes déclarations
non typées dans les fixtures, et le test Rust identifie le fichier en cause
si une commande produit un marqueur `calcul-absent`.

### Stabilisation des saisies dans la version 3.9

La saisie `soit initiale: un caractère = <Saisir>{Quelle lettre ?}`
reste prise en charge par le moteur de document : elle exige exactement un
caractère Unicode, et conserve le champ actif lorsqu'une réponse comporte
plusieurs caractères. Une saisie sans annotation et l'ancienne forme plaçant
le type après `<Saisir>` donnent un diagnostic expliquant que le type se
place **à gauche du signe égal**. Le typage explicite reste obligatoire.


### La langue se resserre

Quatre ruptures d'écriture. Les documents antérieurs doivent être repris ;
`cargo app lint` dit où.

**Les verbes d'action passent à l'infinitif.** `<Calculer>`, `<Tracer>`,
`<Résoudre>`, `<Écrire>` — c'est la forme des énoncés dans le secondaire comme
dans le supérieur. `<Soit>` et `<Soient>` ne bougent pas : le subjonctif y est
déjà la forme juste.

**Les primitives d'algorithmique passent elles aussi à l'infinitif**, par la
même règle : une action se dit à l'infinitif, un état ou une quantité garde sa
forme. Treize noms changent — `trier`, `inverser`, `insérer`, `supprimer`,
`ajouter`, `élaguer`, `compacter`, `empiler`, `dépiler`, `enfiler`, `défiler`,
`découper`, `joindre`. Restent inchangés `longueur`, `somme`, `min`, `max`,
`quotient`, `reste`, `code`, `caractère`, `texte`, `nombre`, `sommet`, `tête`,
`majuscule`, `minuscule`, `aléatoire`, et les deux qui énoncent un fait plutôt
qu'une action : `contient` et `est vide`.

**Six synonymes sont admis**, parce qu'ils sont d'usage courant : `<On pose>`,
`<On considère>` et `<On note>` valent `<Soit>` ; `<Prouver>` et `<Établir>`
valent `<Montrer>` ; `<Évaluer>` vaut `<Calculer>`. La règle pour en ajouter
d'autres : être la formule usuelle d'un énoncé, pas une variante de plus.

**Le type devient obligatoire**, et il est refusé quand il manque. Toute
variable déclare son type à sa naissance — valeurs, conteneurs, styles,
saisies, indices de boucle, paramètres et types de retour. `soit prix = 150`
est refusé ; `soit prix: un entier = 150` est la forme. Les blocs de données nommés, même sur plusieurs lignes, exigent un type déclaré (liste, dictionnaire, etc.). Les composants paramétrés textuels (`soit exo{n} = …`) constituent une construction de gabarit distincte des variables, **pas une permission d'inférer un type**. Une réaffectation ne redit ni `soit` ni le type : on écrit `prix = 180`.

**L'article devient obligatoire avec lui.** `soit v: un vecteur de 4 réels`,
jamais `soit v: vecteur de 4 réels` — parce que docdg parle français. L'article
s'accorde au type, et passe à `des` au pluriel. Les noms de classes en sont
exemptés : une classe n'est pas un nom commun. Pour préserver les deux
écritures explicites de la POO, `soit p: Point = Point(3 ; 4)` et
`soit p: un Point = Point(3 ; 4)` sont acceptées ; `soit p = Point(3 ; 4)`
ne constitue toujours pas une déclaration typée.

### Un nouvel outil

`cargo app lint` relit les exemples, les manuels et les jeux de test, et
vérifie qu'ils parlent la langue que le moteur impose. Il tire la liste des
types du code plutôt que d'une copie, et sort en erreur au premier écart.

### Ce qui a été corrigé en chemin

- une balise commencée par l'objet nu (`<une grille>`) rappelle désormais la
  règle au lieu de répondre « commande non prise en charge » ;
- les messages de type portent l'article et le bon genre — c'était « un chaîne
  de caractères », « un pile », « un file » ;
- `n'appartient pas à` ne fonctionnait pas avec une variable nommée `n` : le
  `n` de l'élision était pris pour elle ;
- `v + v` sur une liste additionnait terme à terme au lieu de concaténer ; la
  somme composante par composante reste celle des vecteurs et des matrices ;
- l'indice d'un `pour` masque maintenant une variable de même nom, et la rend à
  la sortie ;
- une réaffectation seule entre accolades n'est plus lue comme une valeur de
  retour ;
- les chemins d'import Python ont quitté la prose rendue : la méthode se nomme
  en français, jamais le module qui la calcule ;
- dix-huit grandeurs qu'aucun énoncé ne citait ont été retirées du corpus ;
  `cargo app corpus` refuse désormais qu'une grandeur reste orpheline, et
  `docs/REGLES-CORPUS.md` les garde en vue pour la 3.10 ;
- l'onglet Corpus du classeur écrivait `<Énonce>` et `<Démontre>`, à
  l'impératif : les deux balises qu'il insérait étaient refusées par le moteur,
  et c'était la seule place de l'application qui parlait encore l'ancienne
  langue ;
- le message qui rappelle la syntaxe des colonnes disait « Compose » ;
- la clé `graine` existait dans le moteur et dans les manuels, mais ni
  `PageOpts::to_json` ni l'onglet Document ne la portaient : le réglage qui
  rend un tirage reproductible ne se voyait pas à l'écran. Il prend sa place
  dans le groupe Conduite, et zéro veut dire « hasard libre » ;
- l'onglet Corpus proposait les démonstrations par le nom de leur méthode —
  « Démonstration par le discriminant » — et insérait ce nom derrière
  `<Démontrer>`, qui ne connaît que les titres d'énoncés : **568 des 569
  démonstrations produisaient une insertion morte**. Chaque entrée porte
  désormais son `appel`, le nom que le moteur sait résoudre, et la liste
  affiche « énoncé — méthode » pour que l'on sache ce que l'on écrit. Le côté
  énoncés était sain : les 1 425 titres se résolvent, sans ambiguïté ;
- la liste du même onglet s'arrête à 400 entrées alors que le compteur
  annonçait le total trouvé : il dit maintenant « 400 affichés sur 622 » ;
- la cinquième liste du même onglet répétait la deuxième : sur les
  démonstrations, elle n'offrait que le niveau de rédaction, déjà filtré par la
  liste des niveaux. Elle est retirée, et le champ `type` ne voyage plus
  jusqu'à l'interface ;
- l'onglet Programmation du classeur n'offrait qu'une catégorie par zone, qui
  répétait le nom de la zone : `Structure` se segmente en **répétitives**,
  **conditionnelles** et **définitions**, `Instructions` en **mesures**,
  **transformations** et **recherches**. La troisième liste affine désormais le
  choix au lieu de le redire ;
- les dix blocs de `docs/VECTEURS.md` n'étaient étiquetés d'aucune langue :
  aucun test ne les relisait. Ils s'annoncent désormais comme du docdg, et le
  manuel entre dans `tests/manuels.rs`.

### Les sciences de l'ingénieur au corpus

Quatrième matière de la base, aux côtés des mathématiques, de la physique et
de la chimie : **64 énoncés**, de la terminale au master, sur sept domaines —
asservissements, mécanique des structures, signaux, instrumentation, mécanique,
chaîne d'énergie, électricité. `Matiere` les connaît, le recensement les
compte, le classeur les propose, et `si3.txt`, `si4.txt` et `si5.txt` les
appellent.

Le haut du cursus est servi : huit énoncés en licence 3 et six en master 1,
de la représentation d'état au placement de pôles, du flambement d'Euler aux
éléments finis.

Cinq démonstrations rédigées, de la licence 1 au master : le premier
dépassement d'un second ordre par annulation de la dérivée, la stabilité par
décomposition en éléments simples, la flèche d'une poutre par double
intégration, la charge critique d'Euler par recherche d'une déformée non
triviale, le placement de pôles par la forme compagne. Les deux dernières
appuient le corpus de mécanique sur celui de mathématiques : le polynôme
caractéristique y est déclaré comme dépendance, pas supposé connu.

Les alias les atteignent par les formulations d'usage — « le second ordre »,
« le PID », « la marge de phase », « Bode », « Shannon », « le PFS ».

`<Vérifier>l'homogénéité` entre enfin au manuel — le verbe existait depuis la
3.4, aucune page ne l'enseignait, et seul `chimie5.txt` en montrait l'usage.
Sans la clause `avec`, le moteur ne se contente plus de dire qu'une grandeur
n'est pas déclarée : il montre la forme attendue.

Neuf grandeurs nouvelles, 55 symboles et 19 couples formule/relation font
entrer les SI dans le contrôle dimensionnel : une relation de la mécanique des
structures ou de l'automatique est vérifiée à la compilation comme l'est depuis
la 3.4 une relation de physique.

### Les blancs de la ponctuation française

Jusqu'ici docdg rendait tel quel ce que l'auteur avait tapé : une espace
ordinaire devant `:` ou `;`, donc sécable. Une ligne pouvait se couper devant
un point-virgule, dans l'aperçu comme dans le PDF — et le corpus lui-même
portait deux mille de ces espaces. Pour un outil dont le propos est la prose
française, c'était la faute la plus visible qui restât.

`utils::typographie` pose désormais, au rendu, l'espace fine insécable devant
`;`, `!` et `?`, et l'espace insécable devant `:` et `»` et après `«`. L'auteur
n'a rien à écrire ni à régler : il tape une espace ordinaire, docdg met la
bonne. La passe précède la césure et épargne les mathématiques, les attributs,
les entités, le code et tout élément portant la classe `donnee` — l'échappée
pour un passage où le signe sépare des données plutôt qu'il ne ponctue.

Les séparateurs des conteneurs (`{1 ; 2 ; 3}`) reçoivent eux aussi la fine :
c'est déjà ce que le moteur écrit en mathématiques, où une coordonnée se
compose `\left(2\ ;\ 1\right)`, et c'est l'usage dans le supérieur. Cent deux
assertions de test citant une prose rendue ont été reprises en conséquence ;
celles qui citent du LaTeX nu ne bougent pas, la passe ne les touchant pas.


**Un nombre appartient à un ensemble, et docdg le sait.** La chaîne
ℕ ⊂ ℤ ⊂ 𝔻 ⊂ ℚ ⊂ ℝ ⊂ ℂ n'est plus une promesse du manuel : elle est la
représentation interne. Un entier est un grand entier, un décimal une mantisse
et un exposant, un rationnel une fraction irréductible, un réel son écriture
exacte accompagnée d'une valeur approchée. `1/3 + 1/6` vaut `1/2` et non
`0,5000000001` ; `2^64` s'écrit `18446744073709551616` au lieu de saturer.

**L'appartenance se décide sur la représentation exacte, jamais sur un
flottant.** Le moteur précédent sondait les décimales par fractions continues :
il acceptait `soit p: un rationnel = pi` et imprimait `1146408/364913` — un
énoncé faux sur la copie d'un élève. Il refusait en revanche `1/1000003`, un
rationnel parfaitement légitime. Les deux fautes ont disparu avec la méthode
qui les produisait.

**Le refus nomme les deux ensembles, le sens de l'inclusion et la sortie :**
« pi est un réel : il n'appartient pas à ℚ. L'inclusion ℚ ⊂ ℝ ne se remonte
pas — déclarez « un réel », ou demandez une valeur approchée avec
arrondi(… ; n). » En sens inverse l'inclusion s'emploie librement :
`soit z: un complexe = 3` est accepté, puisque ℝ ⊂ ℂ.

**Deux notions se distinguent.** Le *domicile* d'une valeur — le plus petit
ensemble qui la contient — décide de la validité. Le *type déclaré* — celui où
l'on a choisi de travailler — décide de l'écriture : `soit q: un rationnel =
1/3 + 1/6` donne `1/2`, `soit d: un décimal = 1/3 + 1/6` donne `0,5`.

**Nouvelle consigne `<Affiche>le type de x`**, qui dit les deux d'un trait :
« un réel mais sa valeur appartient à ℕ ». Quand les deux coïncident, la
seconde moitié tombe.

**Les complexes s'écrivent en notation algébrique.** `3 - 4i` remplace le
couple `(3 ; -4)`, qui désignait déjà le p-uplet. Rupture assumée avec les
documents antérieurs.

**Les conditions comparent exactement.** `si x vaut 1/3` ne passe plus par un
flottant, et les bornes de boucle non plus : `pour x de 0 à 1 avec un pas de
0,1` fait onze tours, et non dix.

**Le calculateur lit les signes de l'usage français** — `×`, `·`, `⋅`, `÷` et
le vrai signe moins `−` — ainsi que la juxtaposition d'un nombre à un nom ou à
une parenthèse : `2x`, `2x^2`, `2(x+1)`, `3 racine(4)`.

**Nouvelle option `graine` du bloc `document`.** `aléatoire(a ; b)` tirait à
neuf à chaque compilation : l'énoncé et son corrigé ne coïncidaient pas. Une
graine rend le document reproductible, et la semence se dérive par segment,
de sorte que le rendu parallèle donne exactement le même document que le
rendu séquentiel. Absente, le tirage reste libre.

**Les workflows GitHub Actions sont retirés du dépôt.** Les exécutables se
compilent à la main sur une machine de chaque système ; les recettes éprouvées
sont conservées dans `docs/COMPILER.md`.

## 3.9 — le moteur de calcul embarqué

**Plus rien à installer.** docdg embarque son propre moteur de calcul formel :
CPython 3.13 relocatable (python-build-standalone), SymPy 1.14 et mpmath 1.3,
dans une archive propre à chaque système et à chaque architecture, intégrée à
l'exécutable. Au premier lancement, elle se décompresse une fois pour toutes
dans le dossier de données local de l'utilisateur ; une nouvelle version la
remplace et efface l'ancienne. L'interpréteur est lancé en mode isolé (`-I`) :
ni le Python du système, ni `PYTHONPATH`, ni les paquets de l'utilisateur
n'interviennent, et deux machines calculent à l'identique. Le Python du système
ne sert plus qu'aux compilations de développement faites sans runtime.

**SciPy embarqué.** Le runtime embarque désormais SciPy à côté de SymPy : les
deux bibliothèques sont complémentaires (calcul formel d'un côté ; intégration
numérique, transformée de Fourier, filtrage, optimisation, interpolation de
l'autre) et une bibliothèque de référence complète vaut mieux qu'une
couverture partielle. SciPy ne fonctionne pas sans NumPy, embarqué comme
dépendance technique, au même titre que mpmath pour SymPy. Versions : SymPy
1.14.0, mpmath 1.3.0, NumPy 2.5.3, SciPy 1.18.1. Le runtime compressé passe
de 31 à 81 Mo par système : NumPy et SciPy apportent chacun leur OpenBLAS
(24 Mo), non interchangeables (entiers de 64 et de 32 bits).

**Témoins du moteur.** Chaque ouvrier de calcul charge les quatre
bibliothèques au démarrage (environ 0,75 s, dont 0,5 s pour SciPy et ses
sous-modules), puis docdg les affiche en haut de la fenêtre : point rouge
pendant le chargement, vert quand la bibliothèque est disponible, version au
survol ; une bibliothèque introuvable reste rouge et le dit.

 Aucune commande à ajouter : toute compilation
en profil release (`cargo app`, `cargo build --release`) fait fabriquer par le
`build.rs` du transpileur le runtime de sa cible, puis l'embarque. Le script
`outils/fabriquer_runtime.py` télécharge et vérifie (SHA-256) l'interpréteur
et les roues, élague la bibliothèque standard, précompile tout en
`unchecked-hash` ; il ne refait rien tant que sa recette (versions de Python,
SymPy, mpmath) n'a pas changé, et l'archive produite est reproductible. Il
faut Python 3 et le réseau sur la machine de compilation, jamais chez
l'utilisateur ; sans eux, la compilation continue avec un avertissement. Les
compilations de développement et les tests n'embarquent rien et utilisent le
Python du système, pour ne pas alourdir chaque binaire de test de 30 Mo
(`DOCDG_SANS_RUNTIME` supprime aussi l'embarquement en release).

**Premier calcul plus rapide.** Chaque ouvrier de calcul se préchauffe avant de
rejoindre le bassin (une requête par famille d'opérations) et le module de
calcul est désormais importé, donc mis en cache compilé. Sur les 183 requêtes
des exemples, la somme des premiers appels à froid passe de 4,75 s à 0,90 s ;
le temps total de calcul de 3,8 s à 2,9 s. Aucune réponse ne change : les 183
réponses de la graine sont reproduites à l'identique.

**Ajustement et intégrale numérique.** `ajuste` résout ses équations normales
en flottants au lieu de matrices symboliques (plus de dix fois plus rapide) ;
l'intégrale numérique passe par la quadrature de mpmath au lieu d'une
primitive symbolique, ce qui couvre aussi les intégrandes sans primitive
élémentaire.

**Calcul natif sans débordement.** L'arithmétique exacte du moteur interne
détecte désormais tout débordement : au lieu d'un résultat faux (silencieux en
compilation optimisée), la phrase passe à SymPy, qui calcule en précision
arbitraire. Les dénombrements (factorielles, combinaisons, arrangements,
chemins dans un graphe) sont calculés en grands entiers : plus de plafond à
34!, et le nombre de chemins s'obtient par exponentiation rapide. La
décomposition en facteurs premiers passe par Miller-Rabin et Pollard-Brent :
un grand nombre premier ne fige plus le rendu.

**Rendu à froid plus rapide.** Le profilage de l'interpréteur du langage a
mis au jour six coûts parasites (recherche des primitives, comparateurs,
redécoupage des boucles, mise en minuscules des conditions, copie de la table
des fonctions à chaque segment, copie des conditions) : `algo4.txt` passe de
21,2 ms à 11,5 ms à froid, `vitrine.txt` de 12,1 ms à 7,6 ms, sans un octet
de différence dans le rendu des 52 exemples (voir BENCH.md). Puis
l'environnement et les conteneurs passent en copie à l'écriture : cloner l'un
pour un segment ou les autres pour un appel de fonction ne recopie plus rien ;
`algo3.txt` passe de 5,7 ms à 3,7 ms, `vitrine.txt` à 6,2 ms. Enfin, les
expressions numériques sont compilées une fois en arbre puis évaluées sur les
variables, au lieu d'être réanalysées à chaque calcul : `algo4.txt` passe à
7,4 ms, `algo3.txt` à 3,1 ms, avec des résultats identiques bit pour bit à
l'évaluateur d'origine (test différentiel sur 60 000 expressions).

**Intégration avancée (chantier 4).** Des conditions aux deux bouts de
l'intervalle font désormais un problème aux limites, résolu par
`scipy.integrate.solve_bvp` sans syntaxe nouvelle : ailette (θ'(0) = −m th m),
chaînette non linéaire (y'(1) = sh 1), vérifiés contre les solutions exactes.
`jusqu'à ce que y = 0` arrête l'intégration sur un événement terminal de
`solve_ivp` — temps de vol 2v₀/g, apogée v₀²/2g — ; une condition satisfaite
dès l'instant initial n'est retenue qu'au retour. Une condition placée hors
des bords, un nombre de conditions insuffisant, un événement jamais atteint
sont dits en français ; les résidus d'arrondi (10⁻¹⁵) s'affichent 0.

**Géométrie algorithmique et classification (chantier 8, dernier).**
`scipy.spatial` : enveloppe convexe (sommets, aire, périmètre), paire la plus
proche, triangulation de Delaunay (2n − h − 2 triangles, vérifié), diagramme
de Voronoï aux cellules infinies refermées puis découpées au cadre
(Sutherland-Hodgman), k plus proches voisins par arbre k-d avec vote et
égalités. `scipy.cluster` : k-moyennes reproductibles (k-means++, graine fixe,
groupes renumérotés dans l'ordre des points) avec centres et inertie ;
classification ascendante hiérarchique de Ward, dendrogramme et coupe en
groupes. Exemples : `algo3.txt` (k plus proches voisins, NSI), `algo4.txt`
(géométrie algorithmique), `statistiques-probabilites4.txt` (classification).
Les huit chantiers SciPy de la 3.9 sont achevés ; le README en donne le
tableau récapitulatif.

**Constantes et fonctions spéciales (chantier 7).** `<Calcule>la constante de
Planck` et vingt-deux autres : valeur CODATA 2022 de `scipy.constants`, unité,
statut exact (SI de 2019) ou mesuré avec l'incertitude-type relative, chiffres
groupés par trois. `scipy.special` : fonctions de Bessel \(J, Y, I, K\) et
leurs zéros, polynômes de Legendre, Hermite, Laguerre et Tchebychev, fonctions
Γ, ζ et d'Airy — en valeurs ou en courbes légendées, les pôles tronqués
proprement —, intégrales elliptiques complètes et période exacte du pendule
simple. Vérifié : \(j_{0,1} = 2{,}404826\), \(\Gamma(1/2) = \sqrt\pi\),
\(\zeta(2) = \pi^2/6\), \(P_3(2) = 17\). Exemples : `physique3.txt`
(constantes), `physique4.txt` (pendule), `si5.txt` (membrane),
`analyse4.txt` (chapitre « Fonctions spéciales »). Les constantes exactes au développement
illimité sont tronquées avec points de suspension, comme au CODATA
(\(\hbar = 1{,}054\,571\,817\ldots\)) ; la constante de Planck garde l'unité
de l'enseignement, le J·s. `<Donne>la valeur de …` sert désormais ces
constantes par SciPy.

**Signaux et asservissements (chantier 6).** Réponses indicielle et
impulsionnelle par `scipy.signal.step` et `impulse`, avec les caractéristiques
normalisées (valeur finale, D₁, temps de montée 10-90 %, temps de réponse à
5 %) calculées par interpolation à la précision des formules du cours ;
diagrammes de Nyquist (lieu symétrique, point critique, recadrage quand le
module part à l'infini) et de Black-Nichols ; marges de gain et de phase
communes à Bode, Nyquist et Black. La lecture de H(p) est mise en commun.

**Types effectifs et types mathématiques.** Une déclaration typée
(`soit terme: un entier = 1`) enregistrait sa variable sous le nom
« terme: un entier » : elle restait invisible des boucles `tant que` et `pour`,
qui ne produisaient rien. L'annotation est désormais séparée du nom, et la
valeur est vérifiée à la déclaration comme en sortie de boucle — la
vérification d'un type scalaire n'était jamais appelée. Nouveaux types :
`entier naturel`, `entier relatif`, `rationnel` (affiché en fraction
irréductible), dans l'inclusion ℕ ⊂ ℤ ⊂ 𝔻 ⊂ ℚ ⊂ ℝ ⊂ ℂ.

**Sciences de l'ingénieur.** Trois nouveaux exemples : `si3.txt` (terminale :
moteur, suspension, filtre RC, numérisation, lissage), `si4.txt` (PTSI, PT,
licence : premier et second ordres, influence de ξ, Bode, Nyquist, Black,
oscillateur amorti, filtrage de mesure), `si5.txt` (master : modes propres,
flèche d'une poutre par problème aux limites d'ordre 4, filtre de Sallen-Key,
spectres).

**Algèbre linéaire numérique (chantier 5).** Sur une matrice déclarée,
`scipy.linalg` donne la décomposition LU avec pivot (\(A = PLU\)), QR, de
Cholesky (symétrie et définie-positivité vérifiées), les valeurs singulières
et le rang numérique, le conditionnement \(\kappa_2\) et les chiffres
perdus, l'exponentielle de matrice, les valeurs propres numériques. Les
coefficients s'affichent en fractions exactes quand ils en sont, en décimales
ou en puissances de dix sinon. Vérifié : pivot et fractions de LU, \(\sigma_1
= \sqrt{70}\), \(\kappa_2\) de Hilbert ≈ 15 514, rotation \(e^{J}\), racines
de l'unité. Exemple : `algebre4.txt`, chapitre « Algèbre linéaire numérique ».

**Intégrales multiples numériques (fin du chantier 4).** `<Calcule>numériquement
l'intégrale double de …` (ou `triple`) par `scipy.integrate.dblquad` et
`tplquad` ; les bornes peuvent dépendre des variables précédentes (triangle
`[0 ; 1] × [0 ; x]`), le disque est reconnu, l'intégrande et le domaine sont
écrits en toutes lettres avec l'erreur estimée. Vérifié : gaussienne sur le
carré (erf), triangle (1/8), aire du disque (4π), intégrale triple (1/2).

**Fabrication du runtime avec le Python d'Apple.** Sous macOS sans Python de
python.org, `python3` est la version 3.9.6 livrée avec les outils Xcode : elle
ne connaît pas `tarfile.extractall(filter=…)`, et la fabrication échouait. Le
script extrait désormais selon ce que la version sait faire ; il a été éprouvé
de bout en bout sous Python 3.9.6, cache vide, et produit le même runtime à
l'octet près.

**Témoins du moteur et runtime périmé.** Si la refabrication du runtime
échoue alors qu'un ancien runtime est présent, `build.rs` l'embarquait sans le
dire : sur macOS, un runtime sans NumPy ni SciPy, d'où leurs témoins rouges
alors que les exemples, servis par la graine, s'affichaient. L'empreinte de
recette (FNV-1a, calculée à l'identique par le script et par `build.rs`)
permet désormais d'avertir en clair : « RUNTIME PÉRIMÉ embarqué ».

**Exemples.** `statistiques-probabilites4.txt` : l'écart type de la fréquence
s'affichait 0 (`defaut` arrondit à l'entier) ; il s'affiche arrondi à 10⁻⁴.

**Statistique inférentielle (chantier 3).** `<Calcule>l'intervalle de
confiance …` (moyenne par Student ; proportion par l'approximation normale et
l'intervalle exact de Clopper-Pearson) et `<Calcule>le test …` (Student à un
échantillon, Welch, séries appariées ; χ² d'adéquation et d'indépendance ;
Shapiro-Wilk) par `scipy.stats`. Hypothèses énoncées, statistique, degrés de
liberté, p-valeur et décision rédigée au seuil choisi ; pour Student et le
χ², la densité de la loi avec la zone de rejet et la valeur observée.
Exemples dans `statistiques-probabilites3.txt` et
`statistiques-probabilites4.txt`.

**Calculs reproductibles et graine protégée.** Chaque ouvrier Python tourne
avec un seul fil BLAS (`OPENBLAS_NUM_THREADS=1`) : l'ordre des additions ne
varie plus d'une exécution à l'autre, et les ouvriers ne se disputent plus le
processeur. `outils/regenerer_graine.py` désactive la graine embarquée pendant
la capture (`DOCDG_SANS_GRAINE`) et refuse d'écrire une graine vide :
auparavant, le relancer sur une graine à jour la vidait. Trois régénérations
successives donnent désormais une graine identique à l'octet près.

**Fabrication du runtime sous macOS.** Le Python de python.org n'y installe
pas de certificats racines : le téléchargement échouait sur
`CERTIFICATE_VERIFY_FAILED` et docdg se compilait sans runtime embarqué. Le
script passe désormais par `curl`, qui utilise les certificats du système,
quand `urllib` échoue — l'intégrité reste garantie par les sommes SHA-256 —
et tout échec tient en une ligne au lieu d'une pile d'appels.

**Interpolation et lissage (chantier 2).** `<Trace>l'interpolation des données
{…} par …` confie les mesures à `scipy.interpolate` : spline cubique ou
naturelle, affine par morceaux, polynôme de Lagrange, interpolations monotone
(PCHIP) et d'Akima, spline de lissage. `avec sa dérivée` trace la dérivée et
repère le point d'inflexion — l'équivalence d'un titrage pH-métrique ; `en
x = …` donne les valeurs de la courbe ; `de pH en fonction de V` nomme les
grandeurs. Exemples : titrage (`chimie3.txt`), lissage de mesures
(`physique3.txt`), phénomène de Runge (`analyse4.txt`). Un test refuse
désormais toute balise vide (`<>`) dans les exemples et les manuels.

**Optimisation (chantier 1).** `<Ajuste …>` passe à
`scipy.optimize.curve_fit` (jacobienne symbolique, départs multiples) : mêmes
paramètres qu'auparavant, et désormais l'incertitude-type de chacun, vérifiée
contre `scipy.stats.linregress` ; le Levenberg-Marquardt écrit à la main
disparaît. `<Résous>le programme linéaire : maximiser … sous les contraintes …`
résout par `scipy.optimize.linprog` (HiGHS), donne l'optimum en valeur exacte
quand elle est rationnelle et trace, à deux variables, le polygone des
contraintes et la droite de niveau optimale ; programmes sans solution et
non bornés diagnostiqués.

**Exemples par discipline.** Les chapitres de calcul numérique rejoignent les
exemples de leur discipline au lieu de fichiers à part : `physique3.txt`,
`chimie3.txt`, `physique4.txt`, `chimie4.txt`, `analyse4.txt` et, pour la
programmation linéaire, `algebre4.txt`.

**Diagramme de Bode et filtrage.** `<Trace>le diagramme de Bode de H(p) = …`
trace gain et phase sur une échelle logarithmique (décades graduées, grille),
par `scipy.signal.freqs`, et relève le gain statique, la coupure à −3 dB, la
résonance, la coupure à 0 dB et la marge de phase. `<Trace>le filtrage du
signal …` conçoit un filtre de Butterworth ou de Tchebychev (passe-bas,
passe-haut, passe-bande, coupe-bande, en sections du second ordre) et
l'applique sans déphasage (`sosfiltfilt`) ou en temps réel (`sosfilt`), avec
un bruit gaussien reproductible au besoin. Vérifié sur les cas d'école : RC
(coupure à 1/RC), second ordre (résonance en ω0√(1 − 2ξ²)), boucle ouverte à
intégration (marge de phase), passe-bande isolant une composante.

**Analyse spectrale.** `<Trace>le spectre du signal s(t) = …, échantillonné à
fe Hz sur [a ; b]` échantillonne le signal, en calcule la transformée de
Fourier rapide par `scipy.fft.rfft` — fenêtre rectangulaire, de Hann, de
Hamming, de Blackman ou à sommet plat, amplitude corrigée du gain de la
fenêtre — et trace le spectre d'amplitude unilatéral en relevant les raies
principales. Vérifié sur trois cas d'école : deux sinusoïdes (1 et 0,5), un
créneau (harmoniques impaires 4/(nπ)), une modulation d'amplitude (bandes
latérales m/2 à fp ± fm).

**Équations différentielles numériques.** `<Résous>numériquement l'équation
différentielle …` et `<Résous>numériquement le système différentiel … { … }`
intègrent toute équation ou tout système — pendule pesant, oscillateur amorti,
Lotka-Volterra, cinétique chimique, Lorenz — par `scipy.integrate.solve_ivp`
lui-même : RK45 par défaut, `par la méthode de Radau`, `BDF`, `LSODA`, `RK23`
ou `DOP853` au choix ; les problèmes raides (cinétique de Robertson) sont
traités par les méthodes implicites.
L'équation peut être implicite (affine en sa dérivée la plus haute), la
multiplication implicite ; les tracés (évolution temporelle avec légende,
trajectoire, portrait de phase) s'adaptent au nombre de pas et gardent des
graduations lisibles jusqu'aux concentrations en mol/L. Lecture de la phrase
et tracés sont en Rust ; l'intégration est confiée à SciPy.

**Choix écartés, mesures à l'appui.** gmpy2 et python-flint n'apportent aucun
gain mesurable sur ces calculs et ne sont pas embarqués ; Python 3.14 n'est
pas plus rapide que 3.13, officiellement pris en charge par SymPy 1.14.
nalgebra, rustfft (pour l'instant), petgraph, levenberg-marquardt, peroxide,
diffsol et les crates de dérivation symbolique ne sont pas retenus : les opérations coûteuses sont du
calcul formel que seul SymPy rend à l'identique, et ce que ces crates feraient
est déjà natif ou sans usage dans docdg.

## 3.8 — le classeur de saisie

**Correctif des tableaux de signes.** Le moteur tient compte du domaine réel des fonctions comportant des racines carrées et des valeurs absolues. Les intervalles hors domaine sont hachurés, les bornes exclues sont indiquées et les zéros sont préservés. `vitrine.txt` présente désormais la syntaxe actuelle et plusieurs possibilités scientifiques et typographiques de docdg.

**Le bouton Enregistrer disparaît.** L'enregistrement automatique réécrit le
document une seconde après la dernière frappe : un bouton qui fait la même
chose n'a plus lieu d'être. Le ruban Fichier garde Ouvrir, Enregistrer sous et
Exporter, et Ctrl+S (⌘S sur Mac) reste disponible — il enregistre aussitôt, et
c'est lui qui confirme le remplacement d'un fichier par un document vide, que
l'enregistrement automatique ne fait jamais de lui-même.

**La saisie devient un classeur.** La barre d'outils et le panneau « Paramétrer »
laissent place à six sous-onglets disposés comme les intercalaires d'un
classeur au format paysage : Fichier, Document, Styles, Actions, Corpus,
Programmation. Chacun tient sur un seul rang de commandes, et le bandeau garde
une hauteur constante quel que soit l'onglet ouvert : les volets Source et
Aperçu ne bougent plus quand on passe de l'un à l'autre. Dès qu'une famille
compte plus de quatre éléments, elle devient une liste déroulante groupée
plutôt qu'une rangée de boutons — c'est ce qui permet aux trente-huit verbes
d'action de tenir dans la place d'un seul.

Rien ne s'insère plus par un bouton « Insérer » ou « Appliquer » : le choix
fait dans une liste écrit aussitôt dans la source, et continuer à composer
remplace ce qui vient d'être écrit au lieu d'en ajouter. Une balise de style
s'écrit avec ses accolades, curseur placé entre elles ; le texte tapé dedans
survit à toutes les retouches de la balise, qui reste modifiable tant que le
curseur n'en est pas sorti. La liste des actions se lit en deux temps, la
catégorie puis le verbe, au lieu d'une seule liste où les trente-huit verbes
se suivaient. Une balise de style
s'écrit avec ses accolades et le curseur entre elles, prêt pour le texte à
mettre en forme. Les réglages du
document réécrivent de même le bloc `document { }` à chaque changement.

**Les objets s'insèrent avec un exemple complet.** Un tableau, une grille, une
matrice, un système, un graphe, une loi de probabilité ne s'écrivent plus comme
une amorce vide : le classeur pose un exemple générique entièrement formé, avec
sa ligne de pistes, ses fusions par tiret, ses entêtes à deux points et ses
données entre crochets pour un tableau, son plan et ses blocs de zones placés et
colorés pour une grille. Il ne reste qu'à remplacer les mots.

**Le choix d'une action se fait en deux temps.** Une seule liste de trente-huit
verbes était longue à parcourir : une liste de catégories — poser, rédiger,
calculer, démontrer, représenter, disposer — précède maintenant la liste des
verbes, qui ne montre que ceux de la catégorie retenue.

**Le corpus s'appelle depuis la saisie.** Écrire `<Énonce>` supposait de
connaître le titre exact de l'entrée, ou d'ouvrir l'onglet Édition pour aller le
chercher puis de revenir. L'intercalaire Corpus filtre la base par matière,
niveau, domaine et type — théorème, définition, propriété, loi, règle, modèle,
principe, postulat, corollaire, relation, axiome — et écrit `<Énonce>` ou
`<Démontre>` suivi du titre retenu.

**Le point d'insertion ne se perd plus.** Le classeur écrit là où se trouve le
curseur, mais dès qu'on va chercher une commande, le curseur quitte la source et
plus rien n'indique où l'insertion tombera. Un témoin reste maintenant affiché à
l'endroit exact, et le bandeau en rappelle la ligne et la colonne.

**L'exemple `publication5` compose les sept divisions de l'ouvrage.**
Les chapitres et leurs sous-divisions utilisent désormais la numérotation
hiérarchique décimale explicite `num`, conformément à la convention finale
3.9. Les tomes, livres et parties portent également `num` pour conserver
leurs numéros traditionnels et leurs renvois.

**Le booléen s'écrit en quatre mots.** `vrai` et `oui`, `faux` et `non`, la
casse étant indifférente. La lecture était éclatée en quatre endroits du moteur
qui ne connaissaient que `vrai` et `faux` — la condition, l'opérande, la valeur
typée et la saisie ; elle est maintenant unique, dans `booleen_de_mot`, ce qui
garantit que les quatre se comportent de même.

**La répétition se dit comme en Logo.** `répéter 4 fois { … }` exécute son corps quatre fois sans introduire de variable de boucle. `pour k de 1 à 4` obligeait à nommer un rang dont on n'avait que faire, et à le laisser traîner dans le source. Le nombre de tours accepte une expression, la forme `répète` est acceptée de même, et les boucles s'imbriquent — chacune reçoit son propre compteur interne, qui ne paraît jamais dans le rendu. La structure ne se reconnaît qu'à l'accolade ouvrante sur la même ligne : une phrase qui contient le verbe reste du texte.

**Une seule forme de numérotation des titres.** La convention finale
3.9 remplace toutes les anciennes variantes de forme : `num` donne les
numéros hiérarchiques décimaux, tandis qu'un titre sans `num` est non
numéroté. Les styles doivent spécifier l'option explicitement. Les ancres
et la table des matières en tiennent compte.

**Enregistrement automatique.** Une fois qu'un document a été ouvert ou
enregistré une première fois, docdg écrit tout seul dans ce fichier, une
seconde environ après la dernière frappe. Tant qu'aucun chemin n'est connu, le
ruban Fichier le dit : la saisie directe dans la source reste possible, mais
elle n'est gardée nulle part avant un premier Enregistrer.

**Rendre la main à la source.** Une liste déroulante garde le clavier tant
qu'on n'en est pas sorti : après une insertion, il faut cliquer dans la source
pour taper. Ce clic clôt aussi l'élément inséré, tant qu'il reste ouvert un
nouveau choix le réécrit au lieu d'en ajouter un second — c'est ce qui permet
de composer une balise en plusieurs touches. Le manuel le dit à l'endroit où
il décrit l'insertion directe.

**Les actions proposent leur antécédent.** Dresser le tableau de signes d'une
fonction suppose que cette fonction soit déclarée. Le classeur écrit désormais
les deux lignes ensemble — `<Soit>la fonction f(x) = …` puis
`<Dresse>le tableau de signes de f` — partout où la consigne exige une
déclaration préalable. Les objets qui demandent une structure, tableaux,
grilles, listes, cadres et rangées, se paramètrent dans le ruban et s'insèrent
avec leur squelette complet : ligne de pistes, plan de zones, items.

**Le corps d'un bloc commence à la ligne suivante.** Un bloc acceptait du
contenu à droite de l'accolade ouvrante et le composait comme première ligne :
la source cessait alors d'avoir la forme de ce qu'elle produit. Sur la réglure
Seyès et sur un passage en colonnes, c'était la propriété la plus utile qui se
perdait — l'auteur ne voyait plus dans son fichier ce que le cahier allait
montrer. Mais la règle vaut au-delà du seul rendu fidèle : dans tout langage, le
corps d'un bloc s'ouvre à la ligne. Elle s'applique donc à tous les blocs de
verbe — cadres, tableaux, grilles, listes, colonnes, réglure, énoncés et
démonstrations.

Ce qui est écrit à droite d'une accolade ouvrante est signalé, en nommant la
règle. Trois choses n'y comptent pas pour du contenu : les espaces et
tabulations, un commentaire `%`, et une construction qui tient tout entière sur
une ligne — `<Affiche>un cadre{Du texte}` ou `<Saisis>un entier{Combien ?}`
restent ce qu'ils sont. Le contrôle est écrit une fois, `commence_a_la_ligne`,
et appelé aux quatre portes par lesquelles un corps de bloc entre dans le
moteur.

Le corpus a été mesuré avant d'être touché : sur 479 accolades suivies de
contenu dans les 53 exemples, toutes sont des constructions d'une seule ligne,
sauf trois — deux dans `seyes2`, une dans `seyes1` — qui passent à la ligne.

**`<Soient>` existe enfin, et le pluriel des matrices disparaît.** La phrase
rendue accordait déjà l'impératif — docdg écrit « Soient A et B les points
de coordonnées … » depuis toujours — mais la balise, elle, refusait
`<Soient>` : il fallait écrire `<Soit>les points A et B`, du français fautif
dans un langage qui se veut du français. Le verbe accepte maintenant sa forme
plurielle, et les trente-quatre déclarations plurielles des exemples et des
manuels sont accordées.

Dans le même passage d'`algebre4`, l'article pluriel était appliqué à une
matrice : `<Soit>les matrices P { … }` n'en déclarait pourtant qu'une, le
moteur ne retenant que le premier nom et l'unique tableau entre accolades. Une
matrice porte son tableau : elle se déclare seule. Le préfixe pluriel est
retiré, et la forme est refusée en nommant celle qu'il faut écrire. L'exemple
montre désormais ce que sa section annonce — le pluriel sur des vecteurs, qui
tiennent sur la ligne, et la matrice au singulier.

**Un filet de colonnes sur deux manquait à l'écran.** `basique3` compose sur
trois colonnes avec un filet gris clair : celui de droite se voyait, celui de
gauche non. Le filet par défaut mesure 0,2 mm, soit 0,756 pixel CSS, que
l'aperçu réduit encore au zoom — 0,68 pixel à 90 %. Un trait plus mince qu'un
pixel n'est pas dessiné : il est fondu dans les pixels qu'il touche, d'autant
plus pâle qu'il tombe à cheval sur deux d'entre eux. Les deux gouttières d'un
passage à trois colonnes ne tombent pas au même endroit d'un pixel : l'une a
pu être nette, l'autre se diluer jusqu'à disparaître, sur un gris déjà clair.
Le hasard du calage décidait lequel se voyait.

À l'écran seulement, le filet ne descend plus sous un pixel physique — le
zoom compris dans le calcul, de sorte que le plancher tienne à toutes les
échelles. L'épaisseur demandée est exposée en variable pour que la feuille de
style puisse la relever sans la connaître, et la valeur en millimètres reste
seule à l'impression : le PDF garde le filet exact que l'auteur a demandé.

**Deux régimes pour l'aperçu, selon ce qui l'a déclenché.** La pagination n'en
connaissait qu'un : vider `#pages`, puis le remplir page après page en rendant
la main au navigateur toutes les quatre pages. À l'ouverture d'un fichier,
c'est exactement ce qu'il faut — la première page paraît avant que les
suivantes soient composées. Mais la même chose se produisait à chaque
composition déclenchée par la frappe, soit toutes les 250 millisecondes de
répit : l'aperçu passait au blanc et se reconstruisait sous les yeux, alors
qu'il n'y avait aucune raison de montrer le travail.

Les deux régimes sont maintenant distincts. À l'ouverture, rien ne change de
ce qui était voulu : composition dans l'aperçu, page par page, la main rendue
dès la première ; et dès que la page portant une saisie interactive existe, la
vue s'y cale sans attendre la fin — la première page utile n'est pas toujours
la page 1. À la frappe, les pages se composent dans une scène hors écran de
même géométrie et n'entrent qu'une fois toutes prêtes, d'un seul
remplacement : ce qui est affiché reste affiché jusqu'à ce que la suite le
soit. Dans ce régime, la pause cesse de forcer `scrollTop` à chaque reprise de
main, l'aperçu visible ne bougeant plus pendant la composition.

**Le défilement lié, remis d'aplomb.** Trois défauts se cumulaient.

*Le décalage constant.* Les deux volets ne comptaient pas depuis le même
point. La carte du source ramène la ligne 0 à l'origine — chaque hauteur est
mesurée moins celle de la première ligne. La carte du rendu, elle, gardait les
hauteurs brutes : la première marque de ligne se trouve sous la marge haute de
la page, donc à cent et quelques pixels. Pour rattraper l'écart, `synchronise`
retranchait `baseSource`, c'est-à-dire le rembourrage haut de la zone de
saisie — une grandeur du source employée dans l'espace du rendu, qui n'avait
aucune raison de valoir la marge d'une page. Les deux cartes ramènent
maintenant la ligne 0 à zéro, chacune dans son espace, et la correction
croisée disparaît avec le mal qu'elle prétendait soigner.

*Les à-coups.* Chaque événement de défilement écrivait `scrollTop` sur l'autre
volet dans le corps même du gestionnaire, et un défilement en produit des
dizaines par seconde. Le travail est maintenant groupé par trame : un seul
calcul et une seule écriture entre deux images.

*Le renvoi d'écho.* Écrire `scrollTop` déclenche un défilement sur l'autre
volet, qui voudrait à son tour piloter le premier. Cela se réglait par un
verrou de 150 millisecondes posé sur le volet d'origine — d'où l'impression de
lourdeur quand on passait d'un volet à l'autre, et les sursauts quand le
verrou tombait au milieu d'une inertie de pavé tactile. Le pilote est
désormais désigné par le geste : le volet où l'on agit — molette, doigt,
pointeur, touche — prend la main, l'autre suit, et l'écho d'une écriture est
ignoré le temps d'une trame. Aucun compte à rebours n'arbitre plus.

Les deux cartes se dressent en fin de composition et non au premier
défilement : la mesure de toutes les marques ne tombe plus au milieu d'un
geste. La zone morte de deux pixels, qui laissait un reliquat visible, descend
à un demi-pixel.

**Un alias nommé `legende` doublait un mot du langage.** Les quatre exemples
d'histoire et `publication2` déclaraient `soit legende = <gras au centre>`
pour écrire à la main le titre d'une frise — la frise n'en portant plus
depuis que sa description a été réduite. Ce n'est pas une balise du moteur :
aucun code ne connaît ce mot, c'est un alias de style comme `titre` ou
`remarque`. Mais `légende` désigne déjà autre chose dans le langage, la
légende d'une image (`<Insère … et la légende {…}>`), et un lecteur des
exemples pouvait croire à un verbe. L'alias prend le nom de niveau libre dans
chaque document — `h2` dans les quatre histoires, `h3` dans `publication2` où
`h2` sert déjà aux sous-sections. Le rendu ne bouge pas d'un pixel.

Huit exemples déclaraient par ailleurs un alias dont ils ne se servaient
jamais : `h2` dans `basique1`, `publication1` et `publication4`, `enonce` dans
`math2`, `physique3`, `physique4` et `physique5`, `correction` dans `chimie4`
et `physique4`. Ces déclarations sont retirées.

**La rosace d'un exemple doublait ses pétales.** `geometrie4` demandait le
nombre de pétales au lecteur, puis traçait `r = cos(#n*t)` — la courbe polaire
brute, où la saisie sert directement de coefficient. Or une rosace `cos(k·t)`
compte `k` pétales pour `k` impair et `2k` pour `k` pair : quatre demandés,
huit dessinés. Le verbe `la rosace à N pétales`, lui, choisit le coefficient
d'après la parité depuis la 3.4 ; c'est l'exemple qui court-circuitait le
moteur, et le manuel de licence qui enseignait ce raccourci. Les deux passent
à `<Trace>la rosace à #n pétales`.

La parité ne suffisait d'ailleurs pas. `n / 2` pour `n` pair ne donne `n`
pétales que si `n` est multiple de quatre : six pétales demandés traçaient
`cos(3t)`, donc trois — l'erreur inverse, une moitié au lieu d'un double. Un
nombre de pétales congru à deux modulo quatre ne s'obtient d'aucun `cos(k·t)` ;
il est maintenant refusé, en nommant les deux nombres voisins qui, eux, se
tracent.

**Le bandeau rouge est rendu aux seules fautes.** Il annonçait la mise en page
elle-même : tableau non scindé, colonnes non scindées, paragraphe non coupé,
blancs resserrés à 95 %, bloc réduit, avec des classes CSS dans le texte. Rien
de tout cela n'appelle un geste de l'auteur — ce sont des décisions que docdg
prend et assume, et les annoncer en rouge au-dessus de la saisie n'apprenait
rien à personne. Pire : le bandeau s'allumait en cours de composition et
s'éteignait à la fin du rendu, donc à chaque frappe, et son apparition
décalait les deux volets d'autant. C'est ce scintillement que l'on voyait,
`analyse3` et `algebre3` en tête. Les dix messages de mise en page sont
retirés. Le bandeau ne parle plus que de ce qui empêche docdg de travailler :
erreur JavaScript, pont IPC absent, composition mathématique impossible, rendu
impossible, export sans document. Une faute de balise continue de se dire là
où elle est, dans le rendu, à sa place.

**Une composition qui échouait en chemin coupait le défilement lié.** La
chaîne de promesses du rendu n'avait pas de `catch` terminal : une exception
levée après la mise en page des mathématiques laissait `compositionEnCours` à
vrai, et `synchronise` refuse de travailler tant que ce témoin est levé. Le
défilement du source et de l'aperçu restait donc désolidarisé jusqu'au
prochain rendu mené à terme, sans que rien ne le dise — la promesse rejetée
partait dans le vide. La chaîne se termine maintenant par un `catch` qui
rabaisse le témoin et nomme l'interruption.

**L'invite de la zone de saisie renvoyait à un bouton « Charger »** que la
barre d'outils nomme « Ouvrir » depuis longtemps.

**Un énoncé n'a qu'un statut par niveau.** Le corpus portait 184 ancrages
doublés : le même énoncé, au même rang, avec le même statut, une fois muet et
une fois assorti d'une voie — « admis en master 1 » et « admis en master 1,
agrégation externe ». Le doublon muet passait le premier, si bien que la voie
n'était jamais lue et qu'un même énoncé pouvait paraître deux fois au
programme d'un niveau. Les 184 sont retirés, la voie conservée. Le compte le
vérifie mieux qu'un test : la base tient désormais 569 ancrages « démontré »
pour 569 démonstrations, et l'appariement (énoncé, rang) est exact dans les
deux sens. Le validateur refuse maintenant deux ancrages au même niveau, de
sorte que le défaut ne puisse pas revenir par la base d'un enseignant.

**Une rangée ne déborde plus de sa ligne de pistes.** Un tableau dont une
rangée portait plus de cellules que de colonnes déclarées les émettait quand
même : le `<tr>` devenait plus long que le `colgroup`, et ces colonnes sans
largeur sous `table-layout: fixed` ramenaient la divergence entre WebKit et
Chromium que la 3.8 s’emploie à supprimer. La rangée fautive est maintenant
nommée, avec le nombre de colonnes attendu ; aucune cellule n'est émise au
delà, ni en entête ni en données.

**Le placement dans la balise est refusé, non ignoré.** `<Dresse>un tableau
[mc ; mg] { … }` passait sans un mot dès lors que le corps portait sa ligne de
pistes : l'ancienne grammaire était donc à moitié retirée. Tout crochet dans
la balise d'un tableau est désormais signalé, avec la forme à écrire.
`statistiques-probabilites3`, dont le corps était converti mais la balise
oubliée, est corrigé ; c'était le dernier des 52 exemples à porter la forme
ancienne, et le manuel en gardait un en tête de sa table des fonctionnalités.

**Une base de corpus refusée se disait à personne.** `document { corpus: … }`
qui ne s'ouvre pas — fichier absent, scellé illisible, base qui ne passe pas
la validation — rangeait son motif dans un tiroir que rien ne lisait : docdg
reprenait le corpus embarqué sans un mot, et l'enseignant croyait travailler
sur sa base. Le motif paraît maintenant dans le document, par le canal
d'erreur ordinaire. Le tiroir — un verrou global partagé par tous les rendus —
disparaît avec le défaut : `choisit_corpus` rend son diagnostic à l'appelant.

**Quatre fonctions mortes et trois accesseurs pour un seul geste.**
`diagnostic_corpus`, `journal::tronque_apres` — la troncature se fait en ligne
dans `ajoute`, c'était un doublon —, `journal::efface` et `corpus::oublie`
n'étaient appelées de nulle part. Dans l'atelier, `controle`, `coche` et
`cpEl` rendaient tous trois `document.getElementById`, sous trois noms : un
seul subsiste, `parId`, et les 167 appels y passent.

**Le manuel comptait les colonnes à partir de deux** quand le moteur en
accepte une — ce que le même manuel expliquait trente lignes plus haut, et ce
que dit le message d'erreur de `<Compose>`. Les trois passages s'accordent.

**Deux messages mal composés.** Dix-huit espaces au milieu de l'avis de reprise
du journal, une espace de trop avant le guillemet fermant de « doit être un
nombre entier ».

**Le tableau se lit comme il s'affiche.** Une ligne de pistes ouvre désormais
tout tableau : une piste par colonne, entre chevrons, au-dessus de la colonne
qu'elle régit. Elle porte un code de placement (`<mg>`) et, avec « en », une
largeur (`<35 mm en mg>`). Le placement se déclarait jusqu'ici dans la balise,
loin des colonnes (`<Dresse>un tableau [mc ; mg ; md]`), et aucune largeur ne
pouvait s'exprimer. Une colonne sans largeur déclarée prend une part égale de
ce qu'il reste, jusqu'à remplir la largeur disponible ; il n'y a pas de hauteur
de cellule, une cellule prend la hauteur qu'exige son contenu. Les largeurs
partent en `colgroup` avec `table-layout: fixed` : les deux moteurs répartissent
l'espace à l'identique, là où la largeur automatique des tableaux HTML les
faisait diverger.

**Une donnée, une paire de crochets.** `[Maths ; 15]` groupait toute une rangée
dans un seul crochet, points-virgules compris — contraire à la règle n° 8, qui
réserve le point-virgule aux données numériques. Chaque donnée s'écrit
maintenant dans ses propres crochets, séparées par une ou plusieurs
tabulations : `[Maths]	[15]`. Les tabulations n'alignent que la source, elles
ne comptent pas. Une cellule accepte tout ce qu'accepte le corps du document,
`#variable` et boucle `pour` comprises : un tableau se construit depuis un
conteneur.

**Les fusions se lisent dans l'entête.** Verticalement, le deux-points garde son
rôle : une entête qui le porte couvre les rangées qu'elle précède, un seul
suffit quel que soit leur nombre. Horizontalement, un ou plusieurs tirets après une
entête la font couvrir une colonne de plus par tiret — « Identité - » sur deux
colonnes. L'espacement ne compte pas : `Identité-`, `Identité -` et un tiret
seul dans sa colonne disent la même chose, comme partout où les tabulations
n'alignent que la source. Le tiret de fusion n'est jamais suivi d'une lettre :
« Sous-total » reste un seul mot. La règle de la rangée courte, qui étend la
dernière entête jusqu'au bord, est inchangée.

**La grille s'ouvre par son plan.** `zones:[...]`, `colonnes:` et `lignes:`
demandaient trois listes séparées, à garder d'accord à la main, et formaient la
dernière exception « clé : valeur » à la prose de docdg. Le plan se dessine
maintenant comme un croquis : une ligne de largeurs au-dessus des colonnes, puis
une ligne par rangée qui commence par sa hauteur et nomme ses zones. Une zone
qui occupe plusieurs cases répète son nom, un point laisse une case vide. Le
plan se vérifie : une zone doit dessiner un rectangle plein, une zone décrite
hors du plan ou annoncée sans être décrite est signalée à l'endroit de la
grille. Les pistes acceptent `min` (au plus juste), `max` (le reste, partagé)
ou une longueur.

**Une espace avant l'unité, partout.** docdg écrivait `14pt` dans les styles,
par emprunt au CSS, et `20 mm` ailleurs. Le français veut l'espace : l'analyseur
des styles lit désormais `14 pt` comme `14pt`, la virgule décimale comprise
(`10,5 pt`). Les deux formes restent équivalentes — aucun document existant ne
bouge — mais le manuel, les exemples et la documentation sont passés à la forme
espacée, seule enseignée désormais.

**Les grammaires anciennes sont retirées, pas dépréciées.** docdg ne garde
qu'une forme par notion : le placement dans la balise (`[mc ; mg ; md]`), les
données groupées dans un crochet unique (`[Maths ; 15]`), le `zones:` des
grilles avec ses `colonnes:` et ses `lignes:`, les fusions par
`<4 colonnes mc>` et par point — tout cela a disparu du moteur, du manuel et
des exemples. Un document écrit dans l'ancienne forme est signalé, jamais
interprété de travers. Les 52 exemples et le manuel sont convertis ; deux
formes pour un même effet ne survivent nulle part.

**Le PDF est l'aperçu, figé.** L'export imprime une copie de l'aperçu tel que
l'utilisateur le voit : mêmes pages, mêmes coupures, même calage. La copie est
figée avant de partir : chaque bloc y reçoit la hauteur mesurée dans l'aperçu,
si bien que Chrome ne peut ni déplacer un bloc ni déborder d'une page ; il
peint ce que l'aperçu a composé. Sur le banc, les 52 exemples donnent un PDF
aux pages identiques à celles de l'aperçu WebKit, sans aucun débordement ; ligne
à ligne, l'écart médian est de 0,99 pixel, 46 exemples restent sous 2 pixels.
Imprimer avec le moteur de l'aperçu lui-même a été essayé et écarté : le mode
impression de WebKit perd les colonnes et une partie de la réglure.

**Le texte justifié le reste sur la réglure.** Le découpage d'une ligne en
traits, ci-dessous, donnait à chaque trait son propre bloc : chacun devenait
donc une dernière ligne, et une dernière ligne ne se justifie pas. Les traits
qui ouvrent ou poursuivent une ligne portent maintenant `text-align-last`,
comme le fait déjà un paragraphe coupé entre deux pages ; seule la fin d'un
paragraphe reste au fer à gauche, comme il se doit.

**Chaque ligne de la réglure est un trait de 8 mm.** WebKit tronque
l'interligne au pixel : les lignes qui suivent un retour automatique y
remontaient de 0,24 pixel par ligne au-dessus du trait. Le calage découpe
désormais chaque ligne du source en autant de lignes que de traits occupés,
chacune calée à 8 mm exactement, dans tous les moteurs.

**Un entier voisin d'une fraction se tient sur la ligne.** Dans
`$2/5 + 4 = 22/5$` ou `$3 + 1/2 = 7/2$`, la barre, le + et le = se posent sur
le trait ; l'entier, que KaTeX met sur la ligne de base, s'enfonçait d'autant
sous le trait. Les entiers, les lettres et la ponctuation d'une formule à
fraction montent de la hauteur de l'axe (0,25 em) et s'y posent, comme on
l'écrit au cahier.

**Les colonnes des tableaux sont calculées par docdg.** WebKit et Chromium ne
répartissent pas de la même façon la largeur automatique des colonnes : un
tableau de `publication2` y différait de 29 pixels. docdg mesure les largeurs
de contenu, identiques dans les deux moteurs, les répartit lui-même et fixe
les colonnes (`table-layout: fixed`) ; la suite d'un tableau coupé garde les
mêmes.

**Georgia, Times New Roman et Arial voyagent avec le document.** Ce sont les
trois noms que docdg emploie ou documente ; la police qui les porte était celle
de la machine, absente de la plupart des Linux, et chaque moteur en choisissait
alors une autre — sur la même machine, un même paragraphe faisait 20 lignes
dans WebKit et 16 dans Chromium. docdg joint sous ces noms Gelasio, Tinos et
Arimo, trois polices libres (OFL) dessinées sur les chasses des originales, en
WOFF2 réduites au latin : 205 Ko pour les douze styles. Voir
`LICENCES-FONTES.md`.

**Les interlignages tombent sur le pixel entier.** WebKit tronque toute hauteur
de ligne à un nombre entier de pixels — 8 mm, soit 30,24 px, y devient 30 px, et
1,3 × 11 pt, soit 19,07 px, devient 19 —, quand Chromium garde les fractions. La
feuille arrondit désormais au pixel le plus proche chaque interlignage du
document et celui de la racine des formules : les deux moteurs empilent les
lignes au même endroit. KaTeX garde sa géométrie — le banc vérifie que ses
empilements ne bougent pas d'un millième —, et la réglure ses millimètres, que
le calage tient déjà ligne à ligne.

**Une fraction ne remonte plus sur la réglure dans l'aperçu du Mac.** KaTeX
place dans chaque empilement une cellule `vlist-s`, qui ne contient qu'une
espace de largeur nulle : c'est par elle que WebKit trouve la ligne de base.
`docdg-lignes span{line-height:0}` lui retirait sa ligne ; WebKit posait alors
le pied de la fraction sur la ligne de base, la fraction montait de toute sa
profondeur, et le + et le = tombaient au niveau des dénominateurs. Chromium,
qui fait le PDF, se passe de cette cellule : le PDF était juste, l'aperçu faux.
`docdg-lignes .katex .vlist-s{line-height:1.2}` lui rend sa ligne ; indices,
racines, sommes et matrices en profitent de même.

**Les colonnes s'équilibrent au pixel, par docdg.** L'équilibrage des colonnes
CSS est propre à chaque moteur, et WebKit et Chromium ne tombaient pas sur la
même hauteur : une composition en colonnes pouvait changer de page de l'un à
l'autre. docdg cherche lui-même, par dichotomie sur des pixels entiers, la plus
petite hauteur qui loge tout le texte.

**Sous Linux, la fenêtre ne lisse plus les polices.** WebKitGTK arrondissait au
pixel la chasse de chaque lettre, si bien que la Marelle y était de 1,5 à 2,3 %
plus large que dans Chromium : une ligne presque pleine passait à la ligne dans
l'aperçu et pas dans le PDF. docdg coupe ce lissage pour sa fenêtre ; les
chasses rejoignent celles de Chromium au millième.

**Un banc inter-moteurs garde l'ensemble.** `cargo run -p docdg-bench --bin
moteurs -- <dossier>` assemble pour chaque exemple la page de l'application, et
`bench/moteurs.py` la compose dans WebKit et dans Chromium, puis fait imprimer
par Chromium la copie figée de l'aperçu WebKit, et compare ligne à ligne. Le
workflow « moteurs » le rejoue à chaque envoi et échoue si le PDF d'un exemple
n'a pas les pages de son aperçu, s'il déborde, si une ligne s'y écarte de plus
de 2 pixels de l'aperçu, si une composition en colonnes perd ses colonnes ou si
les deux moteurs ne coupent pas les pages au même endroit. Restent six
exemples au-delà de 2 pixels — les colonnes de texte (`basique3`,
`publication3`, `seyes1`), où WebKit ouvre ses colonnes 12 pixels plus bas que
Chromium, et les figures de `geometrie1` à `geometrie3` — et `demonstration4`,
dont une ligne vide change de page d'un moteur à l'autre.

**Nettoyage.** `dans_un_script`, orpheline depuis le passage à `\frac`, est
retirée. Le README connaissait deux clés pour la police du texte, `script` et
`police`, dont une seule existe : il n'en connaît plus qu'une, `script`.

**Un dollar sans partenaire se signale.** Un `$` que rien ne referme ouvrait un
mode mathématique qui ne se fermait jamais : le caractère ressortait tel quel
au milieu de la page, sans un mot, et l'auteur cherchait pourquoi sa formule
n'avait pas pris. Il est maintenant marqué à sa place, et le message rappelle
qu'un dollar qui doit s'écrire se double — `$$`, comme `<<`, `>>` et `##`.

**Une formule ne gonfle plus la ligne réglée.** KaTeX se donne
`.katex{line-height:1.2}`, et une classe l'emporte sur `docdg-lignes span` :
la règle de la réglure qui aplatit les `span` ne l'atteignait pas. Toute ligne
portant une formule mesurait donc 1,452 em au lieu du pas — 9,65 mm pour
8 —, sa ligne de base descendait d'un demi-excès sous le trait, et tout ce qui
suivait dérivait d'autant. Mesuré sur une page rendue : 105 pixels entre deux
lignes de base au lieu de 94,5, exactement la moitié de l'excès. La feuille
reprend la main avec `docdg-lignes .katex{line-height:0}`, qui a la
spécificité qu'il faut.

**Le LaTeX en ligne était mal formé, et c'est de là que tout venait.**
`to_latex` produisait `\dfrac` — du style d'affichage — à l'intérieur d'un
`\( \)`, qui est un contexte en ligne. Une fraction se composait donc au
milieu d'une phrase comme au milieu d'une équation détachée : deux fois trop
haute, débordant au-dessus et au-dessous de sa ligne. Sur la réglure, elle
écrasait la ligne suivante ; en prose, elle disloquait l'interlignage.

Le moteur n'écrit plus que `\frac`, dans le mini-langage comme dans les
phrases construites par les modules de mathématiques et par le pont Python.
Le style se déduit du contexte, ce qui est la règle : texte entre `\( \)`,
affichage entre `\[ \]`. La distinction que faisait `dans_un_script` — `\frac`
dans un exposant, `\dfrac` ailleurs — disparaît avec elle : LaTeX réduit déjà
la taille dans un script.

La graduation des classes `sous-1` à `sous-3` et l'épaisseur imposée à la barre
s'en vont avec l'erreur : une fraction en style de texte tient dans un
interligne, quelle que soit son imbrication, et sa barre a le poids que KaTeX
lui donne.

**Une fraction pose sa barre sur la ligne, sans décaler la suivante.**
Composée en style de texte, elle reste à la taille de la phrase ; sa barre se
mesure au rendu et se pose sur le trait le plus proche, si bien que le
numérateur occupe le dessus du trait et le dénominateur le haut du carreau
d'en dessous. Aucune ligne n'est réservée sous elle : la ligne suivante reste
sur son trait, comme après un exposant, un indice ou une racine. La classe
`sous-1` et sa marge d'un interligne, qui dégageaient la ligne d'après, sont
retirées.

**Une formule ne décale plus les lignes qui la suivent.** KaTeX compose ses
empilements avec `.vlist-t{display:inline-table}` : une table en ligne a une
hauteur réelle, que `line-height:0` ne réduit pas. Le calage mesure donc la
hauteur de chaque ligne et la ramène au multiple entier d'interligne le plus
proche, la ligne de base restant où elle est. Le bloc reste en phase quoi
qu'on y écrive.

**La réglure 5x5 est retirée.** Elle avait été ajoutée comme seconde réglure à
côté du Seyès ; elle n'apportait rien à qui s'en sert. Le quadrillage à petits
carreaux disparaît donc du moteur, des tests, des exemples et des manuels :
`<Écris>` ne connaît plus qu'une annonce, `en réglure Seyès`, et le genre de
réglure disparaît avec elle — la structure `Reglure` n'a plus de variante, la
feuille de style plus de bloc conditionnel, `cahier_en_colonnes` plus de
paramètre. Le bloc de `seyes1` qui montrait le quadrillage passe au Seyès : ce
qu'il démontrait — une étude de fonction complète posée sur les lignes — n'y
perd rien. L'ancienne annonce `en réglure 5x5` est refusée comme l'était
`sur des lignes`, avec le message qui donne la forme à écrire.

**Le corps du document est une composition à une colonne.** `<Compose>sur une
colonne { … }` est désormais accepté et ne pose aucun `column-count` : il rend
exactement ce que rend le même texte hors de toute balise. La composition
cesse d'être un mode à part pour devenir la mise en page ordinaire, dont la
pleine largeur est le cas à une colonne — d'où il suit, sans règle
supplémentaire à retenir, que tout objet qui se compose dans le corps du
document se compose dans une colonne. La seule restriction qui subsistait — une
réglure doit être le contenu unique d'une composition — est ramenée à son
motif : elle ne vaut que de deux colonnes à cinq, parce que la nappe réglée
court alors sous toutes les colonnes. Sur une colonne, `<Écris>` se pose au
milieu du texte comme il le fait dans le corps du document.

**Audit de publication.** La suite de tests était rouge : quatre échecs sur 714.
Trois tenaient à des assertions figées qui n'avaient pas suivi le code — deux
tests d'`ecriture.rs` se contredisaient même l'un l'autre sur la déclaration de
`docdg-objet`, et un troisième attendait une nappe de 310 mm là où la géométrie
en donne 282,68. Le quatrième était réel : en posant les objets sur la réglure,
la 3.6 écrivait `margin-top` en ligne dans la balise, ce qu'interdit la règle
tenue depuis la 3.0 — la feuille de style est seule propriétaire des marges
verticales. La valeur émise valait exactement `--assise-mm`, que la feuille
publie déjà ; `docdg-objet` la lit désormais par `calc(var(--assise-mm,0) *
1 mm)` et la balise ne garde en ligne que son décalage horizontal, qui, lui,
varie avec la tabulation. La valeur cesse au passage d'être calculée deux fois.

**Une majuscule accentuée faisait paniquer le rendu.** `vecteurs_cites` testait
la longueur d'un nom en octets avant d'en tirer deux caractères : `É` et `Ω`
pèsent deux octets pour une seule lettre, et « vecteur Ω » traversait le test
pour se briser sur le second caractère absent. La lecture se fait maintenant
sur les caractères eux-mêmes, et le cas se referme sans panique. Même confusion
corrigée dans `cible`, où elle prenait une lettre accentuée pour deux.

**Le manuel promettait onze chapitres qui n'existaient pas.** Le sommaire en
annonçait quarante-six pour trente-cinq écrits, et dix de ses ancres ne
résolvaient pas — l'émoji d'un titre engendre un tiret initial que les liens
n'avaient pas. Les entrées sans chapitre sont retirées, les ancres recollées,
l'ordre remis sur celui du document. Le README annonçait par ailleurs une
intégration continue qui rejouait les contrôles à chaque poussée, et `BENCH.md`
un banc rejoué de même : il n'y en a pas, l'unique workflow ne fabrique que les
paquets, à la demande. Les deux passages le disent maintenant.

**Les objets d'un cahier tiennent sur les lignes, et un paragraphe change de ligne
tous les 1 cm.** Le calage posait chaque objet indépendamment : il le glissait
jusqu'à la ligne la plus proche, puis annulait ce glissement par une marge
négative au bas, si bien que l'objet suivant repartait de la position naturelle du
flux — et la hauteur naturelle d'une formule, d'un tableau ou d'une image n'est
jamais un multiple du carreau. L'écart s'accumulait d'objet en objet : dans
`seyes1`, la dérivée seconde et les zéros de `q` finissaient sous la ligne. De
plus, la remontée « au plus proche » autorisait un objet à chevaucher le
précédent, et le calage refait à la mise en page lisait des positions réduites
par le zoom de l'aperçu contre une grille non réduite. Désormais chaque enfant
d'un cahier reçoit une hauteur explicite, arrondie vers le haut au multiple de
la grille, de sorte que le suivant commence toujours sur une ligne : l'écart ne
s'accumule plus, et le PDF, composé par Chrome à partir des mêmes hauteurs,
ne dépend plus des hauteurs naturelles du moteur de l'aperçu. Un objet est
glissé vers l'avant (jamais par-dessus le précédent), à une tolérance de
0,35 mm près ; une ligne de texte se cale au plus proche. Toutes les mesures
sont ramenées en millimètres réels, quel que soit le zoom. Dans un
`docdg-objet`, l'interligne devient le pas de la réglure : un paragraphe passe
à la ligne une ligne sur deux, comme demandé ; les
tableaux gardent l'interligne du document, et leurs rangées se calent
maintenant sur des multiples exacts de la grille, bordures fusionnées comprises.
Une ligne dont une formule en ligne est plus haute que le pas descend d'une
ligne pour trouver la place qu'il lui faut.

**Le calage se rejoue dans Chrome au moment d'imprimer.** L'aperçu (WebKit sous
macOS, WebView2 sous Windows) calait, puis Chrome imprimait avec ses propres
métriques de fonte : la ligne de base d'une formule s'y trouvait un demi-
millimètre plus bas, et « les zéros de q » passaient sous le trait. Le calage
vit désormais dans `calage.js`, module autonome chargé par l'aperçu et conservé
dans le document d'impression, où il se rejoue une fois les fontes prêtes ;
l'export attend ce signal avant de tirer le PDF. Dans le même mouvement, le
tracé de la réglure est recalé sur la ligne de base réellement mesurée (les
navigateurs arrondissent les métriques au pixel, ce qui décalait le texte de
0,17 mm au-dessus des traits), et les cases d'un tableau de signes ou
de variations posent leur ligne de base sur un trait : au milieu de la rangée
pour les cases centrées, sur le premier trait sous le filet pour les cases en
haut, sur le dernier trait avant le filet pour les cases en bas — par un
coussin de remplissage, sans toucher aux hauteurs de rangées. Ce calage des
cases se fait une fois le tableau posé sur la grille, pas avant : mesuré avant
le glissement, il reportait ce glissement sur chaque case. Le rejeu dans Chrome
ne mesure qu'à l'événement `load` — les fontes embarquées ne sont pas encore
décodées quand le script s'exécute, et une mesure prise à ce moment-là
reposerait sur la fonte de secours — puis une seconde fois quand
`document.fonts` se déclare prêt ; l'export tient un échec du sondage pour
« pas encore prêt », jamais pour un feu vert.

**La ligne de base d'une formule était lue sur une ligne fantôme.** KaTeX 0.18 a
renommé `.strut` en `.katex-strut` et enveloppe chaque formule affichée dans un
`<span>` sans classe : l'étai n'était plus jamais trouvé, et la sonde de
secours, posée devant cette enveloppe en ligne, créait un bloc anonyme
au-dessus de la formule et mesurait *sa* ligne de base — 0,7 mm de travers
pour les zéros de `q`, 4,9 mm pour un système d'accolades, et différemment
selon le moteur. L'étai est cherché sous ses deux noms, sa hauteur mesurée
compense l'échelle du zoom, et la sonde ne s'arrête plus sur un élément en
ligne qui porte un bloc. Les rangées d'un environnement (`cases`, `aligned`,
`array`, matrices) se posent elles aussi sur les lignes : l'aperçu mesure
l'écart naturel des rangées et leur décalage par rapport à la ligne de base de
la formule, puis recompose la formule avec `\\[…]` entre les rangées et un
`\rule` invisible en tête ou en queue — KaTeX traite ces valeurs comme des
minima, à la manière de `\@xargarraycr`, d'où une correction par mesures
successives jusqu'à 0,05 mm. La source d'origine est conservée sur
l'enveloppe, de sorte que chaque passe repart d'elle. Sur réglure Seyès, la
hauteur d'un objet s'arrondit au multiple du pas (`--retour-mm`), pas de
l'interligne fin : le texte qui suit une image ou un tableau retombe sur une
grande ligne. Les cahiers échappent au resserrement des blancs
(`--conduite` fixé), qui déplaçait l'intérieur des objets après leur pose.
Le document d'impression consigne l'issue du rejeu dans son titre, que
l'export relit et affiche à la suite de « PDF écrit ».

**Le passage en colonnes sautait entièrement à la page suivante dès qu'il ne
tenait pas en entier, même s'il restait de la place.** `<Compose>sur n
colonnes { … }` (hors réglure) repose sur les vraies colonnes CSS du
navigateur, qui répartissent le texte à l'œil (`column-fill: balance`) sans
égard pour la page ; le découpage ne savait déplacer que des paragraphes
entiers d'une colonne à l'autre, et dès qu'aucun paragraphe entier ne
tenait dans la place restante, il renonçait et renvoyait tout le bloc à la
page suivante. Le découpage bascule maintenant, le temps de la mesure,
sur une seule colonne à la largeur d'une vraie colonne, et y réutilise le
même repérage ligne à ligne qu'un paragraphe ordinaire (`coupeParagraphe`)
pour trouver où couper dans le texte, à hauteur de ligne près plutôt que de
paragraphe entier ; le budget de recherche est la place restante multipliée
par le nombre de colonnes, exactement ce que ces colonnes peuvent contenir.
Le bloc qui reste sur la page reçoit une hauteur explicite et
`column-fill: auto`, pour qu'il remplisse ses colonnes dans l'ordre plutôt
que de les équilibrer ; la suite, sur la page qui vient, retrouve
l'équilibrage naturel.

**Scintillement pendant la frappe.** Chaque cahier de réglure signalait sa
pose sur un bandeau rouge plein écran (`#diag`), y compris quand tout est
bien posé — pour un document de plusieurs pages, ce bandeau clignotait donc
à chaque cahier réaligné, à chaque frappe. Ce journal, qui ne servait qu'au
diagnostic en cours de mise au point, est retiré : le bandeau ne s'allume
plus que pour les vrais problèmes (bloc trop grand pour la page, tableau ou
colonnes non sécables), comme partout ailleurs dans le moteur. Au passage,
la pose d'un objet ne mesure plus deux fois sa ligne de base — une mesure
en fin de pose faisait doublon avec celle qui venait de faire converger sa
marge, sans jamais rien y changer.

**Un cahier empile ses lignes, il ne les fait plus fusionner.** Le calage suppose
que la marge qu'on donne à un élément s'ajoute à celle du précédent. En flux
normal, deux marges verticales voisines ne s'ajoutent pas : elles fusionnent, et
seule la plus grande subsiste. Un objet précédé d'un titre lui-même remonté ne
pouvait donc plus descendre : la correction était calculée, écrite, et sans
effet ; la boucle la recalculait à l'identique cinq fois de suite, puis rendait
au bas une compensation qui, elle, s'appliquait. Un cahier est maintenant une
colonne flexible, où les marges des enfants s'ajoutent comme le calcul le
suppose. La boucle abandonne par ailleurs son glissement dès qu'une reprise ne
déplace rien, plutôt que d'insister contre une mise en page qui ne cède pas.

**Une formule se pose par sa ligne de base, jamais par une boîte.** La règle qui
choisit l'ancre cherchait, dans les quatre premiers niveaux de l'objet, un
tableau, une image ou un `svg` — et se posait sur le haut de ce qu'elle trouvait.
Or KaTeX dessine le radical avec un `svg`, et une formule en display enferme ses
boîtes dans une cascade de blocs : selon la formule, la recherche tombait sur une
boîte différente, d'où des écarts qui variaient d'une ligne à l'autre au lieu
d'être constants. La règle est maintenant explicite : un objet qui porte un
tableau se pose sur son filet haut, un objet qui porte une formule se pose sur sa
ligne de base, et la recherche de boîte ne s'applique qu'à ce qui n'est ni l'un
ni l'autre.

**La ligne de base d'une formule se lit sur son étai.** Chercher la ligne de base
d'une formule en sondant le flux d'une boîte donnait un résultat proche mais
jamais exact, et différent d'une formule à l'autre. KaTeX la déclare pourtant
lui-même : chaque `.base` porte un étai dont le style dit la profondeur sous la
ligne de base. Le bas de l'étai moins cette profondeur donne la ligne de base
exacte, sans mesure indirecte. C'est un calcul, non plus une sonde — et c'est,
sur cette réglure, la dernière ancre qui restait mesurée.

**`<page suivante>` s'écrit aussi dans une réglure.** La balise n'y produisait
rien : la coupe d'un cahier ne connaissait que le débordement. Le moteur pose
maintenant la marque de saut dans le cahier, invisible, et la composition y
tranche avant même de regarder si la page est pleine — ce qui évite de compter
les lignes vides pour forcer un changement de page.

**La ligne de base d'une formule se lit dans son socle.** La sonde se posait dans
`.katex-html`, le bloc qui enveloppe une formule composée en display. La ligne de
base qu'on y lit est celle de la ligne entière, où viennent s'aligner des boîtes
que KaTeX déplace ensuite par ses propres décalages verticaux ; ce n'est pas tout
à fait celle que l'œil voit. Elle se pose maintenant dans le premier `.base`, la
boîte où KaTeX cale son étai et sur laquelle la formule est réellement assise.

**Le filet d'un tableau n'est pas son bord.** L'ancre d'un tableau était le haut
de sa boîte, alors que le trait qui doit tomber sur la ligne est dessiné à
l'intérieur : le tableau se posait un demi-filet trop haut, uniformément. La
moitié de l'épaisseur du trait entre désormais dans l'ancre.

**Les rangées d'un tableau se comptent en carreaux, elles aussi.** Elles étaient
calées par tâtonnement : mesurer le filet, corriger, recommencer. Deux défauts en
sont sortis. Le tâtonnement n'effaçait jamais les hauteurs de la passe précédente,
si bien qu'à chaque nouvelle composition il repartait des hauteurs déjà corrigées
et les gonflait — une rangée de 10 mm avait atteint 25. Et il ne pouvait pas
resserrer une rangée sous la hauteur de son contenu, alors que le tiers de
millimètre à reprendre n'était pas du contenu mais le filet lui-même. Les rangées
suivent maintenant la voie des colonnes : hauteurs remises à zéro, mesure de la
hauteur naturelle, puis hauteur imposée en nombre entier de carreaux, cellules en
`border-box` pour que le filet entre dans le compte. Un calcul au lieu d'une
poursuite.

**On glisse un objet, on ne l'écarte plus.** Poser revenait à pousser jusqu'à la
ligne suivante, puis à combler le bas jusqu'à l'interligne d'après : un objet
pouvait ainsi gagner près de deux interlignes de blanc, et six objets à la suite
une page entière. La pose choisit maintenant la ligne la plus proche, au-dessus
comme au-dessous, et rend au bas ce qu'elle prend au haut — la marge basse vaut
l'opposé de la marge haute. L'objet glisse dans sa place au lieu de l'agrandir :
le blanc entre les éléments est celui que l'auteur a écrit, pas celui que le
calage ajoute.

L'ordre des trois calages comptait aussi. Les largeurs de colonne changent le
retour à la ligne, donc la hauteur des rangées : les colonnes se règlent
maintenant avant la pose, et les rangées après, sur une grille qui ne bouge plus.

**Les colonnes d'un tableau se comptent en carreaux.** Ajuster les largeurs une
à une ne pouvait pas aboutir : en disposition automatique, fixer une colonne
redistribue les autres, et la précédente se déréglait. Le tableau passe donc en
disposition fixe, sa largeur totale et celle de chaque colonne étant arrêtées
d'avance en nombre entier de carreaux. Les cellules passent en `border-box`, sans
quoi la largeur demandée s'entend hors marges intérieures et hors filet : la
première colonne, qui porte 6,5 mm de blanc et son trait, débordait d'autant et
poussait le deuxième filet à un millimètre de sa verticale.

**Le calage se rend visible.** Après avoir posé un cahier, l'atelier remesure
chaque ancre et signale au diagnostic le plus grand écart résiduel dès qu'il
dépasse cinq centièmes de millimètre. Un désaccord entre ce que l'atelier mesure
et ce que la page imprime ne se lit pas sur le PDF : il fallait pouvoir le lire
à la source.

**Toute ligne d'un cahier se pose, pas seulement les objets.** Une ligne écrite
au corps de la réglure tombe juste d'elle-même : c'est sur ses métriques qu'est
calculée la position de la ligne de base dans l'interligne. Il suffit d'y glisser
un titre en 11 pt, ou n'importe quoi qui change de corps, pour que la ligne de
base se déplace dans son interligne et flotte à mi-carreau. La pose s'applique
donc maintenant à tous les enfants d'un cahier, la nappe exceptée, et non aux
seuls objets ; une ligne déjà juste ne bouge pas, le premier calcul suffisant à
le constater. Une ligne d'écriture se cale sur l'interligne plein, un objet sur
le pas de pose, plus fin.

**Un tableau se cale aussi sur les verticales.** Les rangées tombaient sur le
quadrillage mais les colonnes le traversaient. Les largeurs de la première rangée
sont désormais ajustées, colonne par colonne, jusqu'à ce que chaque filet
vertical rejoigne une ligne — le navigateur refusant de descendre sous la largeur
du contenu, une colonne trop étroite reste simplement où elle est. Et l'ancre
d'une boîte n'est plus le haut de l'objet mais le haut de la boîte elle-même :
un tableau enveloppé dans un conteneur à marge se posait sinon un demi-millimètre
trop bas, uniformément.

**L'écran et l'impression partagent la même géométrie.** La réglure avait deux
mesures : des millimètres pour l'impression, et sous `@media screen` un interligne
arrondi au pixel entier — 38 px pour 10 mm, 30 px pour 8 — afin que ses traits
restent nets à l'écran. Or l'atelier mesure à l'écran et pose des marges qui
valent pour les deux médias. Un pixel arrondi, c'est 0,054 mm par interligne ; sur
huit interlignes, presque un demi-millimètre, et voilà l'axe des abscisses à côté
de sa ligne. Aucune marge ne pouvait convenir aux deux grilles à la fois. Les
longueurs en pixels sont donc supprimées : tout est en millimètres, l'écran montre
exactement ce que le papier recevra, au prix d'un lissage des traits à l'écran.

Le calage des rangées d'un tableau visait par ailleurs la hauteur de la rangée,
quand ce qui doit tomber sur le quadrillage est le **filet** — la hauteur plus le
trait. Il vise maintenant la position mesurée du filet suivant, et se reprend
jusqu'à ce qu'elle tombe juste.

**La pose se corrige d'elle-même.** Poser un objet supposait de savoir prédire
où tomberait son ancre. Trois choses démentaient la prédiction. La sonde qui
cherche la ligne de base descendait dans `.katex-mathml`, ce doublon MathML que
KaTeX rend invisible et sort du flux : sur une formule composée en display, elle
mesurait donc la ligne de base d'un fantôme d'un pixel, et la formule se posait à
plus d'un millimètre. Les rangées d'un tableau de signes valent 10 mm de contenu
plus le filet qui les sépare, soit 10,3 : deux carreaux et un tiers, et le bas du
tableau dérivait d'un millimètre sur quatre filets. Enfin, un cahier coupé entre
deux pages emportait dans sa suite des marges calculées pour sa place d'avant la
coupe.

Aux trois, la même réponse : ne plus prédire, mesurer et recommencer. La sonde
ignore ce qui n'est pas dans le flux ; la pose mesure l'ancre, corrige, remesure,
jusqu'à quatre fois — ce qui la rend indifférente à toute erreur de modèle ; les
rangées d'un tableau sont ramenées au nombre entier de carreaux le plus proche en
ajustant la hauteur des cases ; et la suite d'un cahier coupé est reposée dès
qu'elle rejoint sa page. L'accord du repère suit la même règle : l'échelle et
l'origine sont reprises jusqu'à ce que la mesure tombe juste.

**Un objet posé sur une réglure garde sa typographie.** La réglure imposait aux
objets qu'elle porte son corps d'écriture et son interligne : un tableau de
variations composé pour un cahier de 5 mm héritait d'un corps de 5,2 mm, tandis
que ses rangées gardaient les 10 et 20 mm que leur donne la feuille de style. Le
contenu ne tenait plus dans la case et venait toucher les filets, quand la même
étude hors cahier restait parfaitement aérée. Pire, la règle qui met à zéro
l'interligne des `span` — indispensable pour que l'écriture cursive garde son
rythme — s'appliquait aussi à l'intérieur des objets, où elle écrasait le blanc
que KaTeX réserve au-dessus et au-dessous de ses lignes. Un objet reçoit
désormais le corps et l'interligne du document, comme partout ailleurs, et la
réglure ne gouverne plus que sa **place**. Le tableau de signes étant bâti sur un
module de 10 mm, soit deux carreaux, ses filets intérieurs tombent d'eux-mêmes
sur le quadrillage dès que son bord haut y est posé.

**Un objet posé sur une réglure y pose sa première ligne.** Le calage d'un
tableau, d'une formule ou d'une figure sur le cahier était fait à l'aveugle :
le moteur décalait le haut de l'objet d'une valeur calculée pour l'écriture
cursive, puis l'atelier comblait le bas jusqu'au prochain interligne. Le résultat
tombait à un demi-millimètre près — assez pour que l'œil voie que rien ne repose
sur les lignes. L'atelier mesure maintenant l'ancre qui convient à la nature
de l'objet — le bord haut d'une boîte (tableau, image, figure), la ligne de base
d'une écriture (prose, formule), l'origine d'un repère — et la pose exactement
sur une ligne de la réglure ; le bas continue d'être comblé
jusqu'au prochain interligne, de sorte que l'écriture qui suit retrouve ses
lignes. La clé `--pose-mm` porte le pas de pose, l'interligne fin de la réglure
Seyès. Le repère va plus loin : `axes()` publie deux
points invisibles, l'origine et l'unité, dont l'atelier tire le facteur d'échelle
qui donne à l'unité un nombre entier de carreaux, puis amène l'origine sur une
intersection — verticale comme horizontale.

**La réglure se déduit de la place, jusqu'au dernier carreau.** Le nombre de
carreaux en largeur et de lignes en hauteur n'est plus une constante à laquelle
il fallait accorder ses marges : il découle de la disposition, des quatre
marges, des quatre espacements et, en composition, du nombre de colonnes. La
nappe était jusqu'ici dessinée sur trois cents millimètres de côté puis rognée
par le bloc, ce qui laissait au bord un carreau ouvert et obligeait à choisir
des marges « qui tombent juste » — `docs/CAHIERS.md` en donnait la liste. Elle
est maintenant taillée à la mesure exacte : le plus grand nombre entier de
carreaux et de lignes qui tienne dans la place, le reliquat laissé en blanc.
Aucun réglage n'est plus interdit, et aucun ne tronque plus rien. La
documentation garde les réglages remarquables — le cahier A4, le petit cahier
17 × 22, le cahier d'écolier en paysage sur deux colonnes — non plus comme une
contrainte mais comme des repères.

**Le corpus n'a plus qu'une source.** Les 2,3 Mo de TOML de `corpus/donnees/` et
le bac à sable `corpus/fusion/` dataient d'avant le passage à SQLite ; plus une
ligne de code ne les lisait depuis la 3.6. Ils sont supprimés : la base
`corpus/corpus.db` est la seule source, comme annoncé.

**La réglure d'une composition est celle de la composition.** Une réglure
placée dans un passage en colonnes était un bloc comme un autre : les colonnes
le fragmentaient, et comme la nappe réglée est posée derrière le bloc, elle ne
se peignait que dans le premier fragment — le reste du texte partait en
colonnes de débordement, sans lignes, hors de la feuille. La réglure est
maintenant hissée sur la composition elle-même : une seule nappe, dessinée
bande par bande à la largeur exacte d'une colonne, court derrière toutes les
colonnes, chacune avec sa marge rouge et ses carreaux, et le texte passe d'une
colonne à la suivante sans quitter les lignes. C'est le cahier d'écolier en
paysage, et il tient. La réglure doit être le seul contenu de la composition —
une nappe réglée ne se partage pas avec des colonnes de texte imprimé —, faute
de quoi le mélange est refusé avec son message.

**La réglure se nomme.** `<Écris>sur des lignes` disait la ligne sans nommer la
réglure : la désignation du papier réglé est plus juste. On écrit maintenant
`<Écris>en réglure Seyès { … }` pour les grands carreaux. L'ancienne écriture
n'est pas conservée : elle est refusée, et le message donne la forme à écrire.
Le motif SVG de la réglure ne voyage avec le document que s'il sert.

**L'annonce de la réglure porte la parure.** La police, la graisse, l'italique
et la couleur se disent dans la description, avec les mots de style ordinaires
— `<Écris>en réglure Seyès en ARIAL bleu nuit { … }` —, la cursive du document
restant le défaut : c'est ainsi qu'on écrit en script sur la réglure, où la
main n'est pas toujours de mise. La taille et l'interligne, eux, sont refusés
avec leur message : ils se déduisent des carreaux, sans quoi l'écriture
quitterait les lignes ; c'est `hauteur` qui les commande, dans le bloc
`document`. Un objet posé sur le cahier ne prend plus la cursive : il reprend
la police du document, ce qu'un tableau de variations avait toujours mérité.

**Le calage des objets sur la réglure se fait au millimètre.** La compensation
était calculée et posée en pixels d'écran, puis imprimée dans une page réglée
en millimètres : l'écart se voyait dès le premier objet, et toutes les lignes
suivantes le portaient. Elle est maintenant mesurée au sous-pixel près
(`getBoundingClientRect` plutôt que `offsetHeight`) et posée en millimètres,
donc identique à l'écran et au PDF. L'objet forme en outre son propre contexte
de bloc, ce qui empêche les marges de ses enfants — un tableau, une figure — de
s'échapper sans être comptées : c'est ce qui décrochait les tableaux de
variations.

**Une réglure ne se pose pas dans une autre.** Une page de cahier n'a qu'une
réglure. L'imbrication est refusée avec son message, à l'endroit même où elle
est écrite ; c'est la colonne qui porte la réglure, jamais l'inverse.

**Le cahier accueille tous les objets.** `<Écris>en réglure Seyès { … }` ne
prenait que du texte : une image, un cadre, un tableau, une figure lui étaient
interdits, ce qui condamnait la réglure à l'exercice de copie. Toute balise qui
ouvre un objet — reconnue à son verbe — s'écrit maintenant sur sa propre ligne
dans le corps du bloc et s'insère entre deux lignes réglées. L'objet échappe à
l'interligne du cahier, mais sa hauteur est arrondie à un nombre entier
d'interlignes au moment de la composition, de sorte que la réglure reste en
phase : les lignes suivantes retombent sur les traits forts. Une tabulation
devant la balise décale l'objet comme elle décale une ligne. Ce qui n'ouvre pas
un objet — un alignement, un style nommé, une mise en forme au fil de la ligne
— reste du texte réglé, et le mode mathématique ne s'ouvre toujours pas sur le
cahier.

**Le chapitre de l'écriture en réglure existe enfin.** Le sommaire du
manuel l'annonçait depuis la 2.6 et l'ancre était posée, mais la place était
vide : la réglure, la cursive, les trois clés du bloc `document`, la ligne
vide comme ligne à remplir, la tabulation comme carreau, les objets sur le
cahier et le cahier d'écolier en paysage y sont maintenant décrits.

**L'espacement des colonnes se règle dans le bloc `document`.** L'option
« espacées de … mm », puis « avec un espacement à gauche de … et à droite
de … », disaient sur la composition ce que la clé `espacements` du bloc
`document` disait déjà pour la page : deux syntaxes pour une seule notion, le
blanc laissé au bord de la zone d'écriture. Il n'en reste qu'une.
`espacements: {haut;droite;bas;gauche}` vaut pour le bord d'une colonne comme
pour le bord de la feuille, et **la gouttière entre deux colonnes est la somme
de l'espacement droit et de l'espacement gauche** — elle se déduit au lieu de
se déclarer, et la composition ne porte plus que le nombre de colonnes et le
filet. Le cahier d'écolier tient donc dans son en-tête : `espacements:
{0;5;0;15}` en paysage donne la marge intérieure large et la marge extérieure
presque nulle, à toutes les colonnes de toutes les pages. Sans espacement, les
colonnes se touchent. L'ancienne écriture est refusée, et le message renvoie au
bloc `document`.

**Un passage se compose en colonnes.** `<Compose>sur deux colonnes { … }` met
en colonnes ce qu'il contient, et rien d'autre : le reste du document garde la
pleine largeur, ce qui évite le défaut d'un réglage global — une frise, un
tableau large ou une figure n'ont pas à s'échapper d'un régime qu'ils n'ont
jamais demandé. De deux à cinq colonnes, en toutes lettres ou en chiffres ; la
gouttière vient des espacements du document ; un filet se demande et se décrit
comme tous les traits de docdg (« avec un filet gris clair en pointillés de
0,3 mm »). Les colonnes s'équilibrent d'elles-mêmes, et
un passage plus haut qu'une page se poursuit sur la suivante, en colonnes de
même — à la différence du cadre, il n'a pas à se déclarer sécable : un texte
courant n'a aucune raison de rester d'un seul tenant. Le verbe `<Compose>`,
retiré avec la page de titre, reprend ainsi du service dans le seul emploi qui
lui reste — composer la page —, et l'ancienne écriture continue d'être
refusée par son message propre. `basique3` en montre la forme, `publication3`
la coupure d'un passage de quatre paragraphes sur deux pages.

**La frise chronologique n'a plus de titre.** La 3.6 tirait un titre du
complément de la description — « la frise chronologique du Moyen Âge » donnait
« Le Moyen Âge », posé sous la figure. Une frise n'a pas plus à porter son
titre qu'un tableau ou une image : celui qui en veut un l'écrit lui-même, avec
les styles du document, et le place où sa page le demande — au-dessus, en
dessous, ou nulle part. La frise s'annonce donc « la frise chronologique » et
rien d'autre. L'ancienne écriture n'est pas conservée : un complément est
refusé, et le message dit quoi écrire à la place. Le calcul de l'article
accordé à la préposition, la ligne de légende du SVG et la hauteur qu'elle
réservait disparaissent ; `histoire1` à `histoire4` et `publication2` sont
récrits dans la nouvelle forme, chacun avec son titre à part — au-dessus dans
les uns, en dessous dans les autres.

## 3.6 — le corpus en base de données

**Le seuil de la césure se règle.** `césure` acceptait `oui`/`non` ; il
accepte maintenant aussi un entier, qui devient le nombre minimal de lettres
d'un mot pour qu'il soit coupé — `césure: 10;` épargne tout mot de moins de
dix lettres, sans toucher aux autres exceptions (mots composés, sigles, noms
propres, mathématiques). Le seuil par défaut reste six, comme avant ce
réglage. Le panneau Paramétrer gagne le champ correspondant, à côté de la
case à cocher.

**L'onglet Édition, lisible.** Le genre d'une entrée était rejeté au bord droit
de sa ligne par un `space-between` : le titre d'un côté, « théorème » de
l'autre, et rien pour les rattacher — copiés ensemble, ils se collaient. Le
genre revient dans le fil du texte, entre parenthèses : « Décomposition
polaire (théorème) ».

**Les volets de l'onglet Édition sont encadrés comme ceux de Saisie.**
Recherche, Résultats et Fiche ne se distinguaient que par une nuance de fond.
Chacun reprend maintenant la construction de Source et Aperçu : un cadre
intérieur qui porte le trait et le défilement, le nom du volet posé sur le
fond au-dessus de ce trait. Le nom de la fiche vire au vert et son cadre avec
lui dès qu'on entre en création ou en modification.

**L'onglet Édition reprend le code couleur de Saisie.** Tout y était de la
même teinte sous la barre. Chaque partie porte maintenant sa couleur, par le
même mécanisme que les groupes de la barre d'outils : Entrée en bleu roi
comme Fichier, puisque l'un et l'autre agissent sur l'objet ; Restauration en
bleu ciel comme Texte, dont elle reprend l'annulation et le rétablissement ;
Recherche en vert comme Vue, puisqu'elle gouverne ce qui s'affiche. Les
volets suivent : Résultats en bleu roi, Fiche en bleu ciel, qui passe au vert
quand on entre en création ou en modification. Le fond des cadres est creusé
sous celui des volets, comme l'éditeur l'est sous son panneau.

**Les noms de volets et de groupes ne crient plus.** SOURCE, APERÇU,
RECHERCHE, FICHIER, RESTAURATION : la capitalisation forcée est abandonnée
partout dans le châssis de l'interface au profit d'une simple majuscule
initiale, un corps un peu plus grand et un interlettrage normal.

**Le titre d'une frise s'affiche comme un titre.** Un tiers plus grand, en
gras, et l'italique abandonné : ce n'est plus une légende de bas de figure.

**Documentation revue avant publication.** Le manuel expliquait la 3.6 en
deux paragraphes qui renvoyaient au journal pour le détail ; il l'explique
maintenant : pourquoi le TOML a cédé la place à SQLite, ce que fait l'onglet
Édition, comment le journal rend l'erreur réversible. Un chapitre « Le
corpus : le personnaliser, l'emprunter » est ajouté, et la clé `corpus` d'un
document — qui n'avait jamais été documentée — l'est enfin. Le sommaire
mentionnait la 3.4 comme dernière version et sa numérotation était rompue :
les deux sont corrigés. Trois erreurs de fait sont réparées — le chapitre de
la frise décrivait encore l'ancienne légende, `PERSONNALISATION.md` annonçait
un dossier `copies/` qui n'existe pas et une extension `.docdgp` là où il faut
`.docdgc`, et le protocole d'essai faisait manipuler un bouton Exporter et un
dossier de copies supprimés depuis — remplacés par les épreuves du journal et
du retour en arrière, qu'aucun test ne couvrait.

**Le titre d'une frise se lit dans sa description.** « la frise chronologique
des grandes périodes » donne « Les grandes périodes », « du Moyen Âge » donne
« Le Moyen Âge », « de la Révolution française » donne « La Révolution
française ». L'article s'accorde à la préposition ; plus de « Frise
chronologique » redit sous chaque frise, puisque le lecteur voit déjà qu'il
en regarde une.

**La version s'affiche 3.6.** Cargo exige trois nombres au manifeste, mais
l'interface et le menu « À propos » laissent tomber le zéro final.

**Sources sans commentaires.** Les 91 fichiers Rust sont livrés nus,
43 687 lignes ramenées à 42 194, et 118 remarques de clippy appliquées.

**Données étrangères refusées au lieu de faire paniquer.** `basedonnees::lit`
décodait les niveaux, les matières et les dimensions par `panic!`, sur la foi
qu'elles venaient toujours de l'atelier. Elle lit aussi la base personnelle de
l'enseignant et les bases externes désignées par la clef `corpus` d'un
document : une valeur inconnue — un niveau renuméroté, une matière renommée
par une version antérieure — emportait docdg au démarrage, et le filet de
`reprend_depuis_journal` ne se déclenchait jamais. Ces cinq sites remontent
désormais une erreur.

**Identité d'une base par numéro de génération.** L'empreinte d'un corpus
était son adresse en mémoire. Le sceau du cache de rendu et l'index des noms
du transpileur la retiennent longtemps : libérer une génération aurait permis
à une base neuve d'hériter de l'adresse d'une ancienne et de se voir servir
ses entrées. Un compteur monotone ferme la porte à ce défaut.

**Les générations abandonnées sont libérées.** Chaque enregistrement de
l'onglet Édition reconstruisait le corpus et abandonnait le précédent —
3,9 Mo par enregistrement, sans plafond, plus une table d'index par
génération. Le corpus passe de `Box::leak` à `Arc` ; l'index du transpileur
possède ses identifiants au lieu d'emprunter à sa base, et se borne aux deux
dernières générations. La mémoire plafonne désormais au lieu de croître.

**Documentation.** `corpus/PERSONNALISATION.md` dit ce que « scellé » veut
dire et ne veut pas dire : la clef est la même pour tous les docdg, le sceau
répond du rangement et non du secret.

**Banc.** Deux programmes de mesure, `mesure_generations` et
`mesure_fuite_rendu`, gardent le corpus contre un retour de la fuite.

La 3.5 et les précédentes rangeaient le corpus en une centaine de fichiers
TOML, embarqués deux fois dans l'exécutable — une fois sérialisés pour le
moteur, une fois en clair pour la personnalisation. La 3.6 retire le TOML du
corpus entièrement : un seul format, SQLite, du poste de l'auteur jusqu'à
l'ordinateur de l'enseignant.

### Le stockage

**Le corpus s'édite dans `corpus.db`, une base SQLite unique.** Les 101
fichiers TOML ont disparu ; `corpus.db` — l'atelier — les remplace, un fichier
que `sqlite3` ou DB Browser ouvrent directement. `build.rs` le valide à la
compilation, exactement comme il validait le TOML : un corpus incohérent fait
toujours échouer `cargo build`, jamais le rendu d'un document.

**Le contrôle des dépendances tues ne balaie plus le corpus entier à chaque
titre.** Il comparait, pour chaque démonstration, le corps replié à chacun
des 1 373 titres d'énoncés — de l'ordre du gigaoctet parcouru par
vérification. Un automate d'Aho-Corasick, construit une fois sur les titres,
ramène ce balayage à un seul passage sur chaque corps.

### La base embarquée

**L'exécutable n'embarque plus qu'une seule copie du corpus, scellée.** Les
deux copies de la 3.5 — le binaire sérialisé pour le moteur, l'archive TOML
comprimée pour la personnalisation — cèdent la place à un unique blob chiffré
(XChaCha20-Poly1305), désérialisé en mémoire au premier appel. Le chiffrement
n'est pas un secret défendable — quiconque possède l'exécutable possède la
clé — c'est une frontière : la représentation interne du corpus n'est plus un
contrat que quiconque peut lire, donc plus une contrainte qui empêche de la
faire évoluer.

### L'onglet Édition

**La base personnelle se charge automatiquement.** Un fichier `.docdgp`
scellé, dans `Documents/docdg/`, fusionné à la base publiée à chaque
lancement. Les boutons Ouvrir et Exporter (au sens de la 3.5 — écrire une
base personnalisable neuve) disparaissent : il n'y a plus de dossier à
choisir. L'emplacement est délibérément **visible** : un dossier de
configuration masqué serait techniquement correct et pratiquement
introuvable pour un enseignant qui veut retrouver son fichier. Une base
laissée par une 3.6 précoce dans `~/.config` est déménagée au premier
lancement, sans rien perdre.

**Un journal, et deux flèches pour le parcourir.** Chaque opération est
consignée avec sa date et ce qu'elle a fait — « 03/09 14:02 — modifié
l'énoncé “Angle droit” ». Deux flèches dans l'onglet Édition font reculer et
avancer dans cet historique, comme l'annulation d'un traitement de texte, et
le libellé affiché dit où l'on se trouve. On peut remonter jusqu'à une
personnalisation vide, et réavancer : rien n'est effacé en chemin.
Enregistrer après avoir reculé abandonne la branche en avant, et docdg le
demande avant, en disant combien d'opérations sont en jeu.

**Exporter et Importer disparaissent.** Les copies intégrales qu'ils
manipulaient étaient nommées par un horodatage en millisecondes : personne ne
pouvait choisir en connaissance de cause. Le journal dit ce qu'il contient,
pèse ce que pèse l'entrée touchée plutôt que la base entière, et conserve
tout l'historique. Pour emporter son travail, deux fichiers visibles se
copient dans le Finder — aucun bouton n'y ajoutait rien.

**La personnalisation est vérifiée à chaque démarrage.** La 3.6 initiale
avalait l'échec : un fichier illisible, et docdg repartait d'une base vide
sans un mot, laissant croire que le travail était perdu. Il est désormais
descellé, fusionné et validé comme à l'enregistrement ; en cas de problème,
docdg remonte tout seul le journal jusqu'au dernier point qui s'accorde
encore avec cette version — un état validé hier pouvant ne plus l'être contre
la base d'aujourd'hui — et dit lequel. Le
fichier refusé est mis de côté sous `personnel-ecarte-<horodatage>.docdgp`,
jamais effacé : le travail qu'il contient reste récupérable. Si aucun point ne
convient, docdg démarre sur sa base seule sans rien toucher. Ce
contrôle vaut aussi pour un fichier déposé à la main dans le dossier, ce que
rien n'empêche maintenant qu'il est visible.

**Fusionner disparaît, parce qu'il n'a plus de raison d'être.** La base
personnelle ne contenait, dès la 3.5, que les ajouts et remplacements de
l'enseignant — jamais une copie de la base publiée. Une nouvelle version de
docdg apporte sa propre base ; les deltas personnels s'y appliquent au
lancement suivant, sans geste à faire. Les conflits — une suppression qui
visait une entrée que la base a fait disparaître — s'écrivent dans le journal
système plutôt que d'exiger une décision.

**Exporter et Importer échangent un unique fichier `.docdgp` scellé.** Le
même format que celui que docdg charge automatiquement : on le garde en lieu
sûr, on le transmet à un collègue, on le reprend sur un autre poste.

**Masquer.** Un bouton retire une entrée de ce que la base sert, sans toucher
à la base de docdg — utile pour un énoncé qu'on juge mal formulé ou hors de
propos, sans vouloir le corriger soi-même. Refusé si l'entrée est encore
requise par une autre : la validation qui protège la base publiée protège
aussi ce geste.

## 3.5 — le chargement et l'atelier

La 3.4 chargeait plus lentement que la 3.3 ; la 3.5 corrige cela et donne à
l'atelier un comportement que l'on attendait depuis longtemps. Aucune
nouveauté dans le langage, une forme retirée.

### Le chargement

**Le bassin de calcul formel se sème après la fenêtre, un ouvrier à la fois.**
Il se semait en première ligne de `main` : quatre Python important SymPy en
même temps que la vue web se lançait, c'était la régression de la 3.4. Un
seul ouvrier part maintenant, une fois la fenêtre affichée ; les autres se
recrutent à la demande ; tous tournent en priorité basse (`nice` sur Unix,
classe « inférieure à la normale » sous Windows). L'archive du mémo se lit
sur son propre fil, et un calcul déjà connu se sert sans attendre qu'un
ouvrier soit prêt : un document dont les calculs sont en mémoire s'ouvre
sans que SymPy ait fini de se charger. L'attente d'un ouvrier n'est plus
une boucle qui dort par milliseconde.

**KaTeX ne recompose que les formules qu'il n'a jamais vues.** Un mémo tient
la source LaTeX et son rendu ; à la frappe, seules les formules du segment
modifié coûtent encore.

**La pagination se fait par paquets, et la première page paraît avant les
autres.** Les blocs se mesurent en une seule passe dans le gabarit, se posent
par paquets prédits sûrs, et seuls ceux qui approchent le bas de page se
mesurent un à un. La composition rend la main au navigateur après la
première page, puis toutes les quatre : la page un s'affiche pendant que
les suivantes se composent, et une frappe survenue entre-temps abandonne la
composition en cours.

**La césure n'alloue plus par balise.** Le nom de chaque balise se lisait
dans une chaîne neuve ; il se lit en place.

**La vue mesure ce que le banc ne voit pas.** La barre d'état affiche, après
chaque composition, le temps du moteur puis celui de la vue — arbre, maths,
pages —, et au premier rendu l'âge du processus à la fenêtre prête. Ce sont
les trois chiffres qui manquaient au relevé de `BENCH.md`.

### L'atelier

**Le code et l'aperçu défilent ensemble, calés sur la ligne.** Le moteur
marque le premier bloc de chaque segment de sa ligne source (`data-ligne`,
sur demande de l'application seulement : tests et banc composent le même
HTML qu'avant). La ligne qui affleure en haut du code amène son bloc en haut
de l'aperçu, et inversement, avec interpolation entre deux blocs ; tant que
l'en-tête `document { … }` occupe le haut du code, l'aperçu reste sur le haut
de sa première page. L'aperçu, plus haut que le code, défile donc plus vite.
Les deux volets gardent en bas une réserve de course d'une fenêtre, pour que
la dernière ligne comme le dernier bloc puissent monter jusqu'en haut : une
seule règle, le haut sur le haut, et rien ne la débraye.

**À l'ouverture, le code se cale sur l'aperçu.** Un document sans entrée
s'ouvre au début des deux côtés. Un document qui attend une réponse s'ouvre
sur son entrée : l'aperçu place le bloc de la saisie en haut, le champ prend
le focus, et le code amène la ligne correspondante à la même hauteur. Chaque
fois qu'une composition redonne le focus à une entrée — réponse validée,
entrée suivante —, le code suit à nouveau l'aperçu. Quand on tape dans le
code, rien ne le déplace.

### Retiré

**« pas à pas ».** La rédaction pas à pas étant le comportement, le suffixe
ne servait à rien et laissait croire à une option : `<Résous>le système s,
pas à pas` est maintenant refusé, et les exemples comme la documentation
n'emploient plus que `<Résous>le système s`.

## 3.4 — la vitesse et la mémoire

### La vitesse

**L'environnement sortant de chaque segment est mémorisé avec son entrée de
cache.** Le cache ne retenait que le HTML : à chaque frappe, tout le langage
du document — chaque boucle, chaque fonction, chaque conteneur — était
réinterprété par `scan_env` pour recalculer les clés, y compris sur les
segments dont le rendu était déjà en cache. La frappe coûtait le document,
pas l'édition. Un segment déjà vu dans le même environnement entrant produit
le même environnement sortant : il se relit, il ne se rejoue plus. Sur le
banc du conteneur d'audit, l'`incr` d'`algo4.txt` passe de 3,63 à 0,34 ms,
celui de `demonstration4.txt` de 4,52 à 0,36 ms, celui de `vitrine4.txt` de
0,73 à 0,05 ms.

**La césure se compose par segment et voyage dans le cache.** Elle était
appliquée par l'application sur le document assemblé, après chaque rendu :
le document entier se recésurait à chaque frappe, cache ou pas. Elle vit
désormais dans le moteur, derrière `Engine::cesure` — les tests et le banc,
qui ne la demandent pas, mesurent exactement ce qu'ils mesuraient. Un trait
conditionnel posé dans le nom ou la cible d'un renvoi est retiré à la
résolution : un renvoi se résout sur le texte nu. Seule la table des
matières n'est plus césurée — ses lignes sont courtes, elles ne se coupaient
jamais.

**`finalise` ne recopie plus le document que deux fois au lieu de quatre.**
La résolution des renvois et le remplacement des marques se faisaient en
deux passes séparées, chacune recopiant tout ; elles n'en font plus qu'une.
Les feuilles de style s'assemblent en tête puis se collent une fois :
chaque `insert_str(0, …)` déplaçait le document entier, et ils étaient
trois.

**Le bassin de calcul formel se sème à l'ouverture de l'application.**
`prechauffe()` existait — le banc l'appelait, l'application jamais.
L'import de SymPy, plusieurs secondes, se payait au premier `<Calcule>`
du document plutôt que derrière l'apparition de la fenêtre.

**La Marelle ne voyage plus dans chaque document composé.** Ses cent
vingt-deux kilooctets de base64 étaient rembarqués dans le HTML à chaque
rendu et retraversaient le pont vers l'affichage à chaque frappe. La
coquille de l'application la déclare une fois ; le document la nomme, et
c'est tout — `seyes1.txt` passe de 137 à 12 kilooctets. L'export par
impression clone la page entière, coquille comprise : la face y voyage
d'elle-même. Toute autre cursive — nommée ou jointe — voyage avec le
document, comme avant, et hors de l'application rien ne change.

**Les primitives du langage consomment leurs arguments au lieu de les
recopier.** « ajoute » recopiait la liste entière pour y pousser un
élément : bâtir une liste de n éléments coûtait n copies de listes — un
carré là où l'auteur écrit une droite. Une des deux copies par tour
demeure, celle de la lecture de la variable ; elle relève des portées de
l'interpréteur, chantier à part.

**Le balayage des primitives s'arrête à la première occurrence valide.**
Il parcourait tout le texte restant pour chacun des trente-deux noms,
alors que seule la plus à gauche est retenue. Et la table des couleurs ne
replie plus chaque essai dans une chaîne neuve : la locution se plie une
fois, dans le tampon qui la porte déjà.

### La mémoire

**Le cache des segments est plafonné en octets, plus seulement en
entrées.** Quatre mille quatre-vingt-seize entrées dont chacune peut porter
une image de huit mébioctets encodée en base64 — près de onze mébioctets de
HTML — faisaient un plafond qui n'en était pas un. Soixante-quatre mébioctets de
HTML au plus ; au-delà, la purge générationnelle habituelle.

**Une image ne se relit et ne se réencode que si elle a changé sur le
disque.** La recomposition d'un segment relisait le fichier et refaisait
l'encodage entier à chaque fois. La taille et la date du fichier suffisent
à savoir que rien n'a bougé ; le mémo est plafonné à trente-deux
mébioctets. L'encodeur base64 écrit des octets et convertit une fois, au
lieu de pousser le document caractère par caractère.

### La base

**Quinze énoncés et deux démonstrations de collège entrent au corpus**
(fichiers `mathematiques-college.toml`) : demi-droite graduée, nombres
relatifs et leurs somme et différence, priorités opératoires, écriture
fractionnaire, réduction d'une expression littérale, test d'une égalité,
repère du plan, augmentation et diminution en pourcentage — démontrée en
quatrième par la distributivité —, échelle d'un plan, hauteur et médiane
d'un triangle, et la propriété, démontrée en cinquième comme le demande le
programme du cycle 4, qu'une médiane partage le triangle en deux triangles
de même aire. Les quatorze appels de `nombres2.txt` qui restaient sans
réponse se résolvent tous ; aucun autre document ne change d'un octet.

**La physique du master est rédigée** — vingt-six démonstrations, qui
soldent les cinquante-et-un ancrages restants, chaque énoncé en portant un
général et un d'agrégation externe. En mécanique quantique : relation de
fermeture, symétries et générateurs — le théorème de Noether lu comme un
développement au premier ordre d'un opérateur unitaire —, perturbations
dégénérées, règles de sélection par parité, approximation semi-classique
et condition de quantification avec sa correction de Maslov, couplage
spin-orbite, effet Zeeman dans ses deux régimes, intégrale d'échange et
règle de Hund, trou de Fermi, ondes partielles et théorème optique. En
matière condensée : liaisons fortes, loi d'action de masse. En physique
nucléaire : goutte liquide, intégrale de Gamow qui donne la loi de
Geiger-Nuttall sur vingt-quatre ordres de grandeur, pic de Gamow et
critère de Lawson. En physique statistique : densité d'états, théorème H
et sa réponse au paradoxe de Loschmidt, Fokker-Planck par Kramers-Moyal,
algorithme de Metropolis. En relativité : géodésiques par extrémalisation
du temps propre, limite newtonienne qui fixe la constante des équations
d'Einstein, équations de Friedmann, limite de Chandrasekhar par
comparaison d'exposants. En électrodynamique covariante : transformation
des champs et leurs deux invariants, diffusions Thomson et Rayleigh.

**Les mathématiques du master sont achevées** — vingt-neuf démonstrations
de plus, et la matière ne déclare plus aucune dette, du collège à
l'agrégation. Neuves : séries de Fourier comme base hilbertienne,
théorème de Fejér par le noyau positif, théorème d'Abel angulaire par
transformation d'Abel, méthode de Laplace — qui donne Stirling —,
théorème d'inversion locale par point fixe à paramètre, théorèmes de Baire
et de Brouwer, Ascoli par extraction diagonale, Stone-Weierstrass par le
treillis, Riesz-Fischer, formule sommatoire de Poisson, théorème spectral
des opérateurs compacts, théorèmes des résidus et de Runge, loi forte des
grands nombres et théorème central limite. Secondes rédactions :
Bolzano-Weierstrass par dichotomie, Rolle par l'extremum sur un compact,
Taylor-Lagrange par Rolle itéré, Heine par recouvrement fini,
Cauchy-Lipschitz par Gronwall — qui donne l'unicité globale et la
dépendance aux conditions initiales —, Newton avec son ordre quadratique,
Liouville par les inégalités de Cauchy, convergence dominée par Fatou
appliqué deux fois, Hölder par Jensen, projection hilbertienne par
inéquation variationnelle, Banach-Steinhaus par Baire, point fixe de
Banach avec ses deux estimations d'erreur.

**L'algèbre linéaire et l'arithmétique du master sont rédigées** —
dix-huit démonstrations. Trois théorèmes n'en avaient aucune : Cayley-
Hamilton par la comatrice, décomposition de Dunford et réduction de
Jordan, Perron-Frobenius par le point fixe de Brouwer sur le simplexe,
loi de réciprocité quadratique par les sommes de Gauss. Les autres
doublent une rédaction antérieure par une seconde, d'esprit agrégation :
théorème du rang comme premier théorème d'isomorphisme, lemme des noyaux
par Bézout polynomial — qui donne les projecteurs comme polynômes en
l'endomorphisme —, théorème spectral par voie variationnelle, décomposition
polaire par la racine carrée symétrique, Gram-Schmidt par les déterminants
de Gram, Cauchy-Schwarz par le discriminant, Bézout par les idéaux de
$\mathbb{Z}$, décomposition en facteurs premiers par noethérianité,
Fermat par Lagrange, infinité des premiers par la divergence d'Euler,
irrationalité de $\sqrt{2}$ par la valuation $2$-adique, corps
$\mathbb{Z}/n\mathbb{Z}$ par les idéaux maximaux, théorème des deux carrés
par les entiers de Gauss.

**L'algèbre du master est rédigée** — onze démonstrations, et le
mécanisme des DEUX rédactions d'un même énoncé entre enfin en service.
Six sont neuves : théorèmes de Sylow par actions de groupe, théorème de
Wedderburn par l'équation aux classes et les polynômes cyclotomiques,
correspondance de Galois par le lemme d'Artin, résolubilité par radicaux,
loi d'inertie de Sylvester, théorème de d'Alembert-Gauss par le principe
du minimum. Cinq autres doublent une rédaction de licence par une seconde,
d'esprit agrégation, qui explique là où la première vérifiait : Lagrange
par l'action de translation, Burnside par le caractère de la
représentation de permutation, structure des groupes abéliens finis par
les modules sur un anneau principal, corps finis par le morphisme de
Frobenius et la théorie de Galois, Maschke par unitarisation du produit
scalaire. Un document servi en master 2 reçoit désormais la seconde
rédaction ; les niveaux inférieurs gardent la première.

**La licence 3 ne déclare plus aucune dette** — trente-huit
démonstrations, et la licence entière est ainsi close. En algèbre :
noyau et image d'un morphisme, groupe quotient et premier théorème
d'isomorphisme, intersection de sous-groupes, groupes d'ordre premier,
critère d'Eisenstein, multiplicativité des degrés, théorème chinois,
théorème de Wantzel et l'impossibilité des trois problèmes antiques. En
algèbre linéaire numérique : disques de Gershgorin, rayon spectral,
méthodes itératives, décompositions LU et en valeurs singulières,
moindres carrés. En analyse : Cauchy-Lipschitz par le point fixe de
Banach, lemme de Gronwall, théorème de Dini, dichotomie, quadratures,
schéma d'Euler, inégalité de Jensen. En intégration et analyse
fonctionnelle : lemme de Fatou, inégalité de Hölder par celle de Young,
projection sur un convexe fermé, représentation de Riesz, inégalité de
Bessel, bases hilbertiennes et Parseval, lemme de Riemann-Lebesgue. En
géométrie : barycentre et son associativité, groupe affine, isométries
du plan, similitudes en écriture complexe, angle inscrit. Ailleurs :
compacité de Riesz, équations de Cauchy-Riemann, inégalité de Markov,
hiérarchie des modes de convergence.

**La licence 2 ne déclare plus aucune dette** — trente démonstrations.
En analyse : condition nécessaire de convergence, séries géométrique,
harmonique et de Riemann, critère de comparaison, comparaison
série-intégrale, règle de d'Alembert, convergence absolue, convergence
simple et uniforme, continuité de la limite uniforme par la coupure en
trois, lemme d'Abel, unicité des coefficients d'une série entière,
caractérisations de la convexité, gradient et extremum, équations
différentielles linéaires du second ordre. En algèbre linéaire :
inégalité de Minkowski, famille orthogonale libre, projection
orthogonale, déterminant et inversibilité, pivot de Gauss, polynôme
caractéristique, critères de diagonalisabilité et de trigonalisation,
sous-espaces caractéristiques, déterminant de Vandermonde, base duale.
Ailleurs : caractérisation séquentielle des fermés, variance d'une somme
de variables indépendantes, corps $\mathbb{Z}/n\mathbb{Z}$, loi de Stokes.

**La licence 1 ne déclare plus aucune dette** — trente-quatre
démonstrations s'ajoutent au socle. En analyse : unicité et opérations sur
les limites, caractérisation séquentielle, composée de continues,
dérivabilité et continuité, dérivée d'une composée par prolongement du
taux, partie entière, caractérisation de la borne supérieure, complétude
de $\mathbb{R}$ par Bolzano-Weierstrass, théorème de la bijection,
dérivée nulle et fonctions constantes, inégalité des accroissements finis,
Taylor-Lagrange par fonction auxiliaire et Rolle, développements limités
usuels, convexité et dérivée seconde, formule de Leibniz, intégration par
parties, changement de variable, inégalité de la moyenne. En algèbre :
produit de fractions, unicité du neutre et du symétrique, inverse d'un
produit, caractérisation d'un sous-groupe, intégrité des corps, degré
d'un produit, division euclidienne et factorisation des polynômes. En
algèbre linéaire : critères de sous-espace, noyau et image, intersection
de sous-espaces, formule de Grassmann, isomorphie à dimension égale,
décomposition en parties paire et impaire.

**Le socle de la licence 1 est rédigé** — quinze démonstrations de
logique, d'ensembles, de dénombrement et d'arithmétique, sur lesquelles
s'appuie tout le reste du supérieur : négation des propositions
quantifiées, implication et contraposée, récurrence forte, lois de De
Morgan, distributivité des opérations ensemblistes, composée de bijections
et d'injections, équivalence entre injectivité et surjectivité en cardinal
fini, nombre de parties d'un ensemble fini — par codage binaire —,
principe des tiroirs, division euclidienne dans $\mathbb{Z}$, lemme
d'Euclide, plus petit diviseur premier, irrationalité de la racine d'un
entier non carré.

**Les trente démonstrations de première et de terminale manquantes sont
rédigées.** En première : termes généraux des suites arithmétique et
géométrique par télescopage, équation de la tangente, dérivées usuelles,
dérivée d'un quotient, extremum et dérivée nulle, croissance de
l'exponentielle, linéarité de l'espérance, produit scalaire en coordonnées
et caractérisation de l'orthogonalité, équation d'un cercle, factorisation
et signe du trinôme, somme et produit des racines. En terminale : critères
de divisibilité, compatibilité des congruences, théorèmes de Bézout et de
Fermat, linéarité, Chasles et positivité de l'intégrale, inégalité de
concentration, formule de Bayes, aires et volumes du disque, de la
pyramide et de la boule, orthogonalité d'une droite et d'un plan,
propriétés du conjugué, formule de Moivre. Le lycée ne déclare plus aucune
dette.

**Les quatorze démonstrations de seconde manquantes sont rédigées** :
variations des fonctions affine, inverse et racine carrée, signe d'une
fonction affine ; théorème de Thalès dans la configuration du triangle —
par les aires — et sa réciproque, effet d'une homothétie sur les longueurs
et les angles, parallélisme par vecteurs directeurs, équation cartésienne
d'une droite ; stabilité de $\mathbb{Q}$, somme d'un rationnel et d'un
irrationnel, inverse d'un irrationnel, maximum et minimum par la valeur
absolue, absence de plus grand entier naturel. La seconde ne déclare plus
aucune dette.

**Huit démonstrations de licence 1 sur les suites entrent au fichier
`analyse.toml`** : toute suite convergente est bornée, toute suite extraite
converge vers la même limite, le produit d'une bornée par une limite nulle,
la divergence des suites non bornées — par contraposée —, le théorème
d'encadrement, les suites adjacentes, la bornitude des suites de Cauchy et
le lemme de Cesàro. Chacune déclare ses appuis (`depend_de`) et ses
citations (`mentions`), et les huit ancrages perdent leur
`demonstration_prevue` : il reste trois cents démonstrations à rédiger.

### Corrigé

**Le garde-fou des exemples ne gardait pas `couleurs1`.** Le fichier enseigne
la règle d'accord des couleurs, et porte pour cela six balises fautives —
quatre accords interdits, deux locutions que la table ignore entières. Six
refus voulus, que la table des comptes attendus ne déclarait pas : le contrôle
les lisait comme six régressions. `couleurs1` y figure désormais à côté
d'`algo3`, `algo4` et `physique4`. Le défaut ne s'était jamais vu parce que le
contrôle d'écriture, qui passe avant par ordre alphabétique, arrêtait la série
avant lui.

**Les deux contrôles dimensionnels de `physique4` se disent maintenant par leur
sens.** Un compte de triangles ne dit pas lequel des deux a parlé : celui de la
relation juste ou celui de la relation fausse. Un contrôle nommé vérifie
désormais que `div(E) = rho / epsilon_0` passe en le disant, et que `E = m * c`
échoue en le disant.

**L'écriture mordait le carreau incomplet du bord droit.** La colonne de
206 mm ne contient pas un nombre entier de carreaux de 8 mm : la réglure,
coupée par le bloc comme une feuille l'est par le massicot, laisse un reste
de 6 mm — et le texte s'y écrivait. La main s'arrête désormais au dernier
carreau entier : le bloc porte ce reste en garniture droite, calculé pour
tout pas et toute largeur, et nul quand la colonne tombe juste.

**Les fonctions périodiques ne se dressaient pas.** Le domaine de la
tangente n'est pas une réunion d'intervalles mais un complémentaire
portant sur une infinité de pôles : le découpage n'y voyait aucun
intervalle et l'étude échouait, alors que la prose du manuel promet
depuis longtemps que le moteur reconnaît la période. Il la reconnaît
désormais : l'étude se restreint à un intervalle d'une période, centré
sur l'origine quand la parité s'y prête, et les pôles de cette fenêtre
— en nombre fini — la découpent en intervalles ouverts à leurs bornes,
de sorte que les limites se prennent du bon côté. Le tableau de la
tangente monte donc de $-\infty$ à $+\infty$ sur $\left]-\frac{\pi}{2}
\,;\frac{\pi}{2}\right[$, et celui du cosinus décrit une période au lieu
de prétendre décrire $\mathbb{R}$ d'un seul trait. La convexité passe par
le même chemin. Les douze appels `<Dresse>` de `analyse3.txt` se dressent
maintenant tous, contre sept auparavant.

**Le nom de la fonction étudiée se lisait de deux façons.** Devant
`<Dresse>le tableau de variations de q sur [-1 ; 1]`, le scan de
l'environnement retenait « q sur [-1 ; 1] » comme nom de fonction, tandis
que le rendu n'en gardait que le dernier mot, « 1] » : ni l'un ni l'autre
ne nommait $q$, et les deux divergeaient — l'invariant qui veut que le scan
prédise exactement le rendu était en défaut, et le tableau ne se dressait
pas. Les deux chemins lisent désormais le nom par la même fonction, qui
rogne la restriction de domaine. La branche des tableaux de signes, qui
souffrait du même défaut, est unifiée avec eux. La restriction elle-même
n'est pas encore honorée : le tableau porte sur le domaine naturel de la
fonction.

**Les trous de justification en bas de page.** Quand un paragraphe se
scindait au bas d'une page, sa dernière ligne recevait `text-align-last:
justify` — le geste juste pour une ligne de milieu de paragraphe. Mais
l'analyse des lignes mesurait les rectangles des mots À L'INTÉRIEUR des
mathématiques, où exposants et fractions vivent à des hauteurs propres :
chacun pouvait fabriquer une fausse ligne, la coupe tombait en travers
d'une vraie, et trois mots s'étiraient sur toute la mesure. Deux gardes :
une formule compte désormais pour sa boîte entière, une par ligne, jamais
pour ses morceaux ; et la justification forcée ne se pose plus que si la
dernière ligne du fragment est effectivement pleine — à défaut, elle reste
au fer à gauche, un défaut discret plutôt qu'un trou.

**Le numéro de version était faux partout.** La 3.3 a été publiée — dépôt,
documentation, exemples, PDF — alors que les cinq manifestes portaient encore
`3.2.0`, que le manuel s'ouvrait sur « docdg 3.2 » et que le paquet macOS
annonçait `2.6.0`, resté tel depuis la 2.6. Comme l'échéance d'une
installation se calcule à partir de `CARGO_PKG_VERSION`, une version publiée
sous le numéro de la précédente partageait son compteur : ce n'était pas une
coquette d'affichage.

**La version ne s'écrit plus qu'à un seul endroit.** Elle était répétée dans
les cinq manifestes, et c'est cette répétition qui l'avait laissée diverger.
`[workspace.package] version` la porte désormais seule ; les cinq membres la
reprennent par `version.workspace = true`. Le manifeste du corpus, le paquet
macOS et le titre du manuel suivent le même numéro.

## 3.2 — les divisions de l'ouvrage et l'atelier

### Ajouté

**`cargo app recensement` : l'état du corpus se mesure au lieu de se déclarer.**
La commande dénombre les ancrages niveau par niveau, les énoncés domaine par
domaine, et nomme les creux — les niveaux sous trente ancrages, les domaines
qui tiennent en moins de trois énoncés. Avec `--redaction`, elle réécrit
`Redaction.md` depuis `corpus/donnees/` : le catalogue ne peut plus diverger
de la base, comme il l'avait fait en annonçant 1 310 énoncés pour 1 373 et en
ignorant l'école élémentaire. Elle lit le corpus par le chargeur qui le valide,
non par une seconde lecture des fichiers.

**Trois divisions majeures au-dessus du chapitre : `tome`, `livre`, `partie`.**
docdg savait composer un article et un mémoire ; il sait désormais composer un
ouvrage. Sept niveaux au total, qui recouvrent exactement ce que la classe
`book` de LaTeX permet d'atteindre — `\part` et `\chapter`, nus ou renommés.

La numérotation ne s'invente pas : elle se reprend. `\part` compte en chiffres
romains, `\chapter` en chiffres arabes, et un tome comme un livre ne sont
jamais que l'un ou l'autre que l'on renomme. D'où Tome I, Livre 1, Partie I,
Chapitre 1 — deux traditions de chiffres, arbitraires dans leur origine et
parfaitement stables dans leur usage.

**Une division majeure prend sa page** et n'a besoin d'aucun `<page suivante>`
pour cela : c'est la conduite de `\part`, et un tome qui partagerait sa page
avec le texte ne serait plus un tome. Le nom se compose au-dessus du titre —
« Tome II » —, sur la page comme dans la table des matières.

**Aucune division majeure ne remet à zéro celle qui la suit.** Les chapitres se
suivent d'une partie à l'autre, comme dans `book`. Aucun numéro ne paraît deux
fois, et un renvoi n'a jamais à dire dans quelle partie chercher.

**Une division se déclare par son mot nu.** `<partie>Le titre` compose une
partie sans passer par `soit` — c'est `\part{Le titre}`, dans la syntaxe de
docdg. La forme nommée reste possible et se combine aux styles :
`soit p = <bleu nuit partie>`.

**`publication5.txt`** — un traité de la division des ouvrages, qui exerce les
sept niveaux sur deux tomes et se décrit lui-même en se composant.

**La page de titre se compose, elle ne se déclare pas.** L'identité d'un
document — titre, auteur, institution, emblème, date, nature — n'est pas un
réglage de papier : c'est du texte et une image sur la première page, et elle
s'écrit avec les outils de tout le monde. Des styles nommés (`au centre`, une
taille, `petites capitales`), `<Insère l'image …>` pour l'emblème, `<page
suivante>` pour refermer la couverture : le même geste compose l'article
sobre, l'exposé, la thèse à emblème et l'essai — les cinq documents de la
série `publication` le montrent chacun dans son registre. Aucune balise
spéciale : une balise qui ne fait qu'arranger du texte et des images sait
moins que la composition générale, et chaque couverture nouvelle — une
quatrième, un dos — lui aurait demandé des clés nouvelles. Le bloc
`document { }` ne décrit que le corps physique — format, marges, polices,
conduite, césure — et une clé d'identité qui s'y glisse est refusée en
nommant ce chemin.

**La série de publication remise d'aplomb, un document par usage réel.** Elle
s'était constituée par sédimentation, autour de ce que chaque version ajoutait ;
elle se règle désormais sur les documents que l'on écrit vraiment.
**`publication1`** reste l'article court. **`publication2`** devient l'exposé
d'élève en histoire — deux frises, dont une multilinéaire à trois bandes qui
confronte les régimes, le droit de vote et les techniques, un tableau de lecture,
un cadre de méthode, une note et une bibliographie. **`publication3`** reste la
démonstration typographique, intacte. **`publication4`** devient la mini-thèse —
page de titre à emblème, résumé et mots-clés, onze environnements numérotés, sept
renvois croisés, trois démonstrations dont une récurrence rédigée par le moteur.
**`publication5`** est l'essai, et exerce les sept divisions.

Les noms de personnes et d'institutions y sont tous inventés, l'emblème compris :
un exemple ne doit engager personne.

### L'atelier

**Rechercher, remplacer.** Un bouton dans le groupe Édition — ou Ctrl+F — ouvre
une bande sous la barre d'outils, au costume du panneau Paramétrer : le champ
de recherche, le champ de remplacement, et quatre icônes — deux chevrons pour
remonter et descendre d'une occurrence, deux marques pour remplacer celle-ci
ou toutes ; le mot se lit au survol. La
recherche est **exacte**, casse et accents compris, comme il sied à une
source où « Montre » et « montre » ne sont pas le même mot ; **elle suit la
frappe** : dès le premier caractère, **toutes les occurrences se surlignent
dans la source** — celle où l'on se trouve en bleu franc, les autres en bleu
tamisé — la source s'y porte, le curseur reste dans le champ, et la bande
annonce « occurrence 2 sur 7 ». Le surlignage passe par un calque posé sous
la zone de saisie : une sélection de zone de texte n'est pas peinte tant que
le curseur est ailleurs, et rien ne se serait vu sans lui.
Elle boucle dans les deux sens — du dernier au premier comme du premier au
dernier — et chaque remplacement passe par l'historique : un Ctrl+Z le défait
comme n'importe quel geste. Entrée descend, Maj+Entrée remonte, Échap referme.

**Les erreurs de l'atelier se nomment.** La page étant chargée depuis une
origine opaque, le navigateur masquait le détail des erreurs de script
derrière un « Script error. » à la ligne 0 — un message sans prise. Chaque
geste de la barre est désormais encadré et se nomme lui-même en cas d'échec,
et les scripts que le moteur injecte dans la page vérifient l'existence de
ce qu'ils appellent avant de l'appeler.

**Le chemin du fichier, en bout du cartouche Fichier.** Il arrive à
l'ouverture, suit l'enregistrement, et le nom s'en déduit : Enregistrer
propose `nomdufichier.txt`, Exporter propose `nomdufichier.pdf`, au lieu des
« document.txt » et « document.pdf » génériques.

**Le bouton Réglages s'appelle Paramétrer** — le nom que le manuel lui donnait
déjà.

**Une citation avalée par un filet.** Le filet se rend sans corps, donc avant
qu'on en cherche un — et cette recherche lisait le chunk entier, corps compris.
Une citation dont le texte mentionnait « un filet à gauche » se voyait donc
composée en filet, son texte disparaissant. La description seule est lue
désormais : ce qui précède l'accolade.

**Le cadre, la citation, le filet.** Trois objets pour trois choses que la
typographie distingue depuis longtemps : le bloc détaché, la parole d'un autre,
le trait qui sépare. Ils ne sont pas trois géométries — un côté, deux côtés,
quatre — mais trois notions, et c'est leur nom qui les sépare, non leur nombre
de bordures. Ils partagent **une seule famille d'adjectifs** : le trait se dit
en prose, avec sa couleur (`bleu marine`), son dessin (`en tirets`,
`en pointillés`, `double`, `sans bordure`) et son épaisseur (`de 0,6 mm`). Le
cadre gagne au passage la largeur — `d'une largeur de 90 mm` — et la place, qui
se dit avec les mots des alignements : aucun mot nouveau pour cela. Sans
largeur déclarée, l'objet prend toute la colonne, comme tout bloc. La
couverture de `publication3` compose son titre entre deux filets, ce que la
défunte page de titre faisait avec une clé dédiée.

**`basique2` et `basique3` échangent leurs rangs.** Le tour du langage — deux
cent soixante-dix lignes, du sommaire aux cadres emboîtés — portait le rang 2,
tandis que les saisies interactives, quarante lignes, portaient le rang 3.
L'ordre suivait la chronologie d'écriture, non la difficulté : il est remis
d'aplomb. Le tour du langage démontre au passage les trois objets — un filet,
une citation en tirets, un cadre étroit centré.

### Épuré

**Deux notions partageaient une marque.** U+E020 servait à la fois de mise de
côté pour l'équivalence `<=>` et de sentinelle de déclaration de classe : la
traduction d'une formule aurait pris l'une pour l'autre. La sentinelle a sa
marque propre, et le registre le vérifie.

**Une notion, un mot — appliqué aux marques du moteur.** Les vingt-six repères
de la zone à usage privé d'Unicode s'écrivaient de trois façons : une constante
nommée pour deux d'entre eux, un littéral `\u{E0xx}` pour les autres, et des
triplets d'octets bruts dans `finalise`. `MARQUE_TOC` était déclarée et jamais
employée, tandis que sa valeur se recopiait à la main deux fois ailleurs.
Le registre vit maintenant dans `utils::marques`, seul endroit où une valeur
s'écrit ; le troisième octet UTF-8 s'en **déduit** au lieu de se transcrire, et
deux tests vérifient que la déduction vaut l'encodage et qu'aucune marque n'en
recouvre une autre.

**Du code mort que le compilateur ne pouvait pas voir.** `pub` désarme la lint
`dead_code` : `unescape` n'avait aucun appelant dans tout l'espace de travail,
tests compris. Un bras de `montre` gardé par `modif.is_empty()` était
inatteignable — le bras `""` le précédait et le capturait déjà —, et son
`unreachable!()` dormait derrière une garde que rustc n'analyse pas. Deux
`let _` résiduels d'un remaniement les accompagnaient.

**Une seule façon de mettre en minuscule.** Le moteur travaille par positions ;
il lui faut donc un repli qui les conserve. `texte::minuscule` ne replie un
caractère que si sa minuscule tient sa place, et les 138 mises en minuscule du
transpileur y passent. Les sept irréductibles restent tels quels — aucun
mot-clé de docdg n'en contient.

**L'index qui glissait d'un octet.** `source.to_lowercase().find(clé)` rendait
une position qui n'appartient pas à `source`. `texte::fin_de_cle`, bâtie sur le
repli aligné, rend désormais un index toujours valide dans l'original — et les
trois `nombre_apres` de l'espace, de la géométrie et des lois s'y ramènent.

**Une notion, un mot — appliqué au langage lui-même.** Les doublets tombent,
et chaque forme retirée est **refusée en nommant son remplacement** — rien ne
casse en silence. Les clés du bloc `document { }` ne s'écrivent plus qu'en
toutes lettres accentuées : `césure`, `décalage`, `précision`, `numérotation`,
`seyès` ; les alias anglais `margin` et `padding` s'effacent devant `marges`
et `espacements`. Les alignements ne connaissent plus que `à gauche`,
`au centre`, `à droite` et `justifié` — les mots nus `centre`, `gauche`,
`droite` et `justifie` disparaissent, des styles comme des colonnes de
tableau. La balise `<étiquette>` s'écrit avec son accent.

**Les clés qui ne faisaient rien n'existent plus.** `math` — lue, transmise,
jamais appliquée : KaTeX impose ses polices mathématiques — et `voie` — le
niveau suffit au corpus — sortent du bloc, du panneau de réglages et du
sceau de cache. L'ancien bloc `page { }` disparaît avec elles : un bloc,
un nom, `document { }`.

**Le manuel ne promet plus que ce que le moteur tient.** La table des styles
enseignait des abréviations — `g`, `i`, `s`, `capitales` — qu'aucun moteur n'a
jamais lues : la colonne disparaît. La palette annonçait « 147 couleurs,
CSS complet » : elle en compte 43, nommées en français, et c'est ce qui est
écrit ; `chimie4` et `chimie5` demandaient un « vert pâle » inexistant, servi
en vert vif par repli — leurs cadres passent au vert menthe, qui existe. La
table des sauts et les options de l'arbre ont reçu le même traitement.

**Vingt-trois documents fantômes supprimés.** `transpiler/tests/` dupliquait
les exemples — tous divergés, aucun lu par les tests, qui lisent `exemples/`.
Les images de test rejoignent l'unique bibliothèque du dépôt, et deux tests
qui visaient encore le dossier mort visent désormais la vraie.

### Corrigé

**L'attribut `alt` d'une image se rompait sur un nom guillemeté.** Le chemin
y était protégé par une fonction qui laisse passer le guillemet droit — or
l'attribut est borné par des guillemets, et `<Insère l'image {mon "chat".png}>`
refermait donc `alt` au milieu du nom. Un nom de fichier a le droit de porter
un guillemet ; le balisage n'a pas le droit de s'en trouver rompu.

**Quatre fonctions d'échappement pour deux notions.** La mise en page en
portait deux — l'une sous nom anglais, mot pour mot identique à celle de
`utils::texte` —, la notation une troisième, et la quatrième protégeait en
plus le guillemet des attributs. Il n'en reste que deux, réunies dans
`utils::texte` : `echappe` pour le contenu d'un élément, `echappe_attribut`
pour ce qui s'écrit entre guillemets. Une notion, un mot — et le doublet
anglais était précisément celui qui servait l'attribut `alt`.

Les deux parcourent désormais la chaîne UNE fois, et sortent sèchement quand
il n'y a rien à protéger : c'est le cas de presque toute la prose, et il ne
coûte plus rien. La forme chaînée qu'elles remplaçaient allouait trois fois
et parcourait trois fois, pour un résultat identique au caractère près.

**Le halo de la saisie active mordait sur le cartouche « Source ».** Il se
dessinait par étalement, donc HORS de la boîte, et le cartouche est posé à
cheval sur le filet du haut : la rencontre était fatale. Deux causes, deux
remèdes — le halo rentre en dedans, et le cartouche passe au-dessus de sa
zone. Le second point valait déjà au repos : à rang égal, c'est l'ordre du
document qui tranche, et la saisie vient après son étiquette. La barre
d'outils n'avait pas le défaut parce que `.groupe-nom` y est enfant de
`.groupe` ; ici la relation est inversée, et le rang doit le dire.

**Le focus se disait de trois façons.** La feuille pose la règle — c'est le
bleu ciel des interlignes, partout — et l'enfreignait deux fois : un champ de
recherche recevait simultanément le liseré ciel et une bordure bleu roi, qui
est la couleur de l'action, non celle d'une position. La seconde grammaire
est retirée. Les deux volets nommés partagent désormais une seule classe et
une seule règle, au lieu d'un `label` et d'un `span` stylés de concert, et les
deux bandeaux — réglages et recherche — cessent d'être écrits deux fois à
l'identique.

**Le champ de saisie du document n'avait plus de focus du tout.** Son
`outline` était retiré sans que rien ne le remplace : c'était le seul contrôle
de docdg où le curseur clavier était invisible, et c'est celui que remplit
l'élève. Son pointillé se ferme désormais quand on écrit dedans.

**La substitution des variables se payait sur toutes les lignes.** Le corps
d'une boucle est reparcouru à chaque tour, et chacune de ses lignes traversait
`subst_var` AUTANT DE FOIS QU'IL Y A DE VARIABLES VIVANTES — cent dans
`algo4.txt`. Or `subst_var` ne remplace que deux formes, `#{nom}` et `#nom` :
sur une ligne sans dièse, tout ce travail est l'identité, payée d'un `format!`
et de deux reconstructions de chaîne. Six pour cent des lignes d'`algo4.txt`
portent un dièse ; `vitrine4.txt` et `couleurs1.txt` n'en portent aucun.

Trois gardes referment le trou — dans `subst_var`, qui couvre ses cinq
appelants, dans la boucle de `execute` qui évite jusqu'aux copies d'identité,
et dans `subst_vars_multi`. La sortie sèche était déjà l'idiome du dépôt :
`resoudre_appels` la pratique, `resoudre_lectures` aussi. La substitution
était l'endroit où elle manquait, et c'est celui que le banc mesure sous le
nom d'`incr` — le seul chiffre que l'auteur ressent à la frappe.

**`lit_style` allouait pour jeter.** Quatre `format!` par balise dont l'unique
destin était d'être recopiés dans la déclaration CSS, et — plus lourd —
quatre `join` par position de mot dans `parse_color_at`, qui essaie quatre
longueurs décroissantes avant de conclure qu'un mot de prose n'est pas une
couleur. Les premiers deviennent des `push_str`, les seconds partagent un
tampon unique. C'est le chemin que `couleurs1.txt` mesure au banc.

**La parenthèse d'un exposant n'était pas convertie.** `u_(n+1)`, `b^(n-k)`,
`e^(2x)` — la façon dont un exposant composé s'écrit au clavier, celle du
manuel et des exemples — arrivaient telles quelles à KaTeX, qui ne prend alors
que la parenthèse ouvrante pour exposant : `e^(2x)` s'imprimait « e puissance
parenthèse, 2x fermante ». La faute était muette — la formule paraissait,
seulement fausse. Dix exemples livrés en souffraient, dont la formule du
binôme, l'inverse d'un produit dans un groupe et les suites récurrentes de
`publication4`.

**Une fraction en exposant gardait sa taille de pleine ligne.** La règle de
docdg — une barre oblique fait une fraction — composait en `\dfrac` partout,
exposant compris : l'exposant devenait haut de deux étages. Le style suit
désormais la place, `\frac` dans un script et `\dfrac` ailleurs ; la règle,
elle, ne change pas.

**Le moteur tombait sur sept caractères d'Unicode.** `to_lowercase` peut
changer la longueur d'un caractère, et deux des sept qui le font sont ceux
qu'un document de sciences écrit : le SIGNE OHM (U+2126) et le SIGNE ANGSTRÖM
(U+212B), que les palettes de caractères donnent pour l'ohm et l'ångström. Tout
index calculé sur la minuscule glissait alors d'un octet dans l'original : au
mieux une valeur ne se lisait plus sans que rien ne le dise, au pire la tranche
tombait au milieu d'un caractère et le moteur avec elle. Une recherche
exhaustive — six commandes, cinq caractères, toutes les positions, 1 443
documents — faisait tomber la version précédente trente-huit fois. Elle est
maintenant dans les tests, et ne fait plus rien tomber.

**Le manuel donnait un exemple qui ne marchait pas.** La description de
`<Affiche>un cadre…` y courait sur deux lignes ; le moteur arrête une
description à la fin de sa ligne. Et le premier bloc `document { }` du manuel
était annoté avec des `//` que rien ne comprenait : chaque ligne partait en clé
inconnue. Le bloc des réglages accepte désormais le commentaire de docdg — un
`%` précédé d'une espace, pour que `décalage: 90%` reste un pourcentage — et le
manuel l'emploie.

**Une erreur en ligne portait la classe sans porter la marque.** Un message
rendu par le calcul s'écrivait `class="calcul-absent"` hors du canal des
erreurs, donc sans le triangle : aucun test ne pouvait le compter. Les deux
canaux sont maintenant verrouillés séparément dans les exemples — les blocs
d'un côté, les alertes de l'autre.

**Le point décimal passait dans les réglages de page.** `interligne: 1.4` se
lisait aussi bien que `1,4` : deux écritures reçues pour une notion, dans un
logiciel qui s'adresse à des classes où l'on apprend qu'un nombre décimal
s'écrit avec une virgule. Le point est désormais refusé, et le refus nomme la
forme attendue — « écrivez 1,4 ». Les trente-sept exemples livrés, qui
l'écrivaient tous au point, sont convertis, et l'application écrit maintenant
le bloc `document { }` qu'elle sait relire : le champ HTML rend « 1.3 », c'est
la forme du HTML et non celle de la classe.

**Une coquille dormait dans `physique3.txt` depuis sa création.** Le fichier
déclarait `interligne: 1.è` — une frappe manquée sur la rangée des chiffres. La
valeur ne se lisait pas, l'exemple se composait à l'interligne par défaut, et
rien ne l'a jamais dit. C'est le premier attrapé par le refus des valeurs
illisibles, et il montre ce que coûte un échec muet : trois versions.

**La règle de la virgule vaut aussi dans le corps.** Une mesure d'objet écrite
`de 0.6 mm` était reçue comme `de 0,6 mm`. Elle est refusée, et le refus nomme
la forme. Le repérage exige l'unité : « la figure 1.2 » reste de la prose, que
rien n'autorise à corriger.

**La précision réglée n'atteignait pas les figures.** `<document précision: 0>`
agissait sur les calculs et pas sur les cotes d'une figure : une clé de page
vaut pour tout ce que docdg imprime, ou elle ne vaut rien. Sans réglage, la
cote garde ses deux décimales — c'est la mesure d'un dessin, non un résultat.

**`taille` ne connaissait que le point.** Une taille écrite à la française —
`taille: 11,5` — échouait à la lecture et retombait au défaut sans un mot.
Toutes les clés numériques passent désormais par la même lecture ; il n'y en a
plus qu'une.

**Un réglage illisible restait muet.** Une valeur que le moteur ne savait pas
lire était simplement ignorée : la clé gardait son défaut, et rien ne le
disait. Elle est maintenant refusée et nommée, dans une phrase distincte de
celle des clés inconnues — une clé qu'on ne connaît pas n'est pas une valeur
qu'on refuse.

**Une démonstration du corpus s'affichait en LaTeX brut.** La preuve que
l'exponentielle ne s'annule pas écrivait `\mathrm{e}^{0}^2` : un double
exposant, que TeX refuse et que KaTeX, ne pouvant le lire, réaffichait en
toutes lettres au milieu de la prose. La formule se pose désormais sans le
carré — `g(0) = \mathrm{e}^{0} \times \mathrm{e}^{-0} = 1 \times 1 = 1` —, ce
qui tombe directement de la définition et de la fonction auxiliaire.

**Un exposant illisible dans la preuve de la stricte positivité.** `\dfrac`
force le style de pleine ligne partout où il se trouve, exposant compris : la
fraction y gardait sa taille entière. L'exposant s'écrit `x/2`, et le carré
prend des parenthèses plutôt que des crochets.

**Le corpus se relit désormais lui-même.** `build.rs` vérifiait les dimensions,
les niveaux, les dépendances et l'acyclicité — jamais le LaTeX. Or KaTeX ne
s'exécute que dans le navigateur, longtemps après la compilation : entre le
clavier et le PDF, une formule n'avait aucun juge. Une passe de plus refuse
maintenant, à la compilation, un dollar non fermé, des accolades dépareillées,
un `\left` sans `\right`, un double exposant ou un double indice, et une
fraction en style de pleine ligne logée dans un exposant. Les 5 460 formules du
corpus y sont passées ; les deux fautes ci-dessus étaient les seules.

**Une citation à fond coloré collait à son texte.** La feuille de style ne lui
donnait qu'un retrait à gauche — celui du filet, qui suffit sur du papier
blanc. Dès qu'une couleur portait le texte, elle le touchait des trois autres
côtés. Un fond appelle désormais sa marge intérieure, à la mesure du corps du
cadre ; une citation sans fond ne bouge pas d'un cheveu. Les `coins arrondis`
la suivent.

**Les intensités de couleur se perdaient sans un mot.** `bleu clair` et
`gris foncé` n'étaient pas dans la table : la lecture reculait d'un mot et
rendait `bleu` et `gris` — un échec muet, la couleur imprimée n'étant pas celle
demandée. La famille est complétée pour les cinq teintes qui l'admettent, et un
test refuse désormais qu'elle se retroue.

**Le manuel et les exemples ne surveillaient qu'un canal d'erreur sur trois.**
Les deux tests ne cherchaient que la classe `calcul-absent` : une faute passée
par `erreur::source` — du rouge gras, hors de tout bloc — ou un renvoi pendant
rendu `??` traversaient sans rien déclencher. Le triangle d'alerte, commun à
tous les canaux, et le renvoi pendant sont maintenant comptés.

**Deux sauts de page qui se touchaient faisaient une page blanche.** Une
couverture ferme sa page, une division majeure ouvre la sienne : le second saut
tombait dans le vide. Les sauts consécutifs fusionnent désormais, et les lignes
vides qui les séparaient avec eux — une page ne se sépare pas d'une page.

**Une frise plus haute qu'une page se faisait rogner.** Un bloc insécable qui
excède la hauteur utile ne peut ni se couper ni se reporter : il débordait en
silence, et la frise à trois bandes de `publication2` y perdait sa dernière
bande. Un tel bloc se réduit désormais pour tenir — ce que son dessin vectoriel
supporte sans perte —, et le journal de composition le signale. La réduction
est uniforme : la première version compensait la largeur (× 1/k), ce qui
faisait recalculer aux dessins en largeur 100 % une hauteur × 1/k que le
facteur k ramenait à la hauteur de départ — réduction annulée, frise enfoncée
dans la marge basse. Le bloc réduit est plus étroit que la colonne, et centré.

**Entre accolades, une ligne est une ligne.** `<12 pt italique>{ … }`
recomposait tout sur une seule ligne, quel que soit le découpage du source.
Désormais les accolades d'un style se comportent comme tous les corps accolés
de docdg — tableau, liste, frise, arbre : ce que l'auteur dispose est composé
tel quel. Un jury, une adresse, une épigraphe s'écrivent d'un seul style, sans
le répéter ni lui inventer un nom ; une ligne vide reste une ligne vide, ce qui
donne enfin la ligne sans en faire une balise. Hors des accolades, rien ne
change : la prose s'y recompose comme avant, et un groupe sans retour à la
ligne reste en ligne. La couverture de `publication4` compose ainsi son jury,
et y perd un style jetable.

**La bande de recherche s'imprimait.** Ouverte au moment de l'export, elle
partait dans le PDF — « Rechercher Remplacer par aucune occurrence Fermer » en
tête de la première page. Elle rejoint la barre d'outils et le panneau parmi
ce que l'impression ne voit pas.

**Les figures de l'espace s'entouraient de blanc.** Le dessin en perspective
réservait vingt-six unités de blanc intérieur — près de deux centimètres à
l'impression — au-dessus et au-dessous du trait. Une figure commence à la
ligne et la suite enchaîne à la ligne : le blanc intérieur est ramené à ce
que réclament les cotes et les pointes de flèches, et l'espace supplémentaire
appartient à l'auteur — une ligne vide, un interligne.

**L'arbre de probabilités lisait zéro en silence.** Une branche écrite
`Pile : 0,5` prenait le deux-points pour sa probabilité et imprimait des
zéros ; une fraction `1/2` se lisait 12. La probabilité se lit désormais en
nombre décimal ou en fraction, et une branche illisible refuse l'arbre entier
en nommant la forme : « Étiquette probabilité ». Le manuel cesse au passage de
prêter à l'arbre des options qu'il n'a pas — il se dessine horizontalement et
imprime toujours ses produits.

**La table des matières réservait une colonne à son numéro.** Le numéro
disposait d'une largeur minimale de dix millimètres, et le titre s'en trouvait
repoussé : « 1 -          Ordonner » là où il fallait lire « 1 - Ordonner ». Le
numéro ne prend plus que sa place, et le tiret colle au titre comme dans le
titre lui-même.

**L'étiquette se lisait dans la table des matières.** `<h1>Le modèle
<étiquette>{modele}` portait son étiquette en toutes lettres dans la table,
échappée et visible. Une étiquette est une marque de renvoi posée dans le
titre, pas un mot du titre : elle en est retirée avant que la table ne le
reçoive.

## 3.0 — le master et l'agrégation en physique-chimie

### Ajouté

**163 énoncés et 55 démonstrations de master**, portant le corpus à 1310
énoncés et 299 démonstrations — et 308 démonstrations déclarées dues par
`demonstration_prevue`, qui restent à rédiger. La physique et la chimie s'arrêtaient à la
licence 3 : elles montent désormais jusqu'à l'agrégation, comme les
mathématiques depuis la 2.8.

Sept domaines neufs portent le compte de dix-sept à vingt-quatre : matière
condensée, physique nucléaire et des particules, relativité générale et
cosmologie du côté de la physique ; chimie quantique, spectroscopie
moléculaire, catalyse et organométalliques, chimie macromoléculaire du côté de
la chimie. Quatre domaines déjà présents montent d'un cran — la mécanique
quantique jusqu'aux inégalités de Bell, la physique statistique jusqu'au groupe
de renormalisation, l'électromagnétisme jusqu'à l'écriture covariante et au
rayonnement, la cinétique jusqu'à Eyring et à la photochimie.

**80 grandeurs et 24 cadres** viennent compléter la base dimensionnelle :
densités d'états, masse effective, énergie de Fermi, longueur de London,
constante de Hubble, rayon de Schwarzschild, déplacement chimique, énergie de
réorganisation, paramètre de Flory, rayon de giration.

**La force de traînée de Stokes** rejoint la licence 2. Le master a révélé la
lacune : l'équation de Langevin et la relation d'Einstein s'y adossent toutes
deux, et les rabattre sur la viscosité aurait été une approximation.

**Deux exemples de niveau master** : `physique5.txt` — du théorème de Bloch à
la conduction, avec le contrôle dimensionnel de la conductivité de Drude — et
`chimie5.txt` — de l'état de transition à la sélectivité. Le niveau 5
n'existait qu'en mathématiques.

### Changé

**Toutes les versions passent à 3.0.0**, y compris celle de l'application, qui
était restée à 2.7.0. Chaque version y ouvre une échéance de trois cent
soixante-cinq jours : une version majeure la rouvre, ce qu'une livraison de
données seule ne justifiait pas.

### Corrigé

**Zéro marge n'est pas zéro conduite : les objets à boîte serrée entraient en
contact.** Une ligne de texte n'a pas de marge et ne touche pourtant pas sa
voisine, l'interligne lui accordant une demi-conduite. Une formule composée
n'en a aucune — KaTeX serre sa boîte au dixième de point près — et un filet de
tableau EST le bord de la boîte. Mis à zéro sans autre précaution, deux tels
objets qui se suivent se rejoignaient : deux tables de Cayley se soudaient en
une seule grille de douze lignes, deux vecteurs colonnes joignaient leurs
parenthèses à un quart de point.

La demi-conduite d'une ligne de texte leur est rendue, et rien de plus :
`(interligne − 1) × corps ÷ 2`. Aucune constante n'est introduite, les marges
de blocs voisins fusionnent comme la conduite se partage entre deux lignes, et
l'air reste gouverné par le seul `interligne`. À interligne 1 elle vaut zéro :
la règle d'origine est retrouvée à l'identique. L'interligne est désormais
exposé au cascade sous `--interligne`, aux deux endroits où `--decalage` l'est
déjà.

**La règle vivait à deux endroits.** Le transpileur écrivait `margin:0` en
style EN LIGNE sur les tables de Cayley et les tableaux bordés, et un style en
ligne bat la feuille : corriger la feuille seule ne changeait rien, les deux
tables restaient soudées. Zéro était l'intrus, non une valeur. La feuille est
désormais seule propriétaire du rythme vertical — le transpileur n'écrit plus
aucune marge verticale en ligne, la neutralisation de la marge par défaut de
`figure` passant elle aussi dans la feuille.

Deux garde-fous, resserrés plutôt que relâchés.
`aucun_objet_ne_pose_de_marge_verticale` proscrit toujours toute marge
verticale constante dans la feuille et ne tolère que `var(--conduite)`.
`le_transpileur_n_ecrit_aucune_marge_en_ligne` inspecte le HTML produit pour
tous les exemples et refuse toute marge verticale en ligne, fût-elle nulle :
c'est précisément ce que le premier ne pouvait pas voir.

**`<Démontre>` disait la preuve d'un autre niveau au lieu de dire « admis ».**
`repondre()` consultait la démonstration avant le statut d'ancrage, si bien que
la branche « admis » était inatteignable dès qu'une rédaction existait
ailleurs : en troisième, `<Démontre>le théorème de Thalès` servait la
démonstration de seconde au lieu de répondre que le programme l'admet. Le
statut se consulte désormais en premier. Aucun énoncé du corpus ne porte de
statuts divergents à un même niveau, la correction est donc sans effet de bord.

**La conduite des objets passe à la conduite entière, de part et d'autre.**
C'est la convention de TeX — `\abovedisplayskip` vaut `\baselineskip` : une
formule hors texte reçoit au-dessus et au-dessous la conduite complète d'une
ligne, là où une ligne n'en apporte que la moitié. Un objet respire ainsi un
peu plus que le texte courant, sans qu'aucune constante n'apparaisse : l'air
suit l'interligne et s'annule avec lui.

**La conduite des formules ne valait que la moitié de celle du texte.** Deux
lignes de texte s'écartent de la conduite entière : chacune apporte sa moitié,
et les moitiés s'additionnent. La conduite des objets était posée en marges, et
des marges fusionnent — le maximum, pas la somme : deux formules ne recevaient
que la moitié du rythme du texte, et deux tables de Cayley à six points l'une
de l'autre se lisaient comme une seule table. La conduite des formules passe en
`padding`, qui ne fusionne jamais : l'objet emporte sa demi-conduite dans sa
boîte, exactement comme une ligne emporte la sienne. À tout interligne, l'écart
formule↔formule et formule↔texte vaut désormais l'écart texte↔texte. Les objets
bordés — cadres, tableaux, rappels — gardent la marge : contre du texte, le cas
courant, leur demi-conduite s'ajoute à celle de la ligne et le compte est le
même.

**L'étiquette touchait l'équation la plus large.** La colonne d'étiquettes d'un
système se pose immédiatement après la ligne la plus longue ; sur cette
ligne-là, `(L_i)` collait au membre de droite. Un cadratin dans la cellule,
identique pour toutes, garde l'écart sans désaligner la colonne.

**À l'écran, les formules tremblaient ; à l'impression, jamais.** L'aperçu
était mis à l'échelle par la propriété CSS `zoom`, à 0,9 par défaut. À facteur
fractionnaire, `zoom` arrondit chaque boîte au pixel de l'écran indépendamment
de ses voisines — et une formule composée est un assemblage de dizaines de
boîtes positionnées en em : numérateurs, barres de fraction, rangées de
matrices, morceaux de délimiteurs. Chacune s'arrondissait de son côté, et les
systèmes comme les matrices apparaissaient décalés à l'écran, alors que
l'impression, qui ignore le zoom, restait exacte — d'où des PDF parfaits issus
d'un aperçu faux. L'échelle passe à `transform`, qui rastérise les pages d'un
seul tenant et préserve la géométrie interne des formules à tout facteur. Le
défilement, raison historique du choix de `zoom`, est compensé sur les deux
axes par des marges calculées sur la taille naturelle — la largeur comprise,
dont l'absence avait causé l'abandon de la précédente transformation.

**Les étiquettes de lignes des systèmes zigzaguaient.** Dans la résolution
pas à pas, `(L₁)`, `(L₂)`… étaient accrochées au membre de droite par un
`\quad` : leur position suivait la largeur du contenu, et deux fractions de
largeurs différentes les décalaient l'une de l'autre — dix points mesurés sur
l'étape à fractions du pivot. Les signes d'égalité, eux, s'alignaient
correctement. L'étiquette forme désormais sa propre colonne d'alignement
(`alignedat` à deux paires), et les `(L_i)` tombent en colonne quelle que soit
la largeur des équations.

**Le manuel documentait une syntaxe inopérante.** `IMAGES/{#f}` conserve les
accolades et rend le chemin introuvable ; la forme juste est `IMAGES/#f`.

**Neuf tests étaient en échec, dont aucun ne venait des données.** Trois
d'entre eux — sur les exemples, les frises et le manuel — ne posaient jamais le
dossier de base, et jugeaient donc les documents avec toutes les vignettes
introuvables. Deux assertions avaient vieilli : une comparaison sensible à la
casse sur des titres devenus capitalisés, et une interdiction de commandes
LaTeX qui proscrivait du MathJax légitime au lieu du dollar nu visé. Un test
exigeait un corps `{ … }` pour `<Énonce>`, d'avant que le corpus n'existe. Un
seuil réclamait plus de cent quarante blocs au manuel, qui en compte cent
vingt-quatre. Et le contrôle de traversée de chemin employait une syntaxe que
le moteur ne reconnaît plus : il ne vérifiait plus rien, et passait sans témoin
positif. La propriété de sécurité, elle, tient — aucun fichier hors du dossier
n'est incorporé.

### Audité avant publication

**La table de Cayley n'a plus qu'une implémentation.** Deux coexistaient :
un tableau KaTeX ouvert dans le module d'algèbre, un vrai tableau HTML à
cellules fermées dans le module des groupes. Toutes les tournures — « la
table de Cayley du groupe Z/nZ », « la table de Z/nZ pour l'addition ou la
multiplication », « (Z/nZ)* » — servent désormais le tableau à cellules
fermées, et le groupe des inversibles se dresse comme les autres.

**La résolution des appels et des lectures ne balaie plus le texte une fois
par nom déclaré.** Un seul balayage ancré sur la parenthèse ou le crochet,
avec une primitive commune aux deux résolveurs, remplace la recherche de
chaque nom dans tout le texte restant : sur `algo4.txt`, le rendu séquentiel
perd un cinquième de ses instructions, à sortie identique.

**Trois verbes rejoignent la documentation** — `<Rappelle>`, `<Équilibre>`
et `<Propage>` étaient implémentés, employés dans les exemples, et absents
des manuels. `<Ajuste>` gagne l'exemple qui lui manquait, et la tournure
`<Mets>… sous forme canonique`, que le moteur n'a jamais reconnue, quitte
le manuel — une notion, un mot.

**Le corpus se range par domicile.** Une démonstration vit dans le fichier
homonyme de celui de son énoncé : les huit fichiers de circonstance —
lacunes par niveau, extensions, master par matière — sont dissous, leurs
124 démonstrations reversées dans les fichiers de domaine.

**La matière se déclare toujours.** Les 567 énoncés de mathématiques la
portaient par défaut silencieux ; elle est désormais explicite partout, le
défaut est retiré du modèle, et l'abréviation « maths » n'est plus admise.

**`chimie5.txt` nomme les grandeurs telles que le corpus les déclare** —
« taux de recouvrement d'une surface », « enthalpie libre standard
d'activation » et leurs sœurs, non leurs formes tronquées — et son contrôle
dimensionnel passe sans avertissement.

**Les doublons inter-champs fusionnent** — même notion, deux noms, de part
et d'autre d'une frontière de niveau ou de matière. Deux paires d'énoncés :
« Capacité d'un condensateur » (licence 1) et « Condensateur et capacité »
(terminale), « Énergie emmagasinée par un condensateur » (licence 1) et
« Énergie stockée dans un condensateur » (terminale) — une seule entrée
porte désormais les deux ancrages, l'ancien titre survit en alias, la
démonstration suit son énoncé, et le facteur un demi se dit en toutes
lettres. Deux paires de grandeurs : « constante de raideur » et « raideur
d'un ressort », « capacité d'un condensateur » et « capacité électrique » —
une seule grandeur subsiste, les tables de symboles sont rebasculées. Le
corpus publie à 1310 énoncés et 243 grandeurs. Les quasi-collisions
légitimes sont recensées et laissées telles : « Relation à l'équivalence »
(titrage) n'est pas « Relation d'équivalence » (ensembles), l'approximation
des régimes quasi stationnaires (électromagnétisme) n'est pas celle de
l'état quasi stationnaire (cinétique), et la chaîne du temps de
demi-réaction — définition, ordre un, selon l'ordre — est trois énoncés
liés par `depend_de`, non trois fois le même.

**La CI mesure ce qu'elle prétend mesurer.** Le banc de non-régression
lançait le binaire par défaut, qui ignore le plafond ; elle lance désormais
`froid_chaud`, qui sort en erreur au dépassement.

**Le plancher Rust dit la vérité.** Le verrou des dépendances exige Cargo
1.85 (édition 2024) : `rust-version` l'affiche, au lieu d'un 1.79 justifié
par un trait stabilisé depuis la 1.59.

### Retiré

**`corpus/valide.py`.** Ce script réimplémentait en Python le moteur
dimensionnel et les contrôles du graphe, et avait divergé : il annonçait quinze
erreurs sur un corpus que `cargo xtask corpus` certifie valide, ignorant les
opérateurs différentiels, les exposants fractionnaires et les symboles
littéraux. Une notion, un mot : la validation a désormais une seule
implémentation, celle de `build.rs`, et une seule porte d'entrée,
`cargo xtask corpus`.

### Précisé

Trois domaines n'avaient jusqu'ici aucun ancrage : la relativité générale et la
cosmologie, la chimie macromoléculaire, et la catalyse organométallique au-delà
de sa simple mention. Le graphe de dépendances traverse maintenant les trois
matières dans les deux sens — un énoncé de chimie quantique dépend de la
perturbation stationnaire du corpus de physique, laquelle dépend du théorème
spectral du corpus de mathématiques.

## 2.9 — la physique et la chimie

### Ajouté

**580 énoncés et 143 démonstrations de physique-chimie**, de la cinquième à la
licence 3, portant le corpus à 1148 énoncés et 244 démonstrations. Dix-sept
domaines : mécanique, électromagnétisme, thermodynamique, ondes, optique,
quantique, physique statistique, mécanique des fluides, relativité restreinte
du côté de la physique ; atomistique, cinétique, solutions aqueuses,
électrochimie, chimie organique, chimie du solide, thermodynamique chimique,
coordination et chimie analytique du côté de la chimie.

**Une base unique aux trois matières.** Le champ `matiere` distingue les
énoncés ; `depend_de` traverse les frontières. La mécanique quantique s'appuie
sur les espaces de Hilbert du corpus mathématique, l'atomistique sur la
quantique, la chimie du solide sur la physique statistique — sans qu'aucun
résultat soit réécrit.

**L'analyse dimensionnelle.** Un moteur vérifie l'homogénéité des relations du
corpus au moment de la compilation. Sept dimensions de base, exposants en
douzièmes, opérateurs différentiels et intégraux — gradient, divergence,
rotationnel, laplacien, dérivées temporelles, circulation, flux. Les équations
de Maxwell, de Schrödinger et de d'Alembert sont vérifiées comme le reste.
Le zéro littéral est traité comme neutre dimensionnel, sans quoi
`div(B) = 0` serait rejeté.

**Les grandeurs et les cadres.** Deux tables neuves. `[[grandeur]]` déclare une
grandeur mesurable et sa dimension ; `[[cadre]]` déclare une hypothèse
partagée, que les énoncés citent par identifiant plutôt que de la redire.

**Les champs propres aux sciences expérimentales.** `formule` pour l'affichage,
`relation` pour la vérification, `symboles` pour lier les deux, `hypotheses` et
`validite` pour dire sous quelles conditions un énoncé vaut. `<Énonce>` les
compose désormais dans sa sortie.

**Les voies de classe préparatoire.** PCSI, PC, MPSI et MP sont des voies,
non des rangs : un même énoncé porte un ancrage en licence et un ancrage de
classe préparatoire, sans corpus parallèle.

### Modifié

**Le README est scindé** en un document général et cinq guides par niveau :
`Ecole.md`, `College.md`, `Lycee.md`, `Licence.md`, `MasterAgregation.md`.

**Les fichiers d'exemples suivent la convention à cinq rangs** : le numéro
désigne l'élémentaire, le collège, le lycée, la licence puis le master.

### Contrôles ajoutés

- une définition ne peut être ancrée « démontré » ;
- un exposant fractionnaire s'écrit entre parenthèses ;
- la monotonie des démonstrations couvre aussi les `mentions` ;
- les titres et alias repliés sont uniques dans tout le corpus.

## 2.8 — le corpus mathématique

### Ajouté

**444 énoncés et 125 démonstrations, de la sixième à l'agrégation.** Le
corpus vit dans son propre crate (`corpus/`), en fichiers TOML éditables à la
main, répartis par domaine. Il est vérifié et sérialisé **à la compilation** :
un corpus incohérent fait échouer `cargo build`, jamais le rendu d'un
document.

**`<Énonce>` sans accolades puise dans le corpus.**

```
page { niveau: quatrième; }

<Énonce>le théorème de Pythagore
<Démontre>le théorème de Pythagore
```

Le texte, le genre et le numéro viennent du corpus ; la balise ne porte que
le nom du résultat, dit en français. Avec accolades, `<Énonce>` garde son
comportement de la 2.7 — l'auteur écrit son énoncé lui-même. Les deux formes
se composent de façon identique.

**`<Démontre>` sert la démonstration du niveau demandé.** `page { niveau: … }`
prend les douze niveaux en toutes lettres, de la sixième au master 2, et
`voie:` les parcours parallèles (spécialité, maths expertes, agrégation).

**Le niveau ne restreint jamais la consultation.** Si aucune démonstration
n'existe au niveau demandé, celle du rang le plus proche est servie — et le
repli est dit au lecteur, jamais tu. Un document de sixième qui demande
Pythagore reçoit la rédaction de quatrième, assortie de sa mention. À
distance égale, le rang inférieur l'emporte : une démonstration plus
élémentaire reste lisible, une plus avancée peut mobiliser des outils
inconnus. La surcharge locale se dit en prose : `<Démontre>le théorème de
Thalès, au niveau seconde`.

**Un résultat admis n'est pas une lacune.** `<Démontre>le théorème de Thalès`
dans un document de troisième répond « ce résultat est admis en troisième » —
distinct du cas où le corpus n'a pas encore de démonstration.

**`<Dresse>les prérequis du théorème de Pythagore`** déduit la liste du graphe
de dépendances. Elle ne se rédige pas à la main et ne se désynchronise pas
quand la démonstration change.

**Une seule façon de nommer une image.** Le chemin s'écrit désormais dans la
balise, en entier, et la forme `dans le dossier {…}{fichier}` disparaît :

```
<Insère l'image IMAGES/chat.png avec une largeur de 18 mm>
<Insère l'image {IMAGES/mon chat.png} avec une largeur de 18 mm>
```

L'accolade ne sert plus qu'aux noms comportant des espaces. Les documents
écrits dans l'ancienne forme doivent être repris — le refus nomme la forme
attendue.

**Une vignette illustre un événement de frise.** « avec l'image » se place en
fin de ligne, après la description entre parenthèses — ou seul, quand l'image
tient lieu de description. Le chemin s'écrit en entier, comme pour `<Insère>`.

```
<Construis>la frise chronologique de la Révolution {
14/07/1789 : Prise de la Bastille (Le peuple s'empare.) avec l'image histoire/bastille.svg
1794 : Le drapeau tricolore devient pavillon national avec l'image histoire/tricolore.svg
}
```

L'image s'inscrit dans un cadre de hauteur fixe sans jamais se déformer, et le
cartouche s'élargit au besoin. L'exemple `histoire1` en donne l'usage : les
grandes périodes de l'histoire, telles qu'on les étudie en fin de primaire. Le format vectoriel est préférable : les
vignettes sont inscrites en base64 dans le document, et le matriciel
l'alourdit vite. Les périodes, logées dans le bandeau, n'en reçoivent pas :
la place y manque.

### Modifié

**Un objet occupe ses lignes, pas davantage.** Toutes les marges verticales
posées par le style ont été ramenées à zéro : cadres, tableaux, listes,
rangées, grilles, saisies, calculs, tracés, frises, bibliographie, table des
matières, environnements numérotés, tableaux de signes et de variations,
rappels et prérequis du corpus. Un objet commence à la ligne suivante et le
texte reprend à la ligne suivant sa fin ; l'air se ménage dans le source, en
laissant une ligne vide — c'est l'auteur qui décide, pas la feuille. Vingt
règles étaient concernées, dont deux écrites en dur dans le HTML des tables de
groupes et des tableaux statistiques.

La règle ne souffre **aucune exception** : les titres de section et la page de
titre y sont soumis comme le reste. Un auteur qui veut de l'air en ménage
lui-même, par une ligne vide ou par un interligne plus large. Un test lit la
feuille de style et échoue si une marge verticale y réapparaît.

**La numérotation se sépare du titre par un trait d'union** : « 1 - Titre »,
« 1.1 - Sous-titre », dans les titres comme dans la table des matières.

**Les mathématiques composées ne se coupent plus.** KaTeX produit une case par
nœud de texte : pour le découpeur de pages, chaque case d'une table de Cayley,
d'une matrice ou d'un système ressemblait à un début de ligne. Le paragraphe
pouvait donc être scindé au milieu du balisage, laissant une moitié de tableau
en collision avec ce qui précède, ou une coquille vide sur la page quittée. Ces
contenus sont toujours mesurés — ils occupent de la place — mais n'offrent plus
de point de coupe, et le journal de mise en page le dit.

**Les blocs d'environnement se scindent entre deux pages.** Énoncés,
démonstrations et rappels étaient insécables : ils basculaient entiers à la
page suivante, laissant un blanc derrière eux. Ils se coupent désormais comme
la prose, et les marges de leur premier et dernier paragraphe ne creusent plus
l'écart. La correction profite aussi aux blocs de calcul, dont le découpeur
refusait les blocs à enfant unique.

**La barre doublée est une barre littérale.** `$Z//nZ$`, `$G//H$`, `$L//K$`
composent un quotient, non une fraction sur deux étages — l'extension de la
convention qui fait déjà `<<` pour `<` et `$$` pour `$` (règle n°7). La barre
simple garde son sens de fraction.

### Vérifié

Le corpus est un graphe orienté acyclique, et six invariants le tiennent :
identifiants et alias uniques, aucune référence pendante, cohérence
voie/niveau, absence de cycle, **monotonie des niveaux** — une démonstration
ne cite que des résultats disponibles à son niveau ou au-dessous — et
couverture par niveau. Un test d'invariant vérifie de surcroît que chacun des
444 énoncés se retrouve par son titre : le corpus peut grossir, il ne doit
jamais devenir ambigu.

Restent 152 démonstrations à rédiger, toutes déclarées : le champ
`demonstration_prevue` distingue la lacune assumée de l'incohérence, et une
entrée annoncée « démontré » sans démonstration ni drapeau fait échouer la
compilation.

## 2.7 — les énoncés numérotés et l'histoire

### Ajouté

**Les environnements numérotés.** Le théorème, la proposition, la propriété,
le lemme, le corollaire, la définition, l'exemple et la remarque s'énoncent :

```
<Énonce>le théorème de Pythagore <étiquette>{pythagore} {
Dans un triangle rectangle, le carré de l'hypoténuse est égal à la somme
des carrés des deux autres côtés.
}
```

Le titre se compose en vedette — « **Théorème 3.2 (Pythagore).** » — et le
corps le suit, en italique pour les énoncés, en romain pour les définitions,
les exemples et les remarques. Chaque genre tient son compteur, remis à zéro
au chapitre, qui préfixe les numéros comme il le fait des sections. Rien
d'inventé : l'étiquette et le renvoi sont ceux du document long, le style du
titre se configure comme celui d'une section (`soit théorème = <bleu nuit
petites capitales>`).

**La preuve loge dans l'énoncé.** Un sous-bloc `démonstration { … }` se
compose en vedette — *Démonstration.* — en romain sous l'énoncé en italique,
et se referme d'un tombeau. Avec un raisonnement, c'est la machinerie de
`<Montre>` qui rédige : `démonstration par récurrence que … {
initialisation{…} hérédité{…} }` déroule le squelette complet, étapes
nommées et conclusion comprises, et les dix raisonnements s'écrivent tels
quels. Quand l'énoncé tient en une phrase, la propriété à démontrer peut se
taire : la démonstration la lit dans l'énoncé lui-même.

**L'énoncé est une citation.** Ce qui s'y déclare y demeure : un `<Soit>`
posé dans un théorème n'existe plus après lui. C'est aussi ce qui permet au
cache incrémental de prédire le rendu sans lire les corps — l'invariant est
prouvé par un test dédié.

Le document d'exemple `publication4` montre l'ensemble en situation.
Dix genres s'énoncent : théorème, proposition, propriété, lemme,
corollaire, axiome, conjecture, définition, exemple, remarque.

**La frise chronologique — l'histoire entre en scène.** Une vraie frise,
non une ligne du temps : un bandeau gradué en années rondes que referme
une grande pointe, les périodes à l'intérieur avec leur nom et leurs
bornes, les événements à l'extérieur en cartouches reliés à leur date.
Une ligne par événement — la date, deux-points, le titre, et, s'il
éclaire, le détail entre parenthèses — et la frise prend toute la largeur
utile de la page, portrait ou paysage.

Les bornes d'une période s'écrivent de quatre façons au choix,
`de 1789 à 1799` comme `1789 - 1799`, `1789 -- 1799` ou `1789 — 1799`.
Les périodes qui se suivent se touchent sans se gêner, celles qui se
chevauchent se partagent la hauteur du bandeau, et celles qui sont trop
étroites pour se nommer dedans se nomment dans un cartouche.

Les cartouches se rangent d'eux-mêmes dans l'ordre du temps et ne se
chevauchent jamais : ils se répartissent de part et d'autre du bandeau,
en alternance le long du temps, et s'étagent sur autant de rangées qu'il
faut de chaque côté. Rien n'est jamais barré — les traits de rappel se
tracent tous avant les cartouches, qui sont opaques, et les verticales de
la graduation s'interrompent devant chaque cartouche comme devant chaque
bandeau, ne subsistant que dans les espaces libres.

La date se lit en `AAAA`, `MM/AAAA` ou `JJ/MM/AAAA`, l'année négative est
admise — l'Antiquité s'écrit `-52 : Alésia` — et « vers » dit
l'incertitude des sources. La date s'imprime telle qu'elle s'est écrite,
et la légende reprend ce qui suit « la frise chronologique ».

**La frise multilinéaire.** Une bande nommée s'ouvre d'un `politique {`
— le deux-points se tolère, `Vie politique: {` — et se referme d'une
accolade seule ; elle porte son nom dans la marge, ses périodes dans son
bandeau et ses cartouches de part et d'autre, dans sa couleur. Toutes les bandes partagent la même échelle du temps : ce qui
est simultané se lit dans une même verticale, et deux découpages
concurrents se confrontent d'un coup d'œil.

Les documents d'exemple suivent les niveaux du programme : `histoire2`
(collège — frise linéaire, frise par périodes), `histoire3` (lycée —
frise thématique et multilinéaire, périodisation des régimes) et
`histoire4` (supérieur — les trois temps de Braudel, deux périodisations
concurrentes en regard).

### Corrigé

**Le manuel annonçait une durée d'essai périmée.** Il parlait encore de
quatre-vingt-dix jours quand le moteur en accorde trois cent soixante-cinq
depuis la 2.6.

**Le document zoomé se laissait mal atteindre.** L'aperçu changeait
d'échelle par une transformation, qui peint plus grand sans rien changer
à la boîte de mise en page : une compensation manuelle rattrapait la
hauteur, rien ne rattrapait la largeur, et le centrage rendait la partie
gauche d'une page trop large inatteignable. Le zoom passe par la
propriété du même nom, qui entre dans la mise en page, et le centrage
cède au bord dès que la page déborde.

**Les deux volets n'avaient pas de bord.** L'éditeur portait exactement
la couleur de la barre d'outils : il devient une surface encadrée, posée
sur son châssis, nommée « Source » dans son coin, et son cadre prend la
couleur du focus quand on y écrit. L'aperçu reçoit le même cadre et le
même cartouche, « Aperçu » — deux zones nommées de part et d'autre du
séparateur ; l'impression, elle, n'en garde rien. Le fond de l'aperçu
passe au sombre, comme celui de la saisie : la page blanche s'y détache
seule, et le hors-page cesse de tirer l'œil.

**La CI rejouait le banc d'essai sans le regarder.** L'étape de
non-régression appelait un binaire ambigu — trois binaires, pas de
`default-run` — et, une fois désambiguïsée, aurait appelé celui qui ne
vérifie aucun plafond. Elle exécute désormais `froid_chaud`, qui mesure en
médianes et sort en erreur au dépassement.

**Le calcul formel ne peut plus geler le rendu.** Une requête au moteur
SymPy est désormais bornée dans le temps — vingt secondes par défaut,
`DOCDG_DELAI_CAS` pour ajuster. Au-delà, l'ouvrier perdu dans son
exploration est tué et remplacé, et l'erreur s'affiche dans le document
comme toute autre.

**La version minimale de Rust est déclarée.** `rust-version = "1.79"`,
vérifiée : le transpileur compile tel quel avec la 1.79, et les dépendances
de l'application déclarent toutes un plancher inférieur.

## 2.6

### Ajouté

**L'écriture en réglure réglées.** `<Écris>en réglure Seyès{ … }` pose la
Seyès de l'école élémentaire et y écrit en cursive. C'est le geste qui
manquait au niveau que docdg servait le moins : le modèle d'écriture, la
ligne à recopier, la fiche de copie du cahier du jour.

```
page {
	seyès: Schola;
}

<Écris>en réglure Seyès{
Léa mange une pomme, Lili un abricot et Murielle des fraises des bois.
}
```

*Le principe qui a guidé la syntaxe :* **ne rien inventer.** Le retrait ne se
dit pas, il se dessine — une tabulation vaut un carreau, et l'enseignant qui
dit « saute deux carreaux » écrit deux tabulations. La source ressemble à la
fiche avant qu'elle ne s'imprime. Une ligne de source est une ligne écrite ;
une ligne vide est une ligne réglée qu'on laisse à remplir. Aucun attribut,
aucun mot nouveau : le bloc réutilise la tabulation, les styles en ligne et
l'interpolation qui existaient déjà.

**Rien ne se calcule.** Le carreau et l'interligne valent 8 mm, et la taille
de l'écriture s'en déduit : une police dessinée pour la Seyès pose ses hampes
sur trois interlignes et ses jambages sur deux, ce qui fixe le corps sans
qu'aucun calcul soit demandé à l'auteur. Un cahier plus large se dit
`hauteur: 12;`, et tout suit.

**L'interligne est une longueur, non un coefficient.** C'est ce qui permet à
`<ARIAL gras 14 pt>{Paris}` de traverser une ligne sans la décrocher : le mot
écrit plus gros déborde de son interligne — ce que fait une main — sans que
la ligne de base bouge d'un dixième de millimètre. Un `line-height` sans
unité s'hérite comme nombre et se recalcule sur la taille de chaque mot ; la
réglure aurait enflé au premier mot plus grand.

**Un mot ne se coupe jamais.** Sur un cahier, la césure n'existe pas : elle
est désactivée dans le bloc même quand le document la demande partout
ailleurs.

**La Schola voyage avec le document.** La cursive nommée est cherchée sur le
système, comme toute police nommée — mais si c'est la Schola, docdg la joint
au document : une fiche s'imprime alors sur une machine où elle n'est pas
installée. Une fois, en tête, et seulement si le document écrit vraiment sur
des lignes.

### Changé

**Trois polices, trois mots.** Le bloc `page` distinguait `police` et `math`.
Il en distingue maintenant trois, une par écriture : `script:` pour le texte
imprimé, `seyès:` pour le manuscrit, `math:` pour les mathématiques. Les deux
premières ont leur défaut ; la cursive n'en a pas — personne ne peut deviner
celle qui est installée, et une cursive de remplacement ne serait pas une
cursive. Sans elle, `<Écris>en réglure Seyès` le dit plutôt que d'écrire en
Times sur des lignes.

*Ce que cela demande aux documents existants :* `police:` devient `script:`.

**Le carreau devient l'unité de retrait du document.** `tabulation` et
`hauteur` valent désormais 8 mm au lieu de 10 et 5 — la réglure de l'école
élémentaire, et la seule valeur qui n'ait jamais besoin d'être écrite. Une
tabulation décale donc de 8 mm partout, pas seulement sur des lignes.

### Corrigé

**Le PDF n'était pas à la hauteur de l'écran.** La réglure était peinte en
image de fond, et Chromium rastérise les fonds à l'export `--print-to-pdf` :
le motif partait dans le document en pixels, rééchantillonnés et compressés
avec perte. D'où ce que le zoom montrait — des carreaux verticaux
franchement disparus, puis, une fois leur épaisseur relevée, des traits
tantôt bleus tantôt magenta, tantôt doublés — quand le même document était
impeccable à l'écran. Une image de fond ne pouvait pas faire mieux : elle
n'est pas de la géométrie.

La réglure est donc désormais un `<svg>` dans le document, en millimètres,
que Chromium exporte en tracés vectoriels : le PDF ne contient plus une
seule image, et l'impression est aussi nette que l'écran à n'importe quel
grossissement. Une seule réglure couvre le bloc — le bloc la coupe à ses
dimensions réelles —, ce qui règle du même coup le repli des lignes : une
ligne de source qui s'étend sur trois lignes écrites est réglée sur les
trois. Et les traits gagnent l'épaisseur qui leur manquait pour tenir à
l'impression : 0,18 mm pour les interlignes, 0,25 mm pour les lignes et les
carreaux, 0,5 mm pour la marge.

**Le bleu des carreaux disputait la page à l'écriture.** Le bleu pur est
criard : à côté de lui, les lettres cessaient d'être ce qu'on regarde
d'abord, et les verticales semblaient passer devant elles alors qu'elles
passent dessous. La grille prend un bleu d'un cran plus clair et moins
saturé. Elle redevient ce qu'elle est — un support — et l'encre ressort.

**Les métriques de la cursive étaient un pari sur la fonte.** La géométrie
de la réglure suppose une ascendante de 0,903 em et une descendante de
0,602 em : c'est ce qui place la ligne de base aux cinq huitièmes du pas.
Mais elle se contentait de l'espérer, et la place réelle dépendait de ce que
le moteur lit dans la fonte — approche de ligne appliquée ou non, arrondis
au pixel entier —, chacun à sa façon. Ces trois valeurs sont désormais
imposées par `ascent-override`, `descent-override` et `line-gap-override` :
elles cessent d'être un pari pour devenir une consigne. La fonte est
déclarée pour toute cursive, y compris celle qui est installée sur la
machine — c'est le seul moyen d'en fixer les métriques.

**Rien ne disait que la réglure passe sous l'écriture.** Elle y passait par
le seul ordre du document, et les moteurs ne rangent pas tous de la même
façon ce qui est positionné. Un plan négatif le dit maintenant, et le bloc
s'isole pour que ce plan ne s'enfonce pas plus bas que lui.

**La justification manquait aux styles en ligne.** Le manuel annonçait
`justifie` parmi les alignements horizontaux, mais le style en ligne ne
connaissait que `centre`, `gauche` et `droite` : `<justifié>` ressortait tel
quel, chevrons compris. Il passe désormais par le même span en bloc que ses
trois voisins — et donc, sur un cahier, par la même hauteur de ligne. Les
deux graphies sont admises.

**docdg porte désormais ses cursives, et n'en réclame plus aucune.** La
Marelle — la cursive du ministère de l'Éducation nationale, publiée sous
licence SIL Open Font License 1.1, qui en permet expressément
l'incorporation — est embarquée au binaire et devient la cursive par défaut.
`<Écris>en réglure Seyès` fonctionne donc sans que le bloc `page` déclare quoi
que ce soit, et la fiche s'imprime sur une machine où rien n'est installé. La
Schola reste la seconde cursive embarquée, et se demande par son nom.

*Ce que cela retire :* l'erreur « aucune police manuscrite n'est déclarée »
n'a plus lieu d'être. Elle se justifiait tant que docdg dépendait de ce qui
était installé sur la machine ; il n'en dépend plus.

**Les métriques d'une cursive sont écrites dans la fonte, non demandées au
moteur.** Les surcharges CSS `ascent-override` et consorts ne suffisaient
pas : un moteur peut les ignorer sans le dire, et l'écriture s'enfonçait
alors sous son trait — mesuré à 0,9 mm dans l'aperçu, quand le PDF était
juste. Toute fonte que docdg embarque, la sienne comme celle que l'auteur
nomme par son fichier, voit donc ses métriques verticales réécrites sur la
Seyès avant l'embarquement : la hampe telle qu'elle la déclare, le jambage
aux deux tiers, l'approche de ligne nulle, et cela dans les trois tables que
les moteurs consultent, `USE_TYPO_METRICS` posé par-dessus. Aucun moteur n'a
plus à choisir.

**Fermer la fenêtre pose désormais une question.** Le panneau annonçait un
état — « Le document a été modifié depuis le dernier enregistrement » — et
laissait l'auteur en tirer les conséquences entre « Revenir au document » et
« Quitter sans enregistrer ». Il demande maintenant « Quitter sans
enregistrer ? », et l'on répond oui ou non.

**La marque de la barre n'avait pas de dimensions propres.** Un SVG en ligne
qui ne porte qu'une boîte de vue vaut cent pour cent de son conteneur, et non
son rapport naturel : la lettre pouvait s'étaler sur toute la barre selon le
moteur. Elle porte ses dimensions en attributs.

**Les barres de défilement se voient.** Dans un thème sombre, celles du
système s'effacent, et l'on ne distingue plus un contenu qui ne déborde pas
d'un défilement en panne.

**Le bas des pages était hors d'atteinte à fort grossissement.** L'aperçu
est mis à l'échelle par une transformation, qui peint plus grand au même
encombrement : la boîte de mise en page, elle, ne bouge pas. Au-delà de
100 %, le document dépassait donc la zone défilable sans qu'aucune barre
n'apparaisse ; en deçà, un blanc s'ouvrait en pied, proportionnel à la
réduction. Le conteneur reçoit désormais la hauteur que la transformation lui
prend ou lui donne. La mesure se prend sur la hauteur de mise en page, que la
transformation ignore : elle ne dépend pas de son propre résultat.

**L'interface prend les couleurs de la feuille.** docdg fabrique de la Seyès :
il lui manquait d'en avoir l'air. Les quinze valeurs écrites en dur dans la
feuille de style deviennent dix-neuf variables nommées, et la palette est
prélevée sur la réglure — bleu roi de la ligne d'écriture pour l'action
principale, bleu ciel des interlignes pour le focus, rouge de la marge pour
l'alerte et rien d'autre. Un thème devient possible ; il ne l'était pas.

**La barre d'outils se range en trois cartouches.** Quatorze boutons de même
poids visuel : rien ne ressortait. Fichier, Édition et Vue deviennent trois
encadrés à la manière des `fieldset` des réglages, nom posé sur le filet — et
**chacun porte sa couleur** : le bleu roi de la ligne d'écriture pour ce qui
touche au fichier, le bleu ciel des interlignes pour l'édition, le vert du
second crayon pour la vue. Un bouton la porte tamisée au repos et pleine au
survol ; l'export et les volets affichés la portent pleine. Le rouge reste
hors du jeu : il ne dit que l'alerte. La marque de docdg, le `d` cursif sur
son trait de marge, ouvre la barre.

**Une pastille dit que le document a changé.** Le panneau de fermeture le
demandait au moment de partir ; rien ne le disait avant. La pastille rouge
paraît dans la barre dès la première frappe et s'efface à l'enregistrement.

*Trois libellés suivent l'action qu'ils déclenchent :* « Charger » devient
« Ouvrir » et « Paramétrer » devient « Réglages » — le nom du panneau qu'il
ouvre.

**Un exposant ne décroche pas la réglure, même hors de l'application.** La
règle qui retire aux fragments de ligne le droit de fixer sa hauteur ne
visait que les `span` ; l'application neutralisait `sup` et `sub` de son
côté, si bien que le cahier en dépendait sans le dire. Il ne dépend plus de
rien : la règle les vise aussi.

**Appliquer les paramètres referme le panneau.** Il restait ouvert sur le
document qu'il venait de changer, et il fallait rouvrir les paramètres pour
le refermer et voir le résultat.

**Une autre cursive que la Schola sortait à moitié trop grande, ou pas du
tout.** Deux fautes se cumulaient. La première : docdg cherchait la fonte par
`local('Marelle')`, or `local()` ne compare pas au nom de famille mais au nom
complet et au nom PostScript — la fonte se présentant comme « Marelle
Regular » ou « Marelle-Regular », elle n'était pas trouvée, et l'écriture
retombait sur une police de secours. Les trois formes sont désormais
proposées.

La seconde tenait à une supposition. Le corps se déduit de la hampe — une
lettre montante doit couvrir trois interlignes — et docdg prenait pour
acquise la hampe de la Schola, 0,90 cadratin. Toutes les cursives ne sont pas
dessinées à la même échelle dans leur cadratin : celle que j'ai sous les yeux
monte à 1,44, et se trouvait donc composée à six millimètres et demi là où
quatre suffisaient — moitié trop grande, débordant sur les lignes voisines.

**Une cursive peut désormais se nommer par son fichier.** `seyès:
Marelle-Regular.ttf;` cherche la fonte à côté du document, la joint à lui
comme docdg joint la Schola, **et y lit ses proportions** : la hampe se lit
dans l'en-tête de la fonte, le jambage s'en déduit — deux interlignes contre
trois, c'est la Seyès qui le dit et non la fonte. Le corps et la ligne de
base suivent. Une cursive seulement nommée reste hors de portée : docdg ne
peut pas ouvrir ce qui est installé sur le système, et il continue d'y
supposer les proportions de la Schola. Nommez le fichier, et il mesure.

**L'aperçu et le PDF ne sont pas composés par le même moteur.** C'était la
clé, et elle a mis du temps à se voir : l'aperçu vit dans la vue web du
système — WebKit sous Linux —, le PDF sort de Chromium en headless. Or un pas
de 8 mm vaut 30,236 pixels, et WebKit arrondit la hauteur de ligne au pixel
entier là où Chromium la garde entière. La réglure, exacte, prenait donc un
quinzième de millimètre d'avance à chaque ligne dans l'aperçu — un millimètre
et demi en bas de page, mesuré — et rien du tout à l'impression, où le même
document était irréprochable.

Chacun reçoit désormais ce qu'il sait tenir. **À l'écran**, le pas est dit en
pixels entiers : il n'y a plus rien à arrondir, et la réglure est étirée
d'autant, si bien que les deux avancent du même pas. **À l'impression**, où le
moteur est exact, les huit millimètres sont rendus tels quels — le papier n'y
perd pas un centième. Le millimètre reste la mesure de la feuille ; le pixel
n'est que la monnaie de l'écran, où il n'a jamais représenté un millimètre
réel. Mesuré sur les deux chemins : la dérive sur vingt-sept lignes vaut
0,014 mm à l'impression et 0,006 mm à l'écran, contre 1,88 mm auparavant.

**Un alignement faisait flotter sa ligne.** `<centre>`, `<gauche>` et
`<droite>` produisent un span qui passe en bloc. La règle anti-gonflement,
faite pour les fragments de ligne, lui retirait toute hauteur : un titre
centré flottait un demi-pas au-dessus de la réglure, et tout ce qui suivait
glissait d'un pas entier — invisible, puisque la réglure se répète au pas,
mais faux. Un span en bloc **est** une ligne : il en reprend la hauteur. La
règle vaut pour tout alignement à venir ; une justification s'y rangera
d'elle-même.

**L'écriture décrochait de sa ligne par intermittence.** Le moteur cale
chaque ligne écrite sur le pixel entier. Or un pas de 8 mm en vaut 30,236 :
la fraction s'accumule d'une ligne à l'autre et se rattrape tous les quatre
pas, si bien que l'écriture décrit une dent de scie d'un pixel — un quart de
millimètre — autour de sa ligne. La réglure, elle, est vectorielle et
exacte : rien ne peut les accorder, et plus la page avançait, plus l'œil
attrapait les lignes en haut de la dent.

Les traits chevauchent donc leur position au lieu d'y pendre : la ligne
forte est centrée sur la ligne de base, les interlignes sur la leur. Une
demi-épaisseur de part et d'autre couvre justement la dent de scie — le
pied des lettres reste dans le trait, qu'elles montent ou qu'elles
descendent, et le jour au pire cas passe de 0,13 mm à 0,01 mm. Deux
conséquences en cascade : les garnitures du bloc deviennent égales, et
l'interligne qui tombait sur chaque ligne forte — jusqu'ici caché dessous —
n'est plus tracé, puisqu'il dépasserait. Il n'y en a jamais eu que trois
entre deux lignes fortes.

**Un cahier plus long qu'une page était perdu.** Le bloc `<Écris>sur des
lignes` était insécable : ne tenant pas sur la page en cours, il basculait
entier sur la suivante, y débordait, et tout ce qui dépassait le bas de
page était rogné — page blanche d'un côté, texte tronqué de l'autre. Le
cahier se scinde désormais comme la prose : les lignes entières qui tiennent
restent, la ligne frontière est scindée à une frontière de ligne écrite
lorsqu'elle s'y prête, et le reste part en page suivante. La réglure, elle,
ne se coupe pas — elle se redessine : chaque moitié reçoit la sienne, posée
depuis son propre bord haut, si bien que la page suivante recommence une
feuille entière, coiffe comprise.

**La fenêtre refusait parfois de se fermer.** Le premier clic sur la croix
n'ordonne pas la fermeture : il interroge l'éditeur, qui ouvre le panneau
« enregistrer ou quitter » si le document a changé. Restait à savoir quand
passer outre — c'était une temporisation de deux secondes, et elle était le
défaut : le second clic ne fermait que s'il tombait dans ces deux secondes,
sinon il ne faisait que rouvrir un panneau déjà ouvert, sans rien changer à
l'écran. Une demande de fermeture est désormais un état, non un instant :
tant qu'elle est en cours, le clic suivant ferme, quel qu'ait été le délai.
Répondre « rester » retire la demande, et la croix retrouve son
comportement ordinaire.

**La feuille commençait à gauche du trait rouge.** La réglure débordait de
deux carreaux dans la marge de la page, comme une feuille dépasse de sa zone
d'écriture. C'était joli et c'était faux : sur une fiche, la zone d'écriture
commence où commence la marge. Le trait rouge est maintenant calé contre le
bord gauche — marge de page plus espacement —, et rien n'est tracé à sa
gauche.

**Les réglages de page ne traversaient pas les fils de rendu.** Ils vivent
dans un `thread_local` : les fils de rayon ne voient pas ceux du fil
appelant. La police manuscrite s'y perdait, et le même document rendait une
réglure en séquentiel et une erreur en parallèle — c'est-à-dire dans
l'application. Les deux rendus sont désormais comparés par un test.

**Un mot écrit plus gros décrochait la réglure.** Même avec un interligne
absolu sur le bloc, un span à grande taille gonfle sa boîte de ligne par ses
propres métriques — mesuré : 8,14 mm au lieu de 8 — et toute la suite du
bloc glissait. La règle `span{line-height:0}`, jointe avec la feuille de
style de l'écriture, retire aux mots le droit de fixer la hauteur : seul
l'étai du bloc la donne. Les vingt-six lignes du document d'exemple mesurent
désormais 8,000 mm chacune, mot en 14 pt compris.

**Le mode mathématique s'ouvrait sur le cahier.** Le manuel promettait le
contraire : « 3 × 4 = 12 » est une ligne que l'enfant trace, non une formule
à composer — et la formule sortait en police mathématique au milieu de la
cursive. Le dollar redevient un caractère dans le bloc.

**La feuille devient véritable.** Trois retouches, toutes prélevées sur une
feuille Seyès réelle. La réglure porte désormais trois interlignes fins
au-dessus de la première ligne forte — la hauteur d'une majuscule — et deux
au-dessous de la dernière — la profondeur d'un jambage : deux coiffes d'un
huitième de pas complètent ce que la géométrie des lignes donne déjà. Les
carreaux verticaux prennent le bleu des lignes fortes — sur la feuille, la
verticale n'est pas un interligne — et la marge rouge se pose par-dessus
tout, en dernière couche, si bien que l'ordre dans lequel un moteur peint
cesse d'avoir la moindre importance.

**Une seule écriture pour une consigne.** Le manuel admettait deux
placements du complément — `<Affiche un cadre avec ...>{...}`, tout entre les
chevrons, et `<Affiche>un cadre avec ...{...}`, le chevron refermé sur le
verbe — en les déclarant équivalents. C'était deux mots pour une notion. Il
n'en reste qu'un : **le chevron se referme toujours sur le verbe**, la
consigne d'abord et l'objet ensuite, comme on parle. Les cent treize balises
du manuel sont réécrites, et la règle n°12 ne présente plus qu'une forme.

**Deux retouches de finition sur la feuille.** L'écriture ne pose plus sa
première lettre sur le trait rouge : elle le laisse respirer d'un
millimètre. Et le trait rouge cesse d'être saucissonné par les lignes qui le
croisent — il est tracé d'un seul tenant, en dernier, de la tête au pied du
bloc.

**Un nom déclaré avalait l'accolade du corps.** `<Soit>la matrice M{`
nommait la matrice « M{ » : tout calcul qui la rappelait ensuite ne la
trouvait plus, et la forme que le manuel donne pour canonique ne fonctionnait
donc pas. Le nom s'arrête désormais où commence le corps.

**Un complément ne pouvait pas passer à la ligne.** Le chevron refermé sur le
verbe, le complément devait tenir sur une seule ligne : toute énumération
d'attributs un peu longue restait condamnée à tout enfermer entre les
chevrons. Une consigne se poursuit maintenant à la ligne suivante dès que la
ponctuation l'appelle — une virgule d'énumération, des deux-points qui
annoncent des valeurs — ou tant que la ligne reste en retrait sous elle. La
poursuite ne s'amorce que sur cette ponctuation : une consigne ordinaire
suivie d'un alinéa n'absorbe pas le paragraphe.

**Les traits de la réglure étaient trop gras.** C'est l'écriture qui doit
ressortir de la page, non son support : les traits sont désormais au plus
fin que l'impression tienne. Seule la marge garde du corps — elle est le
repère où l'œil revient.

**Les carreaux suivaient l'écriture au lieu de la marge.** Le millimètre de
respiration ajouté après le trait rouge déplaçait la grille des carreaux
verticaux, qui quittait celle de la marge. Réglure et écriture ne partagent
plus la même origine : la première se pose sur la boîte de remplissage du
bloc, la seconde à un millimètre de là.

**Deux réglages morts encombraient la structure des pages.** `taille_pt` et
`interligne` avaient été ajoutés aux réglages transmis au rendu quand la
géométrie de la réglure dérivait encore de la typographie du document ; elle
ne dépend plus que de `hauteur`, et ces deux champs ne servaient plus qu'à
faire tousser le compilateur.

**Le signe moins typographique gonflait sa ligne.** U+2212 est absent des
cursives scolaires : le glyphe sortait en police de secours au milieu de la
cursive, et les métriques de cette police gonflaient la boîte de ligne
(8,084 mm au lieu de 8). Sur un cahier, le moins est le trait : U+2212
devient le trait d'union dans le bloc, et nulle part ailleurs.

Cette version s'ouvre par ailleurs sur les correctifs d'un audit de la 2.5 :
rien de visible dans les documents, tout dans la mécanique.

### Changé

**La bibliothèque des démonstrations se charge une fois, non à chaque
appel.** Chaque `<Montre>` résolu par la bibliothèque reparsait les 80 Ko de
`demonstrations.json` — les cent deux fiches entières, dont cent une ne
serviraient pas — puis normalisait chaque clé de chaque fiche pour la
comparaison. La base se parse désormais au premier appel et jamais ensuite,
clés et énoncés normalisés une fois pour toutes au chargement : la recherche
d'une fiche ne coûte plus que la comparaison de ses clés. Le fichier étant
embarqué au binaire, sa validité est une invariante de compilation ; un
test le verrouille avant chaque publication.

**Les temps de rendu se consignent.** `BENCH.md` fixe le protocole — les
quatre temps du crate `bench/` sur `vitrine4.txt` et `algo4.txt` — et tient
le relevé de chaque version : une dégradation doit se voir au commit fautif,
pas à la publication.

**Le code neuf écrit dans le tampon, pas à côté.** Le patron
`sortie.push_str(&format!(…))` — 162 occurrences héritées — alloue une
chaîne pour la jeter aussitôt copiée ; la règle pour tout code nouveau est
`write!(sortie, …)`, qui écrit directement. L'existant ne migre que là où
la mesure le justifie : sur un moteur aussi capillaire que la rédaction
française, une réécriture en masse coûterait plus en régressions qu'elle ne
rapporterait en microsecondes.

### Corrigé

**Une fiche mal formée n'interrompt plus la recherche.** Une fiche sans
champ « clés » faisait abandonner la recherche entière au lieu de passer à
la fiche suivante : toutes les fiches placées après elle dans la base
devenaient introuvables, sans le moindre message. Chaque fiche se lit
désormais pour elle-même.

**Un marqueur de conflit traînait dans ce journal.** Reliquat d'une fusion,
à la frontière des sections 2.5 et 2.4 — retiré.

**Les versions des crates suivent le journal.** `transpiler` et `app`
affichaient encore 2.4.0 alors que la 2.5 était publiée ; les trois crates
de l'atelier portent désormais le même numéro que la version en chantier.

### Outillage

**L'intégration continue rejoue tout à chaque poussée.** Un exemple du
manuel qui cesse de rendre faisait déjà échouer la compilation — encore
fallait-il lancer les tests. Un workflow GitHub Actions les lance désormais
sur Linux et macOS, compile l'application, et termine par le banc d'essai :
la suite de tests ne dépend plus de la discipline de qui pousse.

## 2.5 — la rédaction du supérieur

### Ajouté

**Les démonstrations : neuf raisonnements, une charpente chacun.** Le verbe est
`<Montre>` et lui seul — « Montrons que » compte 425 occurrences dans le corpus
dépouillé, « Démontrons que » 3. Le raisonnement direct est la forme nue ; les
neuf autres se nomment après le verbe, d'un seul nom chacun : `par
contraposée`, `par l'absurde`, `par récurrence`, `par disjonction de cas`, `par
analyse-synthèse`, `par double inclusion`, `pour tout`, `par le principe des
tiroirs`, et `l'existence et l'unicité` par le complément.

```
<Montre>par récurrence que pour tout entier $n$, … {
	initialisation{ … }
	hérédité{ … }
}
```

*La règle d'or s'applique ici comme partout* : le verbe seul dans la balise, le
raisonnement et l'énoncé en complément. Les dix noms sont uniformes — tous
introduits par « par », y compris la propriété universelle qui se dit `par
élément quelconque` : « pour tout » ouvrait aussi bien un énoncé qu'une demande
de raisonnement, et le moteur ne pouvait pas les distinguer.

Le raisonnement est **exigé quand l'auteur écrit le corps** — les étapes le
nomment déjà, `initialisation{}` n'a de sens que pour une récurrence. Il est
**facultatif quand le moteur fournit la démonstration**, puisque le
raisonnement est alors une propriété de la preuve, non de la demande ; mais
s'il est donné et qu'il contredit la fiche, il est refusé plutôt que passé sous
silence — sans quoi le corps d'une preuve directe se verrait réclamer les
étapes d'une récurrence.

Le moteur fournit la charpente — l'annonce, les étapes étiquetées, la
conclusion quand la logique l'exige — et l'auteur n'écrit que les
mathématiques. Le principe directeur vient d'Alain Troesch : **chaque
raisonnement s'annonce avant de se dérouler**. Pour l'analyse-synthèse,
l'annonce n'est pas une politesse — l'analyse commence par supposer la
conclusion vraie, et le correcteur pressé qui ne lit pas l'annonce y voit une
pétition de principe.

Les clôtures sont dosées d'après le corpus, où les formules d'achèvement sont
quasi absentes (« ce qui achève la démonstration » : 12 occurrences sur 2,1
millions de mots ; « cqfd » : 0). Ne sont refermés que les raisonnements dont
la conclusion fait partie de la logique : la récurrence invoque son principe,
la contraposée revient à l'énoncé direct, l'absurde conclut de la
contradiction, la disjonction constate que les cas couvrent tout, la double
inclusion assemble ses deux moitiés. Une étape oubliée est signalée par son
nom ; un raisonnement inconnu répond en listant les formes admises.

Le corps d'une étape est du docdg vivant : prose, mathématiques,
interpolations et commandes s'y composent. Deux documents d'exemple,
`demonstration3.txt` et `demonstration4.txt`, déroulent la panoplie.

**Le moteur démontre lui-même ce qui est à sa portée.** L'absence de corps
signifie dans les démonstrations ce qu'elle signifie partout dans le langage :
le moteur fait le travail. `<Montre>par récurrence que pour tout entier $n$,
$somme(k=0;n) k = (n(n+1))/2$` — sans accolades — vérifie l'initialisation et
l'hérédité par le calcul formel, puis rédige la démonstration complète, chaîne
d'égalités comprise. `<Montre pour tout>réel $x$, $x^2 + 1 >= 2x$` établit
l'inégalité par la forme canonique : la différence s'écrit carré plus
constante positive, et la rédaction le dit.

**Une bibliothèque de démonstrations classiques, du lycée à la L3.** Tout ne se
calcule pas : l'irrationalité de \(\sqrt2\), le théorème de Cantor, la
divergence de la série harmonique reposent sur une idée, et aucun système de
calcul formel ne les trouvera. **Cent deux** démonstrations sont écrites
une fois et rangées dans une base au format JSON, appelées par leur seul
énoncé :

```
<Montre>que $racine(2)$ est irrationnel
<Montre>qu'il existe une infinité de nombres premiers
<Montre>l'existence et l'unicité de la division euclidienne
```

La base stocke le **corps en docdg**, non du HTML : une fiche traverse la même
charpente que la démonstration écrite à la main, et une correction profite
aussitôt à toutes les formes de rendu. Les énoncés se comparent après
normalisation — minuscules, accents pliés, mathématiques et ponctuation
retirées — de sorte que « racine de 2 est irrationnel » et
« que $racine(2)$ est irrationnel. » désignent la même fiche. L'auteur garde le
dernier mot : un raisonnement précisé dans la balise l'emporte sur celui de la
fiche.

*Le principe qui délimite la base :* **on n'y range que ce qu'aucun outil ne
sait faire.** SymPy, SciPy et les crates couvrent la grande majorité des
démonstrations exigibles ; une fiche dont le contenu se réduit à une identité ou
à une inégalité vérifiable serait une redondance, et deux sources pour un même
résultat finissent toujours par diverger. Quatre fiches ont ainsi été retirées —
formule du binôme, inégalité de Bernoulli, parité d'un produit d'entiers
consécutifs, carré pair — parce qu'elles relèvent du calcul formel : elles
figurent désormais à la feuille de route du pont SymPy, pas dans la base.

La base est incorporée au binaire et suit les versions — docdg travaille en
classe, hors ligne, sans dépendance ni compte à créer.

Et le moteur **refuse de démontrer un mensonge** : une formule fausse est
rejetée avec la raison — « la formule est fausse au premier rang », « la
formule ne se transmet pas au rang suivant », « la positivité ne se lit pas
sur une forme canonique ». La vérification précède toujours la rédaction.

### Ajouté

**Chaque version a un terme.** docdg reste distribué gratuitement, mais une
installation est valable **90 jours**. La barre d'outils affiche discrètement
les jours restants, en gris tant que le terme est loin, en avertissement dans
les quinze derniers jours — personne ne doit découvrir l'échéance le matin où
il en a besoin. Passé le délai, l'application s'ouvre sur une page qui explique
où trouver la version suivante ; l'éditeur n'est pas chargé.

La date d'installation vit dans `installation.json`, au même endroit que les
réglages d'interface. La date de dernière ouverture y est conservée à côté, et
le calcul retient la plus tardive des deux : **reculer l'horloge du système ne
rend pas de jours**.

*Ce que le verrou ne fait pas :* il ne touche à aucun document. Les fichiers
`.docdg` sont ceux de l'utilisateur, sur son disque, et la version suivante les
rouvre tels quels. Le terme porte sur le logiciel, jamais sur le travail.

### Changé

**La bibliothèque de démonstrations n'a plus qu'une source.** Le fichier
externe, que l'enseignant pouvait placer à côté de l'exécutable ou dans son
dossier de réglages, est retiré : la base livrée avec le logiciel suit les
versions, et deux sources pour un même résultat finissent toujours par
diverger. Une fiche corrigée arrive désormais avec la mise à jour.

### Interface

**Annuler et rétablir, enfin.** Ctrl+Z annule, Ctrl+Y ou Ctrl+Maj+Z rétablit,
et deux flèches ↶ ↷ dans la barre d'outils font de même à la souris. Le
textarea perdait son historique natif à chaque réécriture programmée du
contenu — tabulation, réglages de page, chargement — : l'éditeur tient
désormais le sien, les frappes rapprochées groupées par gestes de 400 ms,
les insertions ponctuelles isolées dans leur propre pas, l'ouverture d'un
document repartant d'un historique vierge.

**La prose de calcul se scinde entre les pages.** Une résolution pas à pas,
une étude, une position relative — toute sortie rédigée du moteur — formait
un seul bloc qu'il était impossible de répartir sur deux pages : au premier
paramètre modifié, une demi-page se vidait. Ces blocs se scindent désormais
par nature : les paragraphes entiers qui tiennent restent, le paragraphe
frontière se coupe s'il s'y prête, le reste part en page suivante — et
seules les formules hors texte demeurent d'un seul tenant.

**La numérotation des pages se choisit.** Dans le bloc `page { … }`,
`numérotation: simple;` affiche `1`, `2`, `3` ; `numérotation: sans;` ne
numérote pas ; par défaut, la forme composée `1 / 3` demeure. L'option écrite
à la main survit à l'ouverture du panneau de réglages.

**Le grand blanc avant une figure reportée se comble.** Un objet insécable —
figure, tableau de signes ou de variations — qui ne tenait pas dans l'espace
restant basculait en page suivante en laissant une demi-page vide. Les blocs
qui le suivent remontent désormais combler ce blanc, avec trois interdits qui
préservent le sens de lecture : jamais au-delà d'un titre, jamais par-dessus
un saut de page, et l'on s'arrête au premier bloc qui ne tient pas — seul
l'objet reporté flotte, comme une figure de livre, le texte garde son ordre.

**En disposition empilée, le code garde le haut.** L'aperçu passait au-dessus
du code quand les panneaux s'empilaient ; l'ordre naturel — le code en haut,
le rendu en bas — est rétabli, et le séparateur se mesure depuis le haut en
conséquence.

### Corrigé

**Deux rendus étaient faux sans être en erreur — des tests de contenu les
verrouillent.** « <Décompose>4 782 » répondait par une décomposition en
éléments simples (un résultat absurde pour un entier) : la commande écrit
désormais la décomposition positionnelle de l'école — « 4 782 = (4 × 1 000) +
(7 × 100) + (8 × 10) + 2 », chaque produit parenthésé pour que les paquets se
voient, rangs à zéro omis — et la décomposition en éléments
simples se demande avec son complément. La rosace à 4 pétales en dessinait 8 :
\(r = \cos(k\,t)\) donne \(k\) pétales si \(k\) est impair, \(2k\) sinon —
« la rosace à N pétales » choisit maintenant le coefficient d'après la parité,
et l'exemple demande des pétales plutôt qu'un coefficient. Un nouveau fichier
de tests (`contenu.rs`) vérifie ce qui est écrit, pas seulement l'absence
d'erreur.

**Le recueil fait loi — et des tests le vérifient.** Le document de référence
sur le langage mathématique du supérieur est désormais adossé à une suite de
tests : aucun symbole logique (∀, ∃, ⇒, ⇔) dans la prose — le critère est
celui du recueil, le *mélange* de mots et de symboles dans une même phrase,
les formules isolées et les tableaux restant tolérés — ; « Soient » au
pluriel ; le nom puis la nature ; pas de « tel que » parasite dans les
déclarations. L'audit a corrigé six fiches de la bibliothèque qui écrivaient
« il existe N tel que \(n>N\Rightarrow…\) » : l'implication s'y dit
désormais en français — « tel que, pour n>N, … ».

**Le mot juste pour le point : on le place.** `<Place>un point B(3 ; 1)` le
déclare et le marque — c'est le geste du compas posé sur la feuille, et c'est
le mot des enseignants. Le point placé est connu de tout le document : la
collecte des déclarations le voit au même titre qu'un `<Soit>`.

**Chaque action du manuel a son exemple — et les niveaux sont exacts.** L'audit
de couverture croise désormais les commandes du manuel avec les 30 fichiers
d'exemple : arbres horizontaux et en prose, disque, demi-droites dans les deux
sens, cercle par son centre, fonction en la variable \(t\), champ de vecteurs,
pivot pas à pas — tout ce qui manquait a rejoint le fichier de son niveau. Le
PGCD, les pourcentages et les programmes de calcul sont au collège
(`algebre2`), pas à l'école élémentaire : `calcul1` s'en tient au programme du
cycle 2 et 3 — opérations, décomposition, fractions de même dénominateur,
division euclidienne, conversions. Un exemple migre au passage vers la forme
verbe-seul des listes (`<Dresse>une liste à puces`) ; l'insertion d'images
garde sa balise d'objet — `<Insère une image …>{fichier}` — qui est la forme
du manuel (règle n°12). Et
`vitrine4.txt` assume l'autre bout du spectre : la démonstration de force, où
chaque ligne source produit une rédaction complète — pour le futur site comme
pour le lecteur pressé.

**Deux nouveaux documents d'exemple, et un audit de couverture.** Les
commandes du manuel ont été confrontées aux fichiers d'exemple : l'arithmétique
n'y figurait nulle part. `calcul1.txt` la couvre — fractions, PGCD, division
euclidienne, notation scientifique, pourcentages, programmes de calcul — et
`geometrie1.txt` déroule les figures planes. Deux tests permanents verrouillent
l'ensemble : chaque bloc du manuel rend sans erreur, et chaque exemple aussi —
au nombre d'erreurs près pour les deux fichiers qui **démontrent** le canal
d'erreur, dont le compte exact est verrouillé.

**Chaque bloc du manuel rend sans erreur — et un test le garantit.** Les 155
exemples de code du README sont désormais extraits et rendus par la suite de
tests : un exemple du manuel qui échouerait ferait échouer la compilation de
la version. Pour y parvenir, chaque bloc est autoportant — les objets qu'il
utilise s'y déclarent —, les droites s'y tracent par leur équation réduite
(« la droite y = 2x + 1 ») ou entre deux points déclarés (« la droite (AB) »),
les régions du plan se grisent (« la région y > x + 1 »), les racines
n-ièmes d'un complexe quelconque se calculent (« les racines cubiques de
8i »), et un commentaire de fin de ligne n'atteint plus jamais le solveur.

**Les figures planes du manuel, toutes tenues par le moteur.** Le triangle
rectangle se place à son angle droit (« rectangle en A, de côté AB 3 cm et de
côté AC 4 cm »), l'isocèle a ses deux côtés égaux, les longueurs s'entendent
aussi en millimètres. Le segment et la demi-droite portent leur longueur
(« [AB] tel que AB = 4 cm »), le cercle se donne par rayon, par diamètre ou
par référence à deux points déclarés (« de rayon AB »). « <Trace>le point A »
reprend un point posé par `<Soit>`, `<Trace>{ … }` groupe des figures ou des
solides sans changer le vocabulaire, et un objet manquant produit son erreur
nommée — « le point A n'a pas été déclaré — posez-le par <Soit>un point
A(x;y) ».

**Trois commandes documentées rendues opérantes.** `<Représente>graphiquement la
fonction f` sans intervalle trace désormais dans la fenêtre standard
\([-5\,;\,5]\) — la commande la plus naturelle du logiciel échouait sur son cas
le plus simple. `<Soit>{ … }` en bloc déclare une ligne après l'autre, chaque
ligne passant par le même chemin que la forme en ligne. Et le champ de
vecteurs s'énonce : « Soit \(F\) le champ de vecteurs de \(\mathbb{R}^3\) dans
\(\mathbb{R}^3\) défini par… » — déclaration purement notationnelle, comme le
manuel l'annonçait sans que le moteur le fasse.

**Le manuel ne promet plus ce que le moteur ne tient pas.** La suite se déclare
par `<Soit>la suite u définie par u(0) = 1 et u(n+1) = 2u(n) + 1` — la forme
`<Définis>…{ }` documentée n'avait jamais existé. Les statistiques et la droite
graduée s'écrivent en prose (« avec les données {…} », « sur [-5 ; 5],
d'intervalle {…} ») — l'écriture `attribut:valeur` que le manuel montrait est
celle-là même qu'il déclare abandonnée. La section des opérations posées est
retirée : la fonctionnalité n'existe pas encore.

**Une démonstration ne bascule plus en bloc à la page suivante.** Elle sortait
enveloppée dans un conteneur, et la mise en page ne scinde que ce qu'elle sait
scinder : le conteneur en faisait un bloc unique, qu'un manque de place en fin
de page renvoyait tout entier plus loin — en laissant derrière lui un blanc
parfois considérable. La démonstration rend désormais une **suite de
paragraphes** sans enveloppe : chacun se pose où il tient, et la coupure se
fait entre deux étapes plutôt qu'avant la première.

### Changé

**La déclaration nomme avant de qualifier.** docdg écrivait « Soit une fonction
f(x) = x² − 2 », « Soit le point A(2 ; 3) », « Soit la matrice M = … ». L'usage
du supérieur pose l'inverse : le **nom** d'abord, sa **nature** ensuite.

```
Soit f la fonction définie par f(x) = x² − 2.
Soit A le point de coordonnées (2 ; 3).
Soient A et B les points de coordonnées (1 ; 2) et (−1 ; 2).
Soit u le vecteur de coordonnées (3 ; −2).
Soit M la matrice définie par : M = …
Soit (u_n) la suite définie par récurrence, avec …
```

*La mesure, plutôt que le jugement.* Six ouvrages de référence — Deschamps,
Nguyen, Gugger, Monier, Gorny, Preteseille, soit 2,1 millions de mots — ont été
dépouillés. L'ordre nom-nature l'emporte **777 contre 15**, et chez les six
auteurs sans exception : 291 contre 6 chez Deschamps, 149 contre 2 chez
Preteseille, 103 contre 0 chez Gorny. Ce n'est pas une préférence d'auteur,
c'est une convention.

Le système garde l'ordre inverse — « Soit (s) le système » — parce que son nom
est une étiquette parenthésée et non le nom propre de l'objet, et que c'est la
seule forme que le corpus atteste.

**La déclaration est une phrase, non une formule.** Elle sortait en bloc
mathématique, les mots français enveloppés de `\text{}`. Alain Troesch le dit
sans détour dans ses *Fondements* : une bonne rédaction passe par une mise en
langage des règles logiques, on rédige par phrases et non par un enchaînement
de formules. Seule l'expression reste désormais en mathématiques.

Au passage, la forme retenue satisfait une règle que l'ancienne frôlait de
trop près : `f(x)` désigne une **valeur**, jamais une application. « Soit une
fonction f(x) = … » nommait fonction ce qui n'en est pas une ; « Soit f la
fonction définie par f(x) = … » nomme `f`, et n'emploie `f(x)` qu'après
« définie par ».

**L'impératif s'accorde** : « Soient A et B les points… ». Les deux formes se
rencontrent dans les manuels — l'invariable y est même la plus fréquente, 363
contre 209 devant deux noms coordonnés. Mais docdg sert de modèle à qui rédige
une copie, et l'accord est la seule forme qu'un correcteur ne relèvera jamais.

### Corrigé

**La virgule décimale n'est plus prise pour un séparateur de coordonnées.**
`<Soit>un point A(2;-1,5)` posait un point de l'espace, de coordonnées
(2 ; −1 ; 5). Les composantes se coupaient sur le point-virgule **et** sur la
virgule, alors que la règle n°8 du manuel réserve celle-ci au rôle de virgule
décimale à l'intérieur d'un nombre. Encadrée de chiffres, elle appartient
désormais au nombre — et la faute passait jusqu'ici sans le moindre message.

---

## 2.4 — l'informatique au complet

La partie informatique — algorithmique et programmation — couvre désormais
tout le programme de NSI : les conteneurs et les fonctions qui les reçoivent
et les rendent, les piles et les files, les arbres et les graphes, et les
objets avec leurs quatre piliers. Rien n'y manque plus.

L'autre moitié du travail ne se voit pas dans une liste de fonctionnalités :
le vocabulaire et la syntaxe ont été repris pour qu'une notion ne s'écrive
que d'une seule façon. Plusieurs écritures s'étaient accumulées pour une même
action, chacune ajoutée de bonne foi, l'ensemble obligeant le lecteur à se
demander si elles diffèrent. Elles n'en font plus qu'une.

### Ajouté

**La programmation orientée objet.** Classes, attributs typés, méthodes,
constructeur : le dernier chapitre du programme de terminale NSI qui manquait.

```
soit une classe Point {
	abscisse: un réel
	ordonnée: un réel

	soit norme(): un réel = racine(abscisse * abscisse + ordonnée * ordonnée)
	soit translaté(dx: un réel ; dy: un réel): un Point = Point(abscisse + dx ; ordonnée + dy)
}

soit p: un Point = Point(3 ; 4)
```

La phrase de déclaration est celle des mathématiques — « soit une classe
Point ». Le nom d'une classe commence par une majuscule : c'est ce qui le
distingue d'un type du langage. Un attribut se lit `p.abscisse`, une méthode
s'appelle `p.norme()` — le point est ce que l'élève verra en Python, et il ne
sert qu'à l'intérieur d'un calcul, jamais dans la prose où il termine les
phrases.

Dans le corps d'une méthode, **les attributs sont visibles par leur nom**,
sans préfixe : `racine(abscisse * abscisse + …)` se lit comme la formule.

**Décision de conception : une classe est une fonction qui construit.** En
Python, `Point(3, 4)` *est* un appel de la classe. Le constructeur est donc
enregistré comme une entrée ordinaire de la table des fonctions, et les
méthodes sous la clé `Point.norme` — si bien que la vérification d'arité et de
types est celle qui existait déjà, et qu'aucune signature du moteur n'a changé.

**L'encapsulation.** Le défaut est la visibilité, comme en Scala ; un seul mot
la retire, et il se place en tête, comme `private` en C# :

```
soit une classe Compte {
	titulaire: une chaîne
	privé solde: un réel

	privé soit taux(): un réel = 0,02
	soit intérêts(): un réel = solde * taux()
}
```

Un mot, un défaut : il n'y a rien à retenir pour le cas courant, qui est celui
de l'élève. `privée` est accepté au féminin.

Ce qui est privé reste **entièrement visible depuis la classe** : `intérêts()`
lit l'attribut privé et appelle la méthode privée. Du dehors, l'un et l'autre
sont refusés avec un message qui dit l'issue — « il ne se lit que depuis la
classe ».

Une méthode en appelle une autre **par son nom nu**, sans préfixe : c'est tout
l'objet de l'encapsulation, une méthode publique s'appuyant sur des méthodes
privées. Le nom est complété à la lecture de la classe, et les attributs sont
passés sous les noms qu'ils portent déjà dans la portée de l'appelante.

Les fautes sont dites : arité du constructeur, type d'un attribut, attribut
absent, méthode absente, attribut ou méthode privé, objet d'une classe passé
pour une autre.

**L'héritage.** Un mot suffit, et c'est celui du français :

```
soit une classe Chien hérite de Animal {
	race: chaîne

	soit cri(): chaîne = "ouaf"
}
```

L'enfant reçoit les attributs du parent **en tête des siens**, ses méthodes, et
ses secrets — ce qui est privé chez le parent le reste chez l'enfant. Une
méthode redéfinie l'emporte, sans que celle du parent en soit affectée.

**Un enfant tient la place de son parent** : `décrit(x: Animal)` accepte un
chien, et `x.carte()` fonctionne. L'inverse est refusé et dit — « un Animal
n'est pas un Chien ».

*Décision de conception : la lignée voyage avec la valeur.* `Valeur::Objet`
porte le nom de sa classe **et la liste de ses ancêtres**, si bien que le
vérificateur de types n'a jamais à consulter la table des classes — il lit ce
qu'il a sous la main. Les méthodes héritées sont recopiées chez l'enfant à la
lecture de la classe, avec ses attributs à lui : l'appel reste un appel
ordinaire.

**Les arbres et les graphes** — sans un seul type nouveau. Le programme les
demande par leurs représentations, et le langage les portait déjà : un graphe
est une **liste d'adjacence**, c'est-à-dire un dictionnaire dont les valeurs
sont des listes ; un arbre parfait tient dans un tableau, les fils de `i`
étant en `2i+1` et `2i+2`.

```
soit g: dictionnaire de textes et de listes de textes = {A: {B ; C} ; B: {D} ; C: {D} ; D: {}}
```

Les parcours **en largeur** et **en profondeur** s'écrivent avec la file et la
pile — c'est l'exercice du programme, et c'est ce qui donne son sens à leur
distinction.

Deux verrous levés pour y parvenir :

- **Un attribut peut contenir un objet.** Les attributs voyagent sous forme
  écrite jusqu'à l'appel, et un objet ne se relisait pas. Une valeur a
  désormais une **forme relisible**, distincte de sa forme affichée : un point
  s'imprime `Point(abscisse: 3)` pour le lecteur, mais se réécrit `Point(3)` —
  l'appel qui le construit. Sans cela, ni arbre chaîné ni liste chaînée.
- **La source d'une boucle n'est plus forcément un nom** : `pour v dans g[s]`
  parcourt ce qu'une lecture indexée a rendu.

**Les piles et les files**, nommées, avec leurs six opérations et leur
discipline.

```
soit p: pile d'entiers = {}
soit p = empile(p ; 1)
soit p = empile(p ; 2)
#{sommet(p)}   → 2      #{dépile(p)}   → {1}

soit f: file d'entiers = {1 ; 2}
#{tête(f)}     → 1      #{défile(f)}   → {2}
```

`empile`, `dépile`, `sommet` d'un côté ; `enfile`, `défile`, `tête` de
l'autre ; `est vide` et `longueur` pour les deux. Chaque opération rend une
**nouvelle** structure : `soit p = empile(p ; 3)` montre que la pile d'après
n'est pas celle d'avant.

**La discipline est tenue** — c'est tout leur intérêt. Une file n'a pas de
sommet, une pile n'a pas de tête, aucune des deux ne s'indexe, et ni l'une ni
l'autre ne se confond avec une liste. Une structure vide n'a ni sommet ni tête,
et le dit.

Ces types ne remplacent pas l'exercice : `algo4` continue de montrer comment
les écrire à la main, ce que le programme demande avant de les employer. Une
**fonction écrite par l'utilisateur l'emporte d'ailleurs sur la primitive du
même nom** — sans quoi l'élève qui nomme la sienne `sommet` ou `dépile` se
heurterait au langage au lieu d'apprendre.

**L'abstraction.** Une classe peut dire ce que ses filles doivent savoir
faire, sans dire comment : une méthode déclarée sans membre droit n'a pas de
corps.

```
soit une classe abstraite Forme {
	nom: chaîne

	soit aire(): réel
	soit carte(): chaîne = nom
}

soit une classe Carré qui hérite de la classe Forme {
	côté: réel

	soit aire(): réel = côté * côté
}
```

Une classe abstraite ne s'instancie pas — « seules ses classes filles le
font ». Et une classe concrète ne peut rien laisser sans corps : « ou bien la
classe les définit, ou bien elle se déclare abstraite ». C'est la faute que
l'abstraction sert à dire, et elle se dit à la déclaration, non à l'appel.

**La modification d'un attribut** : `p.x = 5`, sans `soit` puisque rien n'est
déclaré. Le type déclaré de l'attribut est vérifié, un attribut inexistant est
dit, et ce qui est privé ne s'écrit pas plus du dehors qu'il ne s'y lit.

*Sur mutation ou copie.* docdg n'a **pas de références** : une boîte n'est
jamais partagée. Muter la boîte et lui réaffecter une copie modifiée sont donc
indiscernables — il n'y a rien qu'un marqueur de référence pourrait
distinguer, et le langage reste entièrement par valeur. Une méthode, elle,
reçoit ses attributs en copie : pour transformer un objet, elle en **rend un
nouveau**, comme `translaté`.

**Le polymorphisme.** La liaison est **dynamique par construction** : le nom
de classe est lu dans la *valeur*, non dans le type déclaré. Un paramètre
déclaré `Animal` qui reçoit un chien appelle `Chien.cri()`.

```
soit z: liste d'Animal = {Chien("Rex") ; Chat("Mia")}
pour a dans z {
	[#{a.cri()}]
}
```

Deux verrous levés pour y parvenir. Un objet peut désormais se **construire à
l'intérieur d'un littéral** de collection. Et un objet **ne survit pas à son
impression** : la boucle qui le parcourt reçoit la valeur, non sa forme
écrite. Au niveau du document, chaque tour reçoit sa propre boîte sous un nom
qui lui est propre — le contenu d'un tour est déroulé sur-le-champ mais lu
plus tard, et un nom réemployé ne porterait que la dernière valeur.

**L'héritage se dit de quatre façons**, de la plus brève à la plus parlée :
`hérite de`, `hérite de la classe`, `qui hérite de`, `qui hérite de la
classe`. C'est la phrase qui commande.

**Le type se passe du déterminant** dans une classe : `x: réel` plutôt que
`x: un réel`. À ce niveau la prose n'apporte rien, et l'article reste accepté.

**L'arbre binaire récursif s'écrit sans valeur nulle** : l'arbre vide est une
classe. `Arbre` abstraite, `Vide` et `Nœud` filles — la hiérarchie dit tout, un
arbre est vide ou c'est un nœud. Rien à ajouter au langage : les quatre piliers
suffisaient.

**Les fonctions reçoivent et rendent des conteneurs et des textes.** Jusqu'ici
`appelle` rendait un `f64` et liait ses paramètres dans une table de nombres :
la documentation le disait — « les paramètres et valeurs de retour sont des
nombres ». Aucun tri, aucune recherche, aucune manipulation de texte ne
s'écrivait donc en fonction. La contrainte est levée.

- Un paramètre déclaré `une collection de ...`, `un dictionnaire ...`, `une
  matrice ...` ou `un texte` est lié en **boîte locale**, non en nombre.
- La valeur retournée est une `Valeur`, vérifiée contre le type annoncé par le
  même `verifie` que les conteneurs.
- **Le passage se fait par copie** : une fonction reçoit une valeur, elle ne
  peut rien renvoyer dans la série de l'appelant. C'est ce qui rend saine
  l'acceptation d'une `collection d'entiers` là où une `collection de réels`
  est attendue — aucune écriture ne peut y injecter un réel.
- Dans un corps de fonction, `soit t = v` copie une boîte, et `t[i] = x` écrit
  par indice : le tri par insertion s'écrit tel qu'un manuel le montre.
- `a + b` joint deux collections ou deux textes, et `a + {x}` fait croître une
  collection, à l'intérieur d'une fonction comme au dehors.
- Un fragment nu attendu comme texte *est* ce texte, conformément à l'usage
  des littéraux (`{chat ; chien ; cheval}`).

**L'interpolation rend les valeurs composées.** `#{f(v)}` où `f` rend une
collection affichait « calcul absent » : l'évaluateur numérique ne sait pas
lire `{1 ; 2 ; 3}`. La forme littérale est désormais rendue telle quelle.

**Les messages de type nomment ce qu'ils attendent, avec l'article accordé** :
« 3 ne se lit pas comme une collection d'entiers » — genre et élision compris.

**Les primitives de conteneur.** Dix mots, résolus avant les fonctions de
l'utilisateur — elles ne sont pas redéfinissables :

| Rend une valeur | Rend vrai ou faux |
|---|---|
| `longueur`, `somme`, `min`, `max` | `contient(x ; v)` |
| `tri`, `inverse` | |
| `indice de(x ; v)` | |
| `insertion(v ; i ; x)`, `suppression(v ; i)` | |

Le nommage suit une règle : un **nom** pour ce qui produit une valeur, un
**verbe** pour ce qui répond par oui ou non. Le nom composé (`indice de`) est
réservé au langage ; un nom de fonction écrit par l'utilisateur tient en un
seul mot.

- Chacune rend une **nouvelle** collection : la série de départ ne bouge pas.
- `min(a ; b)` reste la fonction mathématique à deux arguments ; seule la forme
  à un argument conteneur est une primitive de collection.
- `tri` sur des textes suit la **collation française** : « école » se classe
  avant « Zoé », alors que le codepoint de « é » vient après celui de « z ».
- `indice de` sur un élément absent est une **faute dite**, non un −1 : la
  valeur sentinelle est un idiome de programmeur, pas de pédagogue.

**La tranche `v[i à j]`**, bornes incluses — comme « de 1 à 5 » fait cinq
tours. Le `à` évite la collision avec l'indexation matricielle `A[i ; j]`. Une
tranche dont la borne gauche dépasse la droite est **vide, et non fautive** :
c'est ce qui permet de conclure une fusion de deux listes triées en une ligne.

**Le `soit` d'un corps de fonction** accepte un type déclaré
(`soit r: une collection de réels = {}`) et reconnaît une valeur composée
(`soit t = tri(v)`), qu'il range en boîte locale au lieu de la forcer en
nombre.

**Le vocabulaire s'aligne sur celui des enseignants.** `liste` et `tableau`
nomment désormais le même type que `collection` ; `chaîne`, `chaîne de
caractères` et `texte` sont synonymes ; `renvoie` s'écrit aussi bien que
`retourne`. `inverse(v)` remplace `miroir(v)` : la syntaxe `inverse(...)` et la
prose « l'inverse de la matrice M » ne se confondent pas, la parenthèse les
sépare.

**`non`**, troisième connecteur logique enseigné avec `et` et `ou`, manquait.
Les conditions lisent aussi `vrai` et `faux` en toutes lettres, et un booléen
s'affiche ainsi : `contient(15 ; notes)` rend « vrai », non « 1 ».

**`insère`, `supprime`, `ajoute`** — à l'impératif, non `insertion` et
`suppression` : le nom aurait télescopé « tri par insertion », l'algorithme et
l'opération portant le même mot dans la même page. `ajoute(v ; x)` nomme enfin
l'opération la plus employée du programme, que la concaténation `v + {x}`
couvrait sans la dire.

**La préposition dit qui reçoit l'opération.** `dans notes insère(0 ; 20)` se
lit comme une phrase et nomme sans ambiguïté le conteneur, là où
`insère(notes ; 0 ; 20)` laissait deviner lequel des trois arguments le
désignait. Trois écritures coexistent, au choix de ce qui se lit le mieux : la
forme fonctionnelle, la forme prépositionnelle, et la forme directe
`notes contient(15)` pour les questions par oui ou non.

**La division euclidienne se dit comme au collège** : `quotient de 17 par 5`,
`reste de 17 par 5` — la phrase dit lequel des deux nombres est le dividende,
ce que `quotient(17 ; 5)` taisait. Les formes brèves restent admises, et la
tournure accepte un appel comme dividende : `quotient de longueur(notes) par 2`.

**`sortir`** arrête une boucle sans quitter ce qui l'entoure — c'est la
recherche qui cesse dès qu'elle a trouvé. Dans un corps de fonction comme dans
une boucle de document.

**La forme française `v contient(1)`.** Le conteneur peut précéder la
primitive et se glisse à sa place parmi les arguments : la phrase se lit à voix
haute. `contient(1 ; v)` reste admis.

**Le p-uplet.** Le programme de NSI le distingue explicitement de la liste :
longueur fixe, types pouvant différer. Il s'écrit `(entier ; entier)`, se
retourne, se délie et se lit par rang.

- `soit divise(a: entier ; b: entier): (entier ; entier) = (quotient de a par b ; reste de a par b)`
- `soit (q ; r) = divise(17 ; 5)` — la **déliaison** pose les deux noms d'un
  coup, au niveau document comme dans un corps de fonction ;
- `soit c: (entier ; texte) = (3 ; "trois")` — les membres peuvent différer, et
  `c[1]` rend le second ;
- l'arité est vérifiée : délier trois noms d'un couple est une faute dite, et
  `(1 ; 2)` n'est pas acceptable là où une liste est attendue.

Les extrema d'une série se rendent enfin en un seul parcours.

**`aléatoire(a ; b)`** tire un entier entre les deux bornes, comprises — un
xorshift sans dépendance, semé par l'horloge. Deux compilations donnent deux
tirages : c'est ce qu'une simulation attend. Sans lui, ni Monte-Carlo, ni
marche aléatoire, ni étude de fréquences.

**`continuer`** arrête le tour en cours ; la boucle poursuit. Le pendant de
`sortir`, dans un corps de fonction comme dans une boucle de document.

**Une déclaration typée accepte un appel**, y compris pour un type scalaire :
`soit x: entier = f(3)`.

**L'affectation d'une valeur composée devient cohérente.** Cinq écritures
naturelles échouaient, chacune pour une raison différente :

- `pour k dans d { … d[k] … }` — une **clé de dictionnaire peut être une
  variable**, non plus seulement un mot écrit à la main ;
- `soit f(): un dictionnaire … = {a: 1}` — l'accolade délimite ici un
  **littéral**, non un bloc d'instructions ; la distinction se fait sur la
  présence d'un mot du langage à l'intérieur ;
- `soit p: une liste d'entiers = empile({} ; 1)` — le membre droit d'une
  déclaration typée **n'est plus forcément un littéral** : un appel, une
  primitive, une concaténation conviennent ;
- `soit p = empile({} ; 1)` — une valeur composée **se pose sans que son type
  soit écrit** ; docdg reconnaît ce qu'elle est ;
- `soit v = tri(v)` — un conteneur **se réaffecte**. L'accumulateur
  `soit S = S + {k}` reste prioritaire et intact.

La pile et la file s'écrivent désormais entièrement dans le langage, en sept
lignes et sans une ligne de moteur.

**Le chapitre « texte » du programme s'écrit enfin.** La déclaration d'une
chaîne ne menait nulle part : sept manques la rendaient inerte. Ils sont
comblés ensemble.

- `m[0]` lit **une lettre**, qui est une chaîne d'un seul caractère — docdg
  n'introduit pas de type distinct, pas plus que Python. L'indice hors bornes
  compte en lettres.
- `pour c dans m` parcourt les lettres, dans un document comme dans un corps
  de fonction.
- `majuscule`, `minuscule`, `sans accents` — `majuscule("été")` rend `ÉTÉ`,
  non `ETE` : la typographie française accentue les capitales.
- `code("B")` et `caractère(97)` font le va-et-vient entre une lettre et son
  rang Unicode.
- `texte(42)` et `nombre("1,5")` convertissent, explicitement.
- Un littéral entre guillemets est lu comme chaîne partout, y compris en
  argument : `m contient("jour")`.
- Une **lecture indexée sert d'argument** : `code(m[0])`, `ajoute(r ; a[i])`.
  La concaténation `r + {a[i]}` le permettait déjà, l'appel nommé non.
- **Deux textes se comparent** dans une condition, avec la collation
  française : `si u vaut inverse(u)` reconnaît un palindrome.

César chiffre, le palindrome se reconnaît, le comptage de lettres tourne.

**La chaîne de caractères devient une valeur ordinaire** :
`soit m: chaîne de caractères = "bonjour"`. Un type scalaire n'a pas de
littéral entre accolades — sa valeur tient sur la fin de la ligne. Les
guillemets, droits ou français, délimitent sans appartenir à la valeur, ce qui
permet d'y garder espaces et signes du langage. La chaîne se mesure
(`longueur`), se découpe (`m[0 à 7]`), se joint (`+`) et se passe en argument.

**`quotient(a ; b)`** — la division euclidienne du collège. Le reste s'obtenait
déjà par `%` ; le quotient entier manquait, alors qu'il donne l'indice du
milieu dans une recherche dichotomique.

### Simplifié

**Une notion, un mot.** Plusieurs écritures s'étaient accumulées pour une même
action — chacune ajoutée de bonne foi, l'ensemble obligeant le lecteur à se
demander si elles diffèrent. Elles sont réduites :

| Retiré | Reste |
|---|---|
| `élaguer`, `compacter` | `élague`, `compacte` |
| `renvoie` | `retourne` |
| `hérite de la classe`, `qui hérite de` | `hérite de`, `qui hérite de la classe` |
| `tableau` comme type | `liste` |

`liste` et `chaîne de caractères` sont les mots qu'emploient les professeurs
d'informatique : ce sont **les seuls** du langage, y compris dans les types
composés — « une liste de chaînes de caractères ». `chaîne`, `texte`,
`collection` et `tableau` ne sont plus reconnus du tout : les garder « pour
compatibilité » aurait été garder les doublons sous un autre nom. Les
variantes sans accent (`chaine de caracteres`) restent admises parce qu'un
clavier peut manquer, non parce qu'elles nomment autre chose.

`<Saisis>une chaîne de caractères` remplace `<Saisis>un texte` : la commande
emploie le vocabulaire du langage.

**Les messages suivent le même vocabulaire** : « la liste compte 3 élément(s) »
et non « la collection », « une chaîne de caractères » et non « un texte ». Un langage qui dit `liste` et se plaint d'une
`collection` fait chercher deux notions là où il n'y en a qu'une.

**Les guillemets délimitent une chaîne de caractères partout** : au singulier,
dans une liste, et désormais **en clé de dictionnaire**, où ils restaient
collés à la valeur. C'est la distinction qui compte pour un professeur
d'informatique — le texte d'un document s'écrit nu, comme en LaTeX ; une
chaîne de caractères se cite, parce qu'elle relève de la programmation.

```
soit mots: liste de chaînes de caractères = {"chat" ; "chien"}
soit trajets: dictionnaire de chaînes de caractères et d'entiers = {"Marche": 5}
#{trajets["Marche"]}
```

### Corrigé

**Un `tant que` de document fait enfin croître un conteneur.**
`soit v = v + {k}` n'y accumulait que la valeur d'avant la boucle :
`subst_var` protège les accolades — et c'est ce qu'il faut, une accolade
délimite des données —, si bien que le tour ne pouvait rien y injecter. La
protection est levée pour les seules lignes qui font croître un conteneur ; la
prose garde ses accolades intactes.

**On ne parcourt plus une pile en silence.** `pour x dans p` ne faisait rien
sans rien dire, ce qui laissait croire la pile vide. C'est désormais une faute
dite : « on ne parcourt pas une pile : on la vide, en la dépilant ».

**Deux noms d'exemple corrigés.** `médiane_basse` devient `médiane` — le nom
composé n'avait aucune raison d'être, et la « médiane basse » n'a de sens que
pour un nombre pair de valeurs, ce qui n'était pas le cas. Sa formule emploie
désormais `quotient de longueur(t) par 2` au lieu d'un décalage écrit à la
main, qui datait d'avant l'existence de `quotient`. `remplace_tête` devient
`modifie`.

La règle est rappelée dans `algo3` : un nom de fonction tient en **un seul
mot**, le nom composé étant réservé aux mots du langage. Le trait bas ne sert
que lorsque deux mots sont vraiment nécessaires — parce que l'algorithme porte
ce nom, tel le tri par insertion.

**`élague` et `compacte`** — deux traitements distincts, que confondre serait
une erreur : le premier retire les espaces des deux bouts, celui dont on a
besoin après une saisie ; le second les retire tous, y compris à l'intérieur,
si bien que les mots se resserrent. L'impératif suit `insère`, `supprime`,
`ajoute` ; `élaguer` et `compacter` sont admis aussi, l'un et l'autre se disant
en classe.

**Un tour sauté ne laisse plus de ligne vide.** `continuer` émettait le
séparateur de fin de tour alors que le tour ne produit rien : une ligne vide
apparaissait là où il n'y a précisément rien. Le séparateur n'est plus émis que
si le tour a écrit quelque chose.

**Une primitive prépositionnelle accepte la parenthèse vide** :
`dans m compacte()`.

**`jonction` et `découpe`** — écrire une suite sur une ligne, et le chemin
inverse.

```
#{jonction(premiers(50) ; ", ")}   → 2, 3, 5, 7, 11, …
#{jonction("un code" ; " - ")}     → u - n -   - c - o - d - e
#{découpe("un code" ; " ")}        → {un ; code}
```

Une boucle qui affiche met chaque tour sur sa ligne ; l'accumulateur, lui,
laisse toujours un séparateur de trop à la fin. Il n'y a pas de raison de faire
compter l'élève.

Trois défauts ont été levés au passage, chacun visible seulement à l'usage :

- **Les guillemets gardent les espaces.** Leur contenu était rogné, si bien
  qu'un séparateur `" - "` devenait `"-"`. C'est pourtant ce à quoi ils
  servent.
- **Un point-virgule entre guillemets est une valeur, non une coupure** : le
  découpage des arguments l'avalait, et `jonction(v ; " ; ")` était illisible.
- **Un texte calculé n'est pas recalculé.** `jonction(v ; " / ")` rendait
  « 1 / 2 », que l'évaluateur reprenait pour une division : le résultat valait
  un demi. Un texte déjà calculé porte désormais une marque, ôtée à
  l'affichage — et ôtée aussi dans les conditions, où le texte est comparé et
  non montré.

**`algo4` met en œuvre les quatre piliers**, avec des exemples simples et
exécutés : un point pour les objets et leurs méthodes, un compte bancaire pour
l'encapsulation, un animal et son chien pour l'héritage, une liste d'animaux
pour le polymorphisme, une forme abstraite pour l'abstraction. Le fichier
annonçait encore la POO comme à venir. Il gagne aussi l'arbre binaire écrit
avec des objets, les graphes par liste d'adjacence, les deux parcours, et les
piles et files du langage à côté de celles écrites à la main.

Ces dernières sont renommées avec un suffixe : **une fonction qu'on écrit
masque la primitive du même nom** — c'est voulu, pour que l'élève puisse écrire
la sienne — mais cela empêcherait d'employer les deux dans un même document.
Le fichier le dit désormais.

**La source d'une boucle est vérifiée.** `pour c dans un code` faisait un
unique tour sur « un code », au lieu d'en lire les lettres : la dernière
branche traitait toute source inconnue comme une liste séparée par des
virgules. Une source qui n'est ni un nom posé, ni un littéral, ni une chaîne
entre guillemets est désormais **dite** — « une chaîne écrite sur place se met
entre guillemets ». Les formes `{…}`, `[…]`, le nom d'une boîte et le littéral
cité restent admis.

**L'affectation se passe de `soit`.** `soit` déclare ; le répéter à chaque
tour n'apprenait rien et ne se lisait pas :

```
soit somme = 0
pour k de 1 à 100 {
	somme = somme + k
}
La somme des entiers de 1 à 100 vaut #somme.
```

La condition qui rend la levée sûre tient en un mot : **le nom doit déjà
exister**. Une ligne de prose contenant un signe égal n'est donc jamais prise
pour une affectation, et un dièse à droite la signe comme prose — on écrit
`k=#k` pour afficher, jamais pour affecter. `soit` reste admis partout.

La réécriture se fait sur le texte, avant que quoi que ce soit ne mesure des
positions : rien en aval n'a eu à changer.

**Un attribut textuel s'affiche sans ses guillemets.** La forme *relisible* —
celle qui les porte — sert à faire voyager une valeur jusqu'à un appel ; à
l'affichage, c'est la forme lue qui convient. `#{c.titulaire}` rendait
« "Léa" » au lieu de « Léa ».

**Une primitive restait inerte dans la condition d'un `si` de document.**
`expand_conditions` n'avait accès ni aux conteneurs ni aux fonctions : la même
écriture fonctionnait dans un corps de fonction et pas dans le document. Les
conditions de tour d'une boucle sont désormais résolues au déroulement, ce qui
rend au passage visible un `sortir` niché dans un `si`.

**Un point-virgule d'appel coupait une cellule de tableau en deux.** `split_top`
comptait les accolades et les crochets, mais pas les parenthèses : la rangée
`[contient(2 ; v) ; #{contient(2 ; v)}]` produisait quatre cellules au lieu de
deux. Les parenthèses comptent maintenant au même titre.

**Les boucles ne tournaient pas dans un corps de fonction.** `expand_loops_avec`
et son homologue pour `tant que` balayaient toutes les lignes du document à la
recherche d'un bloc à dérouler, sans savoir qu'une ligne peut appartenir au
corps d'une fonction. La coupure tombait alors au milieu d'une déclaration,
dont l'accolade fermante restait de l'autre côté :

- avec `pour`, `parse_declaration` échouait sur le fragment tronqué et la
  fonction n'était jamais enregistrée — l'appel ressortait en « … » ;
- avec `tant que`, la boucle était extraite du corps et la fonction rendait la
  valeur qu'elle avait avant d'y entrer.

Les deux balayeurs sautent désormais par-dessus une déclaration de fonction
complète. C'est le même défaut, dans la même famille, que celui qui empêchait
autrefois une condition de fonctionner à l'intérieur d'une boucle.

Un corps de fonction accepte maintenant `pour … de … à …`, `pour … dans …`,
`tant que … faire`, `si … sinon` imbriqués, et l'écriture indexée `t[i] = x`.
Moyenne, comptage et recherche linéaire s'écrivent enfin.

**`sortir` et `continuer` agissent dans un `tant que` de document.** Les deux
mots fonctionnaient dans une boucle `pour` et dans un corps de fonction, mais
restaient sans le moindre effet dans un `tant que` ou un `faire … tant que`
écrit au niveau du document : la boucle allait jusqu'au bout, sans message.
Une recherche séquentielle — l'usage même du `tant que` — sortait donc
fausse.

Le corps d'un tour ouvre désormais ses blocs `si` **au fil des lignes**, avec
les variables telles qu'elles sont à ce point du tour, et non telles qu'elles
étaient en entrant : c'est ce qui rend visible à temps un `sortir` niché dans
un `si`. Un tour interrompu qui ne produit rien ne laisse plus de séparateur
derrière lui — la boucle coupée rend exactement le même document que la
boucle bornée.

**Le lanceur Python de Windows était ignoré.** Le moteur essayait `python3`
puis `python`, jamais `py` — que la documentation annonçait pourtant. Sur une
installation Windows ordinaire, SymPy restait donc silencieusement absent, et
les variations, dérivées et lois tombaient en mode dégradé sans que rien ne
le dise.

**Les messages d'erreur parlent d'une seule voix.** Le moteur avait deux
présentations pour la même chose : un filet rouge en marge pour les calculs,
du gras rouge pour les conteneurs. Le vocabulaire et la mise en forme sont
désormais définis en un seul endroit. Le canal des conteneurs garde la mise
en forme du langage — une instruction de conteneur rend du docdg, que le
moteur relit ensuite, et y glisser du HTML le ferait échapper.

### Interne

**Le rendu ne recopie plus l'environnement à chaque segment.** Les conteneurs
et les fonctions sont partagés derrière un compteur de références, et
l'instantané d'environnement est mutualisé entre les segments qui ne le
modifient pas. Le coût du rendu était le produit du nombre de segments par
celui des conteneurs ; il ne l'est plus. Sur mille paragraphes portant deux
cents conteneurs, le rendu passe de 383 ms à 110 ms.

**La découpe en segments ne dépend plus des lignes vides.** Une ligne vide
reste une coupure — c'est la plus lisible — mais elle n'est plus la seule :
deux lignes de prose se séparent d'elles-mêmes. Un document écrit au
kilomètre ne formait qu'un segment unique, et perdait du même coup le cache
incrémental (toute frappe recomposait tout) et le parallélisme (un segment
n'atteint jamais le seuil) : la mise en forme de l'auteur décidait de la
réactivité de l'aperçu, sans qu'il puisse le savoir. Huit cents lignes de
prose donnent maintenant huit cents segments, et une frappe en fin de
document se recompose en 0,7 ms.

*Décision de conception : la coupure fine se recolle à l'assemblage.* Un
segment était **aussi** l'unité de paragraphe — les lignes d'un même segment
se joignent par un saut de ligne. Couper ailleurs changeait donc le rendu.
Deux paragraphes que seule une coupure fine sépare sont recollés, et la
coupure n'est admise qu'entre deux lignes de prose nue, seul endroit où l'on
sache par avance ce que le rendu en fera : une image ou un cadre décide
lui-même s'il ferme le paragraphe. Le HTML des vingt-trois documents
d'exemple déterministes est identique, octet pour octet.

**Le contrôle de flux quitte `rendu.rs`.** Le fichier mêlait sur plus de
quatre mille lignes l'analyse de la source, l'exécution des boucles, les
saisies et la composition du HTML — c'est là que `sortir` avait fini par
fonctionner d'un côté et pas de l'autre, deux traitements du même mot à six
cents lignes l'un de l'autre. Les boucles, les conditions et les affectations
forment maintenant un module à part.

**Le parcours des délimiteurs est écrit une fois.** Cinq fonctions appariaient
des accolades ou coupaient au premier niveau, chacune avec ses règles :
l'une comptait les crochets, l'autre non ; l'une respectait les guillemets,
l'autre les traversait ; l'une tolérait une fermante orpheline. Ces
différences sont réelles et restent — mais elles se déclarent désormais par
un nom au lieu de se réécrire à chaque fois.

### Documentation

**Le chapitre du langage algorithmique rattrape le moteur.** Il datait de la
2.3 et ignorait tout ce qui a suivi : il gagne les piles et les files, les objets et
les quatre piliers, les arbres et les graphes, `jonction` et `découpe`,
`élague` et `compacte`, et la règle des guillemets.

**Les doubles affectations du README sont corrigées.** Il montrait encore
`soit n = n + 1` dans une boucle, là où `n = n + 1` suffit : `soit` déclare une
fois, l'affectation suit. Deux écritures pour un seul effet, c'est un doublon —
non un *shadowing*, puisque le nom est réaffecté et non ombré.

Les 154 blocs de code du README ont été exécutés : les seuls messages restants
viennent de catalogues de commandes montrées hors de tout document, où l'objet
n'est délibérément pas déclaré.

**Les liens du sommaire ne fonctionnaient pas** — ils renvoyaient tous en haut
du fichier. Les titres portent un émoji, que GitHub retire de l'ancre en
laissant un tiret : le vrai lien est `#-les-objets`, non `#les-objets`. Les
émojis à sélecteur de variante (`🛠️`) laissaient en outre un caractère
invisible qui décalait l'ancre une seconde fois. Les 34 liens internes sont
recalculés selon l'algorithme de GitHub, et aucun ne vise plus dans le vide.

**Les exemples d'algorithmique passent de quatre fichiers à trois**, alignés sur
la numérotation des autres séries — qui toutes commencent à 2. `algo1`
disparaît : son contenu relevait de l'école primaire, où docdg n'a pas d'objet.

| Fichier | Contenu |
|---|---|
| `algo2` | déclarer et initialiser, entrer et sortir, décider, répéter — y compris `sortir` et `continuer` |
| `algo3` | les conteneurs, les chaînes de caractères, et les fonctions |
| `algo4` | récursivité, algorithmes classiques, structures de données avancées |

`algo4` gagne les algorithmes que le programme demande et qu'aucun document ne
montrait : recherche linéaire, dichotomie, tri par insertion, tri par
sélection, fusion de deux listes triées.

Une observation en découle, qui vaut d'être écrite : **une saisie arrête le
document jusqu'à la réponse.** Placée au milieu d'`algo2`, elle masquait tout
ce qui suivait. Elle figure désormais en fin de document, et la règle est dite
dans le texte.

`exemples/algo4.txt` gagne une section « Recevoir et rendre un conteneur » et
perd son avertissement obsolète : la collision entre fonction mathématique et
fonction algorithmique était déjà refusée.

### Limite connue

Au **niveau du document**, la condition d'un `tant que` est évaluée avant que
les conteneurs n'existent : `tant que est vide(p) vaut faux` n'y voit pas `p`.
L'ordre du pipeline place ce déroulement avant la création des boîtes. Dans un
corps de fonction, où tout est déroulé au moment de l'appel, la même écriture
fonctionne — et c'est là qu'un algorithme s'écrit.

---

## 2.3 — la qualité du gris typographique

La composition du texte courant, au niveau de la ligne : les mots se coupent
en fin de ligne selon les motifs français, et aucune ligne ne reste seule au
bas ou au sommet d'une page.

**Le vocabulaire s'aligne sur celui des enseignants.** `liste` et `tableau`
nomment désormais le même type que `collection` ; `chaîne`, `chaîne de
caractères` et `texte` sont synonymes ; `renvoie` s'écrit aussi bien que
`retourne`. `inverse(v)` remplace `miroir(v)` : la syntaxe `inverse(...)` et la
prose « l'inverse de la matrice M » ne se confondent pas, la parenthèse les
sépare.

**`non`**, troisième connecteur logique enseigné avec `et` et `ou`, manquait.
Les conditions lisent aussi `vrai` et `faux` en toutes lettres, et un booléen
s'affiche ainsi : `contient(15 ; notes)` rend « vrai », non « 1 ».

**`insère`, `supprime`, `ajoute`** — à l'impératif, non `insertion` et
`suppression` : le nom aurait télescopé « tri par insertion », l'algorithme et
l'opération portant le même mot dans la même page. `ajoute(v ; x)` nomme enfin
l'opération la plus employée du programme, que la concaténation `v + {x}`
couvrait sans la dire.

**La préposition dit qui reçoit l'opération.** `dans notes insère(0 ; 20)` se
lit comme une phrase et nomme sans ambiguïté le conteneur, là où
`insère(notes ; 0 ; 20)` laissait deviner lequel des trois arguments le
désignait. Trois écritures coexistent, au choix de ce qui se lit le mieux : la
forme fonctionnelle, la forme prépositionnelle, et la forme directe
`notes contient(15)` pour les questions par oui ou non.

**La division euclidienne se dit comme au collège** : `quotient de 17 par 5`,
`reste de 17 par 5` — la phrase dit lequel des deux nombres est le dividende,
ce que `quotient(17 ; 5)` taisait. Les formes brèves restent admises, et la
tournure accepte un appel comme dividende : `quotient de longueur(notes) par 2`.

**`sortir`** arrête une boucle sans quitter ce qui l'entoure — c'est la
recherche qui cesse dès qu'elle a trouvé. Dans un corps de fonction comme dans
une boucle de document.

**La forme française `v contient(1)`.** Le conteneur peut précéder la
primitive et se glisse à sa place parmi les arguments : la phrase se lit à voix
haute. `contient(1 ; v)` reste admis.

**Le p-uplet.** Le programme de NSI le distingue explicitement de la liste :
longueur fixe, types pouvant différer. Il s'écrit `(entier ; entier)`, se
retourne, se délie et se lit par rang.

- `soit divise(a: entier ; b: entier): (entier ; entier) = (quotient de a par b ; reste de a par b)`
- `soit (q ; r) = divise(17 ; 5)` — la **déliaison** pose les deux noms d'un
  coup, au niveau document comme dans un corps de fonction ;
- `soit c: (entier ; texte) = (3 ; "trois")` — les membres peuvent différer, et
  `c[1]` rend le second ;
- l'arité est vérifiée : délier trois noms d'un couple est une faute dite, et
  `(1 ; 2)` n'est pas acceptable là où une liste est attendue.

Les extrema d'une série se rendent enfin en un seul parcours.

**`aléatoire(a ; b)`** tire un entier entre les deux bornes, comprises — un
xorshift sans dépendance, semé par l'horloge. Deux compilations donnent deux
tirages : c'est ce qu'une simulation attend. Sans lui, ni Monte-Carlo, ni
marche aléatoire, ni étude de fréquences.

**`continuer`** arrête le tour en cours ; la boucle poursuit. Le pendant de
`sortir`, dans un corps de fonction comme dans une boucle de document.

**Une déclaration typée accepte un appel**, y compris pour un type scalaire :
`soit x: entier = f(3)`.

**L'affectation d'une valeur composée devient cohérente.** Cinq écritures
naturelles échouaient, chacune pour une raison différente :

- `pour k dans d { … d[k] … }` — une **clé de dictionnaire peut être une
  variable**, non plus seulement un mot écrit à la main ;
- `soit f(): un dictionnaire … = {a: 1}` — l'accolade délimite ici un
  **littéral**, non un bloc d'instructions ; la distinction se fait sur la
  présence d'un mot du langage à l'intérieur ;
- `soit p: une liste d'entiers = empile({} ; 1)` — le membre droit d'une
  déclaration typée **n'est plus forcément un littéral** : un appel, une
  primitive, une concaténation conviennent ;
- `soit p = empile({} ; 1)` — une valeur composée **se pose sans que son type
  soit écrit** ; docdg reconnaît ce qu'elle est ;
- `soit v = tri(v)` — un conteneur **se réaffecte**. L'accumulateur
  `soit S = S + {k}` reste prioritaire et intact.

La pile et la file s'écrivent désormais entièrement dans le langage, en sept
lignes et sans une ligne de moteur.

**Le chapitre « texte » du programme s'écrit enfin.** La déclaration d'une
chaîne ne menait nulle part : sept manques la rendaient inerte. Ils sont
comblés ensemble.

- `m[0]` lit **une lettre**, qui est une chaîne d'un seul caractère — docdg
  n'introduit pas de type distinct, pas plus que Python. L'indice hors bornes
  compte en lettres.
- `pour c dans m` parcourt les lettres, dans un document comme dans un corps
  de fonction.
- `majuscule`, `minuscule`, `sans accents` — `majuscule("été")` rend `ÉTÉ`,
  non `ETE` : la typographie française accentue les capitales.
- `code("B")` et `caractère(97)` font le va-et-vient entre une lettre et son
  rang Unicode.
- `texte(42)` et `nombre("1,5")` convertissent, explicitement.
- Un littéral entre guillemets est lu comme chaîne partout, y compris en
  argument : `m contient("jour")`.
- Une **lecture indexée sert d'argument** : `code(m[0])`, `ajoute(r ; a[i])`.
  La concaténation `r + {a[i]}` le permettait déjà, l'appel nommé non.
- **Deux textes se comparent** dans une condition, avec la collation
  française : `si u vaut inverse(u)` reconnaît un palindrome.

César chiffre, le palindrome se reconnaît, le comptage de lettres tourne.

**La chaîne de caractères devient une valeur ordinaire** :
`soit m: chaîne de caractères = "bonjour"`. Un type scalaire n'a pas de
littéral entre accolades — sa valeur tient sur la fin de la ligne. Les
guillemets, droits ou français, délimitent sans appartenir à la valeur, ce qui
permet d'y garder espaces et signes du langage. La chaîne se mesure
(`longueur`), se découpe (`m[0 à 7]`), se joint (`+`) et se passe en argument.

**`quotient(a ; b)`** — la division euclidienne du collège. Le reste s'obtenait
déjà par `%` ; le quotient entier manquait, alors qu'il donne l'indice du
milieu dans une recherche dichotomique.

### Corrigé

**Une primitive restait inerte dans la condition d'un `si` de document.**
`expand_conditions` n'avait accès ni aux conteneurs ni aux fonctions : la même
écriture fonctionnait dans un corps de fonction et pas dans le document. Les
conditions de tour d'une boucle sont désormais résolues au déroulement, ce qui
rend au passage visible un `sortir` niché dans un `si`.

**Un point-virgule d'appel coupait une cellule de tableau en deux.** `split_top`
comptait les accolades et les crochets, mais pas les parenthèses : la rangée
`[contient(2 ; v) ; #{contient(2 ; v)}]` produisait quatre cellules au lieu de
deux. Les parenthèses comptent maintenant au même titre.

- **Une couleur de fond d'entête déteignait sur tout le tableau.** Dans
  `des entêtes en blanc sur fond bleu marine`, le mot `fond` était capté par
  la lecture du fond général : toutes les cellules prenaient la couleur
  réservée aux entêtes. Un `fond` introduit par `sur` ne qualifie plus que ce
  qui le précède — même correction pour le titre d'un cadre.
- La documentation du tableau annonçait une option `bordures` qui n'existe
  plus : un tableau porte toujours ses bordures. La ligne est retirée.
- **Un tableau ou un cadre sécable était entraîné à la page suivante par le
  bloc qui le suivait.** La règle qui garde un titre de section solidaire du
  texte qu'il annonce reconnaissait sa classe `sec` par sous-chaîne, et
  `secable` la contient : tout bloc sécable était traité en titre et emporté
  avec son voisin. La classe est désormais comparée en entier. Selon
  l'interligne et la position du bloc dans la page, le tableau se coupait
  correctement ou basculait en laissant un grand blanc — d'où une apparence
  d'imprévisibilité.

### Ajouté

**La césure française.**
- `césure: oui` (défaut) coupe les mots longs selon les motifs TeX du français
  — deux lettres au moins avant la coupure, trois après. Les blancs
  interlettres d'un texte justifié s'en trouvent régularisés.
- Les traits d'union conditionnels sont posés par le moteur, non par le
  navigateur : l'aperçu et le PDF coupent aux mêmes endroits, ce que les
  dictionnaires internes des navigateurs ne garantissaient pas.
- Sont épargnés : les mots de moins de six lettres, les mots composés, les
  sigles et les noms propres, les titres de section, les zones mathématiques,
  le code et les figures.
- `césure: non` rend le texte tel quel.

**Les veuves et les orphelines.**
- `orphelines: 2` et `veuves: 2` (défauts) fixent le nombre de lignes
  minimales laissées en bas de page et reportées en haut de la suivante.
- Un paragraphe qui déborde est désormais coupé à une frontière de ligne au
  lieu d'être reporté en bloc : moins de blancs en bas de page. La coupure ne
  tombe jamais au milieu d'un mot ni dans une formule, et la ligne qui la
  précède reste justifiée.
- Quand la contrainte est intenable, le paragraphe passe entier à la page
  suivante — le comportement d'avant.

**Les blocs sécables.**
- `avec coupure de page` était documenté depuis la 2.2 pour les cadres, mais
  n'était implémenté nulle part : la mention était sans effet. La locution
  cède la place à l'adjectif `sécable`, antonyme du `insécable` que la
  typographie française emploie depuis toujours, et la chose fonctionne
  désormais — pour les cadres comme pour les tableaux.
- Un cadre sécable se poursuit d'une page à l'autre ; son filet devient tireté
  au point de rupture, et son titre ne se répète pas.
- Un tableau sécable se poursuit de même, et sa **rangée d'entête se répète en
  tête de chaque fragment** — la règle académique du tableau long, sans rien à
  écrire pour l'obtenir. Il se coupe dès qu'une rangée tient dans la place
  restante : les règles de veuve et d'orpheline, faites pour la prose, ne
  s'appliquent pas aux rangées d'un tableau, sous peine de le voir refuser la
  coupure et laisser un grand blanc au bas de la page.
- Le défaut reste l'insécabilité : un théorème, un énoncé bref, un petit
  tableau restent d'un seul tenant. Les grilles ne se coupent pas encore.

**Un exemple pour le voir.** `exemples/publication3.txt` — « De la composition
du texte courant » — met les cinq réglages à l'épreuve : paragraphes assez
longs pour produire veuves et orphelines, mots interminables pour la césure,
formules qu'elle doit épargner, un cadre sécable de trois paragraphes, un
cadre bref insécable en contrepoint, et un tableau de vingt et une rangées.
Sa dernière section indique comment désactiver chaque réglage pour juger par
comparaison directe.

**Au formulaire.** Les trois réglages figurent au panneau **Paramétrer**, et
s'inscrivent dans le bloc `document { }` quand ils diffèrent du défaut.

**L'alinéa partout.** Une tabulation en tête de ligne creusait un alinéa au fil
du texte, mais était ignorée à l'intérieur d'un cadre, d'une grille ou d'un
bloc : la prose d'un cadre s'y composait au fer, sans retrait. L'indentation
est désormais rendue dans tous ces contextes, avec la même règle qu'ailleurs.
Dans un tableau, la tabulation reste le séparateur de colonnes.

**Trois défauts corrigés dans les conditionnelles et les boucles.**
- `si <condition> { ... }` ignorait toute variable posée par un `soit` plus
  haut dans le même segment : la condition était évaluée avant que la
  variable n'existe encore pour le moteur de rendu, silencieusement, sans
  erreur — le bloc conditionnel disparaissait purement et simplement, y
  compris sa branche `sinon`. Corrigé.
- Un `si` niché à l'intérieur d'un `pour` était évalué **avant** que la
  boucle ne soit déroulée, donc avant que sa variable n'existe : le bloc
  entier disparaissait, quelle que soit la condition. Les boucles se
  déplient désormais avant que leurs conditions internes ne soient jugées,
  et chaque tour n'ajoute son contenu au résultat que si sa condition le
  permet — un tour peut désormais ne rien produire, plutôt que de produire
  systématiquement, sans que rien n'existât auparavant pour l'exprimer.
- `appartient à [a;b]` et sa négation `n'appartient pas à [a;b]` n'étaient
  reconnus par aucune condition — seuls les comparateurs numériques
  existaient. Les deux s'ajoutent aux comparateurs existants, cohérents
  avec l'écriture déjà en usage pour les intervalles ailleurs dans le
  langage.

Ensemble, ces trois corrections rendent possible ce qui ne l'était pas :

```
<Dresse>un tableau [mc, mc, mc, mc]{
	Rang	Terme	Écart	Rapport(croissant)
	pour n de 0 à 20 {
		si (n appartient à [16;20]) {
			[#n ; #{2^(n+1) - 1} ; #{2^n} ; 2,000]
		}
	}
}
```

**Les conditions composées.** `et` et `ou` combinent désormais deux conditions
dans le même `si`, avec les parenthèses pour en préciser l'ordre — absents
jusqu'ici, seul un comparateur isolé était reconnu.

**L'accumulateur.** Une variable posée avant une boucle et réaffectée à
l'intérieur (`soit somme = somme + k`) conservait sa valeur initiale : les
affectations n'étaient lues qu'avant le déroulement des boucles, si bien que
les tours successifs restaient invisibles. Elles sont désormais relues une
fois les boucles déroulées, dans l'ordre, ce qui fait de la réaffectation un
véritable accumulateur — sommes, produits, compteurs sous condition. Un
compteur vaut sa valeur finale partout où il est relu, y compris à
l'intérieur de la boucle : afficher un total *en cours* de calcul demanderait
autre chose.

**Deux exemples pédagogiques.** `exemples/algo1.txt` introduit variables,
sortie, boucle simple, condition simple, boucle à pas, et `<Saisis>` — chaque
structure seule, sans en mêler deux. `exemples/algo2.txt` les combine : boucle
filtrante, recherche de diviseurs, filtrage par intervalle, opérateur
ternaire, conditions composées. `algo3`, à venir, portera sur les containers
— vecteurs, matrices, dictionnaires clé:valeur.

**Les conteneurs.** Trois structures de données entrent dans le langage, avec
un typage toujours écrit et le point-virgule pour unique séparateur d'éléments :

```
soit notes: une collection de décimaux = {12,5 ; 15 ; 9,5}
soit trajets: un dictionnaire de textes et d'entiers = {Marche: 5 ; Bus: 3}
soit A: une matrice 2×2 d'entiers = {{1 ; 2} ; {3 ; 4}}
```

La matrice s'écrit aussi en bloc — tabulations entre colonnes, retours à la
ligne entre rangées — et, déclarée avec `{}`, naît remplie de zéros. La
lecture s'indexe à partir de 0 (`#notes[1]`, `#A[0 ; 1]`, `#trajets[Marche]`),
l'écriture se fait sans `soit` (`notes[2] = 14`, `T[i ; j] = v`), la
croissance passe par la concaténation de singletons (`soit S = S + {k}`), la
boucle `dans` parcourt une collection, les rangées d'une matrice, ou les clés
d'un dictionnaire. Toute faute — indice hors bornes, clé absente, valeur d'un
autre type que celui déclaré, rangées inégales — est dite en rouge dans le
document, avec la ligne fautive, au lieu d'un silence. Un tableau à plusieurs
dimensions se compose : `une collection de collections d'entiers`, bâtie par
une rangée locale à la boucle et un conteneur extérieur qui accumule.
`exemples/algo3.txt` déroule l'ensemble.

**Une assertion périmée, corrigée.** Le test `l_exemple_basique3` réclamait une
phrase — « Émile est noté célibataire » — que `exemples/basique3.txt` ne produit
plus depuis que sa formulation a changé en 2.2 ; le document dit « Il est
célibataire ». L'assertion suivait le document, pas l'inverse. La suite est
désormais entièrement verte.

**Une course sur les réglages de page, corrigée.** `tabulation`, `hauteur` et
`précision` vivaient dans un verrou global au processus. Les tests s'exécutant
en parallèle dans un même processus, un document posant `précision: 3` pouvait
se faire écraser par un autre remettant les défauts — d'où des échecs qui
n'apparaissaient que sur les machines à nombreux cœurs. Les réglages sont
désormais propres à chaque fil, et explicitement transmis aux fils de rendu
parallèle. Reproduit puis vérifié à seize fils.

**Une balise porte un verbe, jamais un objet.** Les formes `<matrice>{…}` et
`<système>{…}`, documentées comme équivalentes à `<Soit>la matrice M {…}`,
contredisaient la règle : elles disparaissent du manuel. `<Soit>` déclare, ici
comme partout.

**Le point-virgule devient le séparateur universel des données.** Le
spécificateur de colonnes s'écrit désormais `[mc ; mg ; md]`, comme tout le
reste. La virgule y étant libérée, les **formes longues** deviennent
possibles — `[au centre ; en bas, à droite ; en haut, à gauche]` — là où seuls
les codes à deux lettres étaient lisibles. Les seize fichiers du corpus sont
migrés ; l'ancienne forme à virgules reste acceptée.

**Trois nettoyages avant diffusion.**
- `avec des bordures` disparaît du manuel et des exemples : l'option était
  inerte depuis longtemps, un tableau porte toujours ses bordures. Sept
  fichiers étaient concernés.
- Une boucle parcourt désormais une liste littérale entre **accolades**,
  séparée par des points-virgules — `pour f dans {chat.png ; chien.png}` —
  conformément à la règle qui réserve l'accolade aux données. Les crochets
  restent aux intervalles, `pour x dans [-2 ; 2]`, sans ambiguïté possible.
  L'ancienne forme à virgules continue de fonctionner.
- Un nom ne peut plus désigner à la fois une fonction mathématique et une
  fonction algorithmique : la collision est refusée avec un message explicite,
  au lieu de rendre l'appel indécidable.

**Les fonctions algorithmiques.** Un calcul se nomme, se type et se réutilise,
distinct de la fonction mathématique `<Soit>une fonction f(x)` que les chevrons
continuent de marquer :

```
soit addition(a: entier ; b: entier): entier = a + b
soit hypoténuse(a: réel ; b: réel): réel = {
	soit carrés = a*a + b*b
	retourne racine(carrés)
}
soit factorielle(n: entier): entier = si n vaut 0 { 1 } sinon { n * factorielle(n - 1) }
```

Le corps tient en une expression, ou entre accolades ; dès qu'il compte
plusieurs instructions, la valeur produite se désigne par `retourne` — rien
n'est implicite. La récursivité est admise, bornée à deux cents appels
imbriqués. L'appel s'écrit `#{addition(3 ; 7)}` et vaut partout où un calcul
est admis : dans le texte, dans une rangée de tableau, dans la condition d'une
boucle, dans un littéral de conteneur (`soit S = S + {carré(k)}`). Arité,
type d'argument, type de retour et corps sans `retourne` sont signalés
explicitement. `exemples/algo4.txt` déroule l'ensemble.

Les paramètres et valeurs de retour sont des nombres : ni collection ni texte
en argument pour l'instant. Rien n'interdit encore le même nom pour une
fonction mathématique et une fonction algorithmique.

**Quatre types de nombres, calqués sur les ensembles.** `entier` pour
\(\mathbb{Z}\), `décimal` pour \(\mathbb{D}\) — développement décimal fini —
`réel` pour \(\mathbb{R}\), et `complexe`, couple de deux réels noté
`(a ; b)` comme un point du plan. L'inclusion se vérifie dans les deux sens :
`{1/3}` est refusé à une collection de décimaux, accepté à une collection de
réels. Les matrices acceptent les trois premiers ; une matrice de complexes
est refusée explicitement plutôt que silencieusement mal calculée.

**Les boucles conditionnelles réparées par ricochet.** `tant que … faire {…}`
et `faire {…} tant que …`, documentés depuis longtemps, ne bouclaient pas :
faute d'accumulateur, la variable de contrôle ne pouvait pas avancer et le
texte ressortait tel quel. La correction de l'accumulateur les rétablit
toutes deux, avec leur sémantique propre — `tant que` peut ne faire aucun
tour, `faire` en fait toujours au moins un. `exemples/algo2.txt` les
illustre.

**Ce qui ne se coupe pas encore.** Les grilles restent des blocs entiers, et
les notes de bas de page appelées depuis un bloc scindé se regroupent au pied
de la page où le bloc a commencé.

## 2.2 — écrire un article, une thèse

Le chantier « publication » en entier : la page et les polices se règlent au
détail, le document long se structure (chapitres, page de titre), les renvois
et la bibliographie s'écrivent en français — et l'interface se réorganise
pour la rédaction au long cours.

### Ajouté

**Le bloc d'en-tête au complet.**
- `police:` accepte enfin un nom de police (Georgia, Latin Modern Roman…) et
  ne se confond plus avec `taille:`, qui règle seule le corps en points —
  l'ancienne clé `police: 11` réglait la taille, c'est corrigé.
- `math:` déclare la police mathématique ; la clé est stockée et exposée,
  mais non appliquée au rendu : KaTeX compose avec ses propres polices, dont
  les métriques sont indissociables de son algorithme.
- `tabulation:` règle la largeur d'une tabulation en millimètres (10 par
  défaut) ; les espaces valent le quart d'une tabulation, partout — en tête
  de ligne comme en milieu de paragraphe.
- `hauteur:` règle la hauteur d'un saut de ligne en millimètres (5 par
  défaut), y compris entre segments.
- `décalage:` règle en pourcentage l'amplitude des exposants et indices du
  texte (100 par défaut), via la variable CSS `--decalage`.
- `précision:` arrondit toutes les valeurs numériques affichées au nombre de
  décimales demandé ; `-1` (défaut) conserve le comportement historique. Les
  formes exactes (fractions, racines) ne sont pas concernées.

**La police locale, convention texecole.**
- Une suite de mots en MAJUSCULES dans une balise de style est un nom de
  police : `<TIMES NEW ROMAN gras>{très}` compose « très » en Times gras.
  La convention vaut en début de ligne, en milieu de paragraphe, et dans les
  styles nommés (`soit manuscrit = <SCHOLA italique>`).

**Le bloc `document{}` unifié.**
- Un seul bloc d'en-tête porte désormais tout : métadonnées (`titre`,
  `auteur`, `institution`, `date`) et réglages (`marges`, `police`,
  `taille`, `interligne`, `précision`…). L'ancien couple `page{}` +
  `document{}` reste accepté, dans les deux ordres — `document{}` est la
  forme recommandée.
- Le panneau Paramétrer expose toutes les options de la classe document :
  métadonnées vides par défaut, réglages avec leurs valeurs. À
  l'application, il réécrit un bloc `document{}` unique, n'inscrivant que
  les champs remplis et les réglages non par défaut.

**La structure du document long.**
- Le mot de style `chapitre` ouvre un niveau au-dessus de `section` :
  `soit h0 = <bleu nuit gras chapitre num>`. Les chapitres se numérotent
  seuls, remettent les sections à zéro et les préfixent (`2.1` = chapitre 2,
  section 1). Sans chapitre, la numérotation reste exactement celle d'avant.
- Le bloc `document{}` déclare les métadonnées — `titre`, `auteur`,
  `institution`, `date` — dans le bloc d'en-tête ; la balise `<page de titre>`
  les compose en première page, centrées, puis saute la page. Les clés
  absentes sont simplement omises ; changer une métadonnée invalide le cache.
- La table des matières connaît le niveau chapitre (entrées en gras).

**Les renvois croisés.**
- `<étiquette>{modele}` posée dans un titre ou un paragraphe mémorise la
  section courante ; `<renvoi>{modele}` s'y remplace par son numéro, lié à
  l'ancre (`1.1` sous chapitre, comme la table des matières). L'ordre est
  libre : un renvoi peut précéder son étiquette. Un renvoi sans étiquette
  s'affiche `??` en rouge, à la façon de LaTeX.
- La résolution se fait en fin de composition par marqueurs privés, comme la
  table des matières et les notes — elle traverse donc le cache incrémental
  et le rendu parallèle sans état partagé.

**La bibliographie.**
- `<Dresse>une bibliographie { [clé] Texte libre de l'entrée. }` : une entrée
  par ligne, numérotée dans l'ordre, ancrée par sa clé.
- `<cite>{clé}` s'y remplace par `[n]` lié ; `<cite>{a, b}` groupe plusieurs
  clés. La citation peut précéder la bibliographie — le cas normal, la
  bibliographie fermant le document. Clé inconnue : `??`.

**L'exemple `publication2.txt`** : page de titre, table des matières, deux chapitres
sectionnés — le squelette d'un mémoire.

**L'exemple `publication1.txt`** : un article court — titre, auteur, résumé,
mots-clés en petites capitales, notes de bas de page, tableau de mesures,
propagation d'incertitudes — qui exerce chaque réglage.

**L'interface en panneaux.**
- L'éditeur et l'aperçu sont désormais côte à côte — le code à gauche
  (40 %), la page à droite — parce qu'une page A4 portrait exige la hauteur
  de l'écran, pas sa largeur. Le bouton ⇄ bascule vers la disposition
  verticale d'origine (aperçu en haut), utile en orientation paysage.
- La poignée entre les deux volets se glisse librement (de 15 à 85 %) ;
  un double-clic rétablit le partage par défaut.
- Les boutons Code et Aperçu masquent l'un ou l'autre volet — jamais les
  deux : masquer le dernier réaffiche l'autre.
- La disposition, les proportions, les volets visibles et le zoom se
  retrouvent d'une session à l'autre (`~/.config/docdg/interface.json`,
  `%APPDATA%\docdg` sous Windows) ; un fichier corrompu retombe sans bruit
  sur les défauts.
- L'éditeur occupe enfin toute la largeur de son volet, structurellement :
  le dimensionnement est passé du `width: 100%` fragile au modèle flex.
- Les formules hors-texte ne portent plus d'ascenseur horizontal à l'écran :
  elles débordent visiblement, comme sur le papier — l'aperçu dit la vérité
  du PDF, et la hauteur ajoutée par l'ascenseur ne faussait plus la
  pagination. Aperçu masqué, le volet code occupe désormais tout l'espace,
  symétriquement à l'aperçu.

**Le vocabulaire s'aligne sur celui des enseignants.** `liste` et `tableau`
nomment désormais le même type que `collection` ; `chaîne`, `chaîne de
caractères` et `texte` sont synonymes ; `renvoie` s'écrit aussi bien que
`retourne`. `inverse(v)` remplace `miroir(v)` : la syntaxe `inverse(...)` et la
prose « l'inverse de la matrice M » ne se confondent pas, la parenthèse les
sépare.

**`non`**, troisième connecteur logique enseigné avec `et` et `ou`, manquait.
Les conditions lisent aussi `vrai` et `faux` en toutes lettres, et un booléen
s'affiche ainsi : `contient(15 ; notes)` rend « vrai », non « 1 ».

**`insère`, `supprime`, `ajoute`** — à l'impératif, non `insertion` et
`suppression` : le nom aurait télescopé « tri par insertion », l'algorithme et
l'opération portant le même mot dans la même page. `ajoute(v ; x)` nomme enfin
l'opération la plus employée du programme, que la concaténation `v + {x}`
couvrait sans la dire.

**La préposition dit qui reçoit l'opération.** `dans notes insère(0 ; 20)` se
lit comme une phrase et nomme sans ambiguïté le conteneur, là où
`insère(notes ; 0 ; 20)` laissait deviner lequel des trois arguments le
désignait. Trois écritures coexistent, au choix de ce qui se lit le mieux : la
forme fonctionnelle, la forme prépositionnelle, et la forme directe
`notes contient(15)` pour les questions par oui ou non.

**La division euclidienne se dit comme au collège** : `quotient de 17 par 5`,
`reste de 17 par 5` — la phrase dit lequel des deux nombres est le dividende,
ce que `quotient(17 ; 5)` taisait. Les formes brèves restent admises, et la
tournure accepte un appel comme dividende : `quotient de longueur(notes) par 2`.

**`sortir`** arrête une boucle sans quitter ce qui l'entoure — c'est la
recherche qui cesse dès qu'elle a trouvé. Dans un corps de fonction comme dans
une boucle de document.

**La forme française `v contient(1)`.** Le conteneur peut précéder la
primitive et se glisse à sa place parmi les arguments : la phrase se lit à voix
haute. `contient(1 ; v)` reste admis.

**Le p-uplet.** Le programme de NSI le distingue explicitement de la liste :
longueur fixe, types pouvant différer. Il s'écrit `(entier ; entier)`, se
retourne, se délie et se lit par rang.

- `soit divise(a: entier ; b: entier): (entier ; entier) = (quotient de a par b ; reste de a par b)`
- `soit (q ; r) = divise(17 ; 5)` — la **déliaison** pose les deux noms d'un
  coup, au niveau document comme dans un corps de fonction ;
- `soit c: (entier ; texte) = (3 ; "trois")` — les membres peuvent différer, et
  `c[1]` rend le second ;
- l'arité est vérifiée : délier trois noms d'un couple est une faute dite, et
  `(1 ; 2)` n'est pas acceptable là où une liste est attendue.

Les extrema d'une série se rendent enfin en un seul parcours.

**`aléatoire(a ; b)`** tire un entier entre les deux bornes, comprises — un
xorshift sans dépendance, semé par l'horloge. Deux compilations donnent deux
tirages : c'est ce qu'une simulation attend. Sans lui, ni Monte-Carlo, ni
marche aléatoire, ni étude de fréquences.

**`continuer`** arrête le tour en cours ; la boucle poursuit. Le pendant de
`sortir`, dans un corps de fonction comme dans une boucle de document.

**Une déclaration typée accepte un appel**, y compris pour un type scalaire :
`soit x: entier = f(3)`.

**L'affectation d'une valeur composée devient cohérente.** Cinq écritures
naturelles échouaient, chacune pour une raison différente :

- `pour k dans d { … d[k] … }` — une **clé de dictionnaire peut être une
  variable**, non plus seulement un mot écrit à la main ;
- `soit f(): un dictionnaire … = {a: 1}` — l'accolade délimite ici un
  **littéral**, non un bloc d'instructions ; la distinction se fait sur la
  présence d'un mot du langage à l'intérieur ;
- `soit p: une liste d'entiers = empile({} ; 1)` — le membre droit d'une
  déclaration typée **n'est plus forcément un littéral** : un appel, une
  primitive, une concaténation conviennent ;
- `soit p = empile({} ; 1)` — une valeur composée **se pose sans que son type
  soit écrit** ; docdg reconnaît ce qu'elle est ;
- `soit v = tri(v)` — un conteneur **se réaffecte**. L'accumulateur
  `soit S = S + {k}` reste prioritaire et intact.

La pile et la file s'écrivent désormais entièrement dans le langage, en sept
lignes et sans une ligne de moteur.

**Le chapitre « texte » du programme s'écrit enfin.** La déclaration d'une
chaîne ne menait nulle part : sept manques la rendaient inerte. Ils sont
comblés ensemble.

- `m[0]` lit **une lettre**, qui est une chaîne d'un seul caractère — docdg
  n'introduit pas de type distinct, pas plus que Python. L'indice hors bornes
  compte en lettres.
- `pour c dans m` parcourt les lettres, dans un document comme dans un corps
  de fonction.
- `majuscule`, `minuscule`, `sans accents` — `majuscule("été")` rend `ÉTÉ`,
  non `ETE` : la typographie française accentue les capitales.
- `code("B")` et `caractère(97)` font le va-et-vient entre une lettre et son
  rang Unicode.
- `texte(42)` et `nombre("1,5")` convertissent, explicitement.
- Un littéral entre guillemets est lu comme chaîne partout, y compris en
  argument : `m contient("jour")`.
- Une **lecture indexée sert d'argument** : `code(m[0])`, `ajoute(r ; a[i])`.
  La concaténation `r + {a[i]}` le permettait déjà, l'appel nommé non.
- **Deux textes se comparent** dans une condition, avec la collation
  française : `si u vaut inverse(u)` reconnaît un palindrome.

César chiffre, le palindrome se reconnaît, le comptage de lettres tourne.

**La chaîne de caractères devient une valeur ordinaire** :
`soit m: chaîne de caractères = "bonjour"`. Un type scalaire n'a pas de
littéral entre accolades — sa valeur tient sur la fin de la ligne. Les
guillemets, droits ou français, délimitent sans appartenir à la valeur, ce qui
permet d'y garder espaces et signes du langage. La chaîne se mesure
(`longueur`), se découpe (`m[0 à 7]`), se joint (`+`) et se passe en argument.

**`quotient(a ; b)`** — la division euclidienne du collège. Le reste s'obtenait
déjà par `%` ; le quotient entier manquait, alors qu'il donne l'indice du
milieu dans une recherche dichotomique.

### Corrigé

**Une primitive restait inerte dans la condition d'un `si` de document.**
`expand_conditions` n'avait accès ni aux conteneurs ni aux fonctions : la même
écriture fonctionnait dans un corps de fonction et pas dans le document. Les
conditions de tour d'une boucle sont désormais résolues au déroulement, ce qui
rend au passage visible un `sortir` niché dans un `si`.

**Un point-virgule d'appel coupait une cellule de tableau en deux.** `split_top`
comptait les accolades et les crochets, mais pas les parenthèses : la rangée
`[contient(2 ; v) ; #{contient(2 ; v)}]` produisait quatre cellules au lieu de
deux. Les parenthèses comptent maintenant au même titre.

- **La fenêtre ne se refermait plus après un clic dans la table des matières
  ou sur un renvoi.** La webview est créée par `with_html`, sans URL de base :
  suivre une ancre `#…` y déclenchait une navigation qui détruisait le
  contexte JavaScript, donc `window.demandeFermeture()` n'existait plus et
  `CloseRequested` restait sans effet — il fallait passer par le Dock. Les
  ancres sont désormais interceptées et remplacées par un défilement doux
  vers la cible. Par sécurité, la fenêtre se ferme aussi d'office si le
  script ne répond plus, ou à la seconde demande de fermeture en deux
  secondes : un document ne doit jamais devenir inquittable.
- Le panneau de réglages de l'application préserve désormais les clés qu'il
  n'édite pas au lieu de les effacer en réécrivant le bloc d'en-tête ; il
  expose maintenant toutes les options de la classe document.
- Les virgules décimales des masses molaires et conversions s'espacent
  correctement en KaTeX (`18{,}0` et non `18,0`).
- **Les limites, les zéros de dérivée et les branches sont mémoïsés.** Une
  fonction étudiée puis tracée faisait recalculer à SymPy les mêmes limites
  aux bords et les mêmes zéros de dérivée à chaque commande. Les treize
  sites d'appel à `limit` passent désormais par une aide mémoïsée, comme
  `zeros_dans` et `branche` — un appel répété coûte 0,01 ms au lieu de 89.
- `simplify` ne peut plus rendre une expression plus lourde qu'elle ne
  l'était : son résultat n'est retenu que s'il réduit le nombre
  d'opérations, et le ratio d'expansion est borné. Le pire cas devient
  prévisible.
- Diagnostic : `DOCDG_CAPTURE=/chemin/journal.jsonl` enregistre les requêtes
  envoyées à SymPy, en complément de `DOCDG_TRACE=1` qui les chronomètre.
- **Le ternaire ne confond plus une branche de texte avec une variable.**
  Dans `soit statut = si marié { marié } sinon { célibataire }`, le mot
  `marié` de la branche portait le nom de la saisie booléenne : il était
  évalué comme elle, et `statut` valait `1` au lieu de `marié`. Les deux
  branches s'accordent désormais en nature — si l'une est du texte, le
  résultat est du texte ; deux branches numériques restent numériques, et
  un ternaire sans `sinon` garde son comportement.

## 2.1 — la physique-chimie entre au programme

Du lycée à la licence, les commandes que réclamait une fiche de sciences
physiques : la chimie se calcule en Rust pur, sans détour par SymPy.

### Ajouté

**La chimie (module natif, aucun appel Python).**
- `<Équilibre>l'équation C3H8 + O2 -> CO2 + H2O` : équilibrage par pivot de
  Gauss exact sur entiers ; conservation des éléments et de la charge, donc
  les demi-équations redox ioniques passent (`Fe^2+ + MnO4^- + H^+ -> ...`).
  Flèche `->` ou `→`, signe `=` accepté.
- `<Calcule>la masse molaire de Fe2(SO4)3` : détail terme à terme puis total,
  table périodique embarquée (noms français, H à Pu), parenthèses imbriquées.
- `<Dresse>un tableau d'avancement pour ... avec n(CH4) = 0,5 et n(O2) = 0,8` :
  l'équation est équilibrée d'office ; états initial, en cours, final,
  réactif limitant et avancement maximal. Sans quantités, le tableau reste
  littéral en `n_0 - ax`.

**La physique.**
- `<Convertis>` étendu aux grandeurs physiques : temps, vitesses, pressions,
  énergies (dont l'électronvolt), puissances, fréquences, et températures
  affines `°C` ↔ `K`. Les conversions scolaires existantes sont inchangées.
- `<Donne>la valeur de la constante de Planck` : dix-sept constantes
  fondamentales (CODATA) en notation scientifique française.
- `<Propage>l'incertitude sur R = U/I avec u(U) = 0,05, u(I) = 0,002, ...` :
  formule des dérivées partielles puis application numérique si les valeurs
  sont fournies ; symbolique seule sinon.

**Les opérateurs de champs (licence).**
- Divergence et rotationnel d'un champ inline :
  `<Calcule>la divergence du champ F(x, y, z) = (x^2 ; xy ; z)`.
- Gradient et laplacien sur définition inline (`de f(x, y) = ...`) ; la forme
  existante sur fonction déclarée (`le gradient de psi`) reste la référence.

**Le vocabulaire s'aligne sur celui des enseignants.** `liste` et `tableau`
nomment désormais le même type que `collection` ; `chaîne`, `chaîne de
caractères` et `texte` sont synonymes ; `renvoie` s'écrit aussi bien que
`retourne`. `inverse(v)` remplace `miroir(v)` : la syntaxe `inverse(...)` et la
prose « l'inverse de la matrice M » ne se confondent pas, la parenthèse les
sépare.

**`non`**, troisième connecteur logique enseigné avec `et` et `ou`, manquait.
Les conditions lisent aussi `vrai` et `faux` en toutes lettres, et un booléen
s'affiche ainsi : `contient(15 ; notes)` rend « vrai », non « 1 ».

**`insère`, `supprime`, `ajoute`** — à l'impératif, non `insertion` et
`suppression` : le nom aurait télescopé « tri par insertion », l'algorithme et
l'opération portant le même mot dans la même page. `ajoute(v ; x)` nomme enfin
l'opération la plus employée du programme, que la concaténation `v + {x}`
couvrait sans la dire.

**La préposition dit qui reçoit l'opération.** `dans notes insère(0 ; 20)` se
lit comme une phrase et nomme sans ambiguïté le conteneur, là où
`insère(notes ; 0 ; 20)` laissait deviner lequel des trois arguments le
désignait. Trois écritures coexistent, au choix de ce qui se lit le mieux : la
forme fonctionnelle, la forme prépositionnelle, et la forme directe
`notes contient(15)` pour les questions par oui ou non.

**La division euclidienne se dit comme au collège** : `quotient de 17 par 5`,
`reste de 17 par 5` — la phrase dit lequel des deux nombres est le dividende,
ce que `quotient(17 ; 5)` taisait. Les formes brèves restent admises, et la
tournure accepte un appel comme dividende : `quotient de longueur(notes) par 2`.

**`sortir`** arrête une boucle sans quitter ce qui l'entoure — c'est la
recherche qui cesse dès qu'elle a trouvé. Dans un corps de fonction comme dans
une boucle de document.

**La forme française `v contient(1)`.** Le conteneur peut précéder la
primitive et se glisse à sa place parmi les arguments : la phrase se lit à voix
haute. `contient(1 ; v)` reste admis.

**Le p-uplet.** Le programme de NSI le distingue explicitement de la liste :
longueur fixe, types pouvant différer. Il s'écrit `(entier ; entier)`, se
retourne, se délie et se lit par rang.

- `soit divise(a: entier ; b: entier): (entier ; entier) = (quotient de a par b ; reste de a par b)`
- `soit (q ; r) = divise(17 ; 5)` — la **déliaison** pose les deux noms d'un
  coup, au niveau document comme dans un corps de fonction ;
- `soit c: (entier ; texte) = (3 ; "trois")` — les membres peuvent différer, et
  `c[1]` rend le second ;
- l'arité est vérifiée : délier trois noms d'un couple est une faute dite, et
  `(1 ; 2)` n'est pas acceptable là où une liste est attendue.

Les extrema d'une série se rendent enfin en un seul parcours.

**`aléatoire(a ; b)`** tire un entier entre les deux bornes, comprises — un
xorshift sans dépendance, semé par l'horloge. Deux compilations donnent deux
tirages : c'est ce qu'une simulation attend. Sans lui, ni Monte-Carlo, ni
marche aléatoire, ni étude de fréquences.

**`continuer`** arrête le tour en cours ; la boucle poursuit. Le pendant de
`sortir`, dans un corps de fonction comme dans une boucle de document.

**Une déclaration typée accepte un appel**, y compris pour un type scalaire :
`soit x: entier = f(3)`.

**L'affectation d'une valeur composée devient cohérente.** Cinq écritures
naturelles échouaient, chacune pour une raison différente :

- `pour k dans d { … d[k] … }` — une **clé de dictionnaire peut être une
  variable**, non plus seulement un mot écrit à la main ;
- `soit f(): un dictionnaire … = {a: 1}` — l'accolade délimite ici un
  **littéral**, non un bloc d'instructions ; la distinction se fait sur la
  présence d'un mot du langage à l'intérieur ;
- `soit p: une liste d'entiers = empile({} ; 1)` — le membre droit d'une
  déclaration typée **n'est plus forcément un littéral** : un appel, une
  primitive, une concaténation conviennent ;
- `soit p = empile({} ; 1)` — une valeur composée **se pose sans que son type
  soit écrit** ; docdg reconnaît ce qu'elle est ;
- `soit v = tri(v)` — un conteneur **se réaffecte**. L'accumulateur
  `soit S = S + {k}` reste prioritaire et intact.

La pile et la file s'écrivent désormais entièrement dans le langage, en sept
lignes et sans une ligne de moteur.

**Le chapitre « texte » du programme s'écrit enfin.** La déclaration d'une
chaîne ne menait nulle part : sept manques la rendaient inerte. Ils sont
comblés ensemble.

- `m[0]` lit **une lettre**, qui est une chaîne d'un seul caractère — docdg
  n'introduit pas de type distinct, pas plus que Python. L'indice hors bornes
  compte en lettres.
- `pour c dans m` parcourt les lettres, dans un document comme dans un corps
  de fonction.
- `majuscule`, `minuscule`, `sans accents` — `majuscule("été")` rend `ÉTÉ`,
  non `ETE` : la typographie française accentue les capitales.
- `code("B")` et `caractère(97)` font le va-et-vient entre une lettre et son
  rang Unicode.
- `texte(42)` et `nombre("1,5")` convertissent, explicitement.
- Un littéral entre guillemets est lu comme chaîne partout, y compris en
  argument : `m contient("jour")`.
- Une **lecture indexée sert d'argument** : `code(m[0])`, `ajoute(r ; a[i])`.
  La concaténation `r + {a[i]}` le permettait déjà, l'appel nommé non.
- **Deux textes se comparent** dans une condition, avec la collation
  française : `si u vaut inverse(u)` reconnaît un palindrome.

César chiffre, le palindrome se reconnaît, le comptage de lettres tourne.

**La chaîne de caractères devient une valeur ordinaire** :
`soit m: chaîne de caractères = "bonjour"`. Un type scalaire n'a pas de
littéral entre accolades — sa valeur tient sur la fin de la ligne. Les
guillemets, droits ou français, délimitent sans appartenir à la valeur, ce qui
permet d'y garder espaces et signes du langage. La chaîne se mesure
(`longueur`), se découpe (`m[0 à 7]`), se joint (`+`) et se passe en argument.

**`quotient(a ; b)`** — la division euclidienne du collège. Le reste s'obtenait
déjà par `%` ; le quotient entier manquait, alors qu'il donne l'indice du
milieu dans une recherche dichotomique.

### Corrigé

**Une primitive restait inerte dans la condition d'un `si` de document.**
`expand_conditions` n'avait accès ni aux conteneurs ni aux fonctions : la même
écriture fonctionnait dans un corps de fonction et pas dans le document. Les
conditions de tour d'une boucle sont désormais résolues au déroulement, ce qui
rend au passage visible un `sortir` niché dans un `si`.

**Un point-virgule d'appel coupait une cellule de tableau en deux.** `split_top`
comptait les accolades et les crochets, mais pas les parenthèses : la rangée
`[contient(2 ; v) ; #{contient(2 ; v)}]` produisait quatre cellules au lieu de
deux. Les parenthèses comptent maintenant au même titre.

- Le bassin SymPy se remplit entièrement dès `prechauffe()` au lieu d'un seul
  ouvrier ; un ouvrier abandonné est tué et moissonné (plus d'orphelin).
- Timeout de 20 s par requête dans l'ouvrier (`SIGALRM`, garde Windows) ;
  filtre des expressions étendu aux guillemets doubles et accents graves.
- Mémoïsation de `domaine_reel`, `ruptures_de` et `reduis` : les opérations
  qui étudient puis tracent la même fonction ne recalculent plus son domaine.
- Le rendu parallèle se déclenche dès 2 segments manquants au lieu de 4.
- Les chemins de la suite de tests suivent la nouvelle arborescence
  `exemples/` ; trace opt-in `DOCDG_TRACE=1` pour chronométrer les requêtes.

## 2.0 — le document devient vivant

Changement de nature plutôt que d'ampleur : docdg peut désormais interroger
son lecteur et se recomposer avec ses réponses, ce qu'aucun document figé
(LaTeX, Typst, PDF statique) ne permet.

### Ajouté

**Les saisies interactives.**
- La balise `<Saisis>` : cinq types (texte, entier, décimal à la virgule,
  booléen `vrai`/`faux`, caractère).
- Blocage typé : le document s'arrête à la première réponse manquante ou
  invalide ; rien de ce qui suit — texte, questions, calculs — ne s'affiche
  tant qu'elle n'est pas conforme. Message d'erreur temporaire sous le champ.
  Le champ de saisie prend automatiquement le focus.
- Cliquer sur une réponse déjà donnée (affichée en bleu) rouvre la question
  et redéroule le document à partir de là.
- Les réponses sont des valeurs comme les autres : elles s'affichent par
  `#nom`, entrent dans les calculs `#{...}`, et peuvent alimenter n'importe
  quelle description de balise (`<Trace>le solide cube, d'arête #a cm`).

**L'opérateur ternaire.**
- En bloc : `si <condition> { ... } sinon { ... }`.
- En ligne, comme valeur : `soit x = si <condition> { A } sinon { B }`,
  texte ou nombre.
- Condition nue (`si marié`, vraie si non nulle), `vaut vrai` / `vaut faux`,
  et tous les comparateurs existants (`vaut`, `moins de`, `plus de`,
  `au moins`, `au plus`, `différent de`).

**La géométrie dans l'espace**, portée par un nouveau moteur de projection
cavalière (fuyante 0,45/0,35) :
- sept solides en perspective cavalière, arêtes cachées en pointillés :
  cube, pavé droit, prisme, pyramide, cylindre, cône, sphère ;
- cinq patrons dépliés (cube, pavé, pyramide, cylindre, cône) ;
- le repère de l'espace (O ; x, y, z), gradué, avec points, segments,
  vecteurs et droites tracés, chemin de coordonnées en pointillés rouges ;
- les droites de l'espace comme objets (`<Soit>la droite d passant par ...
  et de vecteur directeur ...`), leur représentation paramétrique rédigée ;
- les positions relatives rédigées pas à pas (`<Étudie>la position
  relative ...`) : droites/droites, droite/plan, plans/plans — tous les cas
  (confondues, parallèles, sécantes, non coplanaires) conclus proprement.

**Les courbes et les coniques.**
- Courbes paramétrées et polaires (`<Trace>la courbe paramétrée ...`,
  `<Trace>la courbe polaire ...`), repère isotrope, couleurs du traceur.
- Coniques rédigées (`<Étudie>la conique d'équation ...`) : réduction
  complète (discriminant, rotation si terme croisé, centre, équation
  réduite), éléments caractéristiques (demi-axes, excentricité, foyers,
  asymptotes pour l'hyperbole, sommet/foyer/directrice pour la parabole),
  cas dégénérés reconnus, tracé avec centre et foyers marqués.

**Les fonctions de deux variables.**
- Surfaces `z = f(x, y)` en perspective cavalière, maillées et ombrées
  selon l'orientation des facettes.
- Lignes de niveau par *marching squares*, niveaux automatiques ou choisis.
- Extremums sous contrainte par multiplicateurs de Lagrange, candidats
  classés (minimum/maximum).
- Intégrales doubles et triples sur un pavé (Fubini) et sur un disque
  (passage en polaires rédigé, jacobien explicite).

**Le plan complexe et les résidus.**
- Évaluateur complexe intégré (`i`, `exp`, `ln`, `sin`, `cos`, `sqrt`,
  puissances).
- Image d'un domaine par une transformation holomorphe (`<Trace>l'image du
  carré ... par w = ...`, `<Trace>l'image du cercle ... par w = ...`).
- Résidus rédigés (`<Calcule>les résidus de ...`) : pôles, ordres,
  `Res(f, z₀)` pour chacun.

**Les groupes.**
- Tables de `ℤ/nℤ` pour l'addition et la multiplication
  (`<Dresse>la table de Z/5Z pour l'addition`).
- Générateurs avec l'indicatrice d'Euler (`<Détermine>les générateurs de
  Z/12Z`).
- Décomposition d'une permutation en cycles à supports disjoints, points
  fixes, signature, ordre (`<Décompose>la permutation (...) en cycles`).

**Les lois à densité.**
- Vérification qu'une fonction est une densité de probabilité (intégrale
  1, bornes finies ou infinies), espérance et variance rédigées
  (`<Étudie>la loi de densité ...`).
- Probabilités exactes (en erf) et approchées pour la loi normale ; tracé
  de sa densité.
- Illustration du théorème central limite : loi exacte de la somme de *n*
  dés (par convolution) superposée à sa limite normale.

**Le vocabulaire s'aligne sur celui des enseignants.** `liste` et `tableau`
nomment désormais le même type que `collection` ; `chaîne`, `chaîne de
caractères` et `texte` sont synonymes ; `renvoie` s'écrit aussi bien que
`retourne`. `inverse(v)` remplace `miroir(v)` : la syntaxe `inverse(...)` et la
prose « l'inverse de la matrice M » ne se confondent pas, la parenthèse les
sépare.

**`non`**, troisième connecteur logique enseigné avec `et` et `ou`, manquait.
Les conditions lisent aussi `vrai` et `faux` en toutes lettres, et un booléen
s'affiche ainsi : `contient(15 ; notes)` rend « vrai », non « 1 ».

**`insère`, `supprime`, `ajoute`** — à l'impératif, non `insertion` et
`suppression` : le nom aurait télescopé « tri par insertion », l'algorithme et
l'opération portant le même mot dans la même page. `ajoute(v ; x)` nomme enfin
l'opération la plus employée du programme, que la concaténation `v + {x}`
couvrait sans la dire.

**La préposition dit qui reçoit l'opération.** `dans notes insère(0 ; 20)` se
lit comme une phrase et nomme sans ambiguïté le conteneur, là où
`insère(notes ; 0 ; 20)` laissait deviner lequel des trois arguments le
désignait. Trois écritures coexistent, au choix de ce qui se lit le mieux : la
forme fonctionnelle, la forme prépositionnelle, et la forme directe
`notes contient(15)` pour les questions par oui ou non.

**La division euclidienne se dit comme au collège** : `quotient de 17 par 5`,
`reste de 17 par 5` — la phrase dit lequel des deux nombres est le dividende,
ce que `quotient(17 ; 5)` taisait. Les formes brèves restent admises, et la
tournure accepte un appel comme dividende : `quotient de longueur(notes) par 2`.

**`sortir`** arrête une boucle sans quitter ce qui l'entoure — c'est la
recherche qui cesse dès qu'elle a trouvé. Dans un corps de fonction comme dans
une boucle de document.

**La forme française `v contient(1)`.** Le conteneur peut précéder la
primitive et se glisse à sa place parmi les arguments : la phrase se lit à voix
haute. `contient(1 ; v)` reste admis.

**Le p-uplet.** Le programme de NSI le distingue explicitement de la liste :
longueur fixe, types pouvant différer. Il s'écrit `(entier ; entier)`, se
retourne, se délie et se lit par rang.

- `soit divise(a: entier ; b: entier): (entier ; entier) = (quotient de a par b ; reste de a par b)`
- `soit (q ; r) = divise(17 ; 5)` — la **déliaison** pose les deux noms d'un
  coup, au niveau document comme dans un corps de fonction ;
- `soit c: (entier ; texte) = (3 ; "trois")` — les membres peuvent différer, et
  `c[1]` rend le second ;
- l'arité est vérifiée : délier trois noms d'un couple est une faute dite, et
  `(1 ; 2)` n'est pas acceptable là où une liste est attendue.

Les extrema d'une série se rendent enfin en un seul parcours.

**`aléatoire(a ; b)`** tire un entier entre les deux bornes, comprises — un
xorshift sans dépendance, semé par l'horloge. Deux compilations donnent deux
tirages : c'est ce qu'une simulation attend. Sans lui, ni Monte-Carlo, ni
marche aléatoire, ni étude de fréquences.

**`continuer`** arrête le tour en cours ; la boucle poursuit. Le pendant de
`sortir`, dans un corps de fonction comme dans une boucle de document.

**Une déclaration typée accepte un appel**, y compris pour un type scalaire :
`soit x: entier = f(3)`.

**L'affectation d'une valeur composée devient cohérente.** Cinq écritures
naturelles échouaient, chacune pour une raison différente :

- `pour k dans d { … d[k] … }` — une **clé de dictionnaire peut être une
  variable**, non plus seulement un mot écrit à la main ;
- `soit f(): un dictionnaire … = {a: 1}` — l'accolade délimite ici un
  **littéral**, non un bloc d'instructions ; la distinction se fait sur la
  présence d'un mot du langage à l'intérieur ;
- `soit p: une liste d'entiers = empile({} ; 1)` — le membre droit d'une
  déclaration typée **n'est plus forcément un littéral** : un appel, une
  primitive, une concaténation conviennent ;
- `soit p = empile({} ; 1)` — une valeur composée **se pose sans que son type
  soit écrit** ; docdg reconnaît ce qu'elle est ;
- `soit v = tri(v)` — un conteneur **se réaffecte**. L'accumulateur
  `soit S = S + {k}` reste prioritaire et intact.

La pile et la file s'écrivent désormais entièrement dans le langage, en sept
lignes et sans une ligne de moteur.

**Le chapitre « texte » du programme s'écrit enfin.** La déclaration d'une
chaîne ne menait nulle part : sept manques la rendaient inerte. Ils sont
comblés ensemble.

- `m[0]` lit **une lettre**, qui est une chaîne d'un seul caractère — docdg
  n'introduit pas de type distinct, pas plus que Python. L'indice hors bornes
  compte en lettres.
- `pour c dans m` parcourt les lettres, dans un document comme dans un corps
  de fonction.
- `majuscule`, `minuscule`, `sans accents` — `majuscule("été")` rend `ÉTÉ`,
  non `ETE` : la typographie française accentue les capitales.
- `code("B")` et `caractère(97)` font le va-et-vient entre une lettre et son
  rang Unicode.
- `texte(42)` et `nombre("1,5")` convertissent, explicitement.
- Un littéral entre guillemets est lu comme chaîne partout, y compris en
  argument : `m contient("jour")`.
- Une **lecture indexée sert d'argument** : `code(m[0])`, `ajoute(r ; a[i])`.
  La concaténation `r + {a[i]}` le permettait déjà, l'appel nommé non.
- **Deux textes se comparent** dans une condition, avec la collation
  française : `si u vaut inverse(u)` reconnaît un palindrome.

César chiffre, le palindrome se reconnaît, le comptage de lettres tourne.

**La chaîne de caractères devient une valeur ordinaire** :
`soit m: chaîne de caractères = "bonjour"`. Un type scalaire n'a pas de
littéral entre accolades — sa valeur tient sur la fin de la ligne. Les
guillemets, droits ou français, délimitent sans appartenir à la valeur, ce qui
permet d'y garder espaces et signes du langage. La chaîne se mesure
(`longueur`), se découpe (`m[0 à 7]`), se joint (`+`) et se passe en argument.

**`quotient(a ; b)`** — la division euclidienne du collège. Le reste s'obtenait
déjà par `%` ; le quotient entier manquait, alors qu'il donne l'indice du
milieu dans une recherche dichotomique.

### Corrigé

**Une primitive restait inerte dans la condition d'un `si` de document.**
`expand_conditions` n'avait accès ni aux conteneurs ni aux fonctions : la même
écriture fonctionnait dans un corps de fonction et pas dans le document. Les
conditions de tour d'une boucle sont désormais résolues au déroulement, ce qui
rend au passage visible un `sortir` niché dans un `si`.

**Un point-virgule d'appel coupait une cellule de tableau en deux.** `split_top`
comptait les accolades et les crochets, mais pas les parenthèses : la rangée
`[contient(2 ; v) ; #{contient(2 ; v)}]` produisait quatre cellules au lieu de
deux. Les parenthèses comptent maintenant au même titre.

- `exp(x)` s'affiche désormais `e^x`, notation francophone, au lieu de
  `\exp(x)`.
- L'interpolation `#nom` replie sur le plus long préfixe de variable connu
  quand le nom lu gloutonnement n'existe pas (`Z/#nZ` avec `n` défini donne
  `Z/7Z` et non un `#nZ` littéral).
- Les cotes et mesures des solides et patrons (module espace) sont
  désormais placées à l'extérieur de la figure, parallèles au segment
  mesuré — reprise du principe déjà appliqué en géométrie plane.
- L'interpolation `#` fonctionne désormais dans la description de toute
  balise (`<Trace>`, `<Calcule>`, `<Étudie>`...), pas seulement `<Trace>`.

### Changé

- Réorganisation des exemples par domaine plutôt que par chantier : les
  nouveautés ci-dessus vivent dans les fichiers `geometrie2/3/4`,
  `analyse4`, `algebre4`, `statistiques-probabilites4`, `basique3`,
  suivant la logique déjà en place pour la 1.0.
- Suppression de `outils/`, `transpiler/examples/` et `transpiler/tests/`
  du dépôt public.

## 1.0 — première publication

Version initiale : docdg couvre le programme de mathématiques du CP aux
classes préparatoires (MPSI/MP), avec la syntaxe en prose française
imperative, la rédaction pas à pas par défaut, et l'export PDF modifiable.

### Points marquants

- Objets et actions de base : `<Soit>`, `<Trace>`, `<Affiche>`, `<Dresse>`,
  `<Calcule>`, `<Étudie>`, `<Résous>`, `<Détermine>`, `<Donne>`,
  `<Applique>`, `<Construis>`, `<Dénombre>`, `<Pose>`, `<Insère>`.
- Collège : trio Pythagore/Thalès/trigonométrie, statistiques d'une série,
  proportionnalité et pourcentages, mesures et conversions, programmes de
  calcul, transformations du plan.
- Lycée : convexité, asymptotes, équations trigonométriques, vecteurs et
  produit scalaire du plan et de l'espace, graphes et matrices
  d'adjacence, chaînes de Markov et état stable, équations diophantiennes,
  racines de l'unité, intervalle de fluctuation, inégalité de
  Bienaymé-Tchebychev.
- Supérieur (CPGE) : algèbre linéaire, réduction, polynômes, séries,
  analyse (limites, dérivées, intégrales, développements limités),
  physique-chimie (unités, conversions, Fourier, Laplace).
- Géométrie plane complète, figures avec repère orthonormé et cercle
  trigonométrique, solides en 3D de base, mode analytique.
- Statistiques : diagrammes, arbres de probabilités, droite graduée.
- Tables de Cayley pour `ℤ/nℤ` et `(ℤ/nℤ)*`.
- Mise en forme : styles en ligne, couleurs, tabulations, notes de bas de
  page, alias `soit`, structures de contrôle, calculs `#{...}`.
- Export PDF modifiable — la différence structurelle avec LaTeX et Typst.
- Publication sur CTAN aux côtés de texecole et scholatex.


### Chantier 3 — qualification des notations (12 octobre 2026)
- Ajout d'une fixture interne de 11 formules pour fractions, complémentaires, négation et quantificateurs.
- Six tests Rust de traduction et de passage dans le rendu HTML ; recette PDF explicitement distincte.
- Précision des conventions de parenthésage logique et de complémentaire dans `mathlang.txt`.
- Les 23 exemples publics regroupés restent inchangés en nombre ; `mathlang.txt` conserve ses 277 formules.

### Chantier 3 — vérification du PDF réel (12 octobre 2026)
- Recette d'un **export natif** du document étalon fractions / logique :
  `outils/recette_pdf_chantier3.py` (`preparer`, `controler`).
- Inspection du PDF réellement produit, et du HTML d'audit facultatif
  (`DOCDG_AUDIT_GEOMETRIE=1`) ; génération de PNG et mesure des boîtes
  de texte via PyMuPDF lorsqu'il est installé.
- Tests Python du contrôleur PDF et recette détaillée sous `docs/`.
- Aucun changement du moteur Rust, des 23 recueils publics, des 40 fixtures
  historiques, des 277 formules mathlang ou des 147 modèles de palette.
- Aucune conformité typographique PDF ne peut être déclarée sans examen d'un
  export réel et de ses pages.

### Chantier 3 — fractions lisibles et vitrine scientifique (12 octobre 2026)
- Synchronisation des tests Rust historiques avec la composition des fractions imbriquées.
- Sur une même ligne de comparaison, les fractions simples utilisent le même style d'affichage que les fractions imbriquées.
- Les fractions compactes isolées et celles de la réglure Seyès conservent leur présentation antérieure.
- La détection des fractions inclut désormais `\dfrac` pour leur mise en page.
- La vitrine intègre la source scientifique révisée, sans texte de remplissage en sciences de l'ingénieur.
- La recette des colonnes utilise ses propres données et reste indépendante du contenu éditorial de la vitrine.

## Chantier 4 — diagnostic natif de l'aperçu WebKit

- Profilage détaillé, sans changement du moteur de pagination, des étapes KaTeX, polices, préparation et pagination ; séparation du temps de calcul approximatif et des attentes de trame.
- Historique borné aux 40 derniers rendus et copie JSON par clic sur la durée affichée dans l'interface.
- Renforcement du contrôle de pagination pour valider les indicateurs instrumentés.

## Chantier S3 — 20 novembre 2026

Régression multiple, ACP, ANOVA, diagnostics et graphiques associés ; trois modèles de bandeau, documentation et tests de qualification.
