[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · [English](CHANGELOG.en.md) · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · [Español](CHANGELOG.es.md) · **Français**

[← Accueil](README.fr.md)　·　[Exemple de dépannage](docs/operations.fr.md)

# CityUnion · Nouveautés du produit

## 2026-12-25

### [AOS · Choisir les modèles d’IA par tâche](docs/operations.fr.md#ai)

AOS prend en charge Claude, OpenAI et DeepSeek. Les administrateurs choisissent un modèle principal et un modèle de secours par tâche. Les groupes et les messages directs WeCom disposent de réglages distincts.

Lors de l’ajout d’une API, AOS récupère la liste des modèles du fournisseur. Recherchez un modèle et lancez un bref essai pour vérifier le résultat et la latence avant d’enregistrer. Sélectionnez les tâches autorisées puis affectez l’API au rôle principal ou de secours. L’essai ne modifie pas les réglages actifs.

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
