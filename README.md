# FireForce
Conception d'une application permettant la gestion complète de quatre casernes de pompiers
(personnel, matériel et missions effectuées).
Cette application offre les fonctionnalités suivantes :
- Volet 1 : tableau de bord des missions en cours.
- Volet 2 : création d’une nouvelle mission puis affectation du matériel nécessaire ainsi que
des pompiers missions.
- Volet 3 : Visualisation en mode 1 à 1 des engins d’une caserne donnée.
- Volet 4 : gestion du personnel d’une caserne (données signalétiques, carrière et habilitations
des pompiers ). L’aspect « mise à jour » est réservé aux utilisateurs disposant de droits
d’administration.
- Volet 5 : Statistiques à destination du régulateur.

# Image
## Tableau de bord

<img width="1851" height="986" alt="image" src="https://github.com/user-attachments/assets/f8929c4a-4325-455b-86a3-3f8fca570b3b" />

## Nouvelle mission

<img width="1857" height="991" alt="image" src="https://github.com/user-attachments/assets/a08a763f-84e4-436b-ac12-74ee61db04d0" />

## Gestion engins

<img width="1854" height="989" alt="image" src="https://github.com/user-attachments/assets/f27667ad-2057-4d22-8182-3bb2e63af887" />

## Statistique

<img width="1853" height="987" alt="image" src="https://github.com/user-attachments/assets/3021b8c1-d69b-4222-8e1f-ea64aebba87a" />

## Gestion personnel

<img width="1852" height="981" alt="image" src="https://github.com/user-attachments/assets/eadba7a2-1558-4217-ac33-32075c8595ca" />

# Guide d'installation
outils necéssaire : Visual Studio Comunity

1) télécharger le zip du projet depuis le github
2) en raison des "Mark of the Web" appliqué par Windows
   * Clique droit sur Form1.resx
   * séléctionner "propriété"
   * dans l'onglet "général" cocher débloquer en bas à droite de la fenêtre
   * appuyer sur appliquer
   * ouvrir le projet "caserneWAVZ.sln"
4) déplacer la base de donné "SDIS67.db" dans le répertoire "caserneWAVZ/bin/debug"
   * si "caserne/bin" n'existe pas : compiler le projet --> cela le créera automatiquement
6) n'ayant pas d'executable, lancer le projet via Visual Studio Comunity

# Cahier des charges 
(<a href="./Document Annexe/Sujet SAE 24 Caserne - Session 2025.pdf">Consulter le cahier des charges</a>)


# Technolmogie utilisé : 
C#, .Net, WinForm, Sql
