# In arrivo

*Ma dove diavolo è il mio pacco?*

Une petite appli web (PWA) pour suivre ses commandes en ligne quand elles se multiplient : boutiques différentes, transporteurs différents, dates qui glissent.

## Ce qu'elle fait

- **Un écran qui trie tout seul** : *En retard*, *Aujourd'hui*, *À retirer*, *À venir*. Les colis reçus sont rangés en bas.
- **Saisie par collage** : on colle un mail, un message WhatsApp ou une notification (Cartes, appli d'une boutique…). L'appli y cherche la boutique, le transporteur, le numéro de suivi, le lien de suivi, le n° de commande, l'étape et la date annoncée, puis propose une fiche à vérifier.
- **Un message collé depuis l'accueil = une nouvelle commande** : aucune recherche automatique de commande existante ; les messages suivants s'ajoutent depuis la fiche.
- **Ajouter un message dans la fiche** : dans une commande existante, le champ « Ajouter un message » accueille la confirmation d'expédition (ou un report, un « prête à retirer »…). Les infos manquantes sont complétées ; si le message contredit une info déjà présente, l'appli montre les deux valeurs et on choisit. Une commande en plusieurs colis se gère à la main, une fiche par colis.
- **Historique des dates promises** : « Annoncée : 5 nov. → 8 nov. → 11 nov. (repoussée 2 fois) ». Une commande dont la date est dépassée passe en *En retard*.
- **Retrait en magasin** (Fnac, point relais) : lieu de retrait et date limite, avec une alerte quand elle approche.
- **Bouton « Suivre »** : ouvre la page de suivi du transporteur (bpost, PostNL, DPD, DHL, UPS, GLS, Colissimo, Mondial Relay, Chronopost, FedEx, Amazon), ou 17track quand le transporteur n'est pas reconnu.
- **« Comment ça marche ? »** : une explication repliable en bas de l'accueil.
- **Sauvegarder / Restaurer** : export et import des commandes dans un fichier JSON.

## Principes

- **Sans serveur, sans compte** : tout reste dans le navigateur (`localStorage`, clé `inarrivo_commandes`).
- **Pas de suivi automatique** : chaque transporteur a ses procédures, l'appli ne les interroge pas. Elle reconnaît le transporteur et ouvre sa page, on met l'étape à jour d'un geste.
- **Reconnaissance sans IA** : de simples motifs (numéros de suivi, dates en français, mots-clés), exécutés localement. Rien n'est envoyé nulle part.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli (HTML, CSS et JavaScript en un seul fichier) |
| `manifest.json` | Installation sur l'écran d'accueil |
| `sw.js` | Fonctionnement hors ligne |
| `icon.png`, `icon-192.png`, `icon-512.png` | Icônes |

## Mise à jour

À chaque déploiement, incrémenter `CACHE_NAME` dans `sw.js` (`inarrivo-v1` → `inarrivo-v2`…) pour que les téléphones récupèrent la nouvelle version.

## Installation sur iPhone

Ouvrir l'adresse dans Safari → bouton Partager → **Sur l'écran d'accueil**.

> Les données de l'appli installée et celles de l'onglet Safari sont séparées : utiliser toujours la même (de préférence l'appli installée).
