# Mémoire de classe
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25426369.svg)](https://doi.org/10.5281/zenodo.25426369)

**Du constat à la règle : enseigner avec une IA qui n'oublie pas votre classe.**

*English: [README.en.md](README.en.md).*

Une IA ne se souvient de rien d'une conversation à l'autre. Elle invente ce qu'elle ignore de votre classe et produit des fiches jolies et creuses. Cette méthode lui donne une mémoire : ce que vous observez en classe devient, peu à peu, des règles courtes et datées, rangées dans quelques fichiers texte. L'IA les relit avant chaque séance qu'elle vous aide à préparer.

La méthode vaut pour toute discipline. Elle est née en français langue étrangère, mais rien n'y est propre aux langues, sauf un module consacré au manuel, à remplacer.

Ce n'est pas un produit fini. C'est une version de travail qui évolue avec le terrain.

---

## À quoi ressemble une règle

```
C3 · Seules les premières minutes sont frontales. Plafond : 8 minutes
     par leçon, tout ce qui se fait tous ensemble compris.
     Pourquoi : au-delà de 8', une partie de la classe décroche.
     ✓ Constaté : 12' de plénière n'ont pas tenu (classe B, 23.11).
     ◆ Décision : plafond à 8' (23.11).
```

Une règle a un ID (C3), une raison, et un statut qui dit d'où elle vient : constatée en classe (✓), décidée par l'enseignant (◆), encore à vérifier (⚠). Ce qui a été essayé et n'a pas marché est gardé à part (✗), pour ne pas le réessayer. Ici, un premier plafond à 10 minutes a été abandonné.

## Essayer sans rien installer

Pas besoin de GitHub ni d'un ordinateur pour commencer.

1. Après une séance, notez en trois minutes ce qui s'est passé : ce qui a marché, où la classe a décroché, ce qui vous a surpris. Une note de téléphone suffit.
2. Avant de préparer la séance suivante avec votre IA, collez-lui vos notes et demandez-lui d'en tenir compte.
3. Quand la même chose revient dans plusieurs séances ou plusieurs classes, demandez-lui de la formuler en règle courte, avec sa raison. Gardez ces règles dans un seul document, que vous recollez à chaque fois.

C'est déjà la méthode. Les fichiers de ce dépôt servent à la tenir sur toute une année.

## Le problème

Travailler avec une IA sur la durée pose quatre problèmes :

- l'IA ne se souvient pas d'une conversation à l'autre ;
- une règle écrite à deux endroits finit par diverger, et la version périmée l'emporte au moment de produire ;
- un ancien document laissé en exemple est imité, défauts compris ;
- l'IA comble ce qu'elle ignore de votre contexte par des suppositions.

## Le principe

Trois sortes de fichiers, une seule place pour chaque information.

| Fichier | Contient | Change |
|---|---|---|
| **Instructions** du projet | où vit chaque règle, ordre de travail, ce qui prime en cas de conflit | rarement |
| **patterns** | les règles de conception, comme C3 ci-dessus | quand un constat se répète |
| **teaching_context**, un par classe | ce qui est vrai de cette classe : horaire, salles, groupe, journal de terrain | quand la classe change |

La boucle :

1. **Observer.** Après la séance, l'enseignant note ce qui s'est passé, en trois minutes.
2. **Consigner.** Le constat entre, daté, dans le journal du teaching_context de la classe.
3. **Formaliser.** Un constat qui se répète devient une règle de patterns, avec un ID stable.
4. **Citer.** Les documents de séance citent l'ID (« → C3 ») au lieu de recopier la règle.
5. **Réviser.** Une règle est confirmée, reformulée ou retirée. Retirée, elle laisse une ligne à sa place ; son ID n'est jamais réattribué.

Détails : [`methode/boucle.md`](methode/boucle.md).

## Ce que ça demande

De la discipline, surtout : noter après chaque séance. Sans observation de terrain, les fichiers restent vides. L'IA formalise, elle n'observe pas.

Et du temps humain. Une règle naît de la répétition, pas d'une seule séance. Une IA a tendance à proposer des mises à jour trop vite ; la méthode doit la freiner.

## D'où ça vient

Un cas réel : français langue étrangère, adolescents en formation commerciale en Suisse alémanique. Un seul enseignant, une IA (Claude, d'Anthropic) utilisée dans des « projets », c'est-à-dire des espaces qui gardent des fichiers d'une conversation à l'autre. D'autres IA offrent un espace semblable.

La méthode est née dans une classe du printemps 2026. Depuis août 2026, elle tourne en parallèle dans deux projets, soit cinq classes : deux classes de débutants (A1–A2, manuel *Français.com*) et trois classes plus avancées (A2 face à un manuel B1). Les deux fichiers de règles sont publiés, et une comparaison montre ce qui converge d'un projet à l'autre, ce qui diverge et ce qui a circulé : [`exemples/convergences.md`](exemples/convergences.md).

L'amélioration des cours, ressources et mise en œuvre, a été nette selon l'enseignant. Elle n'a pas été mesurée.

## Ce qu'on ne sait pas

- Un seul enseignant. Rien ne dit que la méthode tient avec un autre style d'enseignement.
- On ne peut pas séparer l'effet de la méthode de l'effet de l'explicitation : écrire ses règles oblige à les penser.
- Testé avec une seule IA.
- L'IA qui a aidé à construire ce système n'est pas un juge neutre de sa valeur.

## Utiliser les fichiers

1. Copier le dossier `gabarits/`.
2. Remplir un teaching_context par classe, en commençant par le §0 : horaire, salles, effectif, matériel.
3. Partir d'un patterns vide. On peut aussi reprendre un des exemples, mais chaque règle y repasse alors en ⚠ « à vérifier », décisions comprises : ce sont les constats et les choix d'un autre enseignant, rien n'a encore été vérifié chez vous. Certaines règles sont liées au cas d'origine (consignes en allemand, manuel, deux salles) et sont à réécrire ou à retirer.
4. Adapter `gabarits/instructions_projet.md`, le coller dans les instructions du projet de votre IA, et y déposer les fichiers.

Les teaching_contexts contiennent des données sur des élèves : ils restent privés.

## Contenu

```
README.md                  ce fichier (version de référence)
README.en.md               le même README en anglais
AGENTS.md                  pour une IA qui lit ce dépôt ou applique la méthode
CHANGELOG.md               évolution de la méthode, par version
CONTRIBUTING.md            comment participer
methode/boucle.md          la méthode en détail, et ses pièges
gabarits/                  fichiers vides à copier
exemples/patterns_h1.md    le patterns réel des deux classes de débutants, anonymisé
exemples/patterns_h3.md    le patterns réel des trois classes plus avancées, anonymisé
exemples/convergences.md   ce qui converge et diverge entre les deux projets
```

## Participer

Bienvenus : enseignants qui l'essaient ailleurs, dans une autre discipline ou à un autre niveau ; chercheurs en didactique ou en IA dans l'éducation. Voir [`CONTRIBUTING.md`](CONTRIBUTING.md).

Ce dépôt ne contient aucune donnée d'élève, aucun document interne d'établissement, aucun extrait de manuel.

## Auteur

Pierre Vaucher, enseignant de français langue étrangère, Suisse. Les règles des exemples citent « Pierre » : c'est lui.

## Citer

Vaucher, P. (2026). *Mémoire de classe : du constat à la règle, enseigner avec une IA qui n'oublie pas votre classe*. Zenodo. https://doi.org/10.5281/zenodo.25426369

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) : réutiliser et adapter librement, en citant la source et en partageant à son tour sous la même licence.

