# Détecteur PSP — Guide équipe SDR

Outil interne : à partir d'un export HubSpot (ou d'une simple URL), il détecte
le **CMS** et le **prestataire de paiement (PSP)** de chaque lead pour prioriser
les calls. Tout se passe dans une page web locale, **sans terminal**, et les
fichiers ne quittent jamais ton Mac.

---

## 1. Installation (une seule fois, ~5 min)

1. Récupère le dossier `agent-qualification-leads` (transmis par Romain) et
   mets-le par exemple sur ton Bureau. **Ne rien renommer ni déplacer dedans.**
2. Double-clique sur **`INSTALLER.command`** et laisse faire (ça télécharge
   Python + un navigateur d'analyse, ~185 Mo).
3. Quand tu vois « ✅ Installation terminée », c'est bon.

**Si macOS bloque le fichier** (« impossible d'ouvrir… développeur non
identifié ») : clic droit sur le fichier → *Ouvrir* → *Ouvrir* quand même.
À faire une fois par fichier `.command`.

**Si « Python 3 introuvable »** : installe-le depuis
<https://www.python.org/downloads/> puis relance `INSTALLER.command`.

---

## 2. Utilisation au quotidien

1. Double-clique sur **`LANCER.command`**. Une fenêtre noire s'ouvre
   (**laisse-la ouverte**, c'est le moteur) et la page de l'outil s'affiche dans
   ton navigateur (`http://127.0.0.1:8787`).
2. Deux onglets :

### 📄 Fichier CSV (batch) — pour une liste de leads
- Glisse ton export HubSpot dans la zone (n'importe quel CSV avec une colonne
  site web / domaine, détectée automatiquement).
- Mode **Complet** (recommandé) : analyse rapide de tous les sites, puis le
  navigateur va « jusqu'au checkout » sur ceux qui résistent. Compte
  **1 à 3 min par site difficile** — un fichier de 50 leads peut prendre
  30-60 min. Lance-le et fais autre chose.
- Mode **Rapide** : statique seul, quelques secondes par site, mais détecte
  surtout les boutiques Shopify.
- La progression s'affiche site par site. À la fin :
  **⬇︎ Télécharger le CSV enrichi** → tu peux l'ouvrir dans Excel/Numbers et le
  réimporter dans HubSpot.

### 🔍 Tester un site — avant un call
- Colle l'URL du lead, clique **Détecter le PSP**, attends (jusqu'à 2-3 min si
  le site est difficile). Résultat : CMS, PSP confirmé, rail carte, indices.

3. Pour arrêter : ferme la fenêtre noire (ou Ctrl+C dedans).

---

## 3. Lire les résultats (colonnes du CSV enrichi)

| Colonne | Sens |
|---|---|
| `psp_detecte` | PSP **confirmé** (preuve technique). L'info fiable. |
| `psp_carte` | Qui porte le **rail carte** (CB/Visa/MC) — l'info la plus utile en call. |
| `psp_autres_methodes` | Autres méthodes détectées (hors carte). |
| `psp_possible` | **Indice seulement** (mention dans les CGV, module présent…). À vérifier, ne pas l'annoncer comme certain. |
| `bnpl_detecte` | Paiement fractionné (Alma, Klarna, Oney, Scalapay…). Angle d'attaque possible. |
| `cms_detecte_psp` | CMS réel du site (Shopify, PrestaShop, WooCommerce…). |
| `psp_status` | Comment le résultat a été obtenu + drapeaux (voir ci-dessous). |

### Drapeaux `psp_status` à connaître
- `ok/…` → analyse arrivée au bout, résultat fiable.
- `…/anti_bot` → le site **bloque les robots** : résultat incomplet,
  **vérifier à la main** (aller sur le site, regarder le checkout ou les CGV).
- `…/bloque_login` → checkout derrière un compte client : résultat incomplet.
- `…/shopify_config_absente` → Shopify détecté mais config paiement illisible :
  ne pas conclure.
- `home_inaccessible` / `erreur…` → site en panne ou trop lent : relancer plus
  tard, ou cocher « Navigateur visible ».

### Règle d'or
`psp_detecte` = tu peux t'appuyer dessus en call.
`psp_possible` = piste à vérifier. Vide = on ne sait pas (pas « pas de PSP »).

---

## 4. Sites récalcitrants (anti-bot)

Certains sites (Cloudflare…) bloquent l'analyse automatique. Dans ce cas :

1. Relance le fichier (ou juste l'URL en question) en cochant
   **« Navigateur visible »** : des fenêtres Chrome vont s'ouvrir et se piloter
   toutes seules — **ne pas cliquer dedans**, ça passe la plupart des blocages.
   C'est plus lent (1 site à la fois).
2. Si ça bloque toujours : vérification manuelle (checkout ou CGV du site).

---

## 5. Ce que l'outil ne fait JAMAIS

- Il ne **valide aucune commande** et n'entre **jamais de carte bancaire** :
  il s'arrête à l'étape paiement. Si un site à redirection est testé, le statut
  `redirect_psp` confirme juste la redirection vers le prestataire.
- Il remplit les formulaires avec une identité de test fictive
  (Antoine Dupont, antoinetestxxxx@gmail.com).
- Aucune donnée n'est envoyée ailleurs : tout tourne sur ton Mac.

---

## 6. Problèmes fréquents

| Symptôme | Solution |
|---|---|
| La page ne s'ouvre pas | Va manuellement sur `http://127.0.0.1:8787`. Vérifie que la fenêtre noire est ouverte. |
| « L'outil n'est pas encore installé » | Lance d'abord `INSTALLER.command`. |
| macOS refuse d'ouvrir le `.command` | Clic droit → Ouvrir → Ouvrir. |
| Analyse très longue | Normal en mode Complet (navigateur). La progression avance ? Laisse tourner. Un CSV partiel est sauvegardé en continu. |
| Beaucoup d'`erreur` / `home_inaccessible` | Connexion internet ? Relance plus tard ; les échecs transitoires sont déjà retentés une fois automatiquement. |
| Résultat bizarre / question | Voir Romain 🙂 |

---

*Outil basé sur `psp_detect_v3` (voir `GUIDE_UTILISATION.md` pour l'usage
avancé en ligne de commande et `PROJET.md` pour le contexte complet).*
