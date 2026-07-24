# Script oral — Soutenance PercepFlow
**Version v7 · 40 slides · cible 15 minutes**
Touwendé Ouédraogo · Projet DriveSense · Audensiel

---

## Ce qui a changé depuis la version précédente

- Le Knowledge Based Gating ne présente plus qu'**un seul résultat**. Aucune mention des deux expériences ni de la réutilisation des encodeurs.
- Les slides « Améliorations apportées » et « Ce que le gate a appris » ont été supprimés. Le point sur les scores de la caméra est désormais porté par le slide 34, en clôture des trois scènes qualitatives.
- Le Soft-NMS, le LSS et l'entraînement s'appuient sur des visuels : le commentaire est plus court et plus démonstratif.

**Durée :** 2 358 mots.

| Version | Slides | Durée à 150 mots/min |
|---|---|---|
| Complète | 40 | 15 min 45 |
| Sans les slides `[RETIRABLE]` 18, 23 et 35 | 37 | 14 min 05 |

40 slides en 15 minutes suppose un débit soutenu et aucune hésitation. **Si c'est votre première soutenance de ce format, prenez la version à 37 slides** : le raisonnement reste entier et vous gardez une marge de sécurité.

---

# SCRIPT

## Ouverture · 35 s

### [1 — Titre]

Bonjour à toutes et à tous.

Je m'appelle Touwendé Ouédraogo, étudiant en Master Systèmes Machines Autonomes et Réseaux Terrain à l'Université de Lille. Je vous présente le travail mené chez Audensiel dans le cadre du projet DriveSense, sous l'encadrement de Madame Amira Mimouna : la fusion sélective multicapteurs pour la perception robuste en conduite autonome.

### [2 — Sommaire]

Je poserai le contexte, puis l'état de l'art, les travaux antérieurs, l'évaluation des capteurs isolés, et les deux stratégies de fusion étudiées : une approche experte, puis PercepFlow. Je terminerai par l'interface et les perspectives.

---

## 1 · Contexte et problématique · 1 min 40

### [3 — Séparateur]
Commençons par le contexte.

### [4 — Contexte]

La perception est la fonction critique du véhicule autonome : avant de décider, il faut voir.

Plus d'un million trois cent mille décès par an sur les routes, dont 94 % liés à une erreur humaine : c'est la promesse du véhicule autonome, supprimer cette part d'erreur.

Mais les accidents impliquant des véhicules autonomes ont un point commun. Sur cette photo, une Tesla a percuté à pleine vitesse un camion renversé : le véhicule n'a pas vu l'obstacle. La défaillance est une défaillance de perception, et elle survient presque toujours en conditions dégradées.

### [5 — Projet DriveSense]

Ce travail s'inscrit dans DriveSense, projet de R&D mené chez Audensiel, structuré en trois axes : perception hors ligne, perception temps réel, modélisation de la scène et planification. Je me situe sur le premier.

### [6 — Problématique]

Chaque capteur dépend du contexte : la caméra se dégrade la nuit et sous la neige, le radar reste robuste, le LiDAR souffre du brouillard.

L'intuition serait de tout fusionner en permanence. C'est faux, et c'est le cœur du sujet : quand un capteur devient bruité, l'intégrer dégrade la détection au lieu de l'améliorer.

D'où ma question centrale : comment **sélectionner dynamiquement les modalités les plus pertinentes selon la scène**, en tenant compte du contexte météorologique et de l'hétérogénéité géométrique entre les trois capteurs ?

---

## 2 · État de l'art · 1 min 45

### [7 — Séparateur]
Voyons comment la littérature aborde ce problème.

### [8 — Stratégies de fusion]

Quatre familles existent. La fusion précoce combine les données brutes, l'intermédiaire les caractéristiques, la tardive les détections finales. Ces trois-là partagent un défaut : elles sont **fixes**, elles traitent tous les capteurs de la même manière, y compris quand l'un est aveugle.

La quatrième, la fusion adaptative, introduit un module de contexte qui sélectionne les modalités. C'est celle que j'ai retenue : elle seule permet d'écarter un capteur dégradé au lieu de le subir.

### [9 — Travaux de référence]

Trois travaux structurent le domaine, mais HydraFusion est ma référence directe : même jeu de données RADIATE, même principe de sélection.

Regardez ses résultats. Fusionner **toutes** les branches donne 65,47 % de mAP ; les **trois meilleures** en donnent 81,31 %. Moins fusionner donne un meilleur résultat, à condition de bien choisir. C'est le fondement de l'approche.

### [10 — Trois stratégies de gating]

L'article propose trois façons de sélectionner ces branches. Le Knowledge Gating associe un contexte externe à un profil de branches, interprétable mais fondé sur des règles écrites à l'avance. Le Deep Gating apprend la sélection par convolutions. L'Attention Gating y ajoute une couche de self-attention.

L'article établit que l'Attention Gating surpasse les deux autres, que k égal 3 est optimal, et que les gates retiennent la caméra moins de 10 % du temps.

J'ai implémenté la première et la troisième, pour les comparer sur mes propres données.

---

## 3 · Travaux antérieurs · 1 min 45

### [11 — Séparateur]
Le projet ne démarre pas de zéro.

### [12 — CARLA et WeatherCNN]

En 2023, un jeu de données simulé a été généré sous CARLA : neuf conditions météorologiques, quatre villes, deux véhicules, 36 000 captures au total dont 11 851 images annotées.

Sur ces données a été développé le WeatherCNN, qui identifie la condition depuis l'image caméra : 97,6 % de F1 sur CARLA et 97 % sur RADIATE.

### [13 — De CARLA à RADIATE]

Pourquoi ne pas rester en simulation ? Parce que les signaux radar et LiDAR simulés sont trop propres : le bruit capteur, précisément ce qu'on cherche à gérer, n'y est pas représentatif. D'où le passage à RADIATE, jeu réel acquis en conditions dégradées, et référence de HydraFusion.

Ce graphique est important. L'échelle est logarithmique : plus de 72 000 voitures annotées en zone urbaine, contre quelques dizaines de vélos. Ce déséquilibre expliquera une grande partie des écarts de performance.

### [14 — Synchronisation]

Une étape préalable méritait attention.

Le radar tourne à environ 4 hertz, la caméra et le LiDAR sont plus rapides. Utiliser le même numéro de frame ne garantit donc pas que les trois modalités décrivent le même instant : dans une scène dynamique, un véhicule se déplace entre deux acquisitions.

Le SDK RADIATE prend le radar comme référence et apparie chaque modalité par le timestamp le plus proche. Ici, la frame radar 151 est associée à la caméra 576 et au LiDAR 385 : trois numéros différents, un même instant physique.

---

## 4 · Détecteurs monomodaux · 2 min 05

### [15 — Séparateur]
Avant de fusionner, il fallait mesurer chaque capteur isolément.

### [16 — Protocole]

Un mot sur le protocole, car il vaut pour toutes les architectures présentées : 22 séquences de test couvrant ville, carrefour, autoroute, brouillard, pluie, neige et nuit. Huit classes, seuils à 0,5. Tous les chiffres qui suivent sont donc comparables.

Un point de méthode que j'assume : seul le LiDAR a été réentraîné, le radar et la caméra utilisent des modèles préentraînés.

### [17 — Performances par modalité]

Le radar domine avec 32,36 % de mAP et 61,56 % de F1. La caméra suit à 28,84 % : rappel comparable, mais précision très inférieure, donc beaucoup de fausses détections. Le LiDAR est nettement en retrait, à 15,44 %.

### [18 — Détail par condition] `[RETIRABLE]`

Le détail par condition est plus parlant. Regardez la caméra : sous la pluie elle est excellente, 70,8 % de F1 ; sous la neige elle s'effondre à 9,2 %, avec un rappel de 5 %. Elle ne voit littéralement plus rien.

Le LiDAR chute lui aussi sous la pluie et la neige, où la mAP tombe à 6,7 % puis 3 %.

### [19 — Synthèse]

Le constat est net : **aucune modalité n'est supérieure en toutes circonstances**.

Une fusion fixe subirait donc systématiquement le capteur défaillant du moment. Il faut sélectionner. Restait à déterminer comment, et j'ai étudié deux stratégies.

---

## 5 · Knowledge Based Gating · 1 min 55

### [20 — Séparateur]
Première stratégie : une sélection guidée par des règles expertes.

### [21 — Architecture]

Le WeatherCNN prédit la condition depuis la caméra. Une table experte attribue un poids à chacune des sept branches, et les trois plus élevées sont exécutées, avant fusion par Soft-NMS.

La table se lit facilement : en brouillard et en neige, le radar est à 1,0 et la caméra à 0,3 ; de nuit et sous la pluie, radar plus LiDAR atteint 1,0 ; en ville, les branches caméra sont privilégiées car c'est la texture visuelle qui apporte le sens.

L'atout de cette approche est sa transparence : on sait toujours pourquoi telle branche est active.

### [22 — Résultats]

Les résultats sont contrastés, et c'est ce contraste qui est instructif.

Le rappel atteint 64,11 %, largement au-dessus de chaque capteur isolé : la fusion récupère des objets manqués par les modalités seules. Mais la mAP plafonne à 29,01 %, **en dessous du radar seul** à 32,36 %. On détecte plus, on localise moins bien.

J'ai aussi comparé les deux modes de fusion : Soft-NMS devance le WBF de près de sept points. C'est ce qui m'a conduit à l'utiliser dans les deux architectures.

### [23 — Analyse qualitative] `[RETIRABLE]`

Un exemple, scène urbaine en conditions normales. La caméra seule produit neuf détections avec beaucoup de faux positifs ; la fusion BEV n'en retient que cinq, géométriquement précises ; la projection vers la caméra n'en affiche que deux.

Pourquoi ? Parce que trois objets sont hors du champ de la caméra : la fusion en vue de dessus voit à 360 degrés.

### [24 — Limites]

Quatre limites expliquent ce plafond. Les règles sont figées a priori. La condition est prédite **depuis la caméra**, donc depuis la modalité la plus fragile, exactement quand les conditions se dégradent. La granularité est grossière, une seule condition par scène. Et la performance reste sous celle du radar seul.

C'est de ces limites qu'est née la seconde approche.

---

## 6 · PercepFlow · 4 min 45

### [25 — Séparateur]
J'en viens à ma contribution principale.

### [26 — Verrou géométrique et LSS]

Premier verrou : la géométrie.

Radar et LiDAR produisent une vue de dessus où chaque pixel est une position réelle en mètres ; la caméra une vue perspective, sans profondeur. Les concaténer empêche le réseau d'apprendre une correspondance spatiale, et oblige à exclure la caméra du gating.

La solution retenue est Lift, Splat, Shoot. Le schéma en résume le principe : un réseau convolutif prédit une distribution de profondeur par image, l'étape Splat projette ces caractéristiques dans la grille en vue de dessus, et un dernier réseau opère directement en BEV. La profondeur est estimée sur 24 intervalles entre 2 et 52 mètres, et les deux caméras stéréo sont réunies en une représentation commune.

L'alternative classique, l'IPM, suppose le sol plan : elle écrase les objets verticaux et ne couvre que 25 % de l'image. LSS apprend la profondeur au lieu de la supposer.

### [27 — Architecture]

Voici l'architecture complète.

Trois encodeurs partagés produisent les caractéristiques. Le gate contextuel reçoit ces caractéristiques, mais aussi l'état des capteurs, la luminosité et le contraste de la scène.

Sept branches Faster R-CNN, chacune avec son RPN et sa tête RoI. Le gate leur attribue un score, les trois meilleures sont exécutées.

La différence fondamentale avec l'approche précédente : **aucune règle météorologique n'est écrite**.

### [28 — Soft-NMS]

Trois branches détectent souvent le même objet. Cette redondance n'est pas une erreur, c'est un signal de confiance.

Or le NMS classique supprime toute boîte dont le recouvrement dépasse un seuil. Sur ce schéma, la boîte violette décrit un second véhicule réel, mais elle est détruite parce qu'elle chevauche la première.

Soft-NMS ne supprime pas, il réduit le score selon une décroissance gaussienne : le doublon tombe de 0,88 à 0,21, mais le second véhicule est conservé à 0,74.

Ce n'est pas un choix théorique : à sélection identique, Soft-NMS donne 29,01 % contre 22,08 % pour le WBF.

### [29 — Entraînement]

L'entraînement se fait en deux stages, et ce tableau le résume.

Au Stage A, les trois encodeurs et les têtes des sept branches sont entraînés, en orange ; le gate reste gelé, en bleu. Au Stage B, tout s'inverse : les encodeurs sont figés, seul le gate reçoit un gradient, et la sélection s'active.

Pourquoi geler ? Parce que si les branches et le gate apprenaient ensemble, le gate optimiserait sa sélection sur des représentations encore instables. C'est exactement ce qui bloquait le système l'année dernière.

### [30 — Résultats globaux]

Voici le tableau comparatif complet, toutes méthodes sur le même protocole.

PercepFlow obtient **la meilleure mAP de toutes les configurations**, à 36,02 % : près de 4 points au-dessus du radar seul, 7 points au-dessus du Knowledge Based Gating.

Je dois être précis sur un point : le radar seul conserve un F1 légèrement supérieur, 61,56 % contre 60,30 %. PercepFlow localise mieux, mais n'améliore pas encore le compromis précision-rappel. C'est une limite que j'assume et qui figure dans mes perspectives.

Enfin, le prototype de 2024 plafonnait autour de 13 % de mAP, de façon instable : le système est aujourd'hui stabilisé et sa performance presque triplée.

### [31 — Par classe et ablation]

Le détail par classe confirme l'effet du déséquilibre : 52,96 % de mAP sur les véhicules, 19,09 % sur les classes rares.

L'ablation valide k égal 3 : on passe de 33,24 % à 36,02 % entre une et trois branches. Mais le gain est porté par les véhicules. Les classes rares sont insensibles au nombre de branches : leur limite tient aux données, pas à la fusion.

### [32 — Scène de nuit]

Passons au comportement réel du système, sur trois scènes.

Une scène de nuit, 7 % de luminosité. La caméra seule produit quatre détections de bus, toutes fausses : des reflets de phares et des lampadaires.

Regardez la colonne des scores : la caméra reçoit 0.0002. Le gate retient radar, radar_lidar et all, et la fusion ne conserve que deux détections, toutes deux correctes.

### [33 — Scène de neige]

Sous la neige, même logique. La caméra détecte un bus à 0,82 sur le bord droit, là où il n'y a qu'un panneau ; le radar détecte le bus réel à 1,00.

Le gate écarte à nouveau la caméra, score 0.0005, et la fusion élimine la fausse détection en conservant le bus réel.

### [34 — Scène de brouillard]

Enfin le brouillard. La caméra ne produit **aucune** détection. Le radar identifie une voiture à 0,93, la fusion la restitue à 0,92. Sans le radar, l'objet serait invisible.

Et c'est ici que le point essentiel apparaît. Sur ces trois scènes, le score de la branche caméra vaut 0.0002, 0.0005 et 0.0004 : toujours de l'ordre du dix-millième, plusieurs centaines de fois moins que la branche `all`.

Mais regardez camera_radar : 0.2746 dans le brouillard, deuxième retenue. La caméra reste informative en combinaison, alors qu'elle est inutilisable seule.

Le réseau a appris tout cela sans qu'aucune règle météorologique ne soit écrite.

### [35 — Comparaison HydraFusion] `[RETIRABLE]`

Deux différences avec l'article. HydraFusion consacre trois de ses sept branches aux caméras prises séparément ; en les réunissant par LSS, je libère des branches pour les combinaisons multimodales.

Surtout, HydraFusion garde les caméras en perspective et projette les détections vers la caméra avant fusion. Je fais l'inverse : j'amène la caméra en vue de dessus, et les trois modalités partagent le même espace géométrique.

---

## 7 · Interface et conclusion · 1 min 30

### [36 — Séparateur]
Un mot sur l'outil développé, puis le bilan.

### [37 — Interface]

J'ai développé une interface de visualisation, backend Python Flask et frontend HTML, CSS, JavaScript. Elle affiche les trois flux capteurs, les détections par branche et après fusion, et les scores du gate en temps réel.

C'est elle qui m'a permis de diagnostiquer le comportement du modèle, et pas seulement de constater ses métriques. Les trois scènes précédentes en sont issues.

### [38 — Conclusion]

En résumé. PercepFlow est une architecture de fusion sélective fondée sur un gate contextuel appris, opérant intégralement en espace BEV grâce aux caméras stéréo intégrées par LSS.

Elle obtient la meilleure mAP de toutes les configurations évaluées, 36,02 %. Le radar seul garde un F1 légèrement supérieur, ce qui reste à améliorer. Les véhicules atteignent près de 53 % de mAP, les classes rares 19 %.

Pour DriveSense, le système prototypé en 2024 est aujourd'hui stabilisé, complété par une branche caméra cohérente, et évalué sur un protocole unifié.

### [39 — Perspectives]

Cinq perspectives. Finaliser l'évaluation de PercepFlow enrichi du prior WeatherCNN. Poursuivre l'entraînement de la branche caméra. Renforcer les classes rares. Améliorer le compromis précision-rappel, encore en retrait sur le radar. Et préparer le passage au temps réel, deuxième axe du projet.

### [40 — Merci]

Je vous remercie de votre attention et je suis à votre disposition pour vos questions.

---

# Questions probables du jury

**« Votre F1 est inférieur à celui du radar seul, votre architecture apporte-t-elle vraiment quelque chose ? »**
La mAP, qui mesure la qualité de localisation sur l'ensemble des seuils de confiance, est supérieure de près de 4 points. Le F1 est mesuré à un seuil unique et reflète surtout un excès de détections. C'est une limite réelle, que j'identifie dans mes perspectives, mais la capacité à localiser correctement est le critère premier en détection d'objets.

**« Pourquoi la branche caméra a-t-elle un score aussi faible ? »**
Le module LSS est entraîné from scratch et la supervision de profondeur est indirecte, donc la représentation caméra en vue de dessus reste imparfaite. Mais ce faible score n'est pas un échec du système : c'est le gate qui fonctionne correctement. Et camera_radar figure parmi les branches les plus sélectionnées, ce qui montre que la caméra apporte de l'information en combinaison.

**« Vos 36 % sont loin des 81 % de HydraFusion. »**
Les protocoles diffèrent : sous-ensemble de séquences, mapping de classes, seuils d'évaluation. Une comparaison chiffrée directe serait trompeuse. Ce que je compare, ce sont les tendances, et sur trois points elles convergent : hiérarchie des branches, valeur optimale de k, comportement du gate vis-à-vis de la caméra.

**« Le Knowledge Based Gating est-il inutile ? »**
Non. Il reste interprétable et prévisible, ce qui compte pour l'analyse de sûreté en automobile. Ma perspective est de l'hybrider avec l'attention : utiliser le contexte météorologique prédit comme information auxiliaire pour guider la sélection apprise.

**« Pourquoi Soft-NMS et pas WBF ? »**
Je les ai comparés à sélection identique : 29,01 % contre 22,08 % de mAP. Le WBF fusionne les boîtes par moyenne pondérée, ce qui lisse les positions et pénalise la localisation quand les branches ont des précisions géométriques différentes.

**« Comment gérez-vous le coût de calcul ? »**
Trois branches sur sept sont exécutées, soit environ 43 % du coût d'une fusion complète, pour un meilleur résultat. Le chiffrage en latence embarquée relève du deuxième axe de DriveSense.

**« La séquence night_1_1 fait-elle partie du test ? »**
*(À vérifier avant la soutenance : elle ne figure pas dans la liste des 22 séquences de test. Préparez la réponse — entraînement ou validation.)*

---

# Aide-mémoire

| Chiffre | Signification |
|---|---|
| **36,02 %** | mAP de PercepFlow, meilleure de toutes |
| **60,30 %** | F1 de PercepFlow |
| **32,36 % / 61,56 %** | mAP et F1 du radar seul |
| **28,84 %** | mAP de la caméra seule |
| **15,44 %** | mAP du LiDAR seul |
| **29,01 %** | mAP du Knowledge Based Gating |
| **22,08 %** | mAP du KnowledgeGate avec WBF |
| **81,31 %** | mAP de HydraFusion dans l'article, protocole différent |
| **97 %** | F1 du WeatherCNN sur RADIATE |
| **52,96 % / 19,09 %** | mAP véhicules / classes rares |
| **0.0002 · 0.0005 · 0.0004** | score de la branche caméra en nuit, neige, brouillard |
| **0.2746** | score de camera_radar dans le brouillard |
| **22** | séquences du protocole de test |
| **k = 3** | branches activées sur 7 |
