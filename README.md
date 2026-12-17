# 🎳 Bowling 3D — 1 contre 1

Jeu de bowling **3D en ligne, 1 contre 1**, en français, dans un seul fichier `index.html` (aucun build).
Design « Neon Arcade v3.1 », rendu premium dans le navigateur : moteur Three.js moderne (modules ES,
post-processing **bloom** sur les néons/LED, antialiasing FXAA, tone mapping ACES, environnement PMREM
pour les reflets PBR), **reflet planaire** des quilles et de la boule sur la piste en bois verni
(texture haute résolution, flèches et points d'alignement incrustés), quilles haute qualité à
décalcomanie couronne, boule marbrée iridescente à trous biseautés avec ruban lumineux, et surtout
**deux bowleurs 3D animés** (maillots aux couleurs des joueurs) : ils tiennent leur boule pendant la
visée, font leur élan et leur lâcher synchronisés au lancer, célèbrent les strikes et accusent les
gouttières, pendant que l'adversaire regarde depuis le côté. Cadrage v3.1 : caméra de visée reculée
selon le format d'écran pour garder le bowleur en entier au premier plan (accueil, visée, élan,
tour adverse, du mobile portrait au grand écran). Trajectoire de visée en pointillés **rouges**
lumineux à contour sombre, anneau cible et balise rouges, bien visibles sur le bois clair.
Salle en profondeur : fermes de plafond,
masking units numérotés, grand écran LED suspendu, murs texturés, public avec bras levés (ola),
pistes voisines vivantes, light-show disco sur strike/spare, caméra cinématique (travelling au menu,
par-dessus l'épaule en visée, suivi au ras de la piste, zoom impact). Sons synthétisés (roulement,
choc des quilles, jingles strike/spare) avec bouton muet.

Niveaux de qualité automatiques (fps + appareil) : **haut** = bloom + reflet de piste + ombres 2048 ;
**moyen** (mobile/tablette par défaut) = bloom réduit, reflet conservé, ombres 1024 ; **bas** = sans
post-processing ni reflet, effets coûteux coupés, pour rester fluide partout.

## Modes de jeu

- **🌐 En ligne 1v1** : crée un salon, partage le lien d'invitation (`?room=XXXXX`) ou le code à
  5 caractères. La partie démarre automatiquement dès que le 2ᵉ joueur rejoint. Tours alternés
  synchronisés en direct : le lanceur diffuse les paramètres de son lancer, l'adversaire voit la même
  animation (physique déterministe) et le résultat officiel est confirmé par le lanceur. Visée de
  l'adversaire visible en direct. Revanche à la fin si les deux joueurs sont d'accord. Si un onglet
  passe en arrière-plan pendant les boules adverses, les lancers et résultats reçus sont mis en
  file (par numéro de séquence) et rejoués dans l'ordre au retour au premier plan.
- **🤖 Solo contre l'IA** : 3 niveaux (Facile / Moyen / Pro).
- **👥 2 joueurs sur le même appareil** : à tour de rôle.

À la création : partie **rapide 5 manches** ou **classique 10 manches** (l'invité voit le choix de l'hôte).

## Gameplay

Vrai scoring bowling : strikes, spares, dernière manche à 3 boules, tableau de score des 2 joueurs
toujours visible (et reporté sur les écrans 3D de la salle).

1. **Place ta boule** : ◀ ▶, glisser le doigt sur la piste, ou flèches du clavier.
2. **Vise** : flèche en pointillés avec trajectoire prévue, et choix de l'**effet** (la boule courbe
   en fin de piste quand l'huile ne la fait plus glisser).
3. **Puissance** : maintiens le bouton LANCER (ou Espace) et relâche dans la zone blanche.

Physique maison déterministe : roulement, hook, gouttière, collisions boule→quilles et quilles→quilles
en chaîne, rebonds sur le coussin arrière, quilles qui tremblent sans tomber… Vise la « poche » entre
la quille 1 et la 3 pour le strike !

## Classement

Le jeu cherche la table `public.bowling_scores` dans Supabase : si elle existe, classement en ligne
partagé (victoires, meilleur score, parties) ; sinon, classement local sur l'appareil, indiqué comme
tel dans l'interface. Pour activer le classement en ligne, exécuter une fois dans le SQL Editor de
Supabase (même projet que Basket 1v1) :

```sql
create table public.bowling_scores (
  match_id text not null,
  slot int not null,
  player_name text not null,
  score int not null check (score between 0 and 300),
  won boolean not null default false,
  created_at timestamptz not null default now(),
  primary key (match_id, slot)
);
alter table public.bowling_scores enable row level security;
create policy "lecture publique" on public.bowling_scores for select using (true);
create policy "insertion publique" on public.bowling_scores for insert with check (true);
```

## Technique

- Front : HTML/CSS/JS vanilla + [Three.js 0.170 (modules ES + addons officiels : bloom, FXAA, Reflector)](https://threejs.org) via CDN épinglé (jsDelivr),
  textures procédurales (bois, marbrures de boule, enseigne néon), ombres douces, brouillard léger,
  reflets d'environnement néon, qualité adaptative selon les fps, `devicePixelRatio` plafonné,
  zones sûres (encoche), gros boutons tactiles, responsive portrait/paysage.
- Backend : [Supabase](https://supabase.com) Realtime (presence + broadcast) sur le canal
  `bowling-room-<code>`, même projet et même clé *publishable* (destinée au navigateur) que Basket 1v1.
- La logique physique + scoring est isolée entre les marqueurs `BOWLING-CORE-START/END`,
  testable sous Node (partie parfaite = 300, etc.).

## Lancer en local

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Hébergement

Site statique : GitHub Pages (branche `main`, racine du dépôt) suffit.
