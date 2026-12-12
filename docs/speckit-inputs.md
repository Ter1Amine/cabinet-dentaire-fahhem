# Entrées Spec Kit — Cabinet dentaire

Textes à donner aux commandes Spec Kit, dans l'ordre. Issus de la discussion de cadrage du 04/12/2026.

---

## 1. `/speckit-constitution`

```
Crée la constitution du projet "Cabinet dentaire" avec ces principes :

1. Simplicité d'abord : l'application sert un seul cabinet et une seule dentiste. Pas de sur-ingénierie (pas de microservices, pas de CQRS, pas de bus de messages). On ajoute de la complexité seulement quand un besoin réel l'exige.

2. Données de santé locales : toutes les données restent sur la machine du cabinet. Aucun appel à un service externe ne transmet de données patient. Phase d'essai : pas d'authentification, mais l'architecture doit permettre d'en ajouter une plus tard sans réécriture (point d'entrée unique pour la sécurité dans l'API).

3. Sécurité du patient : les antécédents médicaux et allergies d'un patient sont toujours visibles (bandeau d'alerte) sur tout écran où l'on soigne ou prescrit pour ce patient.

4. Intégrité des données médicales : un dossier médical (consultation, acte, ordonnance) n'est jamais supprimé définitivement ; il est archivé. Le schéma de base évolue uniquement par migrations versionnées. Une sauvegarde de la base doit être possible en une commande.

5. Tests : la logique métier du backend est couverte par des tests unitaires ; chaque endpoint de l'API a au moins un test d'intégration contre une vraie base PostgreSQL (conteneur de test). Les parcours critiques du front (créer un patient, une consultation, une ordonnance) ont un test.

6. Lancement sans installation : toute l'application (front, API, base) démarre avec `docker compose up`. Rien d'autre que Docker n'est requis sur la machine du cabinet.

7. Interface en français : textes, formats de date (JJ/MM/AAAA) et numérotation dentaire FDI (11 à 48, 51 à 85 pour les dents de lait).
```

---

## 2. `/speckit-specify`

```
Application de gestion d'un cabinet dentaire, utilisée par une dentiste seule, en local, en phase d'essai.

Patients
- Fiche patient : identité (nom, prénom, date de naissance, sexe), contact (téléphone, email, adresse), mutuelle.
- Recherche rapide d'un patient par nom ou téléphone.
- Antécédents médicaux : liste de conditions à cocher (diabète, troubles de la coagulation/hémophilie, traitement anticoagulant, maladie cardiaque, hypertension, allergie pénicilline, allergie latex, allergie anesthésiques, autre allergie, grossesse, asthme, épilepsie, hépatite, VIH, traitement par bisphosphonates). La liste de conditions est modifiable par la dentiste. Plus un champ texte libre et un champ "traitements en cours".
- Les antécédents cochés et allergies apparaissent dans un bandeau d'alerte bien visible en haut de la fiche patient, de la consultation et de l'ordonnance.

Consultations et actes
- Chaque passage du patient est une consultation : date, motif, notes.
- Une consultation contient un ou plusieurs actes (ex. détartrage, extraction, soin carie, radio), chacun pouvant indiquer la ou les dents concernées (numérotation FDI) et une note.
- La fiche patient montre l'historique chronologique des consultations avec leurs actes.
- La liste des types d'actes est modifiable par la dentiste.

Ordonnances
- Depuis une consultation, la dentiste crée une ordonnance : liste de médicaments, chacun avec posologie et durée.
- Les médicaments viennent de sa propre liste, qui s'enrichit automatiquement : un médicament saisi une fois est ensuite proposé en autocomplétion.
- Ordonnances types (modèles) : ex. "post-extraction" remplit en un clic plusieurs médicaments avec leur posologie. Elle peut créer et modifier ses modèles.
- La fiche patient affiche les médicaments prescrits, avec la date et la consultation d'origine.
- Génération d'une ordonnance en PDF imprimable : en-tête du cabinet (nom de la dentiste, adresse, téléphone, numéro RPPS), nom et âge du patient, date, liste des médicaments avec posologie et durée, zone de signature. Les informations du cabinet sont saisies une fois dans un écran de paramètres.

Agenda
- Vue jour et vue semaine des rendez-vous.
- Un rendez-vous : patient, date/heure de début, durée, motif.
- Créer, déplacer, annuler un rendez-vous.
- Depuis un rendez-vous, ouvrir ou démarrer la consultation correspondante.

Hors périmètre de cette version
- Télétransmission Sécurité sociale / carte Vitale (nécessite un logiciel agréé).
- Paiements et facturation.
- Radios et images.
- Rappels SMS / email.
- Comptes utilisateurs et authentification (prévue plus tard).
- Alerte automatique de contre-indication médicament/allergie.
```

---

## 3. `/speckit-plan`

```
Stack technique :
- Backend : .NET 10 (LTS), ASP.NET Core Web API, EF Core avec le provider Npgsql, migrations EF Core.
- Génération PDF des ordonnances côté backend avec QuestPDF.
- Base : PostgreSQL 17, données dans un volume Docker nommé.
- Frontend : Next.js (App Router) en TypeScript, appelant l'API REST du backend.
- Docker Compose : trois services (db, api, web). `docker compose up` lance tout ; l'application est accessible sur http://localhost:3000.
- Sauvegarde : script de sauvegarde/restauration basé sur pg_dump vers un dossier local.
- Tests : xUnit + Testcontainers (PostgreSQL) côté backend ; Vitest + Testing Library côté front.
```

---

## Ensuite

`/speckit-clarify` (optionnel) → `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement`
