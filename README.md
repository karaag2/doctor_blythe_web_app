# Doctor Blythe

Interface de prise de rendez-vous médicaux : on cherche un praticien, on choisit un créneau, on suit ses consultations. C'est un projet de démonstration front-end, avec un cabinet, des médecins et des chiffres fictifs.

**Démo :** https://karaag2.github.io/doctor_blythe_web_app/

![Page d'accueil de Doctor Blythe](docs/apercu.webp)

## Ce que fait l'application

- **Annuaire :** recherche par nom et filtre par spécialité (cardiologie, chirurgie, dentisterie, pédiatrie, neurologie).
- **Réservation en deux étapes :** praticien, date et créneau, puis coordonnées du patient, avec validation des champs.
- **Mes rendez-vous :** panneau latéral pour consulter, annuler ou supprimer une réservation.
- **Contact :** formulaire validé côté client, avec un envoi simulé.

## Limites assumées

- Il n'y a pas de serveur : les rendez-vous sont enregistrés dans le `localStorage` du navigateur.
- Aucune donnée ne part vers un tiers, et aucun message n'est réellement envoyé.
- Les mentions affichées dans la page (certification, taux de satisfaction, délais) sont des textes de maquette.

## Stack

React 19, TypeScript, Vite 7, Tailwind CSS 4, wouter, Lucide.

## Architecture

```text
src/
  pages/LandingPage.tsx       assemble les sections et l'état d'ouverture des panneaux
  components/                 annuaire, carte praticien, réservation, rendez-vous, contact
  hooks/useAppointments.ts    lecture, ajout, annulation et persistance des rendez-vous
  types/medical.ts            types Doctor, Appointment et catégories
.github/workflows/deploy.yml  build puis publication sur GitHub Pages
```

Toute la logique de rendez-vous passe par le hook `useAppointments`. Pour enregistrer les réservations sur une vraie API, c'est ce fichier qu'il faut adapter : les composants ne connaissent pas le stockage.

## Lancer en local

Prérequis : Node.js 20.19 ou plus récent, et pnpm.

```bash
git clone https://github.com/karaag2/doctor_blythe_web_app.git
cd doctor_blythe_web_app
pnpm install
pnpm dev
```

L'application répond sur http://localhost:5173/doctor_blythe_web_app/. `pnpm build` vérifie les types puis génère le site dans `dist/`.

## Déploiement

Chaque push sur `main` lance le workflow GitHub Actions, qui construit le site et le publie sur GitHub Pages.

## Statut

Démonstration en ligne.

Développé par Amos Issa Yonli.
