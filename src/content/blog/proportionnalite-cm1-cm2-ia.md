---
title: "Proportionnalité au CM1-CM2 : préparer des séances qui font comprendre, avec l'IA"
description: "Proportionnalité CM1-CM2 : distinguer linéarité additive et multiplicative, installer le retour à l'unité, préparer ses séances avec des prompts IA."
category: "Préparer"
pubDate: 2026-12-08
---

La proportionnalité est un des rares chapitres où un élève peut réussir tous les exercices d'un contrôle et ne rien comprendre. Il a repéré qu'« on multiplie par le même nombre », il applique, ça tombe juste — et deux mois plus tard, devant un problème de vitesse ou de recette, il additionne les grandeurs et se trompe. Le savoir-faire est là, la notion non.

Pour l'enseignant, la difficulté est double : il faut faire vivre plusieurs situations avant de nommer la notion, et il faut résister à la tentation du « tableau + règle de trois » qui produit justement cet automatisme vide. C'est un terrain où l'IA est réellement utile — non pour expliquer à la place du prof, mais pour produire vite la banque de situations, de contre-exemples et de variantes dont ce chapitre a besoin.

<div class="essential-box">
<strong>L'Essentiel en 30s</strong>
<ul>
<li><strong>Le vrai objectif</strong> : que l'élève sache <em>reconnaître</em> une situation de proportionnalité avant de savoir la calculer — le calcul vient après.</li>
<li><strong>Le piège n°1</strong> : la linéarité additive. « 2 cahiers coûtent 3 €, donc 4 cahiers coûtent 6 € » fonctionne, mais l'élève en tire « +2 cahiers = +3 € » et l'applique partout.</li>
<li><strong>L'ordre qui marche</strong> : situations vécues → tableau de valeurs → retour à l'unité → coefficient → écriture mathématique.</li>
<li><strong>Ce que l'IA ne remplace pas</strong> : le choix des situations ancrées dans la classe, l'observation des procédures des élèves, et l'évaluation — toujours humaine.</li>
</ul>
</div>

## Pourquoi la proportionnalité résiste autant

Trois mécanismes se cumulent, et les comprendre change la façon de préparer ses séances.

D'abord, la proportionnalité n'est pas une règle de calcul mais une **propriété de la situation**. L'élève doit décider si elle s'applique — et cette décision ne se lit pas dans les nombres, elle se lit dans le contexte. Un prix au kilo est proportionnel, un prix de place de cinéma ne l'est pas, une taille d'enfant ne l'est pas. Tant que la séance ne travaille que des situations proportionnelles, l'élève apprend à calculer sans apprendre à distinguer.

Ensuite, l'élève arrive avec un outil qui marchait : la linéarité additive. Elle est vraie dans les situations proportionnelles (« je double la quantité, je double le prix »), donc elle est renforcée par le succès. Le moment où elle casse (une grandeur qui n'évolue pas avec l'autre, une situation non proportionnelle) est le seul qui compte, et il est souvent absent des exercices.

Enfin, la formalisation arrive trop tôt. Le tableau de proportionnalité, écrit avant que la notion ait de sens, devient une grille à remplir : l'élève cherche le nombre à mettre dans une case, pas une relation entre deux grandeurs. Le retour à l'unité — « combien pour un ? » — est pourtant la procédure la plus robuste et la plus transférable, y compris vers les pourcentages et les échelles.

## Trois leviers didactiques à installer avant tout calcul

**Faire trancher sur des couples de situations.** Par deux, les élèves classent des cartes « proportionnel / pas proportionnel » et doivent justifier. Le débat porte sur l'indice qui permet de décider : deux grandeurs qui varient ensemble ne suffisent pas. C'est ce raisonnement, plus que le calcul, qui est évaluable.

**Passer systématiquement par le « pour un ».** Avant d'autoriser le coefficient, exiger la phrase : « pour un cahier, c'est … € ». Cette phrase rend visible la relation et prépare le passage à l'écriture fractionnaire puis au coefficient, sans court-circuiter le sens.

**Varier les supports de la relation.** Tableau de valeurs, droite graduée, recette, plan à l'échelle : la même relation vue sous plusieurs formes évite que la notion se réduise à un seul format d'exercice. C'est aussi ce qui permet de vérifier qu'un élève a transféré.

C'est là que la préparation prend du temps : produire une banque de situations variées, des contre-exemples solides, des variantes de difficulté croissante. C'est exactement le travail que l'IA accélère.

## Ce que l'IA fait bien, ce qu'elle ne fait pas

Elle excelle sur la **génération de situations contextualisées** — recettes, sorties scolaires, tarifs, échelles, recettes de cantine — à condition qu'on lui impose les nombres et le niveau. Elle est également solide pour **fabriquer des contre-exemples** et pour **décliner un même problème en plusieurs niveaux** de difficulté, ce qui est le cœur de la différenciation sur ce chapitre.

Elle ne sait pas ce que vos élèves ont déjà rencontré, ni quelle procédure ils utilisent spontanément. Une situation inventée sans ancrage réel produit souvent des nombres qui tombent trop juste et masquent la difficulté. Et surtout : aucune production d'IA ne doit être donnée telle quelle à un élève du primaire sans relecture — les énoncés contiennent régulièrement des ambiguïtés ou des valeurs irréalistes.

Le bon réflexe : l'IA propose la matière, vous choisissez ce qui entre en classe, vous observez les procédures, vous évaluez.

## Quatre prompts pour préparer le chapitre

### 1. Construire une banque de situations à trier

<div class="prompt-block">
<span class="prompt-label">📋 Banque de situations « proportionnel / pas proportionnel »</span>

Tu es professeur des écoles. Prépare une banque de 16 situations numériques pour des élèves de CM1-CM2, à classer en deux familles : situations de proportionnalité et situations qui n'en sont pas.

Contraintes :
- 8 situations proportionnelles et 8 non proportionnelles, mélangées.
- Contextes variés et concrets : achats, recettes, déplacements, tarifs, échelles, cantine, sport.
- Nombres simples et réalistes, calculables mentalement ou avec un seul calcul posé.
- Chaque situation tient en une ou deux phrases, sans indice qui trahisse la réponse.
- Pour les situations non proportionnelles, varie les raisons : grandeur qui ne varie pas dans le même rapport, tarif dégressif, forfait, seuil.

Fournis ensuite un tableau de correction avec, pour chaque situation, la réponse et l'indice qui permet de justifier, formulé pour être lisible par un élève de CM2.
</div>

### 2. Générer des contre-exemples pour casser la linéarité additive

<div class="prompt-block">
<span class="prompt-label">📋 Contre-exemples « + de ceci = + de cela »</span>

Je travaille la proportionnalité en CM2. Mes élèves appliquent la linéarité additive : ils retiennent que si une quantité augmente de 2, l'autre augmente d'un montant fixe, et ils l'appliquent même quand ce n'est pas vrai.

Produis 10 énoncés courts conçus pour mettre cette procédure en défaut, avec pour chacun :
1. l'énoncé,
2. la réponse correcte,
3. la réponse erronée que produirait la linéarité additive,
4. une explication de 2 phrases, niveau CM2, pour l'après-coup en collectif.

Varie les contextes et évite les cas où le piège est visible dès la lecture des nombres.
</div>

### 3. Décliner un même problème en trois niveaux

<div class="prompt-block">
<span class="prompt-label">📋 Différenciation sur une même situation</span>

Voici une situation de proportionnalité destinée à des CM1-CM2 : « À la coopérative de l'école, 5 stylos coûtent 4 €. »

Décline-la en trois versions :
- Version A (élève en difficulté) : nombres ronds, une seule étape, question guidée en deux temps, avec la phrase « pour un, c'est … » à compléter.
- Version B (niveau attendu) : la situation telle quelle, avec deux questions dont une qui demande de justifier la procédure.
- Version C (élève rapide) : la même relation, mais avec une donnée manquante à retrouver et une question de comparaison avec un tarif différent.

Pour chaque version, précise l'objectif visé, la procédure attendue et l'erreur typique à surveiller. N'ajoute aucune consigne pédagogique générale.
</div>

### 4. Préparer l'évaluation et sa grille

<div class="prompt-block">
<span class="prompt-label">📋 Sujet d'évaluation + grille de compétences</span>

Conçois une évaluation de fin de séquence sur la proportionnalité pour un CM2, durée 30 minutes, sur 4 exercices :
1. un tri de situations (proportionnel / non proportionnel) avec justification,
2. un problème résolu par retour à l'unité,
3. un problème où le coefficient est un nombre décimal simple,
4. un problème non proportionnel à repérer et à écarter.

Pour chaque exercice, indique la compétence travaillée, le barème et les critères de réussite observables. Propose ensuite une grille à trois niveaux (acquis / en cours / à reprendre) avec des formulations neutres, utilisables telles quelles dans le livret.

Ne rédige pas les corrigés détaillés : je les ajouterai moi-même après avoir observé les procédures de mes élèves.
</div>

## Limites honnêtes

Aucun de ces prompts ne remplace l'observation en classe. La proportionnalité se joue dans les stratégies que les élèves inventent devant une situation nouvelle : c'est en les regardant faire, en ramassant les brouillons, en faisant expliciter les procédures que vous savez ce qui est réellement installé. Une séance bien préparée par IA mais non observée produit de belles fiches et peu d'apprentissages.

Les énoncés générés doivent aussi être relus un par un : l'IA produit parfois des valeurs incohérentes (un prix au kilo qui n'existe pas, une échelle absurde), et un énoncé faux détruit la confiance dans l'exercice. Comptez dix minutes de relecture pour une banque de seize situations.

Enfin, la calculatrice et les outils numériques ne doivent pas court-circuiter le retour à l'unité. L'objectif du chapitre est un raisonnement, pas un résultat.

## FAQ

### À quel moment introduire le tableau de proportionnalité ?

Après plusieurs situations traitées par retour à l'unité. Le tableau doit arriver comme un outil de mise en forme d'une relation déjà comprise, pas comme le point de départ du chapitre. En CM1, il peut rester optionnel ; en CM2, il devient un support de raisonnement.

### Faut-il enseigner la règle de trois ?

Pas comme recette première. Le coefficient de proportionnalité est utile et doit être nommé, mais il vient après la procédure « pour un ». Un élève qui ne sait faire que la règle de trois se retrouve bloqué dès qu'une donnée manque ou que la situation n'est pas proportionnelle.

### Comment évaluer sans refaire un contrôle de calcul ?

En proposant des tâches de tri et de justification, et en demandant d'écrire la procédure utilisée. Un élève qui choisit la bonne opération sans pouvoir expliquer pourquoi n'a pas encore la notion. La grille du quatrième prompt est faite pour cela.

## Conclusion

La proportionnalité s'installe quand l'élève apprend à décider avant de calculer. C'est un chapitre qui demande beaucoup de matière — situations variées, contre-exemples, variantes — et c'est précisément le temps que l'IA peut vous rendre. Le vôtre reste ailleurs : dans le choix des situations qui parlent à votre classe, dans l'écoute des procédures et dans l'évaluation.

## Aller plus loin

- 🧮 [Fractions et nombres décimaux au CM1-CM2 : préparer des séances avec l'IA](/article/fractions-decimaux-seances-ia/) — le prolongement naturel de la proportionnalité, notamment pour les coefficients décimaux.
- 📐 [Grandeurs et mesures au primaire : préparer ses séances avec l'IA](/article/grandeurs-mesures-seances-ia/) — échelles, conversions et unités, qui croisent la proportionnalité.
- 🧩 [Situations-problèmes en maths : préparer des séances avec l'IA](/article/situations-problemes-maths-ia/) — la structure d'énoncé qui fait raisonner plutôt que calculer.
- 🎯 [Exercices différenciés : en générer avec l'IA](/article/exercices-differencies-ia/) — pour décliner une même situation en plusieurs niveaux.
