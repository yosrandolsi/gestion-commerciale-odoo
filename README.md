# Gestion commerciale automatisée avec Odoo

Projet académique : automatiser le cycle de vente complet avec Odoo 19 Community.

## Contexte
Vente de produits alimentaires tunisiens (huile d'olive, harissa, dattes, épices, miel, couscous...)
à des clients professionnels. Société : DAR EL BENNA (Tunisie, TND, TVA 19 %).

## Modules utilisés
Contacts, Sales, Inventory, Invoicing, Purchase

## Workflow
client → devis → confirmation → vérification du stock → livraison (éventuellement partielle)
→ facture sur quantités livrées → paiement

## Automatisations
1. Alerte de rupture de stock + tâche pour le commercial
2. Facturation automatique après livraison
3. Remise automatique (5 % dès 20 unités)
4. Alerte de stock faible (action planifiée quotidienne)
5. Réapprovisionnement automatique (règles de réapprovisionnement + demande de prix)

## Contenu du dépôt
- `automations/` : code des règles d'automatisation
- `docs/` : rapport, support de présentation, script de démo
- `captures/` : captures d'écran de preuve

## Limites
- L'alerte de rupture est informative : elle ne bloque pas la confirmation.
- Les demandes de prix restent en brouillon pour garder un contrôle humain.
