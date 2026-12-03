# IBSA — Cahier de texte numérique v48

**International Bilingual School of Africa — Ouagadougou** · Année 2026-2027 · Décembre 2026

Application web d'une seule page (`index.html`) publiée sur Vercel depuis ce dépôt GitHub. Les données sont partagées via Supabase. Aucune étape de compilation.

## Nouveautés v48
- **Comptes 2026-2027** : enseignants du secondaire alignés sur le fichier Personnel_Planning ; Salifou Coulibaly, Issiaka Ganame, Francis KY et Aïssatou Bagani retirés ; Maria Souli (K3 et G1).
- **Emplois du temps sur la page de chaque enseignant** : secondaire = toutes ses classes ; primaire = ses deux classes.
- **Appel par créneau** sur chaque cours ; **Parole ouverte 7h30-8h00** chez le professeur principal de chaque classe du secondaire (désignation dans la page Classes, plusieurs professeurs possibles).
- **Progression par trimestre** (T1, T2, T3, année) téléversée depuis l'accueil de l'enseignant, suivie par la direction.
- **Notes partagées** avec la direction (table `notes_evaluations`).
- **Remise à zéro** unique des séances et des notes au premier chargement de chaque appareil (copie de sécurité conservée dans le navigateur).
- **G10 (9 élèves) et G10 B (18 élèves)** séparées.
- **Refonte graphique** (phase 1) : palette bleu nuit / bleu électrique / turquoise / orange, police Inter intégrée au fichier, menu à icônes, accueil enseignant.

## Fichiers du dépôt
```
├── index.html           ← Application complète v48
├── config.js            ← URL et clé Supabase (ne pas remplacer)
├── parents.html         ← Espace parents (QR codes des classes)
├── logo.png             ← Logo IBSA
├── vercel.json          ← En-têtes de sécurité, pas de cache sur la page, pas d'indexation (facultatif)
├── netlify.toml         ← Ancienne configuration Netlify (ignorée par Vercel)
├── _redirects           ← Ancienne configuration Netlify (ignorée par Vercel)
├── SETUP-SUPABASE.md    ← Configuration initiale de Supabase (colonnes, tables, buckets, RLS)
└── README.md            ← Ce fichier
```

## Mettre à jour
1. Remplacer `index.html` dans GitHub (Add file > Upload files) et valider par **Commit changes**.
2. Vercel republie automatiquement (onglet Deployments, environ une minute).
3. Recharger la page avec Ctrl + Maj + R (sur téléphone : fermer puis rouvrir le navigateur).

Ne remplacez jamais `config.js` par un autre fichier : il contient la connexion à votre projet Supabase.

## Base de données (Supabase)
Ordre d'exécution des scripts de la v48 (SQL Editor), fournis à part dans `scripts_supabase` et **à ne pas mettre sur GitHub** :
1. `01_migration_v47_autonome.sql` — sauvegarde, remise à zéro des séances, `notes_evaluations`, `prog_files` (trimestre), `home_teachers`, buckets. Efface séances et notes à chaque exécution : ne pas relancer une fois l'année commencée.
2. `02_comptes_et_roles_v47.sql` — comptes et rôles ; affiche les mots de passe provisoires une seule fois.
3. `03_professeurs_principaux.sql` — professeurs principaux de G6 à G12.

Les étapes de `SETUP-SUPABASE.md` (colonnes de `seances` et `appels`, tables `prog_files` et `edt_files`, politiques RLS, buckets) restent valables. Pour que les parents puissent télécharger les pièces jointes depuis `parents.html`, les buckets doivent être **publics** (Supabase > Storage).

## Diagnostic rapide
Ouvrir la console du navigateur (F12 > Console) :
- `[Supabase] Client initialisé ✓` : la connexion fonctionne.
- `[Supabase] config.js manquant ou incomplet` : `config.js` a été remplacé ou est vide. Restaurer le vôtre.
- Le bandeau de l'accueil affiche **Synchronisation active** (données partagées) ou **Mode local seulement** (Supabase indisponible : les données restent sur l'appareil).

## Sécurité
- Ce dépôt doit rester **privé** : la liste des élèves est incluse dans `index.html`.
- Le site publié est accessible à toute personne qui connaît son adresse : ne la diffusez pas hors de l'école.
- Ne jamais mettre la clé `service_role` dans `config.js` ni dans aucun fichier du dépôt.
- Ne jamais déposer ici de fichiers d'identifiants ou de mots de passe.
- Ne pas modifier `DATA_RESET_ID` dans `index.html` : cela effacerait de nouveau les données locales de tous les appareils.

**Conçu pour IBSA Ouagadougou · Burkina Faso · Décembre 2026 · v48**
