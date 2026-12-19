# La méthode

## 1. Trois natures d'information, jamais mélangées

| Nature | Exemple | Fichier |
|---|---|---|
| **Fait** sur une classe | horaire, salles, effectif, position dans le manuel, dates d'épreuve | teaching_context, §0 à §3 |
| **Constat** de terrain | « plénière de 12', la classe décroche vers la 10e minute » | teaching_context, §4 (journal), daté |
| **Règle** de conception | « plafond de 8' pour la plénière » | patterns, avec ID |

Un teaching_context n'explique jamais pourquoi une règle existe. Un patterns ne contient ni prénom, ni horaire, ni salle.

## 2. D'un constat à une règle

1. L'enseignant observe et note, après la séance, en trois minutes au plus, dans une application de notes (Joplin dans le cas d'origine) : deux lignes de faits, une ligne de *registre*.
2. Une fois par mois, les notes entrent au journal du teaching_context : date, moment, fait, registre, et l'ID de la règle concernée. Ce rythme mensuel est voulu : il laisse le temps aux constats de se répéter ou non.
3. Un constat qui se répète dans **une** classe monte au profil du groupe (§2) ou de l'apprenant (§3), et sort du journal.
4. Un constat qui se répète dans **plusieurs** classes devient une règle de patterns. Dans le teaching_context, il ne reste que le renvoi.

L'IA aide à repérer la répétition et à formuler la règle. Elle ne décide pas qu'un constat est assez solide : l'enseignant décide.

**Fait et registre.** Une ligne du journal sépare ce qui s'est passé de ce que l'enseignant en comprend :

```
**18.08 · Séance 3** · production 7' sur 76 · *trois appariements d'affilée, monotonie ressentie* · → C4
```

Le fait reste ; le registre, en italique, peut être révisé. Une règle s'appuie sur des faits répétés, pas sur un registre.

**Ce qui vieillit.** Le profil du groupe (§2) est relu ligne à ligne à la 6e et à la 12e semaine : ce qui n'est pas reconfirmé sort ou descend en annexe. Les données de rentrée (auto-bilans, premières productions) vont en annexe et sont périmées à la 6e semaine, sauf reconfirmation.

## 3. Forme d'une règle

```
**C3** · La règle, en une ou deux phrases actives.
*Pourquoi :* le constat qui l'a fait naître.
✓ *Constaté :* classe, date.
```

Statuts, une ligne par sorte :

| | Statut | Sens |
|---|---|---|
| ✓ | *Constaté* | validé en classe, plusieurs fois (classe, date) |
| ✓ | *Une fois* | une seule observation, à reconfirmer |
| ◆ | *Décision* | un choix assumé de l'enseignant ; se révise, ne se « constate » pas ; jamais pour une affirmation causale |
| ⚠ | *À vérifier* | hypothèse non encore confrontée au terrain, avec sa provenance |
| ✗ | infirmé | ce qui a été essayé et n'a pas marché, gardé en liste |

La liste des ✗ compte autant que les règles : elle empêche de réessayer ce qui a échoué.

## 4. ID

- Une règle modifiée garde son ID.
- Une règle retirée laisse une ligne : `*C9 · retirée le JJ.MM.AAAA, → C4.*`
- Un ID n'est jamais réattribué.
- Les documents citent l'ID (« → C4 ») au lieu de réexpliquer la règle.
- Après un changement de règle, chercher l'ID et les termes modifiés dans tous les fichiers.

Les ID sont propres à un projet : C5 ici n'est pas C5 ailleurs.

## 5. Sections de l'exemple

P principes · C concevoir la séance · L lancer et coacher · X lexique · G grammaire · T tenir la classe · E évaluer · K contrôler · V traces · M manuel (module interchangeable). C'est le découpage du projet H1 ; le projet H3 a les mêmes sections, sans T ni V.

Chaque discipline adaptera X, G et M. Les autres sections se transposent comme catégories ; leurs règles, non : certaines tiennent au cas d'origine (consignes en allemand, manuel, deux salles).

## 6. Arbitrage

- Un principe (P) prime sur une règle de conception.
- À portée égale : ✓ *Constaté* et ◆ *Décision* > ✓ *Une fois* > ⚠ *À vérifier*.
- Une exception connue s'écrit dans la règle qui cède (*Exception :*).
- Le teaching_context prime sur patterns : une classe qui n'applique pas une règle le dit dans son §0.5.
- Devant la classe, le jugement de l'enseignant prime sur tout fichier. Il note ensuite ce qui s'est passé : c'est ainsi que les règles changent.

Une variante, dans le projet H3 de l'exemple : quand deux règles se contredisent à la conception, la plus prudente pour les élèves fragiles s'applique ; à défaut, la mieux établie. Le conflit se résout ensuite dans le texte des deux règles.

## 7. Révision

- **Règle ⚠ ou ✓ *Une fois* non confrontée depuis six semaines** : la valider, la reformuler ou la retirer. Une observation unique ne vaut pas mieux qu'une hypothèse.
- **Mise à l'épreuve des règles établies** (#DÉCENTRE dans l'exemple) : de temps en temps, trois règles ✓ ou ◆ au plus, confrontées au journal et aux ✗ ; pour chacune, ce qui la fragilise et la modification proposée. Rien ne change sans accord de l'enseignant.

Sans ce second mécanisme, seules les hypothèses sont révisées, et les règles établies ne le sont jamais.

## 8. Ce qui reste hors des fichiers

- L'historique : il est dans git, pas dans les fichiers ni dans leurs noms. Pas de numéro de version dans un fichier de travail.
- Les anciens documents de séance : on ne les laisse pas en exemple.

## 9. Plusieurs projets en parallèle

Un enseignant peut tenir plusieurs projets, par exemple un par niveau. Chacun a son patterns et ses ID. Une règle peut passer d'un projet à l'autre : elle prend un ID dans le projet d'arrivée, garde la mention de sa provenance (« reprise de patterns_h1 », « venue de H3 ») et repasse en ⚠, sauf ◆, qui reste ◆ puisque c'est le même enseignant qui décide.

Comparer les projets montre ce qui tient d'un contexte à l'autre et ce qui n'en dépend pas : voir [`exemples/convergences.md`](../exemples/convergences.md).

## 10. Pièges observés

| Piège | Parade |
|---|---|
| L'IA propose une mise à jour des fichiers après chaque séance, alors que l'enseignant avance à un rythme humain (constaté le 19.12.2026) | un constat seulement si l'enseignant le rapporte ; une règle seulement après répétition |
| Une règle recopiée dans deux fichiers diverge ; la version périmée l'emporte | une règle, une place ; on cite l'ID |
| Un ancien document laissé dans le projet est imité, défauts compris | ne pas laisser d'anciens documents comme exemples |
| Des règles importées d'un autre contexte passent pour établies | à la transposition chez un autre enseignant, tout repasse en ⚠, décisions comprises, avec sa provenance |
| L'IA sous-estime les durées en classe | une règle de durée dans patterns (C12 de l'exemple) |
| Un cadre qui change souvent paraît négociable aux élèves | une règle nouvelle à la fois ; le cadre bouge peu en cours de semestre (T8 de l'exemple) |
| Les seules règles révisées sont les hypothèses | une mise à l'épreuve régulière des règles établies (§7) |
| Une observation est attribuée à la mauvaise classe, surtout entre classes parallèles | une fiche par classe ; noter la classe à chaque ligne du journal |
| Une classe déjà connue est traitée comme figée | dater chaque ligne du profil ; relire à la 6e et à la 12e semaine |
| Une classe est réorganisée sur la base d'un seul passage | corriger le lancement suffit ; l'architecture se juge sur plusieurs séances |
