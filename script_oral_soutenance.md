# Script oral — Soutenance PercepFlow
**Durée cible : 15 minutes** · Touwendé Ouédraogo · Projet DriveSense — Audensiel

---

## Avertissement sur le format

Le deck complet compte 54 slides. En 15 minutes, il est impossible de tous les présenter. Ce script s'appuie sur une **sélection de 25 slides**. Les autres restent dans le fichier et deviennent vos **annexes** : vous les gardez sous la main pour répondre aux questions du jury.

**Slides à présenter :** 1, 2, 4, 5, 6, 8, 10, 13, 14, 15, 16, 20, 24, 26, 27, 29, 32, 35, 36, 38, 41, 42, 44, 46, 49, 52, 53, 54
*(les slides séparateurs de section — 3, 7, 12, 19, 25, 33, 48, 51 — défilent en 2-3 secondes, sans commentaire particulier au-delà de l'annonce de section)*

**Slides à basculer en annexes :** 9, 11, 17, 18, 21, 22, 23, 28, 30, 31, 34, 37, 39, 40, 43, 45, 47, 50

---

## Rythme

Le texte ci-dessous fait **1 989 mots**, soit :

| Débit | Durée |
|---|---|
| 145 mots/min (soutenu) | 13 min 40 |
| 130 mots/min (posé) | 15 min 20 |

La marge est volontaire : on parle plus lentement le jour J, et il faut compter les transitions entre slides.

**Conseil :** chronométrez-vous deux fois à voix haute. Si vous dépassez, coupez dans cet ordre — d'abord les slides 13 et 14 (CARLA et WeatherCNN, résumables en deux phrases), puis le slide 42 (ablation k), puis le slide 46 (comparaison avec l'article). Ces trois coupes vous font gagner près de deux minutes sans casser le fil du raisonnement.

---

# SCRIPT

## Ouverture — 40 s

### [Slide 1 — Titre]

Bonjour à toutes et à tous.

Je m'appelle Touwendé Ouédraogo, je suis étudiant en Master Systèmes Machines Autonomes et Réseaux Terrain à l'Université de Lille.

Je vais vous présenter le travail que j'ai mené chez Audensiel, dans le cadre du projet de recherche DriveSense, sous l'encadrement de Madame Amira Mimouna. Le sujet porte sur la fusion sélective multicapteurs pour la perception robuste en conduite autonome.

### [Slide 2 — Sommaire]

Je poserai d'abord le contexte et la problématique, puis je situerai le travail dans l'état de l'art. Je présenterai ensuite les travaux antérieurs, l'évaluation des capteurs pris isolément, puis les deux stratégies de fusion étudiées : une approche experte, puis l'architecture PercepFlow. Je terminerai par les résultats et les perspectives.

---

## 1 · Contexte et problématique — 2 min

### [Slide 4 — Contexte]

La perception de l'environnement est la fonction critique d'un véhicule autonome. Avant de décider, il faut voir.

Le chiffre qui structure le domaine : plus d'un million trois cent mille décès par an sur les routes, dont 94 % liés à des erreurs humaines. C'est la promesse du véhicule autonome — supprimer cette part d'erreur.

Mais les accidents impliquant des véhicules autonomes, comme celui d'Uber en 2018, ont tous un point commun : une défaillance de la perception, survenant presque toujours dans le même contexte — les conditions dégradées. Pluie, brouillard, neige, nuit.

C'est précisément là que se situe mon travail.

### [Slide 5 — Projet DriveSense]

Ce travail s'inscrit dans DriveSense, un projet de R&D mené chez Audensiel depuis 2022, structuré en trois axes : la perception hors ligne, la perception temps réel, et la modélisation de la scène pour la planification.

Je me situe sur le premier axe : construire un framework de fusion multimodale sélective pour la détection d'objets.

### [Slide 6 — Problématique]

Le point de départ est le suivant. Chaque capteur a un comportement qui dépend du contexte. La caméra se dégrade la nuit et sous la neige. Le radar reste robuste en toutes conditions. Le LiDAR donne une géométrie précise mais souffre du brouillard.

L'intuition naturelle serait de tout fusionner en permanence. Or c'est faux — et c'est le cœur du sujet. Quand un capteur devient bruité, l'intégrer dégrade la détection finale au lieu de l'améliorer. À l'inverse, une sélection trop restrictive supprime de l'information utile.

D'où ma question centrale : **comment concevoir une architecture capable de sélectionner dynamiquement les modalités les plus pertinentes selon la scène**, en tenant compte à la fois du contexte météorologique et de l'hétérogénéité géométrique entre radar, LiDAR et caméra ?

---

## 2 · État de l'art — 1 min 30

### [Slide 8 — Stratégies de fusion]

La littérature distingue quatre familles de fusion. La fusion précoce combine les données brutes, l'intermédiaire concatène les caractéristiques, la tardive fusionne les détections finales.

Ces trois-là ont un défaut commun : elles sont **fixes**. Elles traitent tous les capteurs de la même manière, quelle que soit la scène.

La quatrième, la fusion adaptative, sélectionne les modalités selon le contexte. C'est celle que j'ai retenue, parce qu'elle seule permet d'écarter un capteur dégradé au lieu de le subir.

### [Slide 10 — Résultats HydraFusion]

Le travail de référence est HydraFusion, publié en 2022, qui utilise le même jeu de données que moi, RADIATE.

Ce tableau est important. Regardez les deux lignes mises en évidence : fusionner **toutes** les branches donne 65,47 % de mAP. Sélectionner seulement les **trois meilleures** donne 81,31 %. Autrement dit, moins fusionner donne un meilleur résultat.

L'article établit aussi une hiérarchie : l'Attention Gating dépasse le Deep Gating, qui dépasse le Knowledge Gating. Et il note que les gates retiennent la caméra moins de 10 % du temps.

Ces observations ont orienté mes choix — attention, k égal à 3, Soft-NMS — et m'ont donné un objectif : rendre la caméra réellement exploitable, puisque c'est la modalité que les systèmes existants écartent le plus.

---

## 3 · Travaux 2023-2024 — 1 min 45

### [Slide 13 — CARLA]

Le projet ne démarre pas de zéro. En 2023, un jeu de données simulé a été généré sous CARLA : 36 000 captures, 9 conditions météorologiques, dont 11 851 images annotées.

### [Slide 14 — WeatherCNN]

Sur ces données a été développé un classificateur météorologique, le WeatherCNN, qui identifie la condition courante depuis l'image caméra. Il atteint 97,6 % de F1 sur CARLA — et réentraîné sur RADIATE, 97 % **en seulement trois epochs**. Le travail en simulation n'est donc pas perdu : il sert de préentraînement efficace.

### [Slide 15 — Transition CARLA → RADIATE]

Pourquoi alors ne pas rester sous CARLA ? Parce que la simulation atteint ses limites dès qu'on parle de fusion. Les signaux radar et LiDAR simulés sont trop propres. Le bruit capteur, qui est précisément ce qu'on cherche à gérer, n'y est pas représentatif.

D'où le passage à RADIATE, un jeu de données réel acquis en conditions dégradées — et jeu de données de référence de HydraFusion, ce qui rend la comparaison possible.

### [Slide 16 — RADIATE]

RADIATE fournit radar, LiDAR, caméra stéréo et GPS synchronisés, sur huit classes d'objets. Un point à retenir pour la lecture des résultats : la distribution est très déséquilibrée. Les véhicules dominent ; piétons, vélos et motos sont rares.

---

## 4 · Détecteurs monomodaux — 1 min 30

### [Slide 20 — Configuration]

Avant de fusionner, il fallait savoir ce que vaut chaque capteur seul. J'ai donc évalué trois détecteurs Faster R-CNN, sur environ 30 % des séquences.

Un point de méthode que j'assume : seul le détecteur LiDAR a été réentraîné, sur près de 33 000 images BEV. Le radar utilise un modèle déjà préentraîné sur RADIATE, et la caméra un modèle préentraîné sur COCO sans réadaptation — ce qui introduit un décalage de domaine avec les scènes routières.

### [Slide 24 — Synthèse]

Voici le résultat de cette évaluation, et c'est lui qui justifie toute la suite.

Le radar obtient le meilleur F1 global, 53,5 %, et reste stable en conditions dégradées. La caméra a un rappel élevé, presque 65 %, mais s'effondre la nuit — 29 % de F1 — et sous la neige, où elle tombe à 9 %. Le LiDAR est le plus faible globalement mais garde un intérêt sur les scènes structurées.

Le constat est net : **aucune modalité n'est supérieure en toutes circonstances**. Une fusion fixe subirait donc systématiquement le capteur défaillant. Il faut sélectionner — restait à déterminer comment.

---

## 5 · Knowledge Based Gating — 1 min 45

### [Slide 26 — Architecture]

La première stratégie est experte. Le WeatherCNN prédit la condition météo depuis l'image caméra ; cette condition active un profil de fusion défini par des règles.

### [Slide 27 — Knowledge base]

Voici la table de règles. Pour chaque contexte, chaque branche reçoit un poids entre 0 et 1.

La logique se lit facilement. En brouillard et en neige, le radar est à 1,0 et la caméra à 0,3. De nuit et sous la pluie, c'est la combinaison radar plus LiDAR qui domine. En revanche, en ville et aux carrefours, les branches caméra sont privilégiées : c'est la texture visuelle qui apporte l'information sémantique.

### [Slide 29 — Résultats]

Les résultats sont contrastés. Le F1 progresse nettement : 31,2 %, contre 22,7 % pour le meilleur capteur seul. La fusion récupère donc des objets que chaque modalité manquait isolément.

Mais la mAP reste à 14,79 %, **en dessous du radar seul**. La localisation ne s'améliore pas.

### [Slide 32 — Limites]

Quatre limites expliquent ce plafond.

Les règles sont figées à l'avance : une scène ambiguë ne trouve pas de règle adaptée. La condition météo est prédite depuis la caméra — c'est-à-dire depuis la modalité la plus fragile, précisément quand les conditions se dégradent. La granularité est grossière : une seule condition pour toute la scène. Et la mAP reste limitée.

C'est de ces limites qu'est née la seconde approche.

---

## 6 · PercepFlow — 3 min 15

### [Slide 35 — LSS]

Premier verrou à lever : la géométrie.

Radar et LiDAR produisent une vue de dessus, où chaque pixel correspond à une position réelle en mètres. La caméra produit une vue perspective, où chaque pixel encode une direction, sans profondeur. Concaténer ces représentations n'a aucun sens spatialement — et surtout, cela empêche le gating d'évaluer la caméra.

La solution retenue est Lift, Splat, Shoot : un module entraînable qui prédit lui-même la profondeur de chaque pixel — sur 24 intervalles entre 2 et 52 mètres — puis projette les caractéristiques visuelles dans la grille BEV.

L'alternative classique, l'IPM, suppose le sol plan : elle écrase les objets verticaux en artefacts étalés et ne couvre que 25 % de l'image. LSS, lui, apprend la profondeur au lieu de la supposer.

### [Slide 36 — Architecture]

Voici l'architecture complète. Trois stems ResNet-18 extraient les caractéristiques de chaque modalité — la caméra passant désormais par LSS, ce qui rend l'entrée du gating homogène.

Sept branches Faster R-CNN correspondent à chaque modalité seule et à chacune de leurs combinaisons. Le module d'attention leur attribue un score, les trois meilleures sont activées, et leurs détections fusionnées par Soft-NMS.

La différence fondamentale avec l'approche précédente : **aucune règle météo n'est écrite**. Le réseau apprend seul quelles branches privilégier.

### [Slide 38 — Entraînement]

L'entraînement se fait en trois temps, et cet ordre n'est pas anodin.

Phase A.1, 20 epochs : seules les branches radar et LiDAR apprennent. Phase A.2, 40 epochs : les branches caméra sont ajoutées via LSS et entraînées from scratch. Phase B, 20 epochs : toutes les branches sont gelées, et seul le module d'attention apprend.

C'est du curriculum learning. Les branches radar et LiDAR ont 20 epochs d'avance : pendant que les branches caméra convergent, elles servent de référence stable. Sans cela, le module de sélection apprendrait à partir de branches encore immatures — et c'est exactement ce qui rendait le système instable l'année précédente.

### [Slide 41 — Résultats globaux]

Voici les résultats.

PercepFlow atteint 36,02 % de mAP et 60,3 % de F1. Face au meilleur capteur seul, la mAP est multipliée par 1,8. Face à l'approche experte, par 2,4.

Et pour situer par rapport à l'historique du projet : le prototype de 2024 plafonnait autour de 13 % de mAP, de façon instable. Le système est aujourd'hui stabilisé et sa performance triplée.

### [Slide 42 — Ablation k]

L'ablation confirme le choix de k égal à 3 : on passe de 33,2 % à 36,0 % de mAP entre une et trois branches. Le gain est porté par les classes véhicules ; les classes rares, elles, restent insensibles au nombre de branches — leur limite est ailleurs, dans le déséquilibre des données.

### [Slide 44 — Qualitatif brouillard]

Un exemple concret, en brouillard dense. Le gate sélectionne radar_lidar, radar et camera_radar — trois branches dominées par le radar. La voiture est détectée avec un score de 0,99, alors que la caméra ne voit quasiment rien et que le LiDAR renvoie un nuage de points presque vide.

Ce comportement n'a été codé nulle part. Le réseau l'a appris.

### [Slide 46 — Comparaison avec l'article]

Par rapport à HydraFusion, je reprends l'architecture générale, le type de gate, les sept branches, k égal à 3 et le jeu de données.

La différence porte sur la caméra. L'article projette les détections radar et LiDAR vers la perspective caméra — ses auteurs qualifient eux-mêmes cette approximation de fragile. Je fais l'inverse : je projette la caméra vers le BEV. Toutes les branches travaillent alors dans un espace géométriquement cohérent.

Et mes observations rejoignent les leurs : mon gate sélectionne rarement la branche « all », radar_lidar domine, et les branches caméra seules ne sont jamais retenues.

---

## 7 · Interface — 30 s

### [Slide 49 — Interface]

Pour rendre ce comportement observable, j'ai développé une interface : un backend Python Flask, un frontend HTML, CSS et JavaScript.

Elle affiche les trois flux capteurs, les détections par branche et après fusion, et surtout les scores du gate en temps réel. C'est ce qui m'a permis de diagnostiquer le comportement du modèle — et pas seulement de constater ses métriques.

---

## 8 · Conclusion — 1 min

### [Slide 52 — Conclusion]

En résumé.

J'ai proposé PercepFlow, une architecture de fusion sélective fondée sur un mécanisme d'attention, opérant intégralement dans un espace BEV commun grâce à l'intégration de la caméra par LSS.

Elle atteint 36 % de mAP et 60,3 % de F1, et surpasse nettement chaque modalité isolée ainsi que l'approche experte. Les véhicules sont bien détectés, à près de 53 % ; les classes rares restent limitées à 19 %, ce qui est cohérent avec le déséquilibre des annotations.

Pour DriveSense, la contribution est claire : le système prototypé en 2024, instable, est aujourd'hui stabilisé, complété par une branche caméra géométriquement cohérente, et évalué à grande échelle.

### [Slide 53 — Perspectives]

Quatre perspectives. Poursuivre l'entraînement de la branche caméra, qui reste la plus faible. Traiter le déséquilibre des classes rares. Combiner les deux approches — utiliser le contexte météo pour guider l'attention, ce qui allierait adaptabilité et interprétabilité. Et préparer le passage au temps réel, deuxième axe de DriveSense.

### [Slide 54 — Merci]

Je vous remercie de votre attention et je suis à votre disposition pour vos questions.

---

# Questions probables du jury

Préparez ces réponses — elles couvrent les points où le jury va creuser.

**« Pourquoi la caméra reste-t-elle si faible ? »**
La branche caméra seule atteint 0,035 de mAP en phase A. Deux raisons : LSS est entraîné from scratch sur 40 epochs seulement, ce qui est peu pour apprendre une distribution de profondeur ; et la supervision de profondeur est indirecte. C'est ma première perspective. À noter que camera_radar atteint 0,200 : la caméra apporte donc bien de l'information une fois associée au radar.
→ *Annexe : slide 39*

**« Pourquoi ne pas comparer directement vos 36 % aux 81 % de HydraFusion ? »**
Les protocoles diffèrent : sous-ensembles de séquences, mapping de classes, seuils. Une comparaison chiffrée directe serait trompeuse. Ce que je compare, ce sont les tendances : hiérarchie des branches, valeur optimale de k, comportement du gate vis-à-vis de la caméra — et sur ces trois points, mes résultats convergent avec l'article.

**« Le Knowledge Gate est-il inutile ? »**
Non. Il reste interprétable et prévisible, ce qui est précieux pour le débogage et pour l'analyse de sûreté. Ma perspective n'est pas de l'abandonner mais de l'hybrider avec l'attention.
→ *Annexe : slides 30, 31*

**« Pourquoi geler les branches en phase B ? »**
Si branches et gate apprennent ensemble, le gate optimise sa sélection sur des branches qui changent encore — la sélection devient instable. C'est ce qui bloquait le système en 2024 à 13 % de mAP.

**« Comment gérez-vous le coût de calcul ? »**
k égal à 3 signifie que 3 branches sur 7 sont exécutées à chaque inférence, soit environ 43 % du coût d'une fusion complète — pour un meilleur résultat. Le chiffrage précis en latence embarquée relève du deuxième axe de DriveSense.

**« Pourquoi le LiDAR est-il si faible comparé à la littérature ? »**
Le réentraînement est resté limité, et la représentation BEV que j'utilise perd de l'information verticale. C'est une piste d'amélioration identifiée.
→ *Annexe : slide 23*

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
| **97 %** | F1 du WeatherCNN |
| **52,96 % / 19,09 %** | mAP véhicules / classes rares |
| **k = 3** | branches activées sur 7 |
| **11 312** | images annotées de l'évaluation finale |
