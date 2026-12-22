---
title: "Enseignement explicite : modeler, guider, vérifier — avec l’IA"
description: "Quatre prompts pour passer d’une séance expliquée à une séance explicite : script de modelage, exemples et contre-exemples, pratique guidée, vérification."
category: "Préparer"
pubDate: 2026-12-18
updatedDate: 2026-12-22
---

Expliquer une fois, puis distribuer l’exercice. C’est le scénario le plus courant d’une séance de primaire — et le plus coûteux : quelques élèves ont suivi, les autres recopient, et l’on découvre l’écart à la correction. On incrimine alors l’attention, la mémoire, la concentration, alors que le plus souvent la marche a été sautée : personne n’a montré devant eux comment on pense avant de faire.

L’enseignement explicite répond à cela, et il ne demande pas de changer de posture : il demande de rendre visible ce qui se passe dans la tête de quelqu’un qui sait faire. L’IA n’a pas la classe, elle n’a pas vos élèves, elle ne sait pas ce qu’ils ont compris — mais elle écrit très bien ce que vous lui dictez à demi-mot : un script de modelage, une banque d’exemples et de contre-exemples, six items de pratique guidée, une liste de vérification. C’est du temps de préparation, pas du temps d’enseignement.

<div class="essential-box">

## ⚡ L’Essentiel en 30 secondes

**Le principe :** l’enseignement explicite décompose le geste à apprendre et le montre en trois temps — « je fais », « nous faisons », « tu fais » — avec une vérification de compréhension à chaque étape.

**Ce que l’IA apporte :** la mise en mots de ces trois temps. Le script de modelage, les exemples et contre-exemples, la pratique guidée graduée, la checklist qui vérifie votre séance.

**La limite :** le script est une préparation, pas un texte à lire. Le modelage se rejoue devant la classe, avec ses questions, ses silences, et les erreurs que vous voyez en direct.

</div>

## « Explicite » ne veut pas dire « magistral »

Le mot inquiète, et il qualifie mal le dispositif qu’il désigne. L’enseignement explicite, tel que la recherche l’a formalisé (Rosenshine côté américain, Bissonnette, Richard et Gauthier côté québécois), ne consiste pas à parler plus longtemps. Il consiste à supprimer les sauts implicites : ce qu’on va apprendre, pourquoi, dans quel ordre, et comment on le vérifie.

Trois principes le résument, et chacun change une décision de préparation :

- **L’objectif est dit en langage d’élève.** « Aujourd’hui, on apprend à poser une division quand le quotient a deux chiffres — et à la fin, vous saurez le faire seul. » Pas « la division en colonnes ».
- **Le raisonnement est montré à voix haute.** Le professeur ne démontre pas une bonne réponse, il démontre le parcours qui y mène : le tri des données, le calcul intermédiaire, le choix qu’on fait à l’étape 2, l’impasse qu’on abandonne.
- **La compréhension se vérifie pendant.** Pas à la fin, pas par un exercice écrit : par des questions dont toutes les réponses se donnent simultanément (ardoise, cartons, bras), ce qui permet de voir en trois secondes qui décroche.

C’est ce troisième point qui a le plus de conséquences. Une séance explicite a l’air moins « libre » qu’une séance de recherche — mais tout le temps dépensé à corriger des consignes mal prises est récupéré sur la correction.

## Les trois temps, et ce qu’ils demandent

Le canevas familial est celui du « je fais / nous faisons / tu fais ». Il n’est pas une horloge : c’est une suite obligée.

**1. Le modelage — « je fais ».** Une démonstration courte, commentée. On montre un seul exemple (puis un contre-exemple) en explicitant les étapes. Le piège : vouloir tout dire. Un modelage de primaire tient rarement plus d’une dizaine de minutes, et se termine par une phrase de synthèse qui nomme l’obstacle à éviter.

**2. La pratique guidée — « nous faisons ».** On attaque un deuxième exemple, ensemble, en posant les questions de décision une par une : « et là, on pose quoi ? » Ce moment est celui où l’on trie : ceux qui ont suivi le procédé, et ceux qui l’ont récité.

**3. La pratique autonome — « tu fais ».** Quelques items, du plus proche de l’exemple au plus éloigné, et un retour rapide sur les deux pièges repérés lors de la pratique guidée.

On ajoute souvent un quatrième temps, en amont : un rappel des connaissances antérieures (cinq minutes, questions courtes, sur des acquis qui servent la séance). C’est aussi là que vit la révision spiralaire : une notion revue n’est pas une notion réapprise.

## Les prompts, qui écrivent ce que vous décidez

Les quatre prompts ci-dessous ne pensent pas la séance à votre place : ils écrivent la mise en mots. Vos réglages — le niveau, la notion, les prérequis, ce qui a bloqué la dernière fois — sont la matière première.

## Prompt 1 — Le script de modelage : « je pense à voix haute »

Le plus difficile à écrire, et le plus utile : personne ne parle naturellement comme il pense, encore moins devant 25 personnes.

<div class="prompt-block">
<span class="prompt-label">📋 Prompt — Script de modelage (je fais)</span>

Tu es enseignant du primaire et tu m’aides à préparer un modelage d’enseignement explicite sur : [notion, ex. poser une division dont le quotient a deux chiffres].

Niveau : [CE2 / CM1 / CM2]. Prérequis déjà vus : [lister 3 prérequis]. Erreur la plus fréquente observée chez mes élèves sur cette notion : [décrire sans nommer d’élève].

Écris un script de modelage de 8 minutes, en trois colonnes :
1. « Ce que je dis » — phrases courtes, à l’oral, sans jargon, formulées comme si je parlais à la classe.
2. « Ce que je montre » — ce qui s’écrit au tableau à ce moment-là, décrit précisément.
3. « La question que je pose » — une question de décision à chaque étape, dont la bonne réponse est connue de moi seul.

Contraintes :
- 6 étapes maximum, numérotées par ordre chronologique réel.
- L’étape 4 doit montrer explicitement l’impasse ou la fausse piste que les élèves vont naturellement suivre.
- Termine par une phrase de synthèse de deux lignes à dire à haute voix, avec l’obstacle à éviter en une phrase.
- N’invente aucune erreur réaliste d’élève nommé : décris seulement l’erreur type, sans prénom et sans effectif.

Ne produis pas de fiche de préparation administrative : seulement les trois colonnes du script.
</div>

Relu à voix haute la veille, ce script devient une préparation — pas un prompt qu’on lit en classe.

## Prompt 2 — Exemples et contre-exemples, avec les questions de vérification

Un exemple bien choisi enseigne, un contre-exemple enseigne davantage : il rend l’erreur visible avant que l’élève ne la commette.

<div class="prompt-block">
<span class="prompt-label">📋 Prompt — Banque exemples / contre-exemples + vérification</span>

Tu es enseignant du primaire, expert en enseignement explicite. Pour la notion : [notion]. Niveau : [niveau].

Produis un tableau à cinq colonnes :
1. Élément (exemple réussit ou contre-exemple défaillant) — au plus 6 lignes, 3 de chaque.
2. Pourquoi (ce qui le rend juste ou faux — la règle, pas l’intuition).
3. Ce que je dis pour le décrire en 15 mots maximum.
4. La question de vérification que je pose à la classe (une question à réponse unique, ouverte ou fermée).
5. La réponse attendue, et l’erreur qui, à cette question, signale exactement l’élève qui a mal suivi.

Puis ajoute, hors tableau :
- Deux questions de vérification supplémentaires à poser pendant la pratique guidée, formulées comme des questions de décision (« et maintenant, on fait quoi ? »).
- Une liste de 3 erreurs fréquentes sur cette notion, dans l’ordre où elles apparaissent d’habitude.

Contraintes : aucune référence à des élèves réels, aucun effectif, aucune anecdote. Vocabulaire du niveau demandé. Le tableau doit être prêt à imprimer en A4.
</div>

Ce tableau se prépare une fois par notion et se garde : c’est le genre de document qui sert toutes les années, contrairement à une fiche de séance.

## Prompt 3 — La pratique guidée depuis le niveau « nous faisons »

La pratique guidée échoue quand elle répète à l’identique le modelage. Elle réussit quand l’item change un seul paramètre à la fois.

<div class="prompt-block">
<span class="prompt-label">📋 Prompt — Pratique guidée graduée (nous faisons)</span>

Tu es enseignant du primaire et tu m’aides à concevoir la pratique guidée d’une séance d’enseignement explicite sur : [notion]. Niveau : [niveau].

Produis 6 items de difficulté croissante, du plus proche de l’exemple du modelage au plus éloigné, et pour chacun :
- l’énoncé exact de l’item, à écrire au tableau (60 caractères maximum) ;
- la question de décision que je pose à la classe avant de laisser chercher (« qu’est-ce qu’on vérifie en premier ? ») ;
- la réponse attendue, en une ligne ;
- la seule petite variation introduite par rapport à l’item précédent ;
- l’élève qui va bloquer, décrit par son type d’erreur (pas par son profil).

Contraintes : variations strictement additives — un seul paramètre change par item. Aucun item ne doit être résolvable par simple imitation de la réponse du précédent. La série doit tenir en 15 minutes au tableau, au rythme de la classe.

Termine par deux questions de synthèse à poser avant de passer à la pratique autonome : l’une sur la méthode, l’autre sur le raisonnement.
</div>

## Prompt 4 — Passer une séance existante au tamis

La façon la plus rapide de comprendre l’explicite : soumettre une de ses séances à un contrôle qui nomme les manques, sans réécrire la séance par-dessus.

<div class="prompt-block">
<span class="prompt-label">📋 Prompt — Audit explicite d’une séance existante</span>

Tu es formateur spécialiste de l’enseignement explicite. Je te donne ci-dessous le déroulé d’une séance de primaire que je vais mener : [coller le déroulé, sans nom d’élève ni de collègue].

Évalue-le uniquement sur ces six points, un par ligne, réponse par OUI / NON / PARTIEL, suivie d’une justification en une phrase :
1. L’objectif est formulé en langage d’élève, avec ce qu’il saura faire à la fin.
2. Un rappel des prérequis est prévu, avec des questions courtes de vérification.
3. Un modelage est prévu, avec les étapes du raisonnement explicitement commentées.
4. Des exemples et des contre-exemples sont prévus.
5. Une pratique guidée est prévue avant la pratique autonome.
6. La vérification de compréhension est prévue pendant la séance, pas seulement à la fin.

Puis, pour chaque NON et chaque PARTIEL, propose UNE modification minimale (formulée en consigne à faire en 3 minutes), pas une refonte. Enfin, indique la seule modification qui a le plus de rendement, et pourquoi.

N’invente aucun élément de la séance : si une information manque, écris « à préciser » plutôt que de la compléter.
</div>

## Limites honnêtes

**Le script ne fait pas la séance.** Le modelage se rejoue, avec un débit qui n’est jamais celui de l’écrit, des silences et des questions relancées. Lire le script des yeux du tableau produit le contraire de l’effet cherché.

**Tout n’est pas du modèle explicite.** Une séance de débat philosophique, un projet d’écriture longue, une démarche de recherche sur un document ne se scriptent pas. L’enseignement explicite excelle sur les procédures et les connaissances dont l’ordre est connu à l’avance ; il complète le reste plutôt qu’il ne le remplace.

**Vérifier coûte du temps, au début.** Une question de vérification dont on attend la réponse est une minute de plus ; c’est exactement la minute qui manque quand une notion se révèle non acquise deux semaines plus tard. Ce n’est pas un gain immédiat, c’est un solde.

**L’outil ne sait pas ce que vos élèves ont compris.** Il propose des erreurs fréquentes globales, jamais celles de votre classe. La mise à jour de la banque se fait par vous, après la séance, en une phrase sur le document.

## FAQ

### L’enseignement explicite, c’est un cours magistral ?

Non. La part magistrale se limite au modelage — dix minutes dans une séance de quarante-cinq — et elle est active : on y pose des questions à toute la classe, on y vérifie. Le reste est de la pratique, d’abord collective, puis individuelle.

### Faut-il tout script à la lettre ?

Le script existe pour être su, pas pour être lu. Écrire les étapes force à les hiérarchiser et fait apparaître les sauts invisibles ; à l’oral, trois phrases d’improvisation valent mieux qu’un texte débité.

### Et en maternelle, avec des élèves non lecteurs ?

Le procédé s’applique encore mieux : le modelage y est gestuel (montrer où on pose le doigt, comment on tient la paire de ciseaux, comment on cherche), et la vérification se fait par le corps, donc en un coup d’œil. C’est l’écrit du script qui change, pas la structure.

### Comment je fais la différence entre les élèves dans un cadre aussi guidé ?

Par la quantité plutôt que par le contenu, au début : moins d’items, plus de pratique guidée, même objectif. Les variantes de complexification pour les élèves qui ont terminé viennent après, une fois la pratique autonome acquise.

## Conclusion

L’enseignement explicite ne change pas ce que vous enseignez : il change ce que les élèves ont le droit de voir. Le raisonnement, les étapes, l’erreur anticipée, la vérification au moment où elle est encore utile. C’est une discipline de préparation, et c’est là que l’IA rend un service précis : elle écrit, vous jugez — la nuance, le niveau, la vitesse, à quoi la classe ressemblera dans quatre minutes.

Comptez vingt minutes pour un script de modelage, une dizaine pour une banque d’exemples et de vérification, et la même chose pour une pratique guidée graduée. Une séance, une fois, pour plusieurs années.

## Aller plus loin

- 📘 [Préparer ses cours avec l’IA : le guide complet](/article/preparer-ses-cours-ia-guide-complet/) — la méthode d’ensemble, de la programmation annuelle aux supports.
- 🛠️ [Améliorer une séquence existante avec l’IA](/article/ameliorer-sequence-pedagogique/) — reprendre ce qui est déjà écrit avant d’en écrire d’autres.
- 🧩 [Exercices différenciés : les construire avec l’IA](/article/exercices-differencies-ia/) — même objectif, plusieurs niveaux de guidage.
- 🚀 [Élèves rapides : complexifier au lieu d’occuper](/article/eleves-rapides-complexification-ia/) — ce qui vient après la pratique autonome.
- ⏱️ [Le workflow 30 minutes](/article/workflow-30min-sequence/) — préparer une séance complète avant le café.
- 🟣 [Apprendre à apprendre au primaire avec l’IA](/article/apprendre-a-apprendre-primaire-ia/) — le même modelage, appliqué au geste d’apprendre.
