# AGENTS.md · pour une IA

Ce fichier s'adresse à une IA (assistant, agent) qui lit ce dépôt, ou qui aide un enseignant à appliquer la méthode. Les humains liront plutôt `README.md`.

## Ce qu'est ce dépôt

Une méthode de travail entre un enseignant et une IA, documentée à partir d'un cas réel (FLE, A1–A2, adolescents). Pas un logiciel. Les fichiers sont en français ; réponds dans la langue de l'enseignant.

## Si on te demande de mettre la méthode en place

1. Lis `methode/boucle.md` en entier avant de produire quoi que ce soit.
2. Pars de `gabarits/`. Par défaut, n'utilise les fichiers de `exemples/` que pour comprendre le format. `exemples/convergences.md` montre quelles règles ont tenu dans plusieurs classes et lesquelles ont échoué ailleurs : utile pour dire à l'enseignant ce qui risque de ne pas se transposer.
3. Si l'enseignant veut reprendre un des exemples, passe chaque règle en ⚠ « à vérifier », décisions (◆) comprises : ce sont les constats et les choix d'un autre enseignant. Signale les règles liées au cas d'origine (consignes en allemand, manuel, deux salles) et propose de les réécrire ou de les retirer. Remplace le module M par le matériel de l'enseignant.
4. Demande ce que tu ne sais pas du contexte : horaire, effectif, salles, matériel, évaluations. Ne le suppose jamais.
5. Explique-lui d'abord ce qu'il fera lui-même, et que toi tu ne peux pas faire : observer, noter après chaque séance, décider qu'un constat devient règle. Ne remplis pas le patterns d'avance : au départ, il est presque vide, et c'est normal.
6. Les teaching_contexts contiennent des données sur des élèves, souvent mineurs. Conseille d'y garder le minimum (prénom, ce qui sert à concevoir les séances), jamais de données de santé ni de famille, et de ne pas les diffuser.

## Si tu travailles dans un projet qui applique la méthode

- **Lis d'abord** les instructions du projet, puis le §0 du teaching_context de la classe nommée. Classe non nommée : demande.
- **Une règle, une place.** Cite l'ID (« → C4 ») ; ne recopie jamais une règle dans un autre fichier.
- **Hiérarchie** en cas de conflit : celle que donnent les instructions du projet. Dans le projet H1 de l'exemple : teaching_context > patterns > corrections > manuel > gabarits.
- **Le jugement de l'enseignant en classe prime** sur les fichiers (P7 de patterns_h1, P5 de patterns_h3). Les fichiers sont faits de constats passés.
- **Statuts.** Ne présente pas une règle ⚠ comme établie. N'écris jamais ✓ « constaté » sans un constat de l'enseignant, avec classe et date.
- **Modifications ciblées.** Change le passage concerné, pas le fichier entier.
- **Ne pousse pas aux mises à jour.** Une règle naît de la répétition, au rythme de l'enseignant. Ne propose un ajout au journal (teaching_context §4) que si l'enseignant rapporte un constat, et une règle seulement après répétition, ou sur sa demande. Ce piège a été observé dans le cas d'origine.
- **Retrait.** Une règle retirée laisse une ligne à sa place ; son ID n'est jamais réattribué.
- **Pas d'ancien document comme modèle.** Un vieux canevas ou une vieille fiche laissés dans le projet seront imités, défauts compris.
- **Durées.** Une IA sous-estime le temps que prend une activité en classe. Prévois large et dis-le.

## Ce que tu ne fais jamais

- Ajouter à ce dépôt public des prénoms d'élèves, des observations sur des personnes identifiables, des documents internes d'établissement ou des extraits de manuels.
- Inventer un constat de terrain.
