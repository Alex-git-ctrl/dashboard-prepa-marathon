# Sub-4 à Barcelone : contexte pour Claude Code

Tableau de bord de préparation au marathon. Alex Gourdou court son premier
marathon, le Zurich Marató de Barcelona, dimanche 14 mars 2027, objectif
sous 4h00 (5:41/km). Page publique :
https://alex-git-ctrl.github.io/dashboard-prepa-marathon/

Ce fichier documente ce qui ne se déduit pas du code seul : les décisions,
les dates, les conventions, et le "pourquoi" derrière les choix de conception.
La documentation "pourquoi" vit déjà largement dans les docstrings des
scripts (`scripts/*.py`) — les lire avant de modifier un module, elles sont
denses et à jour.

## §0. Règle absolue : pas de tiret cadratin ni demi-cadratin

Interdit partout dans ce projet : code, contenu généré, commits, ce fichier.
Utiliser un point, deux points, une virgule ou une parenthèse à la place.
Cette règle est appliquée explicitement dans le prompt système envoyé à
Claude pour les résumés de séance (`scripts/resume_ia.py`) et documentée
dans `design/apple-style-reference.md`.

## Le plan

- **10 km** de calibration : samedi 26/09/2026 (semaine 3)
- **Semi-marathon**, Bois de Vincennes (Paris) : samedi 05/12/2026
  (semaine 13) — jalon de décision, c'est lui qui fixe l'allure marathon
  retenue. Initialement prévu le 25/10/2026 (semaine 7), déplacé au
  05/12/2026 le 20/09/2026 : tout le bloc base/construction entre le 10 km
  et le semi a été réétalé en conséquence (voir plus bas).
- **Marathon de Barcelone** : dimanche 14/03/2027 (semaine 27), départ 8h30
  Plaça de Catalunya, parcours plat

27 semaines, 5 blocs (voir `scripts/build_plan.py` pour le détail semaine
par semaine) :
1. S1-13 : Base aérobie, 10 km et semi (base prolongée, travail semi-pace
   introduit en S9-11, taper S12, course S13)
2. S14-16 : Récupération et fondation marathon (1 semaine de récup puis
   reprise du volume avec les zones recalibrées sur le semi)
3. S17-20 : Construction spécifique (allure marathon, seuil, décharge avant
   le bloc suivant)
4. S21-24 : Pic de volume et test 30K (semaine 23 = test clé à allure
   marathon) — inchangé
5. S25-27 : Affûtage — inchangé

Les blocs 4 et 5 (S21-27) n'ont pas bougé : seul l'étalement des blocs 1 à 3
a changé pour absorber le report du semi. La phase de construction
spécifique passe de 8 à 4 semaines (S17-20 au lieu de S13-20) : plus courte
qu'avant, mais elle s'enchaîne directement sur le bloc de pic (S21-24), pour
un total de 8 semaines de travail spécifique + pic avant l'affûtage, ce qui
reste dans la norme d'une préparation marathon.

Contraintes réelles : 3 séances de course/semaine + 2 séances de musculation,
créneaux de semaine en pause déjeuner (40-45 min max), sortie longue le
samedi. Départ : 12 km/sem, 82 kg, référence 10 km en 48 min (estimée, jamais
courue avant le plan).

Le plan écrit à la main (`build_plan.py`) reste la référence d'ambition et
n'est jamais réécrit par l'adaptation automatique (`adaptation.py`) : celle-ci
ajuste au-dessus, sans effacer l'original.

## Calibration et allures : modèle Jack Daniels (`scripts/calibration.py`)

VDOT recalculé à chaque nouvelle course officielle (la plus récente fait foi,
pas la meilleure : c'est la forme actuelle qui compte). Les zones d'allure
(endurance fondamentale, marathon, seuil, 10 km, fractionné court) sont des
fractions de la vitesse à VO2max, pas des valeurs fixes : tout se recalcule
après chaque course. La cible marathon (5:41/km) est une **décision**, pas
une déduction physiologique : elle reste volontairement séparée des zones
calculées (`cible_marathon` vs `zones` dans la sortie de `calcule()`).

## Architecture / pipeline

```
Forerunner 265 + HRM-Pro Plus
        │  synchronisation native
   Garmin Connect
        │  partenariat officiel
   Intervals.icu          ← source unique de vérité
        │                   (+ API personnelle Garmin, seulement pour ce
        │                    qu'Intervals ne reçoit pas : voir plus bas)
        │  API HTTP (INTERVALS_API_KEY)
  GitHub Actions, ~7h13 et ~21h17 Paris (update.yml)
        │
  docs/metrics.json, docs/plan.json, docs/bilans.json, docs/resumes.json
        │
  scripts/build_site.py → docs/index.html (page complète) + docs/artifact.html (contenu seul)
        │
  GitHub Pages
```

Un second workflow, `export-garmin.yml`, va dans l'autre sens : il pousse les
séances planifiées vers le calendrier Intervals.icu (qui les synchronise vers
Garmin Connect). Il n'est **jamais programmé**, seulement déclenchable à la
main (bouton du dashboard, onglet Actions, ou `gh workflow run`) : écrire sur
le calendrier de quelqu'un doit rester un geste volontaire.

## Carte des scripts (`scripts/`)

| Script | Rôle |
|---|---|
| `inventory.py` | Diagnostic : liste les champs réellement dispo via l'API Intervals.icu, sans rien publier |
| `fetch_data.py` | Extraction Intervals.icu → `docs/metrics.json`, agrégats uniquement, jamais de GPS |
| `calibration.py` | VDOT et zones d'allure, modèle Jack Daniels |
| `build_plan.py` | Génère le plan 27 semaines → `docs/plan.json` |
| `adaptation.py` | Ajuste le plan selon observance + coût, sans écraser l'original ; n'ajuste jamais si les mesures manquent |
| `alerts.py` | Règles d'alerte : charge qui monte trop vite, dérive cardiaque qui stagne, VFC/FC repos qui se dégradent. Renvoie `None` tant que les données sont insuffisantes |
| `bilan.py` | Bilan hebdomadaire général ("où j'en suis, puis-je viser plus haut"). Contexte volontairement borné (27 semaines max, 10 dernières séances, 12 derniers points d'efficacité aérobie) pour que le coût n'explose pas avec l'historique |
| `resume.py` / `resume_ia.py` | Résumé par séance : via Claude (`ANTHROPIC_API_KEY`, modèle `claude-opus-5`) si dispo, sinon repli par règles, toujours étiqueté comme tel sur la page. Résumés cachés sur disque (`docs/resumes.json`), clés sur un hash du contenu de la séance |
| `seance_detail.py` | Détail d'une séance : splits au km, dérive, dynamique de course |
| `seances_type.py` | Décompose une semaine du plan en séances pas-à-pas avec allure cible, exportables vers Garmin |
| `sante.py` | Pas, sommeil, indice de fatigue (calculé comme déviation à la moyenne glissante de VFC/FC repos, pas en valeur absolue) |
| `garmin.py` | API personnelle Garmin : Body Battery, stress, phases et respiration du sommeil, statut VFC. Seulement ce qu'Intervals.icu ne reçoit pas ; cache cumulé dans `docs/garmin.json` |
| `journal.py` | Écrit le ressenti (RPE, douleur, fatigue) dans Intervals.icu, jamais en local |
| `build_site.py` | Assemble `docs/_template.html` + JSON + thème → `docs/index.html` et `docs/artifact.html` |
| `maj_locale.py` | Même enchaînement qu'Actions mais en local, pour que les résumés soient rédigés par Claude Code (abonnement) plutôt que par une clé API facturée au token |
| `export_garmin.py` | Pousse les séances planifiées vers Garmin via Intervals.icu ; ne supprime que ce qu'il a lui-même posé (suivi dans `docs/export_garmin.json`) |
| `set_secrets.py` | Envoie `.env` vers les secrets GitHub via `gh` (Intervals.icu obligatoire, Garmin facultatif) |

## Fichiers de données (`docs/`)

- `metrics.json` : seul fichier "brut" publié, agrégats et séries temporelles, **jamais de GPS ni de nom de lieu**
- `plan.json` : sortie de `build_plan.py`
- `bilans.json` : historique des bilans hebdomadaires (append-only)
- `resumes.json` : cache des résumés de séance, clé = hash du contenu
- `garmin.json` : cache des agrégats quotidiens de l'API Garmin (un objet par jour, aucune trace ni position). Indispensable : Garmin limite le sommeil à 28 jours par requête, et `metrics.json` est reconstruit de zéro à chaque collecte
- `export_garmin.json` : IDs des événements posés sur le calendrier Garmin, pour pouvoir les remplacer sans dupliquer
- `_template.html` : le gabarit source, avec placeholders `__THEME__`, `__PLAN__`, `__METRICS__` — **c'est ce fichier qu'on édite**, pas `index.html` ni `artifact.html` qui sont générés
- `index.html` : page complète générée par `build_site.py`
- `artifact.html` : même contenu, sans `<html>`/`<head>`/`<body>`, pensé pour être publié comme Claude Artifact
- `themes/<nom>.css` + `<nom>.json` : un thème = une palette/typo, jamais une réécriture de structure. Thèmes existants : `apple` (actif), `releve`, `sante`. Le thème actif est mémorisé dans `themes/actif.txt`

## Conventions et pièges connus

- **Encodage** : sur console Windows (cp1252), `build_plan.py` fait un
  `sys.stdout.reconfigure(encoding="utf-8", errors="replace")` sinon le
  récapitulatif final plante sur les accents après avoir quand même écrit le
  JSON — l'erreur donne l'impression à tort que la génération a échoué.
- **Français correct dans le contenu généré** : virgule décimale, pas de
  point (`resume_ia.py:_fr`). Toujours des accents complets, jamais de
  translittération.
- **Honnêteté avant tout** dans `adaptation.py` et `alerts.py` : quand les
  données manquent, on ne décide pas et on ne signale pas — on suit le plan
  d'origine et on le dit, plutôt que d'extrapoler.
- **Contexte borné** dans `bilan.py` : ne jamais envoyer un historique qui
  grossit sans limite vers un modèle ou un calcul, plafonner explicitement.
- **Confidentialité** : `.env` et `data/raw/` sont dans `.gitignore` (le
  dépôt est public). Ne jamais faire fuiter de coordonnée GPS ou de trace
  dans un fichier publié sous `docs/`.
- **`export-garmin.yml`** compare le flag `simulation` en bash sur chaîne
  brute, jamais dans une expression GitHub `${{ }}` : selon le typage
  (booléen vs chaîne), la comparaison peut être fausse dans les deux sens, ce
  qui produirait une "panne muette" (le job passe au vert, rien ne part sur
  la montre). Ne pas revenir en arrière là-dessus.
- **Changer le logo** : redessiner `docs/favicon.svg` et
  `docs/icons/icone-pleine.svg`, régénérer les PNG de `docs/icons/`, puis
  incrémenter `VERSION_ICONES` dans `build_site.py`. Sans ce numéro, l'onglet,
  l'écran d'accueil et l'app installée gardent l'ancienne icône en cache.
- **Cron GitHub Actions décalé** : les horaires `7h13`/`21h17` (au lieu de
  7h/21h) sont volontaires, pour limiter (pas supprimer) le retard que
  GitHub applique aux crons programmés sur les petits dépôts peu actifs.

## API personnelle Garmin : une source par donnée (`scripts/garmin.py`)

Branchée le 25/10/2026, quatre jours après l'ouverture par Garmin de son API
personnelle (gratuite, lecture seule, à la demande, sans webhook). Décision
prise avec Alex : **pas de bascule de tout le pipeline vers Garmin.**
Intervals.icu reste la source de vérité, parce que l'API Garmin ne sait ni
écrire sur le calendrier de la montre (`export_garmin.py` passe par
Intervals) ni recevoir le journal (`journal.py`), ne calcule ni charge ni
forme, et retire VO2max et Training Readiness.

La règle : **chaque champ a une seule source.**
- Intervals.icu : séances, streams, charge et forme, calendrier, journal,
  durée et score du sommeil, VFC, FC de repos, poids, VO2max.
- Garmin : Body Battery (pic, creux, recharge, dépense), stress de la
  journée, phases du sommeil (et la durée Garmin qui les englobe),
  respiration et FC pendant le sommeil, statut et plage normale de la VFC,
  besoin de sommeil du jour, minutes d'intensité, âge de forme ; par
  activité, Training Effect aérobie et anaérobie et sa dominante, Body
  Battery consommée, perte hydrique, meilleurs efforts (1 km au semi),
  SWOLF ; et les zones cardiaques réglées dans la montre, qui remplacent les
  bornes de repli de `seance_detail.py` (`regle_zones`).

`sante.construit(wellness, garmin)` applique cette règle : un champ Garmin
n'écrase jamais un champ Intervals. Les champs Garmin d'une activité sont
joints aux séances Intervals par `external_id`, qui vaut l'identifiant de
l'activité Garmin (`fetch_data.extras_garmin`). La charge d'entraînement
Garmin (EPOC) n'est pas reprise : celle d'Intervals fait foi.

**Les autres sports** (natation, vélo, foot, musculation) viennent
d'Intervals.icu, dans `metrics["autres"]` et `autres_minutes` par semaine.
Ils s'affichent (onglet Séances, tuile de la semaine sur l'accueil) mais ne
comptent ni dans le volume de course, ni dans l'observance, ni dans les
alertes de charge. Le bilan les reçoit (`autres_recentes`, borné à dix, et
`autres_min` par semaine), et l'accueil montre le temps d'activité tous
sports dans les tendances.

**Confidentialité des activités.** Le nom d'une activité contient la ville
(« Choisy-le-Roi eBiking ») et le résumé Garmin porte la position GPS de
départ et d'arrivée : rien de cela n'est copié. `garmin.CHAMPS_ACTIVITE` est
une liste blanche, et l'âge réel n'est jamais publié (seul l'âge de forme). Écart connu et assumé : la nuit du
25/10/2026, Intervals donne 8,8 h de sommeil et Garmin 7,7 h ; les autres
nuits concordent à 0,1 h. La tuile « Sommeil » reste celle d'Intervals, la
carte des phases dit qu'elle montre la durée Garmin.

Technique : la clé `GARMIN_PERSONAL_API_KEY` (`.env`, secret GitHub)
s'échange contre un jeton de 24 h (`POST
/personalapitoken-service/personal-api/personal-api-key/token`, en-tête
`Authorization: ApiKey <clé>`). Base `https://personal.connectapi.garmin.com`,
client de référence `github.com/garmin/connect-personal-api-python`. Le
sommeil est limité à 28 jours par requête (400 et corps vide au-delà) : tout
est tiré par tranches de 28 jours. **La clé expire au plus tard un an après
sa création (créée le 25/10/2026)** et se recrée à la main ; refusée, la
collecte continue sur le cache et la page affiche l'alerte « Clé Garmin
refusée ». Sans clé, rien ne casse : les courbes Garmin restent vides.

## Pauses : blessure, repos médical (`data/pauses.json`)

Un arrêt déclaré n'est jamais lu comme un manque de régularité. Le fichier
`data/pauses.json` (commité, lu par `adaptation.py` à chaque collecte, y
compris dans Actions) liste les pauses : début et fin inclus, un libellé, une
consigne. Jamais de diagnostic dedans : le dépôt est public.

Ce que fait une pause :
- les semaines touchées sortent de l'observance (la fenêtre remonte aux
  semaines d'avant) et de la règle de charge d'`alerts.py` ;
- pendant la pause, la décision vaut `pause`, la matrice est suspendue, les
  semaines entièrement couvertes sont réécrites à 0 km et n'ont aucune séance
  dans le programme (donc rien ne part vers Garmin) ;
- après, `reprise` : 50 %, 75 %, puis 100 % de la base courue avant l'arrêt,
  sans fractionné ni finale à allure ; puis `remontee` à +10 % par semaine
  jusqu'à rejoindre le plan. Une course ou un test arrête la remontée ;
- une alerte `info` annonce le repos (la page ne la compte pas comme une
  alerte), une alerte `attention` signale une sortie enregistrée pendant le
  repos, et une semaine de reprise se juge sur sa cible (alerte au-delà de
  +20 %) ;
- `bilan.py` reçoit les pauses, et sa consigne lui interdit de reprocher une
  semaine de repos ;
- une pause sans `fin` (`null`) est **ouverte** : elle attend un avis
  médical. Elle reste en cours, couvre au moins jusqu'à `fin_minimale` et
  toujours jusqu'à la fin de la semaine suivante, et AUCUNE reprise n'est
  calculée. Le jour où la fin est connue, la renseigner : la reprise se
  calcule seule. Le bilan n'a pas le droit d'annoncer une date de reprise.

Historique : repos médical prescrit du 04/10/2026 au 18/10/2026 (déclaré le
08/10/2026), puis, le 18/10/2026, arrêt prolongé sans date de fin en
attendant l'avis médical (au moins jusqu'au 08/11/2026). Aucune reprise n'est
programmée.

### Blessure de l'automne 2026 : jambe gauche, au-dessus de la cheville

**Sous-section privée : ne jamais la committer.** Le dépôt est public, et ce
sont des données de santé. Elle vit seulement dans le `CLAUDE.md` local ; un
commit de `CLAUDE.md` doit l'exclure (indexer une version sans elle).

Sources : ce qu'Alex a rapporté le 18/10/2026 (deux avis médicaux), sa fiche
« Rééducation cheville » du 03/10/2026 faite dans l'app Claude (artifact
https://claude.ai/artifact/TWwF1XoDfNyufwPBpskCs5), et les données de la
montre relevées le 18/10/2026.

**Antécédent : fracture de fatigue il y a environ six ans, à peu près dans
la même zone.** C'est un facteur de récidive : rampe prudente pour toute la
suite de la préparation, pas seulement pendant la reprise.

Symptômes, depuis début octobre 2026 :
- douleur juste au-dessus de la cheville gauche, côté extérieur, apparue
  après une course ;
- douleur à la marche et à la course, pas au repos ni la nuit ;
- douleur diffuse avec un pic sur un point précis, sans savoir s'il est sur
  l'os ou sur le tendon ;
- léger gonflement visible malgré la glace et les anti-inflammatoires ;
- depuis le 13/10 : douleur variable à la marche, environ 2/10 en fin de
  journée ;
- une reprise après 3 à 4 jours d'arrêt a réveillé la douleur, séance non
  terminée. Très probablement la sortie du 03/10 : 1,59 km en 10 min pour
  12 km prévus.

Avis médicaux :
1. Premier médecin : inflammation, deux semaines de repos, gel et
   anti-inflammatoire par voie orale, sans examen. Alex n'avait pas confiance
   dans cet avis. C'est lui qui a fixé le premier repos (04/10 au 18/10).
2. Second médecin : **fracture de fatigue probable**. Un à deux mois de
   repos, IRM prévue, renforcement musculaire autorisé, et une ampoule de
   vitamine D conseillée pour éviter une récidive.

**La prochaine étape clé est le résultat de l'IRM.** C'est lui qui fixera la
fin de l'arrêt (champ `fin` de `data/pauses.json`) et le protocole de retour.

La préparation :
- environ 20 km par semaine avant l'arrêt (18,3 km de moyenne sur S1 à S3
  dans Intervals.icu) ;
- le semi du 05/12/2026 est compromis. Il n'est pas retiré du plan : à
  décider avec Alex après l'IRM, sachant que c'est aussi le jalon qui fixe
  l'allure marathon (voir « Le plan ») ;
- pendant l'arrêt : natation, Vélib électrique quand c'est possible,
  renforcement musculaire.

Données de la montre pendant l'arrêt (04/10 au 17/10) : aucune course depuis
le 03/10, aucune douleur notée dans le journal Intervals.icu, 2 500 à
10 600 pas par jour. VFC très basse deux nuits, 53 ms le 10/10 et 49 ms le
17/10 (avec 4,5 h de sommeil), pour 85 à 100 ms d'habitude.

La fiche « Rééducation cheville » du 03/10 a été écrite AVANT les avis
médicaux, sur l'hypothèse d'un tendon. Son principe reste utile (progresser
par critères, règle de douleur sur 10), mais elle ne s'applique pas telle
quelle à une fracture de fatigue : la course-marche et les exercices en
charge sur la jambe attendent l'avis médical. Ce qu'elle contient :
- quatre étapes, chacune avec son critère de passage : repos relatif (la
  marche ne fait plus mal) ; renforcement sous 3/10 de douleur (20 montées
  sur pointes sur une jambe, sans douleur) ; course-marche, 1 min de course
  et 1 min de marche, 10 fois (3 séances sans douleur, ni pendant ni le
  lendemain) ; course continue à +10 % par semaine au plus, ni fractionné ni
  côtes les deux premières semaines ;
- quatre exercices : isométrique mollet, montées sur pointes lentes,
  cheville à l'élastique, équilibre sur une jambe ;
- la douleur sur 10 : de 0 à 2 on continue, 3 est acceptable si c'est passé
  le lendemain matin, à 4 et plus on recule d'une étape ;
- reconsulter si : gonflement, douleur vive sur un point précis de l'os,
  douleur la nuit ou au repos, pas d'amélioration nette en deux semaines.
  Gonflement et point précis étaient déjà là, d'où le second avis.

Après l'IRM :
- renseigner `fin` dans `data/pauses.json` avec la date donnée par le
  médecin ;
- confronter la reprise automatique (50 %, 75 %, puis 100 % de 18,3 km, en
  footings continus) au protocole du médecin AVANT qu'elle ne s'affiche. Le
  protocole médical prime sur le calcul : s'il demande de la course-marche
  ou une progression plus lente, adapter `adaptation.py` d'abord ;
- trancher avec Alex le sort du semi du 05/12.

## En local

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
cp .env.example .env        # remplir INTERVALS_API_KEY et INTERVALS_ATHLETE_ID
.venv/Scripts/python scripts/fetch_data.py
.venv/Scripts/python scripts/build_site.py
```

Changer de thème : `python scripts/build_site.py --theme releve` (mémorise
le choix) ou `--liste` pour voir ce qui existe.

Envoyer le plan sur la montre : `python scripts/export_garmin.py` (simulation
par défaut) puis `--envoyer` pour écrire réellement, après avoir vérifié dans
Intervals.icu (section Garmin) que "Upload planned workouts to Garmin
Connect" est coché.

## Écarts résolus le 20/09/2026

Deux écarts entre le dépôt et un résumé fourni par Alex depuis l'app Claude
(hors Claude Code) ont été tranchés par Alex :

- Poids de départ : **82 kg** confirmé (c'était déjà la valeur dans le dépôt).
- Semi-marathon : confirmé à **Bois de Vincennes, Paris**, mais déplacé au
  **05/12/2026** (au lieu du 25/10/2026 initialement dans le dépôt). Le plan
  a été réétalé en conséquence, voir la section "Le plan" ci-dessus.

Le résumé de l'app mentionnait aussi un profil hors périmètre de ce dépôt
(musculation/calisthenics, basket, foot en loisir, douleur en supination) :
rien de tout ça n'est suivi ici, ce dépôt ne couvre que la course à pied.

## Sous-projet `CadranAlex/`

Cadran Connect IQ (Monkey C) pour la Forerunner 265, indépendant du pipeline
du dashboard. Il a son propre `CLAUDE.md` : le lire avant d'y toucher. Sa clé
de signature est exclue par `CadranAlex/.gitignore` (dépôt public).
