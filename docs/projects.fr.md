[简体中文](projects.md) · [繁體中文](projects.zh-TW.md) · [English](projects.en.md) · [日本語](projects.ja.md) · [한국어](projects.ko.md) · [Español](projects.es.md) · **Français**

[← Accueil](../README.fr.md)　·　[De l’alerte au règlement de l’intervention](operations.fr.md)

# Un contrat de ligne dédiée, deux versements

**Exemple.** Le campus doit 24 000 yuans pour la période. Il verse 5 000 puis 19 000 yuans. Le chef de projet doit connaître le solde restant et le service financier doit rattacher chaque justificatif au contrat et à la période.

## Fixer les conditions de livraison et de paiement

Renseignez le client, l’adresse de raccordement, le débit, la durée, le montant TTC et la périodicité des paiements. Les avenants précisent séparément les augmentations et les diminutions.

![Préparation d’un contrat de service réseau dans PMS](../assets/pms-contract.png)

Le projet conserve le contrat signé et revêtu du cachet, les pièces de réception et l’historique des renouvellements. Les champs extraits peuvent être vérifiés et corrigés à partir de l’original. Le contrat donne accès aux périodes correspondantes.

## Rapprocher les versements du relevé

```mermaid
flowchart TD
    A["Projet et contrat"] --> B["Réception et relevé de la période"]
    B --> C["Factures émises"]
    B --> D["Premier versement de 5 000 CNY"]
    B --> E["Second versement de 19 000 CNY"]
    D --> F["Contrôle des pièces et du solde"]
    E --> F
    F --> G["Confirmation de l’affectation"]
    G --> H["Mise à jour du solde"]
```

Facturation et encaissement se suivent séparément. Même si tout a été facturé, il faut vérifier que le paiement a été imputé à la bonne période.

| Étape | Total imputé | Solde à imputer |
| --- | --- | --- |
| Création du relevé | ¥0 | ¥24 000 |
| Premier versement imputé | ¥5 000 | ¥19 000 |
| Second enregistré, en attente de confirmation | ¥5 000 | ¥19 000 |
| Second imputé | ¥24 000 | ¥0 |

<a href="../assets/receipt.png"><img src="../assets/receipt.png" width="354" alt="Confirmation de l’affectation de 19 000 yuans au relevé associé"></a>

Un paiement enregistré depuis le relevé en conserve la référence. En saisie manuelle, le gestionnaire choisit le relevé. PMS vérifie justificatifs, montants et affectations antérieures, bloque les doublons sur un relevé soldé et réévalue son état en cas d’annulation.

## Achats, paiements et commissions

Le centre de validation distingue les demandes en attente et traitées. Le responsable peut accepter une demande ou la renvoyer en précisant le motif. La modification d’un montant dépend des droits et de l’état du document.

| Opération | Contrôle |
| --- | --- |
| Achats | Consulter par projet les contrats d’achat, factures fournisseurs, paiements et justificatifs. |
| Modifier un montant | Les brouillons restent à l’état de brouillon. Toute modification d’une demande en attente, renvoyée ou approuvée mais non réglée impose une nouvelle validation. Le montant payé est verrouillé en présence d’un justificatif. |
| Demande de commission | Rattacher au contrat les frais d’agence, de courtage, de distribution ou d’apport d’affaires. Vérifier le montant admissible à partir des encaissements imputés avant de demander l’approbation. |

## Qui peut consulter ces données ?

Le chef de projet suit les livraisons, les recettes et les dépenses. Les agents habilités confirment les affectations. Chaque client ne voit que ses données autorisées. Les actions disponibles dépendent de la version publiée du mini-programme et des droits de l’utilisateur.
