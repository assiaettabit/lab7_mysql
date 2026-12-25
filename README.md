# Lab 7 : Transactions, verrouillage et sécurité

## Étape 2 : Rappel des fondamentaux des transactions
J'ai créé la base lab7 et la table comptes avec deux comptes. Ensuite, j'ai effectué un virement de 100 du compte 1 vers le compte 2 dans une transaction, validée avec COMMIT. Les deux comptes ont maintenant un solde de 400.

![Étape 2](lab7_etape2.png)
## Étape 3 : Les propriétés ACID en détail
J'ai créé les tables commandes et stock pour illustrer l'atomicité. Dans une même transaction, j'ai ajouté une commande de 500 et diminué le stock du produit 10 de 5 à 4, puis j'ai validé avec COMMIT. Les deux opérations ont été enregistrées ensemble.

![Étape 3](lab7_etape3.png)
