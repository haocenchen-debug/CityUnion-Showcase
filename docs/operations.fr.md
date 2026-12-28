[简体中文](operations.md) · [繁體中文](operations.zh-TW.md) · [English](operations.en.md) · [日本語](operations.ja.md) · [한국어](operations.ko.md) · [Español](operations.es.md) · **Français**

[← Accueil](../README.fr.md)　·　[Du contrat à l’encaissement](projects.fr.md)　·　[Historique des mises à jour](../CHANGELOG.fr.md)

# Réparer une liaison fibre sur un campus

**Exemple.** À 09:12, une unité optique (ONU) du bâtiment Est passe hors ligne. Le terminal de ligne optique (OLT) du central reste joignable. L’équipe détermine l’étendue de la panne puis vérifie le rétablissement de cette ligne précise.

## Les mesures sont-elles encore valides ?

AOS interroge les équipements par SNMP et d’autres méthodes. L’administrateur règle le parallélisme des trois files de commutateurs et des collectes principales et complémentaires des OLT. Les tâches visant le même appareil ne s’exécutent pas en parallèle. En cas de dépassement du délai, consultez la durée et la dernière mesure valide. Les échecs transitoires déclenchent de nouvelles tentatives.

Le premier rapport d’une passerelle Panabit attend une approbation avant toute apparition dans la supervision et sur le tableau de bord. Si les rapports cessent au-delà du délai, la passerelle passe hors ligne jusqu’à la reprise des envois. Les interfaces WAN et LAN virtuelles peuvent être regroupées séparément.

| Cible | Points à comparer |
| --- | --- |
| ONU et OLT | Comparer les heures de coupure et les puissances optiques des ONU du même port PON pour distinguer panne individuelle et panne collective. |
| Liaison montante | Comparer VLAN, état des ports, débits émis et reçus, volumes cumulés et débit nominal aux deux extrémités. Une mesure absente ne signifie pas un trafic nul. |
| Passerelle | Vérifier le WAN, les sessions d’accès, le processeur, la mémoire, les terminaux en ligne et les connexions actives. Les données varient selon le modèle et le mode de collecte. |

Retrouvez le point de livraison par client, numéro de contrat, référence de liaison ou adresse IP. En l’absence de débit mesuré, les flèches simulées dans les deux sens indiquent seulement la connectivité. Leur vitesse ne mesure pas le trafic.

**Puissance reçue et atténuation.** Dans le même sens et sur le même intervalle, une émission à +2 dBm et une réception à −22 dBm donnent une perte de 24 dB. La réception seule peut se comparer à un seuil, mais ne suffit pas à calculer la perte totale.

<a name="daily-warnings"></a>

## Quelles alertes figurent dans le récapitulatif WeCom ?

À 09:00, heure de Pékin, AOS envoie un seul récapitulatif au groupe d’exploitation si de nouvelles alertes jaunes ont été émises. Pour chaque équipement et chaque liaison, les alertes de même type apparaissent une seule fois avec la dernière mesure valide.

En cas de faible puissance optique, le message précise le côté concerné (ONU ou OLT) et distingue la valeur de référence du seuil de l’équipement. Les alertes rouges, les coupures de courant, les interruptions de liaison, les précisions sur la cause et les avis de rétablissement restent transmis immédiatement.

## De l’alerte au terrain

L’administrateur cite l’alerte et confirme la création du ticket. AOS vérifie que l’alerte est toujours active et évite les doublons. Le responsable affecte une équipe ou laisse les intervenants habilités prendre la mission dans la file commune.

Le compte officiel informe les destinataires associés des affectations, réaffectations, reprises et clôtures.

```mermaid
flowchart TD
    A["Équipement et port"] --> B["Confirmation du ticket"]
    B --> C["Intervention et compte rendu"]
    C --> D{"Nouvelle mesure sur la cible"}
    D -->|Rétabli| E["Clôture automatique"]
    D -->|Panne persistante| F["Reprise"]
    F --> C
    D -->|Données insuffisantes| G["Contrôle manuel"]
    E --> H["Frais admissibles à régler"]
```

| Prendre une mission | Rendre compte |
| --- | --- |
| <a href="../assets/dispatch.png"><img src="../assets/dispatch.png" width="245" alt="Panne optique dans la file commune"></a> | <a href="../assets/field.png"><img src="../assets/field.png" width="245" alt="Photos géolocalisées et fournitures"></a> |

**La distance à vol d’oiseau et la longueur posée sont distinctes.** Après autorisation de la géolocalisation, l’équipe photographie la panne et la réparation. Les points sont distants de 111,2 m et le tracé utilise 127,5 m de câble. L’équipe ajoute les photos requises des repères et précise le nombre de boîtiers et de fibres soudées.

## Contrôler à nouveau l’ONU concernée

L’ONU revient en ligne à 09:36 et l’équipe transmet son compte rendu à 09:37. AOS se fonde sur une mesure postérieure à cet envoi.

| Contrôle à 09:38 | Suite donnée |
| --- | --- |
| ONU en ligne et critères de reprise satisfaits | Clôture automatique. Les frais admissibles restent attribués à l’équipe d’origine dans l’attente du règlement. |
| ONU toujours hors ligne ou puissance inférieure au seuil de reprise | Renvoyer la mission à l’équipe pour poursuivre les travaux et soumettre un nouveau compte rendu. |
| Seule la disponibilité de l’OLT est connue, la mesure est trop ancienne ou la cible a changé | Demander un contrôle manuel. |

La coupure a duré **24 minutes**. Le contrôle a eu lieu à 09:38, mais le service était rétabli à 09:36.

<a name="recovery"></a>

## Lire un avis de rétablissement

L’alerte affiche la description de l’ONU ou, à défaut, le nom de l’équipement. Les événements enregistrés permettent de distinguer une coupure d’alimentation d’une perte de signal optique. Cette dernière ne suffit pas à prouver une rupture de fibre. Faute de preuves, la cause reste à vérifier.

Par exemple, l’équipement indique une coupure à 09:12 et un rétablissement à 09:36, soit **24 minutes** d’interruption. Si la supervision détecte la panne à 09:13 et confirme le rétablissement à 09:38, il s’écoule **25 minutes** entre ces constats. Si l’un des deux événements manque, la durée réelle reste non vérifiée.

## Si le service revient avant la remise du rapport

- **Pas encore créée** → Clore la proposition
- **Non acceptée** → Annuler, consigner le motif et notifier
- **Acceptée, sans rapport** → Demander confirmation à la personne qui a accepté
- **Rapport remis, validation ou règlement en cours** → Poursuivre la procédure habituelle

**Acceptée, sans rapport**

```mermaid
flowchart TD
    A["Rétablissement confirmé pour la même panne"] --> B["Demander confirmation à la personne qui a accepté"]
    B --> C{"Confirmation du responsable ?"}
    C -->|Non| D["Conserver la mission"]
    C -->|Oui| E{"Identité, équipement et mesure validés ?"}
    E -->|Non| D
    E -->|Oui| F["Annuler et consigner le motif"]
```

Après confirmation, AOS vérifie à nouveau l’identité de la personne, l’équipement concerné et la dernière mesure. Une récidive ou un changement d’équipement bloque l’annulation automatique. Une mission annulée ne génère pas de frais de main-d’œuvre à régler.

<a name="ai"></a>

## En cas d’indisponibilité du service d’IA

AOS prend en charge Claude, OpenAI et DeepSeek. Les administrateurs choisissent un modèle principal et un modèle de secours par tâche. Les groupes et les messages directs WeCom disposent de réglages distincts.

Collez une configuration New API de confiance pour compléter l’adresse de discussion et charger la liste des modèles. Le choix du modèle enregistre une nouvelle connexion sans modifier les affectations principales ni celles de secours.

Par défaut, l’IA intervient en cas de pertes simultanées du signal optique ou de déconnexions répétées. Si les indices restent identiques pour un même élément, aucune nouvelle requête n’est envoyée. Les administrateurs règlent le périmètre, le délai et le plafond quotidien de jetons. Chaque requête indique l’équipement, l’interface, le motif et le diagnostic.

Testez l’adresse HTTPS complète pour vérifier la réponse et la latence sans envoyer de clé. Recherchez un modèle dans la liste du fournisseur et envoyez une courte requête pour vérifier vos droits. Les réglages complets sont enregistrés automatiquement. Les brouillons restent sur la page en cours.

AOS enregistre les API principale et de secours, les modèles et le niveau de raisonnement dès leur sélection. Les administrateurs peuvent consulter les appels et les jetons consommés sur 30 jours par module et par usage.

Le suivi distingue les requêtes métier, les tests manuels et les contrôles de reprise. Chaque ligne indique le module, l’usage, le fournisseur, le modèle, la latence et le résultat. Les nombres de jetons en entrée et en sortie manquants sont signalés comme indisponibles. Les questions, réponses et clés ne sont pas enregistrées.

Par exemple, DeepSeek Flash peut prendre le relais pour vérifier le rétablissement du service associé à un ticket. En cas de panne, AOS essaie le modèle de secours dans le temps restant, vérifie le service principal chaque minute et y revient dès son rétablissement. Le nombre d’échecs et l’historique des bascules sont consultables. Les accès, les preuves requises et les droits de validation restent inchangés.

Le modèle de secours couvre les questions sur les modules, la lecture des plaques signalétiques, les suggestions de noms pour les ONU et les ports des commutateurs, l’analyse des pannes et les contrôles de rétablissement. Dans WeCom, il interprète les questions, sélectionne les consultations en lecture seule, rédige les réponses et vérifie les rapports d’intervention.

<a name="wan"></a>

## Traçage de la liaison client de bout en bout

> **En validation dans un environnement isolé, pas encore disponible.** L’objectif est de suivre la liaison depuis le point de livraison jusqu’à la sortie WAN réellement utilisée. Les tronçons sans données probantes restent à vérifier.

Pour un accès fibre, partir de l’équipement associé. Si le client utilise son propre commutateur, partir du port de livraison convenu et de l’adresse MAC vérifiée de sa passerelle Internet.

```mermaid
flowchart TD
    A["Point de livraison"] --> B["ONU et VLAN de service de l’OLT"]
    A --> C["Port du commutateur client"]
    B --> D["Table MAC et liaison montante"]
    C --> D
    D --> E["Adresse source et sessions actives"]
    E --> F["Sortie WAN par session"]
```

Deux sessions d’un même client peuvent utiliser des sorties différentes. Le port seul ne suffit pas. Un conflit d’adresses, l’absence de session active ou des mesures trop anciennes exigent une vérification supplémentaire.
