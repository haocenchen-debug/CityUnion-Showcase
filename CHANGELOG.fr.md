[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · [English](CHANGELOG.en.md) · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · [Español](CHANGELOG.es.md) · **Français**

[← Accueil](README.fr.md)　·　[Exemple de dépannage](docs/operations.fr.md)

# CityUnion · Nouveautés du produit

Dates en heure de Pékin. Les versions de développement et les vérifications ne valent pas mise en production. Les premières entrées sont datées selon les archives.

## 2026-12-28

### [AOS · Récapitulatif quotidien des alertes jaunes dans WeCom](docs/operations.fr.md#daily-warnings)

WeCom regroupe les alertes jaunes chaque jour à 09:00, heure de Pékin. Le récapitulatif fusionne les alertes répétées sur une même liaison et indique de quel côté la puissance optique reçue est faible.

### En production

- **PMS · Vue du contrat** Un clic sur le contrat ouvre la vue d’ensemble. Un clic sur une branche la déplie ou la replie. Un double-clic ouvre les détails à droite. Au dernier niveau, un clic suffit. Sur mobile, les détails occupent tout l’écran.
- **PMS · Aperçu des pièces jointes** Les nouveaux PDF sont convertis en images en arrière-plan, en commençant par la première page. Les anciens fichiers sont convertis au premier aperçu et les images sont réutilisées. Les originaux et les droits d’accès restent inchangés.
- **PMS · Raccordement de plusieurs équipements** Choisissez un port par équipement. Si plusieurs équipements partagent une ligne, chacun peut reprendre le raccordement du précédent à partir du deuxième. Vous pouvez compléter les ports manquants plus tard. Les équipements sont associés en une seule fois quand tous les choix sont faits.
- **PMS · Localisation du modem optique** Une adresse IP complète limite la recherche aux correspondances exactes. L’adresse MAC du modem permet de vérifier l’OLT, le port PON et le numéro de l’ONU. Le port est présélectionné uniquement pour un seul équipement avec un seul emplacement admissible.
- **PMS · Projets et contrats** Les projets sont regroupés par responsable. Le groupe du projet le plus récent vient en tête et les projets sans responsable visible en dernier. Si un numéro de téléphone est en double, le champ à corriger est indiqué. La durée des contrats mensuels va de 1 à 18 mois. Les projets sans accès au réseau conservent leur facturation et l’historique des équipements.
- **AOS · Association de plusieurs équipements** Après activation, AOS vérifie chaque point de raccordement. Un équipement peut partager la ligne du précédent. Un seul conflit annule tout le lot. Une nouvelle tentative ne réserve aucun port supplémentaire.
- **AOS · Recherche par IP de gestion** Une adresse IP complète doit correspondre exactement à l’adresse de gestion. La recherche d’un OLT par adresse affiche un résumé sans énumérer les autres modems optiques du port.
- **AOS · Vérification du modem optique** La présélection exige une seule correspondance, en ligne et assortie d’une mesure valide. Après activation, AOS vérifie à nouveau la version du contrat, l’adresse MAC et le point de raccordement. Un changement de modem ou de port suspend l’association.
- **AOS · Mur de supervision** La fiche ONU affiche le nom du client uniquement aux personnes habilitées et si le lien avec le contrat est unique et vérifié. Sinon, elle privilégie la description de l’équipement. Cette description sert aussi à la recherche dans l’inventaire.
- **AOS · Nom des équipements hors ligne** Si le nom d’un ONU est temporairement indisponible, la fiche reprend le dernier nom vérifié pour cet appareil et l’heure du relevé. Elle abandonne cet ancien nom si l’appareil est remplacé ou si le nom est effacé volontairement.
- **AOS · Types de panne** Les alertes et les avis de rétablissement distinguent les équipements, les interfaces, les lignes et les ONU. Le rétablissement d’un port de commutateur ne déclenche plus un avis de rétablissement d’ONU.
- **AOS · Suivi des pannes** Une file dédiée permet 2 contrôles simultanés par défaut, réglables de 1 à 5. Le contrôle est prioritaire sur l’équipement touché. Les autres restent surveillés au rythme habituel. On peut comparer le premier relevé au plus récent. La recherche de la cause se poursuit jusqu’à 15 minutes après le rétablissement.
- **AOS · Avis de rétablissement** La durée figure en premier, suivie du défaut initial et des heures de détection et de rétablissement. Seuls les ports confirmés sont indiqués. Les durées tirées des seuls relevés sont signalées comme estimations.
- **PMS · Fiches de projet** Sur le web, la couleur du haut dépend du responsable et celle du centre du numéro de projet. Elles restent stables au retour. La zone de liaison WeChat du client conserve un fond clair.
- **AOS · Diagnostic** Le nombre d’alarmes, d’anciens journaux ou un seul ONU hors ligne ne suffisent pas à conclure à une panne générale. Seuls les incidents précis sont signalés au groupe. Le rétablissement exige de nouveaux contrôles de la gestion, des liaisons montantes et des alarmes.
- **AOS · Liaisons** Les alertes, compléments et avis de rétablissement indiquent les deux extrémités connues. Une reconnexion sur un autre port ne rétablit pas la liaison initiale.
- **AOS · Échantillonnage** Le suivi distingue les conclusions antérieures des mesures manquantes. Lorsqu’un port PON est omis selon le planning, son compteur de panne continue et les autres ports sont contrôlés séparément.

### Versions de développement du mini-programme

- **Mini-programme v1.0.10** Le personnel peut consulter ses tâches et gérer la mise en service, les échéances, les factures et les encaissements depuis la vue du contrat. Il peut choisir les ports par équipement et prévisualiser le PDF page par page. Les périodes de la même année apparaissent séparément. Seule la version de développement a été envoyée.
- **Mini-programme v1.0.9** Les fiches du personnel reprennent les couleurs du site. Touchez le numéro ou ses derniers chiffres pour le copier en entier. Les projets en attente, terminés, archivés et les résultats de recherche sont regroupés par responsable avant pagination. Le groupe du projet le plus récent vient en tête et les projets sans responsable visible en dernier.

## 2026-12-27

### En production

- **AOS · Horloges** AOS lit l’heure à l’ajout de l’équipement et lors des collectes ordinaires. Les heures brutes et corrigées selon le décalage mesuré restent visibles, sans modifier l’équipement.
- **AOS · Alertes de coupure** La première alerte précise la liaison et la cause connue. Une cause établie plus tard complète le message en attente ou donne lieu à un seul suivi après envoi. Toute nouvelle coupure électrique ouvre un incident distinct.
- **AOS · Collecte** Les mesures principales, les lectures complémentaires et les files s’actualisent automatiquement. Le diagnostic distingue délai SNMP dépassé, erreur d’identité et commande bloquée. Après une expiration, le réglage du parallélisme est vérifié avant un nouvel envoi.
- **AOS · Tickets** Ouvrez l’équipement depuis l’alerte et retrouvez vos filtres au retour. Sélectionnez ou saisissez l’équipement et le port, enregistrez un brouillon et repérez les champs manquants. Sur petit écran, la commande d’annulation est séparée.
- **IAM** Les listes de personnes et de droits conservent la position. Les actions groupées affichent leur portée. Le catalogue paginé se filtre par erreur. Un échec conserve la version saisie. Les réglages de notification et les résultats des contrôles s’enregistrent séparément.
- **PMS · Projets** Retrouvez le projet et les filtres au retour. Les corrections non enregistrées sont signalées. Reprenez un contrat et consultez les motifs de retour. L’aperçu d’activation repère les champs manquants et les adresses MAC en double. La lecture des périodes de facturation peut être relancée.
- **PMS · Facturation** En cas d’activation tardive, deux échéances annuelles V2 tombant la même année gardent leurs montants, appels de paiement, factures et rapprochements distincts. Une nouvelle confirmation ne crée aucun doublon. L’historique reste intact.
- **PMS · Pièces** Correction de la vérification des scans et de la reconnaissance des unités monétaires et numéros de série. Le changement de pièce efface les anciennes sélections et pièces jointes. Les avis expirés ne bloquent plus les avis de paiement.
- **Connexion commune et compte officiel** Seul le dernier contrôle de compte par QR code fait foi. Les demandes de liaison en double sont bloquées. Les équipes peuvent relancer la vidéo d’aide et ne voient que les erreurs de l’étape en cours.
- **Plateforme** L’outil de déploiement AOS se limite au contrôle, au changement et au rétablissement des versions.

### Versions de développement du mini-programme

- **Mini-programme v1.0.8** Changer de numéro ou d’identité efface l’ancien identifiant de projet et conserve les données valides du lien partagé. Les brouillons V2 sont enregistrés automatiquement et peuvent être repris par projet. La réception de factures par QR code reste désactivée.

### Vérifications

- **AOS et connexion commune** Tests de connexion par clé publique par commutateur et du circuit de validation, d’activation et de révocation des anciennes demandes des équipes. La connexion des commutateurs par clé reste désactivée.

## 2026-12-26

### En production

- **AOS · Accès optique** La confirmation d’une coupure de courant ou d’une perte de signal complète l’alerte initiale sans perdre son acquittement. Un seul avis de rétablissement distingue la durée mesurée de l’estimation. Les avertissements de faible puissance sont regroupés par port PON.
- **AOS · Coupures répétées** Trois coupures en une heure ou cinq en 24 heures sur un même ONU déclenchent un avertissement. Seuls les passages confirmés de l’état connecté à déconnecté comptent. Les contrôles répétés ne s’ajoutent pas et aucun ticket n’est créé.
- **AOS et IA** Les contrôles de tickets reprennent après une erreur temporaire. Le manque de preuves est enregistré séparément. Si les deux modèles d’une fonction échouent pendant cinq minutes, les administrateurs liés reçoivent un message privé WeCom, puis un avis de retour à la normale.
- **AOS · Commutateurs** Les résultats SNMP et les lectures complémentaires en ligne de commande sont séparés. Après un échec, la prochaine tentative est indiquée et les ports déjà lus restent visibles.
- **AOS · Chemins clients** La recherche par MAC affiche équipements, ports, VLAN et heures de collecte. Les adresses locales et apprises sont distinctes. La supervision souligne les liaisons vérifiées. L’IA respecte les droits et les sorties incertaines restent à vérifier.
- **PMS · Projets et IAM** La version bureau s’ouvre sur les opérations de projet. La création et la correction contrôlent les noms des projets et clients tiers. Un téléphone client ne peut être réutilisé qu’au sein du même projet. Le contrôle inclut salariés, équipes, fixes, projets archivés et anciens contrats.
- **PMS · Corrections** Les projets vides admissibles peuvent être corrigés ou annulés, avec contrôle indépendant si nécessaire. Les opérations attendent la décision. L’annulation conserve le numéro et l’historique.
- **PMS · Nouveaux contrats** Sélectionnez le projet, réutilisez ses données et remplissez le formulaire V2 à enregistrement automatique. Les anciens documents gardent leur format. Le texte et les annexes sont consultables avant validation. Nul ne peut approuver son propre dossier.
- **PMS · Exemplaires signés et échéances** La tâche ouvre le contrat concerné. Après validation, l’auteur de la version dépose l’exemplaire revêtu des deux cachets. Les droits de lecture, création et modification requis sont indiqués. Les clauses déclenchent les échéances et les demandes de facturation.
- **PMS et AOS · Raccordement** Les responsables de chaque étape sont définis par projet ou par version du contrat. Recherche par IP, modèle ou description et vérification du port avant activation. La synchronisation contrôle la version et préserve les liens existants en cas de conflit.
- **PMS · Choix du port** Une seule adresse MAC avec un seul port admissible permet la présélection. Plusieurs adresses imposent un choix manuel. Le port peut être précisé plus tard. Contrôles en lecture seule en production, essais de présélection et d’écriture en environnement isolé.

### Versions de développement du mini-programme

- **Mini-programme v1.0.6** Filtrez les projets, contrats, factures et commissions par état en cours ou terminé. Les fiches indiquent les éléments manquants. Les corrections contrôlent les doublons de noms et de téléphones.
- **Mini-programme v1.0.7** La barre du personnel est plus compacte. La recherche se déplie à la demande, tandis que le mot-clé et l’étape restent visibles.

### Vérifications

- **IAM** Vérification des entrées du catalogue d’API pour le raccordement, les opérations de projet, les recherches MAC et le suivi des chemins clients.

## 2026-12-25

### [AOS · Enregistrement automatique et suivi des appels](docs/operations.fr.md#ai)

AOS enregistre les API principale et de secours, les modèles et le niveau de raisonnement dès leur sélection. Les administrateurs peuvent consulter les appels et les jetons consommés sur 30 jours par module et par usage.

Le suivi distingue les requêtes métier, les tests manuels et les contrôles de reprise. Chaque ligne indique le module, l’usage, le fournisseur, le modèle, la latence et le résultat. Les nombres de jetons en entrée et en sortie manquants sont signalés comme indisponibles. Les questions, réponses et clés ne sont pas enregistrées.

### [AOS · Choisir les modèles d’IA par tâche](docs/operations.fr.md#ai)

AOS prend en charge Claude, OpenAI et DeepSeek. Les administrateurs choisissent un modèle principal et un modèle de secours par tâche. Les groupes et les messages directs WeCom disposent de réglages distincts.

Collez une configuration New API de confiance pour compléter l’adresse de discussion et charger la liste des modèles. Le choix du modèle enregistre une nouvelle connexion sans modifier les affectations principales ni celles de secours.

Par défaut, l’IA intervient en cas de pertes simultanées du signal optique ou de déconnexions répétées. Si les indices restent identiques pour un même élément, aucune nouvelle requête n’est envoyée. Les administrateurs règlent le périmètre, le délai et le plafond quotidien de jetons. Chaque requête indique l’équipement, l’interface, le motif et le diagnostic.

Testez l’adresse HTTPS complète pour vérifier la réponse et la latence sans envoyer de clé. Recherchez un modèle dans la liste du fournisseur et envoyez une courte requête pour vérifier vos droits. Les réglages complets sont enregistrés automatiquement. Les brouillons restent sur la page en cours.

### [AOS · Alertes et interventions](docs/operations.fr.md#recovery)

L’alerte affiche la description de l’ONU ou, à défaut, le nom de l’équipement. Les événements enregistrés permettent de distinguer une coupure d’alimentation d’une perte de signal optique. Cette dernière ne suffit pas à prouver une rupture de fibre. Faute de preuves, la cause reste à vérifier.

Par exemple, l’équipement indique une coupure à 09:12 et un rétablissement à 09:36, soit **24 minutes** d’interruption. Si la supervision détecte la panne à 09:13 et confirme le rétablissement à 09:38, il s’écoule **25 minutes** entre ces constats. Si l’un des deux événements manque, la durée réelle reste non vérifiée.

Dès que le rétablissement est confirmé pour la même panne, AOS annule les interventions que personne n’a acceptées et consigne le motif. Si une personne a accepté la mission sans avoir encore remis son rapport, AOS lui demande confirmation.

Après confirmation, AOS vérifie à nouveau l’identité de la personne, l’équipement concerné et la dernière mesure. Une récidive ou un changement d’équipement bloque l’annulation automatique. Une mission annulée ne génère pas de frais de main-d’œuvre à régler.

### [AOS · Centre d’IA · WeCom](docs/operations.fr.md#ai)

Le modèle de secours couvre les questions sur les modules, la lecture des plaques signalétiques, les suggestions de noms pour les ONU et les ports des commutateurs, l’analyse des pannes et les contrôles de rétablissement. Dans WeCom, il interprète les questions, sélectionne les consultations en lecture seule, rédige les réponses et vérifie les rapports d’intervention.

Dans un groupe WeCom ou par message privé, on peut citer une alerte pour poser une question. Si le modèle principal ne répond pas à temps, atteint une limite de requêtes ou tombe en panne, AOS essaie DeepSeek Flash dans le temps restant. Il contrôle le modèle principal chaque minute et le réutilise dès son rétablissement. Un diagnostic valide de panne persistante ou de résultat incertain reste valable. Les droits, le contrôle des preuves et les validations sont inchangés.

### En production

- **Connexion commune et AOS** Après autorisation du numéro par WeChat, vérifiez sur la même page le nom associé à l’identité ou le numéro du projet client. Les droits sont conservés. Les nouveaux salariés et équipes passent par le compte officiel.
- **Compte officiel et PMS** Le personnel existant vérifie son compte avant de le lier. Les nouveaux salariés demandent l’ouverture à un administrateur PMS. Les droits de projet sont attribués à part.
- **PMS** Les centres des contrats et des approbations partagent un seul brouillon en cours par projet pour la création, le transfert ou le renouvellement. Les nouvelles signatures électroniques sont désactivées. Les anciens documents restent téléchargeables et leurs cachets vérifiables.
- **IAM** Ajout des API du compte officiel, des contrats, des permanences d’approbation et des réglages de l’IA au catalogue.

### Versions de développement du mini-programme

- **Mini-programme v1.0.5** Vérification de l’identité sur une page, navigation par balayage entre les étapes du contrat, aperçu des pièces et calcul préalable des commissions.

## 2026-12-24

### AOS · Supervision et collecte

Le tableau de bord charge les données à l’ouverture et au retour sur l’onglet, puis toutes les 15 secondes tant qu’il reste visible. Le rendu des liaisons animées et de la barre latérale a été optimisé. Après un échec temporaire, la collecte OLT reprend avec un délai. Les écarts d’identité ou de droits restent à vérifier.

### [CityUnion · Nouveautés du produit](https://www.cityunion.link/platform/fr/)

Les guides du produit et les schémas d’exploitation et de gestion des projets sont disponibles en sept langues.

### En production

- **Surveillance des services** En l’absence d’heure de dernière réception, un nouveau contrôle évite de signaler à tort une coupure du tunnel.

## 2026-12-23

### En production

- **AOS · Espace de travail** Navigation organisée par tâche et questions de suivi sur les alertes et tickets cités dans WeCom. La supervision ajoute un halo de panne, une grille facultative et des commandes assorties au thème. Le scintillement du menu est réduit.
- **AOS · Collecte** Durées, délais dépassés, trois files pour les commutateurs et parallélisme réglable. Les débits montants sont affichés par sens, avec davantage de détails sur les ports OLT et VLAN. Certains modèles ne fournissent pas de compteurs individuels.
- **PMS** Les pièces d’achat se chargent page par page avec reprise sur erreur. Projets et vues partagées recalculent les commissions selon encaissements, taxes et coûts fournisseurs. Les pièces signées restent archivées.
- **IAM et site** Extension du catalogue d’API réseau et projets. Le site présente les services réseau, les questions de dépannage et les schémas allant de l’affectation à l’encaissement.

### Versions de développement du mini-programme

- **Mini-programme v1.0.1** Aperçu des pièces de plusieurs pages, enregistrement des commissions et demandes de paiement.
- **Mini-programme v1.0.2** Un raccourci mobile regroupe les projets, contrats, factures et commissions autorisés.
- **Mini-programme v1.0.3** Ajustement du bouton flottant en bord d’écran, du regroupement des menus et de l’espacement des commandes.
- **Mini-programme v1.0.4** Les comptes de contrôle passent par la connexion habituelle avec des données isolées. Les contrôles ultérieurs des commissions ont été testés séparément.

### Vérifications

- **AOS** Tests du suivi du point de raccordement client jusqu’à la sortie et du guide de collecte des passerelles avec recherche.

## 2026-12-22

### En production

- **Connexion commune et IAM** Domaines de production harmonisés. Un compte identifié sans ambiguïté par QR code ouvre l’espace choisi. En cas de conflit, le titulaire doit confirmer. Chaque service distribue ses avis selon les liaisons et les droits.
- **AOS et PMS** Migration des services. Les groupes et messages privés WeCom partagent les requêtes tout en respectant les autorisations de chaque système.

### Versions de développement du mini-programme

- **Mini-programme v1.0** Connexion aux domaines de production pour les tickets, projets, modifications des paiements fournisseurs et espace client.

## 2026-12-21

### Historique du développement

- **AOS et compte officiel** Suivi des passerelles approuvées et détection des dépassements de délai. Contrôles distincts pour l’affectation, la réaffectation, la reprise des travaux et la clôture.
- **PMS** Les contrats distinguent le total TTC des ajustements. Modifier un paiement fournisseur exige les droits nécessaires et, selon le cas, une nouvelle approbation.
- **IAM** Fiches du personnel, accès aux projets, état des comptes WeChat liés, approbation sur plusieurs clients et gestion des versions d’API. Exercice de restauration réalisé.

## 2026-12-20

### Historique du développement

- **AOS** Construction web unifiée. Le site, les API et la collecte disposent de déploiements et de retours arrière séparés avec contrôle de compatibilité.
- **Connexion commune et mini-programme** Traçabilité des liens entre personnel, comptes métier, équipes et clients. Après contrôle du téléphone, l’espace dépend du rôle.

## 2026-12-19

### Historique du développement

- **12/15–19 · Compte officiel** Demandes et validation des équipes, menu de tickets, affectation, localisation sur site et comptes rendus.
- **12/15–19 · Mini-programme et connexion commune** Espaces réseau et projets, consultation des seuls projets autorisés pour les clients et accès aux tickets pour les administrateurs.
- **12/15–19 · PMS** Demandes de matériel, archives signées, liaison WeChat et suivi des équipements clients.
- **PMS et espace client** Les recherches autorisées indiquent le client, les renouvellements effectifs et l’origine de l’enregistrement du matériel. L’état des équipements est transmis sous forme chiffrée. Les originaux tamponnés sont consultables par numéro, avec vérification et avis WeCom.

## 2026-12-18

### Historique du développement

- **PMS · Contrats** Rédaction guidée, récupération des brouillons, collaboration temporaire, réutilisation des données et échéancier. Chaque page porte une version et un code de contrôle. Les éléments archivés servent à l’exécution et la facturation commence à l’activation réelle.
- **Mini-programme et connexion** Vérification de l’état et de l’unicité de la liaison WeChat. Les fiches de projet ouvrent les formulaires mobiles selon les droits.

## 2026-12-17

### Historique du développement

- **PMS** Vérification des commissions par relevé, mois et encaissement réel pour éviter les demandes en double. Les fiches indiquent les pièces manquantes et l’avancement. L’ancien circuit de signature comprenait approbation par pièce, contrôle par page et archivage des exemplaires signés.

## 2026-12-16

### Historique du développement

- **PMS · Matériel** Chaque équipement associe plaque, numéro de série et adresse MAC. Après lecture du code-barres, choisissez l’adresse appropriée.

## 2026-12-15

### Historique du développement

- **PMS · Exécution** Demandes groupées, saisie déléguée, retrait sur autorisation et retours avec contrôle des références et numéros de série. Les renouvellements ajustent la date de fin. Chaque projet accepte sa propre formule de commission.
- **PMS · Rapprochement** Ajout des relevés XLS. Le courrier distingue relevés et justificatifs bancaires par période et conserve les originaux transférés.

## 2026-12-14

### Historique du développement

- **PMS · Courrier** Seules les nouvelles pièces de rapprochement reçues après activation du transfert sont envoyées aux destinataires prédéfinis.

## 2026-12-11

### Historique du développement

- **PMS · Projets** Archives, droits par projet et restrictions de création. Les fiches web et mobiles partagent le registre des contrats et permettent de copier les identifiants. WeCom propose consultations privées autorisées, partage et avis d’approbation.
- **PMS · Comptes** Suivi des factures et encaissements partiels par relevé principal. Le rapprochement exige un justificatif bancaire et isole le solde restant. Les fiches fournisseurs indiquent pièces, soldes et paiements. La messagerie synchronise, reconnaît et transfère les originaux.
- **PMS · Commissions** La base dépend des contrats et des coûts d’achat. Approbation et paiement sont distincts. Les rôles et pièces valides déterminent l’enregistrement, le paiement, les taxes et le contrôle des doublons. Les pièces annulées sont exclues.

## 2026-12-10

### Historique du développement

- **PMS V1.5** Droits par projet, partage limité, versions et formulaires de contrat. La vue du contrat regroupe réception, exécution, fournisseurs, échéances et originaux. Les contrats importés conservent les dates d’opération.
- **PMS · Reconnaissance** Lecture de zones de contrats, factures et justificatifs bancaires. Conservation de la source par champ, examen des montants contradictoires et réutilisation des modèles entre projets.
- **PMS · Finances** Liaison des relevés, factures, encaissements, règlements, commissions et marges brutes. Les achats suivent le contrat client et la période. Les justificatifs des factures retirées sont conservés. Export selon les droits et mise à niveau des données existantes.
