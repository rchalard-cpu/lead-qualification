# Guide — Trouver des sites WooCommerce utilisant FunnelKit (prospects français)

Objectif : obtenir un **CSV d'entreprises françaises** dont le site WooCommerce
utilise le plugin **FunnelKit** (`funnel-builder`), sans inspecter le code à la
main et **sans rien payer**.

Principe : HTTP Archive crawle chaque mois des millions de sites et publie tout
sur **Google BigQuery** (dataset public gratuit). On y cherche les sites qui
chargent `/wp-content/plugins/funnel-builder/`. Puis un script Python récupère le
nom de l'entreprise et ne garde que les sites français.

**Fichiers fournis avec ce guide :**
- `requete_funnelkit_autre_mois.sql` — la requête à lancer dans BigQuery
- `enrich_funnelkit.py` — le script d'enrichissement + filtre France

> 💡 Important : le résultat d'un mois de crawl est **figé**. Pour trouver
> d'AUTRES sites qu'un export précédent, il suffit de **changer le mois** dans la
> requête (voir Étape 2). Chaque mois ramène des domaines différents.

---

## Étape 1 — Accès BigQuery (5 min, gratuit, sans carte bancaire)

1. Va sur https://console.cloud.google.com et connecte-toi avec un compte Google.
2. Crée un projet (« New Project », nom quelconque).
3. Ouvre BigQuery : https://console.cloud.google.com/bigquery
   Le dataset `httparchive` est public, rien à importer.

Le quota gratuit est de **1 To (1000 Go) de données traitées par mois** — la
requête ci-dessous reste très en dessous.

## Étape 2 — Lancer la requête (et choisir le mois)

1. Dans BigQuery, clique **+ Compose new query**.
2. Copie la requête principale de `requete_funnelkit_autre_mois.sql`.
3. **Choisis le mois** sur la ligne `WHERE date = '2026-04-01'`. Mets un autre
   mois que ceux déjà exportés (ex. `'2026-03-01'`, `'2026-02-01'`…). Les dates
   sont toujours le **1er du mois**.
   - En cas d'erreur « no data / table not found » : la requête utilitaire (dans
     le fichier `.sql`) liste les mois disponibles.
4. **Vérifie le coût** : en haut à droite, « Cette requête traitera X Go ». Tant
   que c'est **< 1000 Go**, c'est gratuit.
5. Clique **Run**.

Résultat : une table `site_url | domaine` de tous les sites FunnelKit crawlés ce
mois-là.

## Étape 3 — Exporter en CSV

Au-dessus des résultats : **Save results → CSV (local file)**.
Si le CSV local est grisé (trop de lignes), choisis **Google Drive** ou **BigQuery
table** puis exporte. Nomme-le par ex. `funnelkit_avril.csv`.

## Étape 4 — Enrichir + filtrer la France (script Python)

Sur un Mac, ouvre le **Terminal** (Cmd+Espace → « Terminal »).

**a) Installer les librairies (une seule fois) :**
```bash
pip3 install requests beautifulsoup4
```
Si erreur « externally-managed-environment », ajoute `--break-system-packages` :
```bash
pip3 install requests beautifulsoup4 --break-system-packages
```

**b) Se placer dans le dossier** contenant `enrich_funnelkit.py` ET le CSV
exporté (mets-les dans le même dossier, ex. le Bureau). Tape `cd ` puis glisse le
dossier depuis le Finder dans le Terminal, Entrée. Par ex. :
```bash
cd ~/Desktop
```

**c) Lancer le script :**
```bash
# uniquement les entreprises françaises
python3 enrich_funnelkit.py funnelkit_avril.csv -o funnelkit_avril_france.csv --france-only

# (ou tous les sites, avec une colonne is_france oui/non)
python3 enrich_funnelkit.py funnelkit_avril.csv -o funnelkit_avril_tous.csv
```
Remplace `funnelkit_avril.csv` par le nom exact du fichier (astuce : tape les
premières lettres puis `Tab` pour l'autocomplétion).

Le CSV final contient : `domaine`, `url`, `nom_entreprise`, `is_france`,
`indices_france` (preuves : tld_fr, siren_siret, tva_fr, mentions_legales,
lang_fr…), `funnelkit_confirme`, `statut`.

Le filtre France attrape aussi les `.com/.store/.shop` français (via SIREN/SIRET,
TVA `FRxx`, mentions légales, langue `fr`).

---

## Éviter les doublons entre plusieurs mois

Après avoir traité plusieurs mois, fusionne les CSV en gardant une ligne par
domaine. Dans le Terminal, tous les CSV dans le même dossier :

```bash
head -1 funnelkit_avril_france.csv > tous_uniques.csv
tail -q -n +2 *_france.csv | sort -u -t, -k1,1 >> tous_uniques.csv
```

## Bon à savoir

- **Couverture** : HTTP Archive crawle surtout les sites ayant un minimum de
  trafic (liste CrUX de Chrome). Bonne nouvelle en prospection : ce sont des
  prospects déjà actifs. Les toutes petites boutiques peuvent manquer.
- **Élargir** : relancer sur plusieurs mois (Étape 2) est le meilleur moyen d'en
  trouver davantage. Ajouter `client IN ('desktop','mobile')` élargit aussi (voir
  variante dans le `.sql`, mais ça coûte plus cher).
- **RGPD / prospection B2B** : le script lit uniquement des pages publiques.
  Respecte les règles CNIL (intérêt légitime, opt-out simple, pas d'emails
  personnels type prenom.nom@gmail).
- **Réglages script** : `--workers 12` pour la vitesse ; `TIMEOUT` modifiable en
  tête de fichier si beaucoup de sites « injoignable ».
