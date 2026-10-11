# Auto Fix

Site vitrine pour un service d’entretien et de réparation automobile. Il présente les services, des projets réalisés et un formulaire de contact avec demande d’informations ou de rendez-vous.

## Fonctionnalités

- Page d’accueil avec présentation des services, de l’entreprise et des projets.
- Navigation responsive avec menu mobile.
- Page de contact reliée à Formspree.
- Choix du type de demande : information ou rendez-vous.
- Pour les rendez-vous, la date et l’heure sont demandées ; les dates passées sont désactivées.

## Technologies

- HTML
- CSS
- JavaScript
- Formspree pour la réception des demandes du formulaire

Aucune installation de dépendances ni compilation n’est nécessaire.

## Lancer le site

Ouvrir `index.html` dans un navigateur. Pour un aperçu plus proche d’un site hébergé, lancer un serveur local, par exemple avec l’extension **Live Server** de VS Code.

La page de contact est accessible depuis le menu ou directement en ouvrant `contact.html`.

## Formulaire de contact

Le formulaire de `contact.html` envoie les demandes à Formspree. Pour que l’envoi fonctionne, l’endpoint configuré dans son attribut `action` doit rester valide et le formulaire Formspree doit être activé.

Après un test, vérifier la boîte de réception associée à Formspree, y compris le dossier des courriers indésirables.

## Structure du projet

.
├── index.html
├── contact.html
├── README.md
└── assets/
├── css/
│ └── style.css
├── images/
└── js/
└── script.js
