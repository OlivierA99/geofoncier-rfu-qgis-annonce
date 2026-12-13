# Géofoncier RFU – assistant de versement pour QGIS

> 🚧 **Version bêta en préparation.** Le code n'est pas encore public.

Le **Cabinet ABELLO, géomètre-expert**, développe un assistant pour **verser plus vite les limites au RFU** de Géofoncier, à partir de QGIS et de l'extension officielle « Géofoncier Éditeur RFU ».

## Aperçu

![Revue des sommets, plan en fond](images/demo_revue.gif)

*Captures réelles de l'extension dans QGIS. Les données affichées sont fictives.*

| | |
|---|---|
| **1. Le plan se cale tout seul en fond, sans IA ; la limite nouvelle est tracée en bleu.** Sommet rouge : nature à choisir. Sommet orange : nature proposée, à confirmer. | ![Vue d'ensemble](images/demo_1_vue_ensemble.png) |
| **2. Zoom sur chaque sommet.** Ici, un type inconnu de Géofoncier est signalé : sans cette alerte, il aurait été importé comme « Borne ». | ![Sommet à choisir](images/demo_2_sommet_a_choisir.png) |
| **3. Tout est confirmé, en vert.** Le fichier peut être transmis à l'extension Géofoncier ; l'envoi reste au géomètre-expert. | ![Tout confirmé](images/demo_3_tout_confirme.png) |

## L'idée : deux briques distinctes

**1. L'extension QGIS** – elle complète l'extension officielle Géofoncier.
- Plus de mot de passe à retaper : une connexion par jour, en un double-clic.
- QGIS s'ouvre, télécharge la zone, règle la projection et importe les sommets tout seul.
- Le plan PDF du dossier se cale tout seul en fond, **sans IA** : l'extension retrouve dans le plan les numéros des sommets, l'échelle et le trait de la limite.
- La limite nouvelle est tracée par-dessus ; on clique sur chaque sommet pour confirmer sa nature (borne, axe de mur, clou…).
- Le géomètre-expert vérifie et **reste seul à valider l'envoi**.

**2. Le skill** – un assistant IA (skill pour Claude), à côté de l'extension.
- Il retrouve le procès-verbal de bornage et contrôle que chaque limite est signée par toutes les parties. Limite non signée ou carence : pas de versement.
- Il vérifie que les noms des signataires correspondent aux propriétaires indiqués par les titres.
- Il relève les coordonnées des sommets et prépare le fichier d'import pour l'extension.

Le skill prépare et contrôle, il n'envoie rien. L'extension fonctionne aussi sans lui.

## Où en est-on

- [x] Premier versement réel réalisé avec l'outil
- [x] Calage automatique du plan PDF par l'extension, sans IA : premier essai réussi
- [x] Première version de l'extension : plan en fond, revue des sommets un par un
- [ ] Validation sur une série de dossiers
- [ ] Skill : contrôle du procès-verbal (signatures, noms par rapport aux titres)
- [ ] Skill : préparation du fichier d'import à partir du plan et du listing de points
- [ ] Ouverture du code

## Suivre le projet

Cliquez sur **Watch** en haut de cette page pour être prévenu de l'ouverture.

*Projet indépendant, non affilié à Géofoncier ni à l'Ordre des géomètres-experts.*
