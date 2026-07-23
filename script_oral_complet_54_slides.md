# Script oral complet — Soutenance PercepFlow
**54 slides · version intégrale** · Touwendé Ouédraogo · Projet DriveSense — Audensiel

---

## Durée

Ce script couvre l'intégralité du deck, les 54 slides. Il fait **4 628 mots**, soit :

| Débit | Durée |
|---|---|
| 145 mots/min (soutenu) | ≈ 32 minutes |
| 130 mots/min (posé) | ≈ 36 minutes |

C'est donc **plus du double de votre cible de 15 minutes** — c'est assumé : cette version longue sert de matière première. Une fois vos images intégrées, nous couperons ensemble pour arriver à 25-28 slides et environ 2 000 mots.

Chaque slide porte une étiquette qui prépare cet arbitrage :

- `NOYAU` — porte le raisonnement, à conserver quoi qu'il arrive (35 slides, dont les 8 séparateurs de section qui défilent en 3 secondes)
- `COUPABLE` — à arbitrer selon la qualité de votre illustration (16 slides)
- `COUPABLE EN PRIORITÉ` — les premiers à sacrifier (3 slides : 18, 31, 50)

Retirer les 19 slides coupables vous amène à 35 slides. Il faudra ensuite condenser le commentaire des slides `NOYAU` les moins centraux pour atteindre les 15 minutes — c'est ce que nous ferons ensemble sur la version illustrée.

---

# SCRIPT

## Ouverture

### [Slide 1 — Titre] · `NOYAU`

Bonjour à toutes et à tous.

Je m'appelle Touwendé Ouédraogo, je suis étudiant en Master Systèmes Machines Autonomes et Réseaux Terrain à l'Université de Lille.

Je vais vous présenter le travail que j'ai mené chez Audensiel, dans le cadre du projet de recherche DriveSense, sous l'encadrement de Madame Amira Mimouna. Le sujet porte sur la fusion sélective multicapteurs pour la perception robuste en conduite autonome.

### [Slide 2 — Sommaire] · `NOYAU`

Je vais procéder en huit temps. Je poserai d'abord le contexte et la problématique, puis je situerai le travail dans l'état de l'art. Je présenterai ensuite les travaux antérieurs du projet, l'évaluation des capteurs pris isolément, puis les deux stratégies de fusion que j'ai étudiées : d'abord une approche experte, ensuite l'architecture PercepFlow. Je terminerai par les résultats, l'interface développée, et les perspectives.

---

## 1 · Contexte et problématique

### [Slide 3 — Séparateur] · `NOYAU`

Commençons par le contexte et la problématique.

### [Slide 4 — Contexte] · `NOYAU`

La perception de l'environnement est la fonction critique d'un véhicule autonome. Avant de décider, il faut voir.

Le chiffre qui structure tout le domaine : plus d'un million trois cent mille décès par an sur les routes dans le monde, dont 94 % liés à des erreurs humaines. C'est la promesse du véhicule autonome — supprimer cette part d'erreur.

Mais les accidents impliquant des véhicules autonomes, comme celui d'Uber en 2018 où une piétonne a été percutée de nuit, ou celui de Tesla en 2020 contre un camion renversé, ont tous un point commun : une défaillance de la perception. Et cette défaillance survient presque toujours dans le même contexte — les conditions dégradées. La pluie, le brouillard, la neige, la nuit, les occultations.

C'est précisément là que se situe mon travail.

### [Slide 5 — Projet DriveSense] · `NOYAU`

Ce travail s'inscrit dans DriveSense, un projet de recherche et développement mené chez Audensiel depuis 2022, et qui court jusqu'en 2027.

Il est structuré en trois axes. Le premier concerne la perception hors ligne : construire un framework de fusion multimodale sélective pour la détection d'objets. Le deuxième porte sur la perception temps réel, avec l'implémentation embarquée et l'optimisation matérielle. Le troisième vise la modélisation dynamique de la scène et la planification de trajectoire.

Je me situe sur le premier axe.

### [Slide 6 — Problématique] · `NOYAU`

Le point de départ est le suivant. Chaque capteur a un comportement qui dépend du contexte. La caméra se dégrade la nuit et sous la neige. Le radar reste robuste en toutes conditions. Le LiDAR donne une géométrie précise mais souffre du brouillard.

L'intuition naturelle serait de tout fusionner en permanence. Or c'est faux — et c'est le cœur du sujet. Quand un capteur devient bruité, l'intégrer dégrade la détection finale au lieu de l'améliorer. À l'inverse, une sélection trop restrictive supprime de l'information utile.

D'où ma question centrale : **comment concevoir une architecture capable de sélectionner dynamiquement les modalités les plus pertinentes selon la scène**, en tenant compte à la fois du contexte météorologique et de l'hétérogénéité géométrique entre radar, LiDAR et caméra ?

Formellement, on part de trois flux capteurs et on doit produire un ensemble de détections : des boîtes englobantes, avec une classe et un score de confiance.

---

## 2 · État de l'art

### [Slide 7 — Séparateur] · `NOYAU`

Voyons comment la littérature aborde ce problème.

### [Slide 8 — Stratégies de fusion] · `NOYAU`

La littérature distingue quatre familles de fusion.

La fusion précoce combine les données brutes dès l'entrée du réseau. La fusion intermédiaire extrait d'abord les caractéristiques de chaque modalité, puis les concatène avant classification. La fusion tardive laisse chaque capteur produire ses détections et ne fusionne que les boîtes finales.

Ces trois familles ont un défaut commun : elles sont **fixes**. Elles traitent tous les capteurs de la même manière, quelle que soit la scène — donc y compris quand l'un d'eux est aveugle.

La quatrième famille, la fusion adaptative, pondère ou sélectionne les modalités selon le contexte. C'est celle que j'ai retenue, parce qu'elle seule permet d'écarter un capteur dégradé au lieu de le subir.

### [Slide 9 — Travaux de référence] · `COUPABLE`

Trois travaux structurent ce domaine.

AdaFusion, en 2021, introduit une pondération adaptative entre caractéristiques visuelles et LiDAR : c'est l'idée fondatrice de pondérer les modalités selon le contexte.

HydraFusion, en 2022, va plus loin avec une fusion sélective multi-branches : sur sept branches possibles, seules k sont activées. C'est le travail de référence directe de mon projet, car il utilise le même jeu de données que moi, RADIATE.

MT-DETR, en 2023, combine caméra, LiDAR et radar avec des mécanismes de confiance, et démontre une robustesse accrue en conditions dégradées.

### [Slide 10 — Résultats HydraFusion] · `NOYAU`

Je m'arrête sur les résultats de HydraFusion, parce qu'ils ont directement orienté mes choix.

Regardez les deux lignes que j'ai mises en évidence. Fusionner **toutes** les branches donne 65,47 % de mAP. Sélectionner seulement les **trois meilleures** donne 81,31 %. Autrement dit, moins fusionner donne un meilleur résultat. C'est contre-intuitif, mais c'est exactement le fondement de l'approche sélective.

L'article établit aussi une hiérarchie entre stratégies de sélection : l'Attention Gating dépasse le Deep Gating, qui dépasse le Knowledge Gating. Il montre que k égal à 3 est optimal. Et il note que les gates retiennent la caméra moins de 10 % du temps.

Ces observations ont orienté mes choix : sélection par attention, k égal à 3, fusion Soft-NMS. Et elles m'ont donné un objectif — rendre la caméra réellement exploitable, puisque c'est la modalité que les systèmes existants écartent le plus systématiquement.

### [Slide 11 — Trois stratégies de gating] · `COUPABLE`

HydraFusion propose trois manières de sélectionner les branches.

Le Knowledge Gating repose sur une base de connaissances qui associe un contexte externe — neige, pluie, brouillard — à un profil de branches. C'est interprétable, mais dépendant de règles fixées à l'avance.

Le Deep Gating apprend la sélection à partir des cartes de caractéristiques, via des convolutions et un perceptron multicouche, mais sans mécanisme d'attention.

L'Attention Gating ajoute une couche de self-attention avant le perceptron. C'est celle que j'ai retenue pour PercepFlow.

J'ai en fait implémenté deux de ces trois stratégies — le Knowledge Gating et l'Attention Gating — précisément pour pouvoir les comparer sur mes propres données.

---

## 3 · Travaux 2023-2024

### [Slide 12 — Séparateur] · `NOYAU`

Venons-en aux travaux antérieurs du projet, sur lesquels le mien s'appuie.

### [Slide 13 — CARLA] · `COUPABLE`

Le projet ne démarre pas de zéro. En 2023, un jeu de données simulé a été généré sous CARLA, un simulateur open source de conduite autonome.

Le protocole : deux véhicules instrumentés avec caméra, LiDAR et radar, neuf conditions météorologiques, quatre configurations routières et quatre villes. Au total, 36 000 captures et 72 combinaisons d'environnement.

Un sous-ensemble de 11 851 images a été annoté sur sept classes d'objets, avec une pré-annotation automatique par Mask R-CNN suivie d'une validation manuelle via une interface développée pour l'occasion.

### [Slide 14 — WeatherCNN] · `NOYAU`

Sur ces données, un classificateur météorologique a été développé : le WeatherCNN. C'est une architecture convolutive compacte, à noyaux 9 par 9, qui prend l'image caméra en niveaux de gris, recadrée sur sa partie haute — la zone qui concentre les indices météorologiques, ciel et luminosité.

Il atteint 97,6 % de F1 sur CARLA, et a été intégré en ligne dans le simulateur pour prédire la condition en temps réel.

Point important pour la suite : ce modèle, réentraîné sur RADIATE, atteint 97 % de F1 **en seulement trois epochs de fine-tuning**. Le travail en simulation n'est donc pas perdu — il sert de préentraînement très efficace.

### [Slide 15 — Transition CARLA → RADIATE] · `NOYAU`

Pourquoi alors ne pas rester sous CARLA ?

Parce que la simulation atteint ses limites dès qu'on parle de fusion. Elle offre un contrôle total des conditions et des annotations gratuites — c'est idéal pour valider un concept comme le WeatherCNN. Mais les signaux radar et LiDAR simulés sont trop propres, trop peu réalistes. Le bruit capteur, qui est précisément ce que la fusion sélective cherche à gérer, n'y est pas représentatif.

D'où le passage à RADIATE, un jeu de données réel acquis en conditions dégradées. C'est aussi le jeu de données de HydraFusion, ce qui rend la comparaison possible.

### [Slide 16 — RADIATE] · `NOYAU`

RADIATE fournit radar, LiDAR, caméra stéréo et GPS synchronisés, sur des environnements urbains, autoroutiers et suburbains, en conditions de nuit, pluie, brouillard et neige.

Huit classes d'objets sont annotées. Et un point à retenir absolument pour la lecture des résultats : la distribution est très déséquilibrée. Les véhicules dominent largement ; piétons, vélos et motos sont rares. Cela explique en grande partie l'écart de performance que je montrerai plus loin.

### [Slide 17 — Capteurs] · `COUPABLE`

Les trois capteurs sont complémentaires par construction.

Le radar Navtech offre une robustesse météo et une représentation en vue de dessus native, mais avec une résolution limitée et des réflexions parasites.

Le LiDAR Velodyne donne une géométrie tridimensionnelle précise, mais reste sensible au brouillard, à la neige et aux occultations.

La caméra stéréo ZED apporte l'information visuelle et sémantique la plus riche, mais dépend de la luminosité et fournit une vue perspective — ce qui posera un problème géométrique majeur que j'aborderai en partie 6.

### [Slide 18 — Synchronisation] · `COUPABLE EN PRIORITÉ`

Une étape technique préalable méritait attention : la synchronisation.

Les capteurs fonctionnent à des fréquences différentes — le radar tourne à environ 4 hertz, la caméra et le LiDAR sont plus rapides. Utiliser le même numéro de frame pour les trois modalités ne garantit donc pas qu'elles décrivent le même instant physique. Dans une scène dynamique, un véhicule se déplace entre deux acquisitions.

Le SDK RADIATE résout cela en prenant le radar comme référence temporelle et en cherchant, pour chaque modalité, l'acquisition la plus proche en timestamp. Sur cet exemple, la frame radar 151 est appariée avec la frame caméra 576 et la frame LiDAR 385, avec des écarts résiduels de 260 et 289 millisecondes.

---

## 4 · Évaluation des détecteurs monomodaux

### [Slide 19 — Séparateur] · `NOYAU`

Avant de fusionner, il fallait savoir ce que vaut chaque capteur pris isolément.

### [Slide 20 — Configuration] · `NOYAU`

J'ai évalué trois détecteurs Faster R-CNN, sur environ 30 % des séquences, couvrant sept conditions distinctes.

Un point de méthode que j'assume et que je précise d'emblée : les trois détecteurs n'ont pas le même statut. Le radar utilise un ResNet-101 déjà préentraîné sur RADIATE, utilisé directement. Le LiDAR utilise un ResNet-50 que j'ai **réentraîné** dans ce travail, sur près de 33 000 images BEV générées depuis les nuages de points, avec un regroupement des huit classes originales en cinq catégories. La caméra utilise un ResNet-50 préentraîné sur COCO, sans réadaptation — ce qui introduit un décalage de domaine entre les images COCO et les scènes routières de RADIATE.

Cette hétérogénéité doit être gardée en tête pour interpréter les résultats qui suivent.

### [Slide 21 — Détecteur radar] · `COUPABLE`

Le détecteur radar prend en entrée des images cartésiennes de 1152 par 1152 pixels, avec des seuils de confiance et d'IoU fixés à 0,5.

Il obtient une précision de 53,9 %, un rappel de 53,0 %, donc un F1 de 53,5 %, et une AP50 de 36,6 %.

Ses limites sont directement liées à la nature du capteur : la résolution spatiale est grossière, donc les petits objets — piétons, vélos — sont mal séparés. Et les réflexions parasites génèrent des fausses détections sur les zones ouvertes.

### [Slide 22 — Détecteur caméra] · `COUPABLE`

La caméra présente le profil le plus contrasté selon les conditions.

Sous la pluie, elle est excellente : 70,8 % de F1. En conditions claires, 54,9 %. Mais de nuit elle tombe à 29 %, et sous la neige elle s'effondre à 9,2 % de F1, avec un rappel de seulement 5 % — autrement dit, elle ne voit quasiment plus rien.

Globalement, son rappel est élevé, presque 65 %, mais sa précision est faible, 42,6 % : elle détecte beaucoup, mais produit aussi beaucoup de fausses alarmes. Le décalage de domaine COCO explique une partie de ce comportement.

### [Slide 23 — Détecteur LiDAR] · `COUPABLE`

Le LiDAR, seul détecteur que j'ai réentraîné, obtient les performances globales les plus faibles : 23,5 % de F1 et 18,7 % de mAP.

Il est correct en conditions claires — 30,6 % de F1 — mais se dégrade fortement sous la pluie et la neige, où la mAP chute à 6,7 % puis 3 %.

Deux explications : l'entraînement est resté limité, et la représentation en vue de dessus perd une partie de l'information verticale, ce qui pénalise particulièrement les classes rares.

### [Slide 24 — Synthèse] · `NOYAU`

Voici la synthèse de cette évaluation, et c'est elle qui justifie toute la suite.

Le radar obtient le meilleur F1 global, 53,5 %, et reste stable en conditions dégradées — brouillard, nuit, carrefour. La caméra domine sous la pluie et en conditions claires. Le LiDAR garde un intérêt sur les scènes structurées, en ville et aux carrefours.

Le constat est net : **aucune modalité n'est supérieure en toutes circonstances**. Une fusion fixe subirait donc systématiquement le capteur défaillant du moment.

Il faut sélectionner. Restait à déterminer comment — et j'ai étudié deux stratégies, que je vais maintenant présenter dans l'ordre où je les ai développées.

---

## 5 · Knowledge Based Gating

### [Slide 25 — Séparateur] · `NOYAU`

Première stratégie : une sélection guidée par des règles expertes.

### [Slide 26 — Architecture] · `NOYAU`

Le principe enchaîne deux composants.

Le WeatherCNN prend l'image caméra et prédit une condition parmi cinq : brouillard, nuit, normal, pluie ou neige. Cette condition active ensuite un profil de fusion défini par des règles expertes. Les branches du profil sont exécutées, et leurs détections fusionnées dans le repère radar cartésien.

L'atout majeur de cette approche est sa transparence : à chaque instant, on sait quelle condition a été détectée et pourquoi telle branche est active. C'est précieux pour le débogage et pour l'analyse de sûreté.

### [Slide 27 — Knowledge base] · `NOYAU`

Voici la table de règles. Pour chaque contexte, chaque branche reçoit un poids entre 0 — branche inadaptée — et 1 — branche optimale.

La logique se lit facilement, et elle est double.

Logique météorologique d'abord : en brouillard et en neige, le radar est à 1,0 et la caméra à 0,3. De nuit et sous la pluie, c'est la combinaison radar plus LiDAR qui atteint 1,0.

Logique environnementale ensuite : en ville, aux carrefours et sur autoroute, ce sont les branches caméra qui sont privilégiées — caméra plus LiDAR à 1,0. Parce que dans ces contextes, c'est la texture visuelle qui apporte l'information sémantique, et le radar est peu informatif en milieu urbain dense.

### [Slide 28 — Fiabilité WeatherCNN] · `COUPABLE`

La fiabilité de cette chaîne repose entièrement sur le classificateur météo. Il atteint 97 % d'accuracy et 97 % de F1 macro.

Les classes visuellement distinctives sont presque parfaitement reconnues : neige à 100 %, brouillard et nuit à 99 %. La classe « normal » est la plus difficile, à 94 %, ce qui est logique puisqu'elle regroupe ville, autoroute, carrefour et rural — des contextes visuellement très hétérogènes.

Et je le redis parce que c'est un résultat intéressant : ces 97 % sont atteints en trois epochs seulement, grâce au préentraînement sur CARLA.

### [Slide 29 — Résultats quantitatifs] · `NOYAU`

Les résultats sont contrastés, et c'est ce contraste qui est instructif.

Le F1 progresse nettement : 31,2 %, contre 22,7 % pour le meilleur capteur seul. La fusion récupère donc effectivement des objets que chaque modalité manquait isolément — le rappel monte à 34,7 %.

Mais la mAP reste à 14,79 %, **en dessous du radar seul** qui est à 20,2 %. Autrement dit : on détecte plus d'objets, mais on les localise moins bien.

### [Slide 30 — Analyse qualitative] · `COUPABLE`

Un exemple concret sur la scène city_3_0, en conditions normales, avec une confiance de 0,99 sur la prédiction météo.

À gauche, la caméra seule produit neuf détections, mais avec de nombreux faux positifs — des bus et des camions qui n'existent pas. Au centre, la fusion BEV radar plus LiDAR ne retient que cinq boîtes, géométriquement précises. À droite, la projection finale vers la vue caméra n'affiche que deux objets, un van à 0,93 et une voiture à 0,95.

Pourquoi seulement deux ? Parce que trois des cinq objets sont physiquement situés derrière la caméra. La fusion en vue de dessus voit à 360 degrés, alors que la caméra a un champ limité. C'est une illustration directe de l'intérêt de travailler en BEV.

### [Slide 31 — Autres conditions] · `COUPABLE EN PRIORITÉ`

Le même comportement s'observe sur d'autres conditions — ici la pluie, avec une confiance de prédiction plus basse, 0,74, ce qui est cohérent avec l'ambiguïté visuelle d'une scène pluvieuse.

Ces captures montrent la sortie du terminal : la condition prédite, les poids attribués à chaque branche, et le Top-3 finalement retenu.

### [Slide 32 — Limites] · `NOYAU`

Quatre limites expliquent le plafond de cette approche.

D'abord, les règles sont figées a priori. Une scène ambiguë, ou un contexte non prévu par la table, ne trouve pas de règle adaptée.

Ensuite — et c'est la limite la plus problématique — la condition météo est prédite **depuis l'image caméra**. C'est-à-dire depuis la modalité la plus fragile, précisément au moment où les conditions se dégradent. Le système dépend donc du capteur qu'il cherche à compenser.

Troisièmement, la granularité est grossière : une seule condition pour toute la scène, alors que la fiabilité d'un capteur varie aussi selon la géométrie et le contenu local.

Enfin, la mAP reste limitée à 14,79 %.

C'est de ces limites qu'est née la seconde approche.

---

## 6 · PercepFlow

### [Slide 33 — Séparateur] · `NOYAU`

J'en viens à ma contribution principale : PercepFlow.

### [Slide 34 — Verrou géométrique] · `NOYAU`

Premier verrou à lever : la géométrie.

Le radar et le LiDAR produisent une vue de dessus, où chaque pixel correspond à une position réelle, en mètres. La caméra produit une vue perspective, où chaque pixel encode une direction de vue, sans profondeur associée.

Si on concatène les cartes de caractéristiques, on obtient un vecteur où les premiers canaux décrivent des positions métriques et les suivants des directions de vue. Le réseau d'attention ne peut pas apprendre de correspondance spatiale cohérente sur une entrée aussi hétérogène.

La conséquence est directe et grave : sans mise en cohérence géométrique, la caméra doit être **exclue du module de gating**. Elle ne pourrait rejoindre le pipeline qu'au niveau de la fusion des détections, sans jamais être pondérée selon le contexte. On perdrait tout l'intérêt de l'approche.

### [Slide 35 — LSS] · `NOYAU`

La solution retenue est Lift, Splat, Shoot.

C'est un module PyTorch entraînable de bout en bout, qui ne fait aucune hypothèse géométrique fixe : il prédit lui-même à quelle profondeur se trouve chaque pixel.

Trois étapes. Le Lift : un extracteur ResNet-18 produit une carte de caractéristiques, et une tête dédiée estime pour chaque pixel une distribution de profondeur sur 24 intervalles logarithmiques entre 2 et 52 mètres. Le Splat : le produit externe entre caractéristiques et profondeurs donne un volume tridimensionnel, projeté dans la grille BEV. Le Shoot : cette carte alimente un Faster R-CNN identique à celui des branches radar et LiDAR.

J'avais testé l'alternative classique, l'IPM, une transformation homographique. Mais elle suppose que le sol est plan : elle écrase les objets verticaux — voitures, piétons — en artefacts étalés, et ne couvre que 25 % de l'image. LSS, lui, apprend la profondeur au lieu de la supposer.

### [Slide 36 — Architecture] · `NOYAU`

Voici l'architecture complète.

Trois stems ResNet-18, préentraînés sur ImageNet, extraient les caractéristiques de chaque modalité — la caméra passant désormais par LSS, ce qui rend l'entrée du gating parfaitement homogène.

Sept branches Faster R-CNN correspondent à chaque modalité seule et à chacune de leurs combinaisons : radar, caméra, LiDAR, les trois paires, et la branche « all » qui utilise les trois capteurs.

Le module d'attention attribue un score à chaque branche, les trois meilleures sont activées, et leurs détections sont fusionnées par Soft-NMS.

La différence fondamentale avec l'approche précédente : **aucune règle météo n'est écrite nulle part**. Le réseau apprend seul, à partir des caractéristiques capteurs, quelles branches privilégier.

### [Slide 37 — Module d'Attention Gating] · `COUPABLE`

Voici le détail du module de sélection.

Il prend en entrée la concaténation des trois stems, passe par une succession de convolutions avec normalisation par batch, et surtout — c'est la contribution principale — par une couche de **self-attention spatiale** : chaque position de la carte de caractéristiques pondère toutes les autres selon leur pertinence contextuelle. C'est ce mécanisme qui distingue l'Attention Gating du Deep Gating.

Un pooling adaptatif et une couche linéaire produisent finalement les sept scores.

Côté fusion, j'utilise Soft-NMS avec un sigma de 0,5 et un seuil d'IoU de 0,3. L'intérêt du Soft-NMS est que les boîtes proches voient leur score **réduit** plutôt que supprimé, ce qui préserve les détections légitimes dans les scènes denses — typiquement un carrefour encombré.

### [Slide 38 — Entraînement] · `NOYAU`

L'entraînement se fait en trois temps, et cet ordre n'est pas anodin.

Phase A.1, 20 epochs : seules les branches radar, LiDAR et radar-LiDAR apprennent. Les branches caméra restent inactives, le gating est gelé.

Phase A.2, 40 epochs : les quatre branches caméra sont ajoutées, entraînées from scratch via LSS. Le gating reste gelé.

Phase B, 20 epochs : toutes les branches sont figées, et seuls les stems et le module d'attention reçoivent un gradient.

C'est du curriculum learning. Les branches radar et LiDAR ont 20 epochs d'avance : pendant que les branches caméra convergent, elles servent de référence stable. Sans cela, le module de sélection apprendrait à partir de branches encore immatures — et c'est exactement ce qui rendait le système instable l'année précédente.

Côté données : 31 scènes en entraînement, environ 4 350 frames, 7 scènes en validation, et les scènes de test ne sont jamais chargées pendant l'apprentissage.

### [Slide 39 — Phase A par branche] · `COUPABLE`

À l'issue de la phase A, j'ai évalué chaque branche isolément. Ce diagnostic est instructif.

Les branches multimodales dominent nettement : « all » à 0,215 de mAP, radar-LiDAR à 0,201, caméra-radar à 0,200.

Mais regardez la dernière ligne : la branche **caméra seule** est à 0,035. C'est très faible. Le module LSS demande manifestement davantage d'epochs pour converger — c'est ma principale limite identifiée.

En revanche, caméra-radar atteint 0,200 : la caméra apporte donc bien de l'information, mais uniquement une fois associée à une autre modalité.

Ce déséquilibre entre branches justifie précisément la sélection : il ne faut surtout pas leur donner le même poids.

### [Slide 40 — Phase B] · `COUPABLE`

Voici le suivi de l'apprentissage du gate. Le meilleur point de contrôle est atteint à l'epoch 6.

Ce qui est intéressant, c'est le comportement appris. Le module sélectionne systématiquement radar et radar-LiDAR comme branches dominantes, avec caméra-radar ou LiDAR en troisième position selon le contexte. Et la branche caméra seule n'est **jamais** retenue — ce qui est parfaitement cohérent avec ses faibles métriques de la phase A.

Le réseau a donc appris seul ce que la table experte encodait manuellement. Et ce comportement rejoint celui observé dans l'article HydraFusion, où les gates sélectionnent la caméra moins de 10 % du temps.

### [Slide 41 — Résultats globaux] · `NOYAU`

Voici les résultats finaux.

PercepFlow atteint 36,02 % de mAP et 60,3 % de F1, avec une précision de 57,8 % et un rappel de 63,1 %.

Face au meilleur capteur seul, le radar à 20,2 %, la mAP est multipliée par 1,8. Face à l'approche experte, à 14,8 %, elle est multipliée par 2,4.

Et pour situer par rapport à l'historique du projet : le prototype de 2024 plafonnait autour de 13 % de mAP, de façon instable. Le système est aujourd'hui stabilisé et sa performance triplée.

### [Slide 42 — Ablation k] · `COUPABLE`

L'ablation confirme le choix de k égal à 3. On passe de 33,24 % de mAP avec une seule branche à 36,02 % avec trois.

Le détail est instructif : le gain est intégralement porté par les classes véhicules, avec 5,6 points de mAP supplémentaires. Les classes rares, elles, restent totalement insensibles au nombre de branches — leur limite n'est pas la fusion, elle est ailleurs, dans le déséquilibre des données.

### [Slide 43 — Résultats par classe] · `NOYAU`

Ce point se confirme dans le détail par classe.

Les véhicules sont bien détectés : voiture à 56 %, camion à 56 %, van à 52 %, bus à 47 %. Moyenne : 52,96 %.

Les classes rares décrochent : groupe de piétons à 29 %, piéton à 25 %, moto à 13 %, vélo à 9 %. Moyenne : 19,09 %.

Trois raisons à cela. Ces classes ont peu d'exemples d'apprentissage. Elles occupent une surface très réduite en représentation vue de dessus — un piéton fait quelques pixels. Et leur visibilité se dégrade encore en conditions difficiles.

Quant au comportement du gate, il privilégie les branches multimodales, avec la branche radar seule qui remonte dans les conditions les plus dégradées — ce qui correspond exactement au rôle attendu de cette modalité.

### [Slide 44 — Qualitatif brouillard] · `NOYAU`

Un exemple concret, en brouillard dense.

Le gate sélectionne radar-LiDAR, radar et caméra-radar — trois branches toutes dominées par le radar. La voiture est détectée avec un score de 0,99, alors que l'image caméra est presque entièrement blanche et que le LiDAR renvoie un nuage de points quasiment vide.

J'insiste sur ce point : ce comportement n'a été codé nulle part. Il n'y a aucune règle disant « en cas de brouillard, privilégier le radar ». Le réseau l'a appris seul, à partir des caractéristiques capteurs.

### [Slide 45 — Qualitatif conditions normales] · `COUPABLE`

Deux autres scènes pour montrer l'adaptation du gate.

Sur un carrefour en conditions normales, six détections pour quatre vérités terrain, avec des scores élevés sur les trois branches sélectionnées. Sur une scène urbaine dense, 18 détections pour 17 vérités terrain.

Ce qui change, c'est la troisième branche. Le socle radar et radar-LiDAR reste constant, mais le gate choisit caméra-radar quand la visibilité le permet, et LiDAR en scène urbaine dense où la précision géométrique prime.

### [Slide 46 — Comparaison avec l'article] · `COUPABLE`

Par rapport à HydraFusion, je reprends l'architecture générale, le type de gate, les sept branches, k égal à 3, la fusion Soft-NMS et le jeu de données.

La différence porte sur la caméra. L'article projette les détections radar et LiDAR vers la perspective caméra — et ses auteurs qualifient eux-mêmes cette approximation de fragile, parce qu'elle dépend de la calibration et de l'élévation de la route. Je fais l'inverse : je projette la caméra vers le BEV. Toutes les branches travaillent alors dans un espace géométriquement cohérent.

Et mes observations rejoignent les leurs sur quatre points : mon gate sélectionne rarement la branche « all », radar-LiDAR domine systématiquement, les branches caméra seules ne sont jamais retenues, et l'Attention Gating surpasse largement le Knowledge Gating.

### [Slide 47 — Comparaison des deux stratégies] · `NOYAU`

En comparant mes deux approches.

Le Knowledge Based Gating reste interprétable et prévisible, ce qui est utile pour le débogage — mais il dépend de la caméra pour prédire la météo, et plafonne à 14,79 % de mAP.

PercepFlow apprend la sélection depuis les caractéristiques capteurs, s'adapte aux situations ambiguës non prévues, et atteint 36,02 %.

La piste la plus prometteuse serait de les combiner : utiliser le contexte météorologique prédit comme information auxiliaire pour guider ou régulariser l'attention. On conserverait l'adaptabilité de la sélection apprise tout en retrouvant l'interprétabilité des règles expertes.

---

## 7 · Interface

### [Slide 48 — Séparateur] · `COUPABLE`

Un mot enfin sur l'outil que j'ai développé pour valoriser et analyser ce travail.

### [Slide 49 — Interface] · `NOYAU`

J'ai développé une interface de visualisation : un backend en Python Flask, un frontend en HTML, CSS et JavaScript.

Elle affiche les trois flux capteurs, les détections par capteur et après fusion, et surtout les scores du gate en temps réel avec les branches actives. On peut régler le seuil de confiance et naviguer image par image.

C'est ce qui m'a permis de diagnostiquer le comportement du modèle — et pas seulement de constater ses métriques. Quand le gate fait un choix surprenant, je peux remonter à la scène exacte et comprendre pourquoi.

### [Slide 50 — Exemples d'analyse] · `COUPABLE EN PRIORITÉ`

Voici quelques captures illustrant l'analyse sur différentes conditions : une scène claire, une scène pluvieuse, une scène enneigée.

Le panneau des scores de branches en bas permet de voir directement quelles branches ont été retenues et avec quelle marge. Le panneau d'état des capteurs, à gauche, indique la qualité du signal de chaque modalité.

---

## 8 · Conclusion et perspectives

### [Slide 51 — Séparateur] · `NOYAU`

Pour conclure.

### [Slide 52 — Conclusion] · `NOYAU`

J'ai proposé PercepFlow, une architecture de fusion sélective multicapteurs fondée sur un mécanisme d'attention, opérant intégralement dans un espace vue de dessus commun grâce à l'intégration de la caméra par Lift, Splat, Shoot.

Elle atteint 36 % de mAP et 60,3 % de F1 sur RADIATE, et surpasse nettement chaque modalité isolée ainsi que l'approche experte par règles.

Les classes véhicules sont bien détectées, à près de 53 %. Les classes rares restent limitées, à 19 %, ce qui est cohérent avec le déséquilibre des annotations.

Pour le projet DriveSense, la contribution est claire : le système sélectif prototypé en 2024, alors instable autour de 13 % de mAP, est aujourd'hui stabilisé, complété par une branche caméra géométriquement cohérente, et évalué à grande échelle. Et une interface rend désormais son comportement observable.

### [Slide 53 — Perspectives] · `NOYAU`

Cinq perspectives.

Poursuivre l'entraînement de la branche caméra via LSS, qui reste la plus faible et demande davantage d'epochs — c'est la priorité.

Traiter le déséquilibre des classes rares par des stratégies d'équilibrage et de sur-représentation.

Combiner le contexte météorologique du Knowledge Based Gating avec la sélection apprise, pour allier adaptabilité et interprétabilité.

Approfondir l'étude du paramètre k, sous l'angle du compromis entre performance, robustesse et coût de calcul.

Et enfin préparer le passage vers la perception temps réel, qui constitue le deuxième axe du projet DriveSense.

### [Slide 54 — Merci] · `NOYAU`

Je vous remercie de votre attention et je suis à votre disposition pour vos questions.

---

# Questions probables du jury

**« Pourquoi la caméra reste-t-elle si faible ? »**
La branche caméra seule atteint 0,035 de mAP en phase A. Deux raisons : LSS est entraîné from scratch sur 40 epochs seulement, ce qui est peu pour apprendre une distribution de profondeur ; et la supervision de profondeur est indirecte. C'est ma première perspective. À noter que caméra-radar atteint 0,200 : la caméra apporte donc bien de l'information une fois associée au radar.

**« Pourquoi ne pas comparer directement vos 36 % aux 81 % de HydraFusion ? »**
Les protocoles diffèrent : sous-ensembles de séquences, mapping de classes, seuils d'évaluation. Une comparaison chiffrée directe serait trompeuse. Ce que je compare, ce sont les tendances — hiérarchie des branches, valeur optimale de k, comportement du gate vis-à-vis de la caméra — et sur ces trois points, mes résultats convergent avec l'article.

**« Le Knowledge Gate est-il inutile ? »**
Non. Il reste interprétable et prévisible, ce qui est précieux pour le débogage et pour l'analyse de sûreté — un point important dans un contexte automobile. Ma perspective n'est pas de l'abandonner mais de l'hybrider avec l'attention.

**« Pourquoi geler les branches en phase B ? »**
Si branches et gate apprennent simultanément, le gate optimise sa sélection sur des branches qui changent encore — la sélection devient instable. C'est exactement ce qui bloquait le système en 2024 à 13 % de mAP.

**« Comment gérez-vous le coût de calcul ? »**
k égal à 3 signifie que 3 branches sur 7 sont exécutées à chaque inférence, soit environ 43 % du coût d'une fusion complète — pour un meilleur résultat. Le chiffrage précis en latence embarquée relève du deuxième axe de DriveSense.

**« Pourquoi le LiDAR est-il si faible comparé à la littérature ? »**
Le réentraînement est resté limité, et la représentation en vue de dessus que j'utilise perd de l'information verticale. C'est une piste d'amélioration identifiée.

**« Votre évaluation porte sur 40 % des séquences — est-ce représentatif ? »**
Les séquences retenues couvrent les sept conditions du jeu de données, donc la diversité est préservée. Certaines séquences ont été exclues pour des raisons de volume de calcul. Une évaluation exhaustive fait partie des travaux à poursuivre.

---

# Aide-mémoire — chiffres à ne pas confondre

| Chiffre | Signification |
|---|---|
| **36,02 %** | mAP finale de PercepFlow |
| **60,3 %** | F1 final de PercepFlow |
| **14,79 %** | mAP du Knowledge Based Gating |
| **13 %** | mAP du prototype 2024 (instable) |
| **81,31 %** | mAP de HydraFusion dans l'article (protocole différent) |
| **53,5 %** | F1 du radar seul (meilleur monomodal) |
| **97 %** | F1 du WeatherCNN sur RADIATE |
| **97,6 %** | F1 du WeatherCNN sur CARLA |
| **52,96 % / 19,09 %** | mAP véhicules / classes rares |
| **0,035 / 0,200** | mAP branche caméra seule / caméra-radar (phase A) |
| **k = 3** | branches activées sur 7 |
| **20 / 40 / 20** | epochs des phases A.1, A.2 et B |
| **11 312** | images annotées de l'évaluation finale |

---

# Pour l'étape suivante

Quand vous m'enverrez le deck complété, on procédera ainsi :

1. Les slides marqués `COUPABLE EN PRIORITÉ` (18, 31, 48, 50) partent en premier — environ 2 minutes gagnées.
2. Les slides `COUPABLE` sont arbitrés au cas par cas selon la qualité de vos illustrations : un slide avec une figure parlante mérite d'être gardé, un slide dont l'image est faible se résume à l'oral.
3. Les slides `NOYAU` restent — ils portent le raisonnement et sans eux, l'argumentation ne tient plus.

Objectif final : **25 à 28 slides** pour tenir en 15 minutes.
