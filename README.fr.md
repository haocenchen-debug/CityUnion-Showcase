[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français**

<p align="center">
  <a href="https://www.cityunion.link/"><img src="assets/cityunion-enterprise.png" width="380" alt="CityUnion"></a>
</p>

<h1 align="center">CityUnion · CNL 网联</h1>
<p align="center"><strong>Plateforme d’exploitation réseau et de gestion de projets</strong></p>
<p align="center">
  <a href="docs/operations.fr.md">De l’alerte au règlement de l’intervention</a> ·
  <a href="docs/projects.fr.md">Du contrat à l’encaissement</a> ·
  <a href="CHANGELOG.fr.md">Historique des mises à jour</a> ·
  <a href="https://www.cityunion.link/platform/fr/">Site du produit</a>
</p>

Lorsqu’un campus perd sa connexion, l’opérateur cherche la liaison touchée et l’équipe de terrain doit savoir où intervenir. Au renouvellement du contrat, le chef de projet a besoin de la date d’échéance, des documents de livraison et du solde à recouvrer. **CityUnion** regroupe ces informations pour les équipes chargées des lignes dédiées et des réseaux de campus ou d’entreprise.

![Topologie AOS avec commutateurs, VLAN et débits dans les deux sens](assets/aos-wall.png)

*Sélectionnez une liaison pour comparer ses extrémités. Les scénarios et les captures utilisent des données fictives.*

## L’ONU est de nouveau en ligne. Faut-il encore se déplacer ?

Dès que le rétablissement est confirmé pour la même panne, AOS annule les interventions que personne n’a acceptées et consigne le motif. Si une personne a accepté la mission sans avoir encore remis son rapport, AOS lui demande confirmation.

[Voir les conditions d’annulation et un exemple de notification →](docs/operations.fr.md#recovery)

## Fonctions par domaine

- **AOS · Collecte**<br>Interroger les commutateurs et les OLT, valider les équipements Panabit qui transmettent leurs données, régler le parallélisme et suivre les files, durées, délais dépassés et nouvelles tentatives.
- **AOS · Exploitation**<br>Relier les clients aux équipements et ports de livraison. Comparer puissance optique, VLAN, trafic et état du WAN. Affecter ou réaffecter les interventions et suivre les reprises et frais de main-d’œuvre.
- **PMS · Exécution**<br>Préparer, signer, apposer le cachet et archiver les contrats. Vérifier les champs extraits sur l’original. Suivre les travaux, la réception, les périodes de facturation et les renouvellements.
- **PMS · Finances**<br>Rapprocher factures, encaissements et soldes. Gérer les achats, les factures fournisseurs, les demandes de paiement et la validation des commissions.
- **IAM · Accès**<br>Gérer fiches individuelles, comptes associés, rôles, équipes, accès clients et validations. Tenir le catalogue des versions d’API, les règles de notification et le journal d’audit.
- **WeChat**<br>Le compte officiel propose un guide et des notifications. Le mini-programme permet de prendre une mission, de rendre compte et de consulter les projets. WeCom accepte les questions de suivi.

## Comment les accès sont-ils répartis ?

```mermaid
flowchart TD
    A["Web et mini-programme"] --> C["Identité et autorisations"]
    B["Compte officiel et WeCom"] --> C
    C --> D["Exploitation AOS"]
    C --> E["Projets PMS"]
    D --> F["Équipements, tickets et équipes"]
    E --> G["Contrats, relevés et paiements"]
```

IAM gère les personnes et les rôles. AOS contrôle le domaine et le ticket. PMS vérifie les droits sur le projet et les opérations financières. Administrer IAM ne donne pas automatiquement le droit de valider une opération métier. Le centre de messages définit les règles de notification. Chaque application vérifie les comptes liés et les droits des destinataires.

[**Connexion web**](assets/web-login.png)　Sélectionnez AOS ou PMS, puis scannez le code avec WeChat. Si un seul compte correspond, l’espace s’ouvre directement. Un conflit impose une vérification d’identité.

## De l’alerte au règlement de l’intervention

Le terminal optique du bâtiment Est se déconnecte, mais l’OLT en amont répond toujours. Un administrateur confirme le ticket. L’équipe transmet ses photos et les quantités utilisées. AOS contrôle de nouveau **le terminal concerné** avant la clôture automatique. Les frais admissibles restent en attente de règlement. Le service financier effectue le paiement séparément.

WeCom regroupe les nouvelles alertes jaunes chaque jour à 09:00, heure de Pékin. Les interruptions de liaison et les rétablissements restent signalés immédiatement.

[**Critères de clôture, de reprise et de contrôle manuel →**](docs/operations.fr.md)

## Du contrat à l’encaissement

Depuis un contrat, consultez les relevés et les justificatifs de chaque période. Depuis un encaissement, retrouvez la période correspondante. PMS vérifie les montants et les pièces. Une personne habilitée confirme l’affectation.

![Préparation d’un contrat de service réseau dans PMS](assets/pms-contract.png)

[**Deux versements pour un relevé de 24 000 yuans →**](docs/projects.fr.md)

## Équipes terrain, opérateurs et clients

| Prendre une mission | Rendre compte | Trouver un projet |
| --- | --- | --- |
| <a href="assets/dispatch.png"><img src="assets/dispatch.png" alt="Panne optique dans la file commune" width="220"></a> | <a href="assets/field.png"><img src="assets/field.png" alt="Photos géolocalisées et fournitures" width="220"></a> | <a href="assets/cnl-projects.png"><img src="assets/cnl-projects.png" alt="Liste de projets du mini-programme" width="220"></a> |

Mentionnez l’assistant dans un groupe WeCom associé ou citez une alerte en privé. L’IA tient compte de la conversation pour identifier l’équipement et rechercher les mesures et tickets autorisés. En cas de noms identiques, elle demande un lieu ou un identifiant.

AOS prend en charge Claude, OpenAI et DeepSeek. Les administrateurs choisissent un modèle principal et un modèle de secours par tâche. Les groupes et les messages directs WeCom disposent de réglages distincts. AOS enregistre les API principale et de secours, les modèles et le niveau de raisonnement dès leur sélection. Les administrateurs peuvent consulter les appels et les jetons consommés sur 30 jours par module et par usage. Vous pouvez coller une configuration New API. Les règles locales traitent les mesures courantes. Par défaut, l’IA analyse les incidents complexes. [Fonctionnement du relais →](docs/operations.fr.md#ai)

> **Opérateur**　Combien de temps le terminal du bâtiment Est a-t-il été hors ligne ?<br>
> **Assistant**　24 minutes. Coupure à 09:12 et retour à 09:36.<br>
> **Opérateur**　Quelle est la puissance reçue maintenant ?<br>
> **Assistant**　−22 dBm à 09:40. Il manque la puissance émise à l’autre extrémité pour calculer l’atténuation.

Les équipes suivent le guide du compte officiel et ouvrent les tickets AOS. Dans l’espace client du mini-programme 网联CNL, seuls les projets, contrats, factures, relevés, pièces jointes et états de ligne autorisés sont visibles.

## Traçage de la liaison client de bout en bout

**En validation dans un environnement isolé, pas encore disponible.** L’objectif est de suivre la liaison depuis le point de livraison jusqu’à la sortie WAN réellement utilisée. Les tronçons sans données probantes restent à vérifier. [Comment vérifier le chemin →](docs/operations.fr.md#wan)

---

Ce dépôt présente les écrans et les processus du produit. Il ne contient ni code applicatif, ni paramètres de déploiement, ni données clients.

[陕西城市网联网络科技有限公司](https://www.cityunion.link/)　·　[cswl@sxcswl.cn](mailto:cswl@sxcswl.cn)
