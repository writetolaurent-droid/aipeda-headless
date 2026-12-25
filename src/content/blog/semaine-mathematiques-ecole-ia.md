---
title: "La Semaine des mathématiques : en faire un levier, pas une vitrine"
description: "Cinq problèmes, cinq jours, quatre ateliers : préparer la Semaine des mathématiques avec l’IA sans y passer trois week-ends."
category: "Préparer"
pubDate: 2026-12-09
updatedDate: 2026-12-25
---

Chaque année, à la mi-mars, un message arrive dans la boîte de l’école. Il annonce la Semaine des mathématiques, avec un thème national et une invitation à « mettre en valeur les mathématiques ». Deux réactions se partagent alors les salles des maîtres : ceux qui ressortent l’affiche de l’an dernier et colorient des figures géométriques un vendredi après-midi, et ceux qui ne font rien du tout parce que le programme est déjà serré et que la semaine tombe en plein milieu d’une période chargée.

Les deux réactions se ressemblent plus qu’on ne croit : dans un cas comme dans l’autre, la semaine ne change rien à ce que les élèves savent faire en avril. Or c’est le seul critère qui compte. Une semaine réussie, ce n’est pas une semaine qui s’est bien passée — c’est une semaine après laquelle la classe cherche des problèmes différemment.

Il existe une troisième voie, et elle tient dans une phrase : se servir de l’événement comme d’une **rampe de lancement**. Cinq jours de mathématiques quotidiennes, c’est exactement la dose nécessaire pour installer une habitude que l’emploi du temps ne prévoit pas — à condition que les cinq jours soient préparés comme une séquence, et non comme cinq animations indépendantes.

C’est là que le travail explose : trouver cinq situations qui se tiennent, prévoir la rotation des ateliers avec le matériel réellement disponible, écrire aux familles, construire une grille d’observation. Ce sont des tâches longues, répétitives, à faible valeur ajoutée pédagogique. C’est précisément le domaine de l’IA.

<div class="essential-box">

## ⚡ L’Essentiel en 30 secondes

**Le principe :** l’IA produit le rétroplanning, les cinq énoncés, la rotation des ateliers, la grille d’observation et le courrier aux familles. Vous choisissez les variables didactiques, vous testez les énoncés, vous gardez la main sur ce qui se dit en classe.

**La règle d’or :** un seul problème par jour, le même pour toute la classe, avec des aides différentes. Cinq problèmes différents pour cinq groupes produisent cinq animations ; un problème commun produit une culture de classe.

**Le gain :** la préparation complète de la semaine en cinq prompts, réutilisable d’une année sur l’autre en changeant deux variables.

</div>

## Ce qui doit rester après la semaine

Avant de préparer quoi que ce soit, il faut décider de ce qu’on veut retrouver en avril. Trois traces, observables, suffisent à distinguer une semaine qui a servi d’une semaine qui s’est contentée d’exister :

**Chaque élève a cherché un problème par jour.** Pas résolu — cherché. Un élève qui a passé dix minutes à essayer, à raturer, à recommencer, a travaillé les mathématiques ; un élève qui a recopié la correction au tableau n’a rien fait, même si son cahier est propre.

**Chaque élève a expliqué une démarche à l’oral, au moins une fois dans la semaine.** C’est l’objectif le plus ambitieux et le plus rentable. Expliquer oblige à reconstruire le raisonnement ; écouter les autres installe l’idée qu’un problème a plusieurs entrées légitimes.

**La classe est sortie avec cinq affiches de démarches, pas cinq affiches de résultats.** La différence est visible sur le mur : « on a essayé de faire des paquets de 10, ça ne tombait pas juste, alors on a … » n’a rien à voir avec « la réponse est 42 ».

Si ces trois traces sont visées dès la conception, tout le reste — le thème national, les couleurs, la porte ouverte aux parents — devient de la décoration utile. Si elles ne le sont pas, aucune quantité d’affichage ne rattrapera la semaine.

## Ce que l’IA prépare, ce qu’elle ne peut pas décider

L’IA excelle sur le **matériau** : produire des énoncés calibrés, décliner des aides, planifier une rotation d’ateliers en tenant compte du nombre de photocopies, rédiger un courrier lisible par tous les parents, anticiper les erreurs typiques. C’est un travail qui prend des heures et dont la qualité dépend presque uniquement de la précision de la consigne.

Elle ne peut pas, en revanche, trancher trois choses qui appartiennent à l’enseignant :

**La variable didactique.** C’est le nombre en jeu, la structure du problème, le choix de ce qui est donné et de ce qui est cherché. Un même énoncé devient très facile ou très difficile selon qu’on passe de 25 à 250, ou qu’on demande le résultat au lieu du chemin. L’IA propose ; c’est vous qui choisissez le curseur, parce que vous savez ce que la classe a déjà rencontré.

**Le niveau réel des élèves.** Le modèle ne connaît ni les trois élèves qui confondent encore 60 et 16, ni ceux qui ont besoin d’une consigne écrite en une seule phrase. Fournissez-lui des contraintes concrètes (« trois élèves lecteurs fragiles », « un élève allophone arrivé en janvier ») : il en tiendra compte. Laissez-le deviner : il produira un niveau moyen qui ne correspondra à personne.

**La validation des énoncés.** Un énoncé doit être résolu par vous avant d’être donné. C’est non négociable, et rapide : cinq minutes pour cinq problèmes. Les erreurs de ce type sont fréquentes et coûteuses en classe — un problème insoluble transforme une séance de recherche en séance de doute sur l’enseignant.

Enfin, la ligne rouge de KAIEDU, valable ici comme partout : **aucun élève ne dialogue avec un modèle**. Les prompts ci-dessous sont des outils d’enseignant, utilisés avant la classe. Pendant la semaine, l’IA a préparé la veille, puis elle s’efface.

## Cinq prompts pour tout préparer

Ils se donnent dans l’ordre. Le rétroplanning conditionne les quatre autres.

### 1. Le rétroplanning à rebours

Le premier prompt sert à savoir si la semaine est matériellement possible dans votre école. Il faut lui donner des faits, pas des intentions.

> « Je suis professeur des écoles en [niveau], classe de [effectif] élèves, dans une école où je dispose de [nombre] photocopies par mois et de [matériel listé : jeux de cartes, dés, jetons, cubes, mètre ruban]. La Semaine des mathématiques se déroule du [date] au [date]. Construis un rétroplanning à rebours de J-30 à J+5 : à chaque étape, la tâche précise, qui la fait, le temps nécessaire et le matériel à réunir. Signale les trois tâches les plus susceptibles d’être oubliées et propose pour chacune une version dégradée si le temps manque. »

La demande de « version dégradée » vaut mieux qu’un plan idéal : elle vous donne un plan B déjà écrit le jour où l’imprimante tombe en panne. Vérifiez systématiquement les dates contre le calendrier officiel de votre circonscription — le modèle se trompe régulièrement sur les ponts et les rentrées décalées.

### 2. Les cinq problèmes du jour

C’est le cœur de la semaine, et l’endroit où la plupart des préparations dérapent : cinq problèmes différents pour cinq groupes produisent cinq animations séparées. La structure inverse est bien plus puissante — **une situation commune, des aides différenciées**.

> « Propose cinq problèmes pour des élèves de [niveau], un par jour, en respectant une structure commune : une situation concrète courte (3 phrases maximum), une seule question, des nombres qui obligent à calculer. Difficulté croissante du lundi au vendredi, mais même format d’énoncé. Pour chaque problème, donne : (a) l’énoncé élève en une seule question, (b) trois niveaux d’aide — indice matériel, indice de procédure, reformulation — sans jamais donner la réponse, (c) l’erreur typique à surveiller, (d) la procédure experte attendue. »

L’intérêt de la structure commune est pédagogique, pas esthétique : au bout de trois jours, les élèves reconnaissent le format et entrent dans le problème plus vite. La charge cognitive libérée par la familiarité de la forme passe dans la recherche. C’est exactement ce qu’on cherche.

Les trois niveaux d’aide, eux, remplacent la différenciation par le contenu. Toute la classe travaille le même problème ; ce qui varie, c’est le coup de pouce. Cela évite l’effet de tri explicite, et cela permet à un élève d’avoir besoin de l’aide 2 le lundi et plus du tout le jeudi.

### 3. La rotation des ateliers avec le matériel réel

Un atelier qui demande du matériel absent est un atelier qui n’existe pas. La consigne doit donc partir du placard, pas du catalogue.

> « Je dispose de 50 minutes et de 4 ateliers à faire tourner sur [nombre] groupes de [nombre] élèves. Matériel réellement disponible : [liste exhaustive]. Propose un plan de rotation minuté (durée par atelier, passage, rangement), avec pour chaque atelier : l’objectif mathématique en une phrase, la consigne que les élèves lisent seuls, le matériel exact, ce que fait l’ATSEM pendant ce temps, et l’erreur typique. Aucun atelier ne doit nécessiter d’écran. »

Deux détails font la différence entre un plan de rotation et un plan sur le papier : le **temps de rangement** (souvent oublié, il mange cinq minutes par rotation) et le **rôle de l’ATSEM** — un atelier autonome mal cadré se transforme vite en atelier à trois adultes. Demandez-les explicitement.

Le choix « aucun écran » n’est pas un refus de principe du numérique : c’est une contrainte de fiabilité. Un atelier qui dépend d’une connexion ou d’une batterie n’a pas sa place dans une semaine où l’objectif est que trente élèves cherchent des mathématiques en même temps.

### 4. La grille d’observation, une seule page

L’observation est la partie que les enseignants sacrifient en premier, faute de support utilisable en classe. Une grille à trois colonnes qu’on peut remplir debout, entre deux passages, vaut mieux qu’un tableau de douze indicateurs qu’on ne sortira pas.

> « Construis une grille d’observation pour [nombre] élèves, tenant sur une seule page A4 paysage, avec trois critères seulement : (1) l’élève entre dans le problème sans aide, (2) il essaie, se trompe, recommence, (3) il explique sa démarche en une phrase. Pour chaque critère, donne trois niveaux décrits en mots observables (pas “acquis / en cours / non acquis”, mais ce qu’on voit concrètement). Ajoute une colonne “à revoir” avec deux cases libres. »

Les niveaux en mots observables sont le point clé : « cherche, se trompe, recommence » se voit en trois secondes de passage entre deux tables, « en cours d’acquisition » ne se voit pas. Une grille remplie à 60 % pendant la semaine vaut mieux qu’une grille parfaite remplie à 0 %.

### 5. Le courrier aux familles et le défi maison

Beaucoup d’écoles ouvrent la semaine aux parents. C’est une bonne idée à une condition : que le défi proposé à la maison soit réellement faisable sans achat, sans écran, et sans que les parents aient à « faire l’école ».

> « Rédige un court message aux familles (150 mots maximum, vocabulaire simple, lisible par des parents allophones) qui annonce la Semaine des mathématiques : ce que les élèves vont faire, une photo à envoyer si les familles le souhaitent, et un défi maison de 20 minutes maximum par soir, sans matériel à acheter et sans écran. Le défi doit pouvoir être fait par un enfant seul : propose-en cinq, un par jour, avec pour chacun la consigne exacte à lire et ce que le parent peut dire s’il veut aider — sans donner la solution. »

Le « sans donner la solution » est essentiel : la plupart des fiches envoyées aux familles contiennent la réponse, ce qui supprime l’intérêt du défi. Précisez-le, le modèle respectera la contrainte. Prévoyez une version papier pour les familles sans boîte mail : dans beaucoup d’écoles, c’est encore la moitié des foyers.

## Les cinq minutes qui font la différence

Toute la préparation ci-dessus sert une seule chose : le temps de mise en commun, à la fin de chaque séance. Cinq minutes, pas plus, avec trois règles.

**On ne corrige pas au tableau.** La correction affichée tue la recherche du lendemain : pourquoi chercher, si la réponse arrive de toute façon ? On relève les démarches, on les affiche, et on laisse les erreurs vivre un jour de plus.

**On demande « comment as-tu commencé ? », pas « as-tu trouvé ? »** La première question rend l’essai légitime et enseigne la métacognition ; la seconde ne classe que les élèves.

**On écrit une seule phrase sur l’affiche du jour.** Une démarche, formulée avec les mots d’un élève, une seule. Au vendredi, cinq phrases sont accrochées au mur. C’est peu, et c’est exactement ce qui restera en avril.

## Ce qu’il ne faut pas faire

**Ne pas noter la semaine.** Dès qu’une note est annoncée, la recherche disparaît au profit de la réponse rapide, et l’évaluation perd toute valeur diagnostique.

**Ne pas chronométrer.** Le temps contraint transforme un problème en épreuve de vitesse ; les élèves rapides gagnent, les autres apprennent qu’ils ne savent pas chercher.

**Ne pas multiplier les intervenants.** Un atelier animé par un parent est une bonne chose ; trois intervenants le même jour dans la même classe ne produisent pas des mathématiques, ils produisent du bruit.

**Ne pas viser trop grand.** Cinq jours, cinq problèmes, quatre ateliers : c’est déjà beaucoup de préparation. Une semaine plus modeste tenue jusqu’au bout vaut mieux qu’une semaine spectaculaire abandonnée le mardi.

## Après la semaine : convertir l’essai

Une semaine réussie crée un problème agréable : les élèves ont pris l’habitude de chercher, et le lundi suivant, plus rien. La conversion la plus simple consiste à garder un seul élément de la semaine — le problème du vendredi — en rituel de 20 minutes, hebdomadaire, toute l’année.

Le format est déjà prêt : une situation, une question, trois niveaux d’aide, cinq minutes de mise en commun. Il ne demande plus aucune préparation lourde, et il maintient exactement ce qui a été installé en mars.

Deux ressources prolongent naturellement ce rituel : la construction de situations-problèmes comme outil régulier, et l’automatisation du calcul mental, qui constitue l’autre versant — celui des procédures rapides, à ne pas confondre avec la recherche.

## FAQ

**La Semaine des mathématiques a-t-elle un thème imposé ?** Un thème national est publié chaque année par l’Éducation nationale, en début d’année civile. Vous n’êtes pas tenu de le suivre, mais s’en saisir donne une cohérence au projet d’école. Vérifiez le thème de l’année sur le site officiel avant de construire les énoncés.

**Combien de temps faut-il y consacrer réellement ?** Comptez deux heures de préparation avec l’IA pour les cinq problèmes et la rotation, plus une heure pour les supports et le courrier. C’est le prix d’une semaine qui laisse une trace.

**Peut-on faire la semaine en cycle 1 ?** Oui, en réduisant la voilure : trois jours, des situations de manipulation courtes, aucune trace écrite individuelle. Les prompts s’adaptent en remplaçant « problème » par « situation de recherche » et en supprimant la question de mise en commun écrite.

**Faut-il des outils numériques ?** Non, et c’est même préférable de s’en passer pour les ateliers. La préparation, elle, se fait sur un ordinateur la semaine précédente — c’est le seul moment où un écran intervient.

## Aller plus loin

- 📘 [Préparer ses cours avec l’IA : le guide complet](/article/preparer-ses-cours-ia-guide-complet/) — la méthode globale de préparation.
- 📙 [Situations-problèmes en maths : les construire avec l’IA](/article/situations-problemes-maths-ia/) — le format à conserver toute l’année après la semaine.
- 📗 [Calcul mental : fiches et séries graduées avec l’IA](/article/calcul-mental-ia/) — l’autre versant, celui des procédures rapides.
- 🎲 [Jeux pédagogiques papier avec l’IA](/article/jeux-pedagogiques-papier-ia/) — transformer un atelier d’entraînement en jeu de plateau.
- 🎯 [Groupes de besoin : organiser la différenciation avec l’IA](/article/groupes-de-besoin-organisation-ia/) — si vous préférez différencier par groupe plutôt que par aide.
- 🤲 [Travailler avec l’ATSEM : préparer, répartir, ajuster](/article/atsem-collaboration-maternelle-ia/) — le brief d’atelier et la répartition des rôles sur un créneau rotatif.
- 🧩 [Créer des exercices différenciés avec l’IA](/article/exercices-differencies-ia/) — la logique des trois niveaux appliquée aux exercices classiques.
