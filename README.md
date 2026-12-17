# Plan de com Activation C1 · Saramba Manorina

Outil de planning en ligne du plan de communication d'activation C1 du projet Saramba Manorina (EAGER 2.1).

- **Lecteur** : consulte le plan sans identifiant (chronologie, semaine, synthèse, historique).
- **Éditeur** : entre avec un identifiant et un mot de passe, puis **propose** des modifications.
- **Validateur** : valide ou rejette les propositions. Rien ne change dans le plan sans validation.
- **Historique** : chaque décision est conservée (qui a proposé, qui a validé, avant / après, commentaire).
- **Export Excel** du plan, avec un onglet « Historique ».

## Contenu du dossier

```
index.html               la page
css/style.css            charte Saramba Manorina (vert Eager, Baloo, Poppins)
js/config.js             LE fichier de réglages (hébergement, identifiants)
js/store.js              enregistrement des données (Claude, Supabase ou démonstration)
js/app.js                fonctionnement de l'outil
data/plan-initial.json   le plan importé de l'Excel (24 actions, budget 16 985 000 Ar)
supabase/schema.sql      création de la base pour le site autonome
supabase/seed.sql        chargement du plan initial dans la base
img/, fonts/             logos et polices
```

## Mettre le dossier sur GitHub

1. Sur github.com, cliquez **New repository**, donnez un nom (ex. `plan-com-c1`).
   Choisissez **Private** si vous laissez le mot de passe dans `js/config.js` (voir Sécurité).
2. Sur la page du dépôt vide : **uploading an existing file**, glissez **tout le contenu** du dossier
   (pas le dossier lui-même), puis **Commit changes**.

Le dépôt sert alors de sauvegarde et de version de référence du code.

## Trois façons de faire tourner l'outil

### 1. Sur Claude (version actuelle)

Rien à faire : l'outil en ligne sur claude.ai utilise la base partagée de l'artefact.
Les droits viennent du bouton **Partager** de l'artefact :

| Invité par e-mail comme… | Rôle dans l'outil |
|---|---|
| Lecteur (Viewer) ou lien public | Lecteur |
| Contributeur (Contributor) | Éditeur : propose |
| Éditeur (Editor) ou propriétaire | Validateur : propose et valide |

Il faut avoir un compte claude.ai connecté pour voir les données.

### 2. GitHub Pages en démonstration (lecture seule)

Sur GitHub : **Settings > Pages > Branch : main / root > Save**.
Sans base de données configurée, le site affiche le plan initial de `data/plan-initial.json` en lecture seule.

### 3. Site autonome : GitHub Pages + Supabase (gratuit)

Les lecteurs consultent sans aucun compte ; éditeurs et validateurs ont de vrais comptes.

1. Créez un compte et un projet sur [supabase.com](https://supabase.com) (offre gratuite).
2. **SQL Editor > New query** : collez `supabase/schema.sql`, **Run**. Puis `supabase/seed.sql`, **Run**.
3. **Authentication > Providers > Email** : désactivez « Confirm email ».
4. **Authentication > Users > Add user** pour chaque personne. Pour l'identifiant
   `kom.eager`, l'e-mail est `kom.eager@saramba.local` (le domaine est réglé dans `js/config.js`).
   Supabase exige au moins 6 caractères : le mot de passe `kom` est trop court, choisissez-en un plus long.
5. **SQL Editor** : donnez un rôle à chaque compte (remplacez l'e-mail et le nom) :
   ```sql
   insert into public.membres (user_id, nom, role)
   select id, 'Équipe com', 'editeur' from auth.users where email = 'kom.eager@saramba.local';

   insert into public.membres (user_id, nom, role)
   select id, 'Riveltd', 'validateur' from auth.users where email = 'riveltd@saramba.local';
   ```
6. **Project Settings > API** : copiez **Project URL** et la clé **anon public** dans `js/config.js` :
   ```js
   supabaseUrl: 'https://xxxx.supabase.co',
   supabaseAnonKey: 'eyJ...',
   ```
7. Envoyez le fichier modifié sur GitHub, puis activez **Settings > Pages** comme au point 2.
   Le site est en ligne à l'adresse `https://<votre-compte>.github.io/plan-com-c1/`.

La clé « anon public » peut être publique : ce sont les règles de `schema.sql` qui protègent les données.

## Sécurité : à savoir

- Dans la version Claude, l'écran « Éditeur » (`kom.eager` / `kom`) n'est qu'un **écran d'accès** :
  le mot de passe est écrit dans `js/config.js`, lisible par qui ouvre la page. La vraie protection,
  c'est le partage de l'artefact (qui peut proposer, qui peut valider).
- Sur un dépôt GitHub **public**, videz `editeurIdentifiant` et `editeurMotDePasse` dans `js/config.js`
  ou gardez le dépôt privé.
- En mode Supabase, seuls les comptes Supabase comptent ; ces deux valeurs ne servent plus.

## Comment marche la validation

1. Un éditeur modifie une case ou une fiche : cela crée une **proposition** (en pointillés orange dans la chronologie).
2. Le validateur l'ouvre dans l'onglet **Validations** : il voit l'avant / après, ajoute un commentaire, **valide** ou **rejette**.
3. Validée : la modification s'applique au plan. Dans tous les cas, la décision entre dans l'**historique**.
4. **Paramètres > Règle des 4 yeux** : si elle est cochée, un validateur ne peut pas valider ses propres propositions.
   Sinon il le peut, mais l'historique les marque « Auto-validée ».

## Modifier le plan initial

`data/plan-initial.json` sert au mode démonstration et a généré `supabase/seed.sql`. Une fois la base en service,
les modifications se font dans l'outil, pas dans ces fichiers.
