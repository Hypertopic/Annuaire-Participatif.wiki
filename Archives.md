#Fonctionnalité : Ajout d'une fiche d'informations

## Existant
Actuellement, les info-bulles sont inutilisables car beaucoup de mots-clés ne sont pas compréhensible par tout le monde ce qui entrave la communication entre les enseignants-chercheurs et l'administration. De plus la trop grande liberté quant au remplissage des info-bulles par le personnel mène parfois à des débordements non-professionnels et ne renseigne pas forcément sur ce que l'on veut vraiment.
Par ailleurs, l'affichage des info-bulles, une fois remplies, encombre la page.

## Fonctionnalité proposée
### Description
Le bût serait de créer une fiche d'informations qui serait affichable ou non par un simple clic afin d'améliorer la lisibilité de l'affichage des personnes et la compréhension de leurs informations.

### Ajout/Edition des informations via le profil
1. L'utilisateur se connecte.
2. [Il va dans son profil](../issues/15).
3. Il remplit les champs du formulaire.
4. Il valide le formulaire.

### Recherche des informations d'un utilisateur
1. Lancer une recherche sur l'utilisateur recherché.
2. Le localiser
3. Étendre sa fiche d'information via un bouton "voir plus d'informations".

-------------------------------------------------------------------------------------------------

#Fonctionnalité : Ajout de nouveaux attributs

##Description
L'étudiant Baptiste B. souhaite enrichir son profil afin d'être contacté le plus rapidement possible. Il se rend donc sur l'annuaire participatif pour consulter sa fiche en mode édition afin d'ajouter un certains nombre d'attribut. Il renseigne donc son numéro de téléphone et l'email de la personne de référence.

-------------------------------------------------------------------------------------------------

#Fonctionnalité : Définir   Déterminer le niveau de compétences

##Description

L'étudiante Carine AGBEFOU souhaite modifier sa compétence en Symfony2 pour changer le niveau de compétence qui était à "Débutant" pour la passer en "Intermédiaire" parce qu'elle vient d'obtenir la certification en ligne sur le MOOC Symfony2 du site [https://openclassrooms.com](https://openclassrooms.com).

Elle se rend donc sur l'annuaire participatif pour consulter sa fiche en mode édition pour modifier le niveau de compétences pour "Symfony2".

Son conseiller UTT reçoit automatiquement une notification mail. Il prend contact avec Carine pour confirmer cette nouvelle compétence. Après avoir discuter avec Carine, l'étudiante, il confirme le niveau de compétence.

-------------------------------------------------------------------------------------------------

#Fonctionnalité : Gestion de projet via l'annuaire

Sur le trombinoscope:
- possibilité de créer un projet, avec titre, description et compétence requise pour le rejoindre, possibilité de limiter seulement aux étudiants ou professeurs
- pour un étudiant/professeur, possibilité de rejoindre un projet (demander de le rejoindre)
- pour le créateur du projet, possibilité d'accepter, refuser une demande
- possibilité de rechercher des projets (par titre, par créateur, pas contributeur ou par compétences nécessaires)
- possibilité d'inviter des membres de l'annuaire (et donc de les rechercher, pendant la création)
- possibilité de consulter la liste de tous les projets en cours
- possibilité de créer un fil de discussion (chat) pour le groupe de projet
- possibilité de créer des jalons pour un projet
- possibilité de commenter un projet ou une tâche relative au projet

-------------------------------------------------------------------------------------------------

#Fonctionnalité : Liste de compétences

## Description du scénario

M.Durant vient de finir une formation de 2 semaines sur AngularJS avec 2 de ses collègues Mme Cahier et M.Bic. Afin d'informer l'établissement de ses nouvelles compétences, M.Durant souhaite compléter l'annuaire participatif. Cependant M.Bic ayant attrapé la varicelle à la fin de la première semaine, il n'a pas pu assister à la seconde moitié de la formation.

### [Ajout de compétences](../issues/2)
 
version 0 :

1 - Bob a acquit une nouvelle compétence, la modélisation 3D. Il l'ajoute a son profil. Il n'y a aucune vérification du système. La compétence est enregistrée telle quelle.

version 1 :

1 - Bob a acquit une nouvelle compétence, REST et souhaite le renseigner dans l'annuaire pour participer éventuellement à des projets liés à ce domaine.

2 - Il saisit le mot clef webservice et le système lui propose le mot-clef 'REST'

version 2 :

1 - Bob a acquit une nouvelle compétence, REST et souhaite le renseigner dans l'annuaire pour participer éventuellement à des projets liés à ce domaine.

2 - Il saisit le mot clef webservice et le système lui propose le mot-clef 'REST'

3 - Le système lui propose aussi des compétences associées : JSON, XML... car 3 autres utilisateurs ont les mots-clefs webservice et REST.


### Proposition de compétences
6. M.Durant recherche le profil de Mme Cahier en renseignant son nom dans le champs de recherche associé
7. M.Durant sélectionne le profil de Mme Cahier parmi la liste des profils proposés en s'aidant de la photo de profil
8. M.Durant clique sur le bouton "Ajouter une compétence"
9. M.Durant renseigne "AngularJS" dans le champ texte prévu à cet effet
10. M.Durant valide sa saisie en cliquant sur le bouton "Enregistrer"
11. De manière analogue, M.Durant recommence les étapes 6 à 10 pour M.Bic

-------------------------------------------------------------------------------------------------

#Fonctionnalité : Recherche d'une personne par des critères

##Description

M. Jean DUPONT souhaite initier un projet pour mettre à jour le site étudiant [https://etu.utt.fr](https://etu.utt.fr) et ajouter de nouveaux modules. Pour ce faire, il a besoin de personnes ayant un certain nombre de compétences dans les technologies web (PHP5, Symfony2, MySQL). 

Etant donné que l'annuaire participatif est ouvert aux étudiants, il fait une [recherche pour avoir les personnes correspondants aux compétences voulues](../issues/1). Il obtient une cinquantaine de résultats, ce qui est beaucoup. 


Pour affiner sa recherche, [il décide d'ajouter dans sa recherche, un filtre sur les branches et les filières. Il choisit donc la branche ISI et la filière MPL](../issues/16). Il obtient une liste de 5 étudiants dont les profils correspondent aux critères. Il ordonne la liste selon les niveaux de compétences et imprime alors la fiche des étudiants pour les étudier et prendre directement contacte avec eux.

-------------------------------------------------------------------------------------------------
