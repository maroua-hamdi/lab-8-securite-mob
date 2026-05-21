# LAB 8 : Analyse de posture et exposition d'applications mobiles avec BeVigil et Yaazhini

**Auteur :** Maroua HAMDI
**Cours :** Sécurité des applications mobiles

##  Vue d'ensemble et Objectifs
Ce document retrace les étapes de réalisation du Lab 8, dont l'objectif est d'effectuer une analyse de posture de sécurité et d'étudier l'exposition d'applications mobiles. Les analyses sont menées à l'aide de l'outil CloudSEK BeVigil (OSINT/Analyse en ligne) et de Yaazhini (Scanner APK/API local).



### Prérequis
- Connaissances de base en sécurité informatique
- Ordinateur avec accès à internet
- Accès aux outils BeVigil et Yaazhini
- APK pédagogique ou domaine autorisé pour l'analyse

---

##  Task 1 — Préparation du workspace et traçabilité

La première étape consiste à préparer un environnement de travail propre et à configurer la traçabilité de nos commandes via PowerShell.

Création du répertoire de portée (`00-scope`) :

<img width="2169" height="725" alt="pic1" src="https://github.com/user-attachments/assets/d8f5c6d2-6d7b-4200-bf78-ae412da36228" />


Mise en place de la journalisation et création des fichiers de logs et d'analyse (`commands.log`, `analyse_info.txt`) :

<img width="1632" height="293" alt="pic2" src="https://github.com/user-attachments/assets/ff839a53-8890-4b14-95d8-55f7216c3db7" />

---

##  Task 3 & 4 — Démarrage et collecte avec BeVigil

Utilisation de la plateforme BeVigil pour analyser l'application cible. 

Connexion au portail CloudSEK BeVigil :
<img width="950" height="461" alt="pic3" src="https://github.com/user-attachments/assets/b72c9687-33df-4143-9179-b0438b8addc8" />

Analyse de l'application **LabThreadsAsyncTask** (`com.example.labthreadsasynctask`). 
Le rapport met en évidence un score de sécurité de 9.2 avec la détection de certains points d'attention (Activités exportées, possibles secrets détectés).
<img width="946" height="443" alt="pic4" src="https://github.com/user-attachments/assets/2759235f-c470-49ac-855f-05030eaec8d4" />


---

##  Analyse locale avec Yaazhini

Utilisation de l'outil de scan de vulnérabilités Yaazhini (VegaBird Technologies) pour une analyse plus approfondie de l'APK.

Interface d'accueil du scanner Yaazhini :

<img width="671" height="446" alt="pic5" src="https://github.com/user-attachments/assets/6417bae4-2b64-4f7c-9683-7c5d707b9b2d" />

Résultats du résumé de scan pour l'application **Lab8_analyse_diva** (`jakhar.aseem.diva` - version SDK cible 23) :

<img width="901" height="471" alt="pic6" src="https://github.com/user-attachments/assets/e0b4cf14-596d-4014-8dc7-e41ab4bd70c8" />
