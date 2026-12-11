# Journal des versions

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions selon [SemVer](https://semver.org/lang/fr/).

## 1.0.4

### Corrigé
- QR code de don Bitcoin (page À propos) : il contient l'adresse seule au lieu de l'URI `bitcoin:…`, que des wallets lisaient puis refusaient (D-042). Données comparées en CI à commun-crypto `v1.3.1`.

## 1.0.3

### Corrigé
- Le tableau de bord plantait (« 'int' object has no attribute 'is_infinite' ») dès qu'un poste valait exactement 0, par exemple sans liquidités en trading manuel : un `Decimal(0)` est « faux » en Python et était remplacé par l'entier `0`. Même défaut dans le total des PnL latents de Trades. La mise en forme des montants accepte désormais aussi un entier.

## 1.0.2

### Sécurité
- Certificats : `certifi` 2026.10.19 minimum et mise à jour de `ca-certificates` dans l'image Docker. Les versions antérieures acceptaient des certificats TLS forgés avec les clés eMudhra compromises (CVE-2026-111943), ce qui exposait la clé Alchemy à une interception réseau. Reconstruire l'image : `docker compose build --pull --no-cache`.

## 1.0.1

### Corrigé
- Après une synchronisation entièrement en échec (réseau coupé, clé invalide), le serveur relançait un essai chaque minute et consommait le quota Alchemy. Les essais s'espacent désormais (15 min, 30 min, 1 h…, jusqu'à l'intervalle choisi).

### Modifié
- Réglages → Clé Alchemy : cumul des requêtes du mois et du jour, en plus du détail de la dernière synchronisation (qui paraissait figé : même nombre à chaque synchronisation).

## 1.0.0 — J3 : migrations, sécurité, mesure Alchemy

### Ajouté
- Migrations automatiques de la base au démarrage (Alembic), avec copie de sauvegarde avant chaque migration. Les bases 0.x sont reprises telles quelles.
- Nombre de requêtes Alchemy de la dernière synchronisation, par méthode, avec projection par jour et par mois (Réglages et `wallet-crypto sync`).

### Sécurité
- Sans mot de passe, l'interface ne répond qu'aux adresses locales (protection contre le « DNS rebinding » et contre un port publié par erreur).
- Changer ou supprimer le mot de passe déconnecte les autres sessions.
- Blocage temporaire et croissant après 5 mots de passe erronés.
- Le mot de passe ne peut plus être supprimé depuis l'interface quand elle écoute sur le réseau.
- Dossier de données en 700 et base en 600.
- Texte saisi échappé dans les pastilles.

### Modifié
- Supprimer un wallet retire aussi sa part des relevés passés et son historique importé ; bouton « Nettoyer l'historique » dans les Réglages pour les wallets déjà supprimés (copie de sauvegarde avant nettoyage).
- Les positions ouvertes Hyperliquid passent de Wallets en haut de l'écran Trades.
- Les cases de chiffres d'une même ligne ont toutes la même hauteur.

## 0.2.0 — J2 : interface web, Docker

### Ajouté
- Interface web en français (`wallet-crypto serve`, http://127.0.0.1:8090) : tableau de bord (patrimoine, évolution, composition, gains cumulés par poste), Wallets, Staking, Hold, Trades, Réglages, À propos et limites. Thème sombre et clair, mobile, navigation au clavier.
- Saisies dans l'interface : adresses (en masse, plusieurs réseaux), achats, ventes et frais du hold, positions de staking manuelles (dépôts, retraits, récompenses, changements de taux), trades d'autres plateformes.
- Synchronisation automatique selon une fréquence réglable, bouton « Synchroniser », prix courants rafraîchis toutes les 5 minutes.
- Prix historiques journaliers (Binance, sinon Hyperliquid) mis en cache pendant la synchronisation, pour valoriser récompenses et hold dans le temps.
- Clé Alchemy saisissable dans les Réglages, avec guide pas à pas ; la variable d'environnement reste prioritaire.
- Mot de passe de l'interface, obligatoire hors de la machine locale.
- Export et import de la base.
- Démonstration avec données fictives : `wallet-crypto serve --demo`.
- Image Docker non root et `docker-compose.yml` publié sur 127.0.0.1 seulement.
- Auteur et soutien avec QR codes générés localement.

### Modifié
- L'écran Trades montre tous les comptes Hyperliquid par défaut.

## 0.1.0 — J1 : moteur, sources, base, ligne de commande

### Ajouté
- Moteur de calcul pur, en décimal exact, testé : patrimoine sans double comptage, staking automatique (APR réel, récompenses re-lockées) et manuel (APR composé ou récompenses saisies), hold (prix moyen, frais de transfert, passages vers le staking), trades Hyperliquid (reconstruction à partir des fills, statistiques nettes), trades saisis à la main, gains cumulés par poste.
- Sources : Hyperliquid (compte unifié ou standard, positions, spot, vaults, délégation HYPE, fills, funding, historique de staking), Alchemy (EVM sur 6 chaînes, Solana, staking WCT sur Optimism), mempool.space (Bitcoin), prix Binance. Registre extensible pour de futures plateformes.
- Base SQLite locale (montants stockés en texte décimal exact), archivage incrémental et idempotent des historiques.
- Synchronisation avec verrou de fichier : une source en échec garde ses anciens soldes ; un relevé du patrimoine par synchronisation.
- Ligne de commande : `wallet add | list | remove`, `sync [--if-due]`, `status [--eur]`, `trades`, `about`.
- Refus des clés privées et phrases de récupération ; contrôle des adresses par réseau ; clé Alchemy masquée dans les journaux et les messages.
- Auteur et soutien, adresses de don vérifiées en CI et comparées à commun-crypto.

### Corrigé par rapport au module d'origine
- Staking manuel en mode « récompenses » non réintégrées : les récompenses étaient comptées deux fois dans la quantité détenue.
