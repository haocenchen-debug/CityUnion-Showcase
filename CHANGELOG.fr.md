[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · [English](CHANGELOG.en.md) · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · [Español](CHANGELOG.es.md) · **Français**

[← Accueil](README.fr.md)　·　[Exemple de dépannage](docs/operations.fr.md)

# CityUnion · Nouveautés du produit

## 2026-12-28

### [AOS · Récapitulatif quotidien des alertes jaunes dans WeCom](docs/operations.fr.md#daily-warnings)

WeCom regroupe les alertes jaunes chaque jour à 09:00, heure de Pékin. Le récapitulatif fusionne les alertes répétées sur une même liaison et indique de quel côté la puissance optique reçue est faible.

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

## 2026-12-24

### AOS · Supervision et collecte

Le tableau de bord charge les données à l’ouverture et au retour sur l’onglet, puis toutes les 15 secondes tant qu’il reste visible. Le rendu des liaisons animées et de la barre latérale a été optimisé. Après un échec temporaire, la collecte OLT reprend avec un délai. Les écarts d’identité ou de droits restent à vérifier.

### [CityUnion · Nouveautés du produit](https://www.cityunion.link/platform/fr/)

Les guides du produit et les schémas d’exploitation et de gestion des projets sont disponibles en sept langues.
