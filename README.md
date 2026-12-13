# Du FEC au DCF

Outil web qui transforme un **fichier des écritures comptables (FEC)** ou une balance générale en **valorisation par DCF**, en reprenant les étapes d'une due diligence financière (Transaction Services).

**Démo en ligne :** [https://alexandrencls.github.io/fec-dcf/](https://aann999.github.io/Projet-DCF-automatis-/)

## Ce que fait l'outil

- **Mapping automatique** du plan comptable vers un compte de résultat de gestion et un bilan économique.
- **Retraitements d'EBITDA** : détection des éléments non récurrents (indemnités, honoraires de cession, aides ponctuelles…), crédit-bail, IFRS 16. Chaque retraitement peut être activé ou désactivé.
- **Dette nette ajustée** et éléments assimilés à de la dette (comptes courants d'associés, dividendes non versés, IS dû, provisions…).
- **BFR normatif** calculé sur la moyenne des 12 fins de mois.
- **Valorisation DCF** : passage de la valeur d'entreprise à la valeur des titres, table de sensibilité WACC / croissance à l'infini, export du databook vers Excel.

## Données

La démo intégrée porte sur une société **entièrement fictive** (menuiserie, environ 42 M€ de chiffre d'affaires, trois exercices). Aucune donnée réelle n'est utilisée.

Les fichiers chargés par l'utilisateur sont traités **uniquement dans le navigateur** : rien n'est envoyé sur un serveur.

## Auteur

Alexandre Nicolas – Audencia, MSc Corporate Finance & Investment Banking.
Conception fonctionnelle et logique financière par l'auteur, développement réalisé avec l'aide d'outils d'IA.
