# TiniDrop

[English](README.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · **Français** · [العربية](README.ar.md) · [日本語](README.ja.md)

Data rooms et liens suivis pour les levées de fonds et les transactions.

TiniDrop est un produit hébergé de pitch et de data room, basé à Würzburg, en Allemagne. Un fondateur envoie un pitch deck, une proposition ou un dossier de due diligence, puis voit qui l'a ouvert, quelles pages ont été lues et si la personne a signé. Les analyses par page, les signatures, les NDA et les liens investisseurs sont réunis sur un seul compte. Quand le pitch doit être une page plutôt qu'un PDF, le même compte héberge le HTML et le ZIP.

**[tinidrop.com](https://tinidrop.com)** · Würzburg, Allemagne · Anglais, espagnol, portugais, allemand, français, arabe, japonais

<p align="center">
  <img src="assets/homepage.png" alt="Page d'accueil de TiniDrop" width="820" />
</p>

## Data rooms

Les data rooms commencent avec Pro, avec 3 salles. Pro Max ajoute des salles illimitées et des autorisations au niveau des fichiers, avec des dossiers, des questions-réponses écrites, un journal d'audit et des tâches de transaction. La salle est conçue pour la due diligence, de la seed à la Series A, à un prix publié, depuis le même compte qui a déjà envoyé le pitch deck. Pro Max propose un essai gratuit de 14 jours.

## Liens investisseurs suivis

Les PDF, pitch decks, propositions et contrats s'ouvrent dans le navigateur. Le destinataire ne télécharge aucun fichier et ne crée pas de compte. Le nombre de vues est inclus dans Free. Les offres payantes ajoutent qui a ouvert le lien, quand, et un e-mail quand la personne revient. Pro ajoute le temps passé sur chaque page.

<p align="center">
  <img src="assets/scene-link.png" alt="Copier un lien partageable" width="520" />
</p>

## Signatures et verrous

Solo peut exiger une signature avant l'ouverture du fichier. Pro ajoute la signature multipartite et un NDA que le lecteur accepte avant l'ouverture du fichier. Mot de passe, lecture seule, filigrane, capture d'e-mail et protection contre les captures d'écran sont sur le même lien.

<p align="center">
  <img src="assets/scene-pdf.png" alt="Lire un document dans le navigateur" width="520" />
</p>

## Pages de pitch

Un dossier de fichiers se téléverse en un ensemble. Le HTML, et un ZIP contenant `index.html`, devient un site en ligne sur `*.tinidrop.app`. Le domaine personnalisé pour les sites web commence avec Starter, et pour les documents avec Pro. Un build statique est une démo hébergée : HTTPS, sans Git, sans CI.

<p align="center">
  <img src="assets/scene-upload.png" alt="Téléverser un fichier depuis votre bureau" width="520" />
</p>

Solo et les offres supérieures incluent aussi une API, des webhooks et des liens de demande de fichiers, pour que l'autre partie puisse renvoyer un fichier sans compte. Il existe une [CLI](https://github.com/TiniDrop/cli) et une [documentation API](https://tinidrop.com/api-docs).

## Tarifs

Prix mensuels du produit actuel. La facturation annuelle est disponible sur le site. Pas de carte pour Free. Les fichiers sont stockés dans l'UE.

| Offre | Prix | Inclus |
| --- | --- | --- |
| **Free** | $0 | 5 Mo par fichier, 1 fichier + 1 site web, liens de 30 jours, QR, nombre de vues, PDF/HTML dans le navigateur |
| **Starter** | $7 | Liens permanents, sans marque TiniDrop, 25 Mo, qui a consulté, alertes e-mail, domaine personnalisé pour les sites web |
| **Solo** | $15 | Mot de passe, désactiver le téléchargement, signature eSign obligatoire, URL personnalisée, API, webhooks, demandes de fichiers, 75 Mo |
| **Pro** | $35 | Data rooms (3), analyses par page, NDA, filigrane, eSign multipartite, domaine personnalisé pour les documents, 5 places d'équipe |
| **Pro Max** | $99 | Data rooms illimitées, autorisations au niveau des fichiers, journal d'audit, Q&R, protection contre les captures d'écran, 10 places d'équipe, essai gratuit de 14 jours |

[Comparaison complète](https://tinidrop.com/pricing)

## Dépôts publics

Le produit lui-même est privé. Voici les éléments publics.

| Dépôt | |
| --- | --- |
| [TiniDrop](https://github.com/TiniDrop/TiniDrop) | Ce profil |
| [cli](https://github.com/TiniDrop/cli) | `tinidrop deploy ./dist` |
| [brand](https://github.com/TiniDrop/brand) | Logo et couleur |
| [templates](https://github.com/TiniDrop/templates) | HTML à compresser en ZIP et à héberger |
| [examples](https://github.com/TiniDrop/examples) | Site Sweet Delights et un exemple de NDA |
| [security](https://github.com/TiniDrop/security) | Comment signaler une vulnérabilité |

## Contact

[hello@tinidrop.com](mailto:hello@tinidrop.com) · [tinidrop.com](https://tinidrop.com) · [API](https://tinidrop.com/api-docs) · [LinkedIn](https://linkedin.com/company/tinidrop) · [X](https://x.com/tinidrophq) · [Instagram](https://www.instagram.com/tinidrop/) · [Facebook](https://www.facebook.com/p/TiniDrop-61590698865356/)
