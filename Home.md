Welcome to the caeli-project wiki!

| Nom  | Github |
| ------------- | ------------- |
| Ozcelik Baris  | baris-ux |
| ........  | ........ |
| ........  | ........ |
| ........  | ........ |
| ........  | ........ |
| ........  | ........ |

## Description des utilisateurs cibles

Ce projet est dédié aux personnes qui partagent un lieu de vie ou qui doivent organiser des tâches collectives.  

### Utilisateurs principaux
- **Couples** : qui souhaitent mieux répartir les tâches ménagères et garder une vision commune de l’organisation.  
- **Colocations** : qui ont besoin d’un système simple et transparent pour équilibrer les responsabilités et éviter les conflits.  
- **Ménages/Familles** : pour organiser les activités quotidiennes (courses, ménage, repas, rendez-vous), visibles par tous.  


## Déscription du projet 

Ce projet est une application mobile développée en React Native, conçue pour améliorer l'organisation des tâches au sein d'un foyer (famille, colocation, etc.).
Elle permet aux membres du foyer de créer, attribuer, et suivre efficacement les tâches ménagères ou quotidiennes à réaliser.

Chaque utilisateur peut :

<li>Créer des tâches avec des détails (titre, description, date, etc.)</li>
<li>Répartir les tâches entre les différents membres du foyer</li>
<li>Consulter le calendrier des tâches à venir</li>
<li>Suivre l’avancement de ce qui a été fait ou reste à faire</li>

L'application propose également un accès via un moniteur (écran partagé dans le foyer), sur lequel un membre peut se connecter et visualiser en temps réel les tâches assignées, le calendrier ou d'autres informations importantes.

L’objectif principal est de favoriser la communication et la répartition équitable des tâches dans un foyer, tout en simplifiant le suivi grâce à une interface intuitive accessible depuis un smartphone ou un écran partagé.

## Maquettes de l'application

Les maquettes de l’interface utilisateur ont été réalisées avec Figma.
Elles regroupent l’ensemble des écrans de l'application mobile ainsi que l’affichage prévu pour le moniteur partagé dans le foyer.

lien du figma : https://www.figma.com/design/DWFY4UBlnQS45ZmFmRBRZZ/Untitled?node-id=0-1&t=352vmdHeHVsv0W0n-1

## Objectifs et valeur ajoutée du projet

<li>Application dédiée au foyer : conçue spécifiquement pour gérer les tâches d’un foyer, colocation ou couple, contrairement aux applis généralistes.</li>
<li>Réduction des conflits : facilite la répartition et le suivi des tâches pour éviter les tensions.</li>
<li>Inclusivité : prend en compte les membres sans smartphone ou avec un téléphone ancien (enfants, personnes âgées).</li>
<li>Affichage partagé : un moniteur accessible à tous permet de consulter les tâches facilement, assurant une participation collective.</li>

## Liste des contraintes

### contraintes techniques 
- **Limitation de connexion** : le moniteur ne permet qu’à un seul utilisateur d’être connecté simultanément.  
- **Connectivité** : le moniteur doit être connecté en permanence au réseau → coupure internet = informations non mises à jour. 
- **Consommation électrique** : le moniteur et le système doivent rester économes en énergie, surtout si l'écran est allumé en permanence.