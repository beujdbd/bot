# Détecteur de ruggers pump.fun — conception

Date : 2026-12-11
Statut : brouillon, en attente de validation

## 1. Intention

Le projet complet comprend deux bots reliés par une seule chose, la **liste des ruggers** :

- **Bot 1, le détecteur** (ce document) : il trouve automatiquement, sur pump.fun (Solana), les ruggers qui valent la peine d'être suivis. Il produit leur liste avec l'empreinte qui permet de les reconnaître.
- **Bot 2, le sniper** (projet suivant, document séparé) : il lit cette liste, reconnaît un nouveau lancement d'un rugger connu, achète dans les premières secondes et revend avant le rug.

Pourquoi : l'utilisateur connaît déjà les memecoins. Ce qui lui manque, c'est la capacité de surveiller en permanence et de réagir en quelques secondes. Le détecteur fait le travail de repérage qu'il ferait lui-même, mais en continu et sur tous les lancements.

Le détecteur commence par une raison simple : sans liste, le sniper n'a rien à surveiller. Ses données servent aussi à régler le sniper (délai avant le rug, hauteur du pump) et à le tester en simulation.

## 2. Ce que l'on sait du comportement des ruggers (selon l'utilisateur)

- Un rugger garde ses fonds sur un **wallet mère**. Il crée un **wallet neuf** pour chaque lancement.
- L'argent passe le plus souvent **par un exchange** (Binance, etc.) entre la mère et le wallet créateur. La trace directe on-chain est donc coupée.
- L'utilisateur reconnaît un même rugger d'un coin à l'autre **à ses montants**, qui sont **quasiment identiques** à chaque fois.

Sur pump.fun, tant que le token est sur la bonding curve, il n'y a pas de liquidité à retirer. Un « rug » y est une **vente massive** du créateur et de ses wallets complices (le bundle), qui fait s'effondrer le prix. Le détecteur doit aussi traiter les rugs après migration vers l'AMM (PumpSwap). Le constructeur vérifie le fonctionnement actuel de pump.fun (programmes, frais, seuil de migration), car il évolue.

## 3. Objectifs

1. Enregistrer en continu chaque lancement pump.fun et l'activité utile des premières heures de chaque token.
2. Détecter automatiquement les tokens qui ont rugué.
3. Relever pour chaque rug une **empreinte** : montant du retrait d'exchange qui a financé le créateur, achat initial du dev, montants des achats du bundle dans le même bloc, réglages de frais (priority fee, tip Jito).
4. Regrouper les rugs qui viennent de la même personne (voir §6).
5. Calculer pour chaque rugger son profil et sa **rentabilité simulée** : ce qu'on aurait gagné en achetant au lancement et en revendant avant le rug, frais compris.
6. Produire la liste des ruggers rentables avec leur empreinte, dans un format que le sniper lit directement.
7. Permettre à l'utilisateur de **relire et valider** la liste avant de miser de l'argent.

## 4. Non-objectifs

- Le détecteur **n'achète ni ne vend rien**. Il ne détient **aucune clé privée**.
- Il ne fait pas le sniping (bot 2).
- Il ne couvre ni les autres blockchains ni les autres launchpads que pump.fun.
- Pas d'interface graphique : une commande en ligne et des rapports texte suffisent.
- Pas de téléchargement de l'historique complet de pump.fun. Seul un court rattrapage est prévu (approche 1, voir §5).

## 5. Approches envisagées

| Approche | Pour | Contre |
|---|---|---|
| **1. Enregistreur en direct + court rattrapage** (retenue) | Peu coûteux (offre RPC gratuite ou petit plan). Mêmes briques que le sniper. Ne suit que les ruggers actifs aujourd'hui. | Quelques jours à quelques semaines de collecte avant une liste fiable. |
| 2. Historique complet via RPC | Liste riche dès le départ. | Des dizaines de milliers de tokens par jour : très lourd en requêtes, plan payant, lent. Beaucoup de ruggers ne sont plus actifs. |
| 3. Base publique (Dune, SQL) | Idée testable en quelques heures. | Données en retard et moins détaillées (frais, bundle exact). Il faudrait refaire l'enregistreur pour le sniper. |

**Choix de l'utilisateur : approche 1.**
Langage : **TypeScript (Node.js)**. C'est un choix de Claude : c'est l'écosystème où les bibliothèques Solana et pump.fun sont les plus complètes, et le sniper réutilisera le même code.

## 6. Fonctionnement

### 6.1 Collecte (en continu)

- Abonnement en temps réel aux transactions des programmes pump.fun (création de token, achats, ventes, migration) via un nœud RPC Solana (Helius par défaut, configurable).
- Pour chaque nouveau token : créateur, achat du dev, transactions du même bloc et des premiers blocs (bundle), réglages de frais.
- Pour chaque wallet créateur : d'où viennent ses SOL (la ou les transactions qui l'ont financé avant la création) et l'âge du wallet.
- Suivi du token pendant une fenêtre limitée (par défaut quelques heures, configurable, ou jusqu'à inactivité), pour voir les ventes du créateur et du bundle et la courbe de prix.
- Après un rug : où partent les SOL du créateur et du bundle (destinations des transferts sortants), pour repérer les adresses de dépôt d'exchange.
- **Rattrapage au démarrage** : relit les dernières heures ou les derniers jours (durée configurable, bornée par les crédits RPC) pour ne pas partir de zéro.
- Reprise après coupure : le collecteur sait où il s'est arrêté et rattrape le trou.

### 6.2 Détection d'un rug

Un token est marqué « rugué » quand le créateur et/ou ses wallets du bundle vendent la majorité de leurs tokens sur une courte période **et** que le prix chute fortement. Valeurs par défaut proposées : au moins 80 % vendus et une chute d'au moins 70 % depuis le sommet. Tous les seuils sont configurables.

Pour chaque rug, on enregistre : le pump maximal atteint, le **délai entre le lancement et le début du rug**, et qui a vendu.

### 6.3 Empreinte

Pour chaque rug :
- montant du financement du créateur, et sa source : un exchange connu, un autre wallet ou inconnu ;
- montant de l'achat initial du dev ;
- nombre de wallets du bundle et leurs montants ;
- priority fee et tip Jito ;
- adresses de destination des gains après le rug.

**Piège à éviter :** des montants ronds (0,5 / 1 / 2 SOL) sont utilisés par énormément de monde. Une ressemblance sur un montant banal ne prouve rien. Le détecteur pondère chaque montant par sa **rareté**, mesurée sur l'ensemble des lancements enregistrés. 1,37 SOL est distinctif, 1,00 SOL ne l'est pas. La tolérance « quasiment le même montant » vaut ±5 % par défaut (configurable).

### 6.4 Regroupement par rugger

Deux rugs sont attribués à la même personne par deux sortes de liens :

- **Liens sûrs** :
  - les gains sont envoyés vers la **même adresse de dépôt d'exchange** ;
  - transfert direct de SOL entre les wallets ;
  - même wallet de financement (hors exchange).
- **Liens probables** : empreintes de montants concordantes. Il faut **plusieurs** montants distinctifs concordants, jamais un seul montant banal.

Une adresse de dépôt d'exchange se reconnaît ainsi : elle reçoit des fonds, puis les reverse vers un hot wallet d'exchange connu. Les hot wallets d'exchange connus sont dans une liste de configuration, éditable à la main et fournie avec quelques exchanges courants au départ.

Chaque groupe constitue un « rugger ». Le rapport indique pour chaque groupe si ses liens sont sûrs ou seulement probables.

### 6.5 Profil et rentabilité simulée

Pour chaque rugger :
- nombre de rugs, période d'activité et date du dernier lancement ;
- pump moyen et délai moyen avant le rug, avec leur dispersion ;
- montants caractéristiques (l'empreinte à reconnaître) ;
- **rentabilité simulée** de chaque lancement :
  - achat d'une mise fixe dans le premier bloc où l'on pouvait raisonnablement entrer (latence configurable) ;
  - revente dès que le créateur ou le bundle commence à vendre, avec un retard d'un bloc (configurable), ou à un objectif de gain s'il arrive avant ;
  - frais pump.fun, priority fee et tip Jito déduits ;
  - prix d'exécution calculé sur la bonding curve (glissement inclus).
- **taux de réussite** et gain moyen par trade simulé.

Un rugger entre dans la liste si :
- il a au moins N rugs (par défaut 3) ;
- il a été actif récemment (par défaut dans les 14 derniers jours) ;
- son gain simulé moyen est positif après frais.

Tous ces seuils sont configurables.

### 6.6 Sorties

- **Liste des ruggers** (fichier JSON versionné, plus une table en base) avec, pour chacun :
  - un identifiant ;
  - son empreinte : montants et tolérances, source de financement habituelle ;
  - ses wallets connus et adresses de dépôt ;
  - son profil et ses statistiques simulées ;
  - le niveau de confiance du regroupement ;
  - un champ `valide_par_utilisateur`, à faux par défaut.
- **Rapport lisible** (commande en ligne) : classement des ruggers, détail d'un rugger avec ses tokens passés, les liens qui justifient le regroupement et le résultat simulé de chaque lancement.
- **Validation** : une commande pour marquer un rugger comme validé ou exclu. Par défaut, le sniper ne suivra que les ruggers validés.

## 7. Contraintes

- Fonctionne 24 h/24 sur une machine allumée en permanence : petit serveur VPS ou PC de l'utilisateur.
- Coût RPC maîtrisé : démarrage possible avec l'offre gratuite de Helius, passage à un plan payant seulement si nécessaire. Le collecteur respecte les limites de débit.
- Aucune clé privée ni aucun fonds dans ce bot. La clé API RPC est lue depuis une variable d'environnement, jamais commitée.
- Volume pump.fun très élevé (des dizaines de milliers de tokens par jour). On ne stocke pas tout indéfiniment : agrégats par token, et détail complet seulement pour les tokens rugués et ceux encore dans la fenêtre de suivi.

## 8. Anti-objectifs (ce qui serait un échec même si « ça marche »)

- Une liste remplie de faux ruggers, à cause de montants banals pris pour des empreintes.
- Une rentabilité simulée flatteuse parce qu'elle ignore les frais, la latence ou le glissement. La simulation doit être pessimiste plutôt qu'optimiste.
- Une facture RPC qui dépasse ce que la stratégie peut rapporter.
- Un outil dont l'utilisateur ne peut pas vérifier les conclusions : chaque rugger doit montrer ses preuves.

## 9. Laissé au constructeur

- Le choix exact de l'abonnement temps réel (websocket standard ou flux gRPC) selon l'offre RPC disponible.
- La base de données (SQLite par défaut, suffisante pour un seul processus) et son schéma.
- L'algorithme de regroupement (union-find sur les liens sûrs, puis rattachement des liens probables au-dessus d'un score).
- Le décodage des instructions pump.fun et PumpSwap (IDL à jour), et la liste initiale des hot wallets d'exchange.
- Les valeurs par défaut fines des seuils, à ajuster une fois les premières données collectées.
- L'organisation du code, pour que le sniper puisse réutiliser la collecte temps réel et le décodage.
