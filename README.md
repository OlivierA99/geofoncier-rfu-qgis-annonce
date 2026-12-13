# Géofoncier RFU – assistant de versement pour QGIS

> 🚧 **Version bêta en préparation.** Le code n'est pas encore public.

Le **Cabinet ABELLO, géomètre-expert**, développe un assistant pour **verser plus vite les limites au RFU** de Géofoncier, à partir de QGIS et de l'extension officielle « Géofoncier Éditeur RFU ».

## L'idée : deux briques distinctes

**1. L'extension QGIS** – elle complète l'extension officielle Géofoncier.
- Plus de mot de passe à retaper : une connexion par jour, en un double-clic.
- QGIS s'ouvre, télécharge la zone, règle la projection et importe les sommets tout seul.
- Le plan s'affiche en fond, la limite nouvelle par-dessus ; on clique sur chaque sommet pour confirmer sa nature (borne, axe de mur, clou…).
- Le géomètre-expert vérifie et **reste seul à valider l'envoi**.

**2. L'assistant IA** – un outil à part, à côté de l'extension.
- Avant tout versement, il lit le procès-verbal de bornage et contrôle que chaque limite est signée par toutes les parties. Limite non signée ou carence : pas de versement.
- Il lit le plan et propose la nature de chaque sommet.

L'extension fonctionne sans l'assistant IA : celui-ci prépare et contrôle, il n'envoie rien.

## Où en est-on

- [x] Premier versement réel réalisé avec l'outil
- [ ] Validation sur une série de dossiers
- [ ] Assistant IA : contrôle des signatures du procès-verbal
- [ ] Préparation automatique à partir du plan et du listing de points
- [ ] Extension : revue des sommets un par un, plan en fond
- [ ] Ouverture du code

## Suivre le projet

Cliquez sur **Watch** en haut de cette page pour être prévenu de l'ouverture.

*Projet indépendant, non affilié à Géofoncier ni à l'Ordre des géomètres-experts.*
