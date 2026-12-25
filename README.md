# Lab 7 : Transactions, verrouillage et sécurité

## Étape 2 : Rappel des fondamentaux des transactions
J'ai créé la base lab7 et la table comptes avec deux comptes. Ensuite, j'ai effectué un virement de 100 du compte 1 vers le compte 2 dans une transaction, validée avec COMMIT. Les deux comptes ont maintenant un solde de 400.

![Étape 2](lab7_etape2.png)
## Étape 3 : Les propriétés ACID en détail
J'ai créé les tables commandes et stock pour illustrer l'atomicité. Dans une même transaction, j'ai ajouté une commande de 500 et diminué le stock du produit 10 de 5 à 4, puis j'ai validé avec COMMIT. Les deux opérations ont été enregistrées ensemble.

![Étape 3](lab7_etape3.png)
## Étape 4 : Gestion des erreurs et ROLLBACK
J'ai créé la table clients et une procédure stockée passer_commande qui vérifie que le client existe. Pour le client 1, la commande est enregistrée et validée avec COMMIT. Pour le client 99, qui n'existe pas, la transaction est annulée avec ROLLBACK et le message « Client introuvable » s'affiche.

![Étape 4](lab7_etape4.png)
## Étape 5 : Niveaux d'isolation et concurrence
J'ai utilisé deux sessions MySQL avec le niveau READ COMMITTED. Dans la session A, j'ai lu un solde de 400. La session B a ensuite modifié ce solde à 450. En relisant dans la même transaction, la session A a obtenu 450 : c'est une lecture non répétable (non-repeatable read).

![Étape 5](lab7_etape5.png)
## Étape 6 : Analyse des anomalies : Dirty Read
Avec le niveau READ UNCOMMITTED, la session A a lu un solde de 450. La session B l'a modifié à 200 sans valider, et la session A a quand même lu 200 : c'est une lecture sale (dirty read). Après le ROLLBACK de la session B, la session A a relu 450. La valeur 200 n'a donc jamais été validée.

![Étape 6](lab7_etape6.png)
## Étape 7 : Phantom Reads et Serializable
Dans la session A (READ COMMITTED), une première requête sur les commandes a retourné 1 ligne. La session B a ensuite inséré une nouvelle commande. En relançant la même requête dans la même transaction, la session A a obtenu 2 lignes : c'est une lecture fantôme (phantom read). Le niveau SERIALIZABLE permet d'éviter cette anomalie.

![Étape 7](lab7_etape7.png)
<img width="554" height="536" alt="image" src="https://github.com/user-attachments/assets/ac2170ca-658a-4b92-b41e-6dd69549d207" />
## Étape 9 : Deadlocks : détection et prévention
Avec deux sessions, j'ai provoqué un deadlock : la session A a verrouillé le compte 1 et la session B le compte 2, puis chacune a demandé le compte de l'autre. MySQL a détecté le blocage (erreur 1213) et annulé une des transactions. Pour l'éviter, il faut toujours accéder aux comptes dans le même ordre.

![Étape 9](lab7_etape9.png)
## Étape 10 : Optimisation des transactions
J'ai gardé la transaction courte en préparant le nouveau prix avant de la démarrer. J'ai ensuite utilisé un SAVEPOINT : après une modification risquée (prix à 999), ROLLBACK TO sp1 l'a annulée sans annuler toute la transaction. Le prix final est 120.

![Étape 10](lab7_etape10.png)
## Étape 11 : Création d'utilisateurs et rôles
J'ai créé deux utilisateurs, app_user et report_user, et deux rôles, role_lecteur et role_ecrivain. J'ai attribué role_lecteur à report_user et role_ecrivain à app_user, selon le principe du moindre privilège.

![Étape 11](lab7_etape11.png)
<img width="745" height="374" alt="image" src="https://github.com/user-attachments/assets/95ecd84a-d754-4bc3-84d2-15d5deb5d3ca" />
## Étape 12 : Attribution des privilèges (GRANT/REVOKE)
J'ai donné à app_user le droit de lecture sur clients, puis les droits SELECT, INSERT et UPDATE sur commandes. J'ai ensuite retiré le droit INSERT avec REVOKE. J'ai aussi accordé le droit CREATE sur la base lab7 et vérifié le résultat avec SHOW GRANTS.

![Étape 12](lab7_etape12.png)
## Étape 13 : Audit et bonnes pratiques de sécurité
J'ai créé un utilisateur applicatif app_prod avec des droits limités sur clients et commandes, et un utilisateur backup_user avec un droit de lecture seule sur la base lab7. J'ai ensuite audité les privilèges avec information_schema et SHOW GRANTS.

![Étape 13](lab7_etape13.png)
## Étape 14 : Résumé et conclusion
Ce lab m'a permis de pratiquer les transactions ACID, les niveaux d'isolation, les verrous, les deadlocks et la gestion des privilèges avec GRANT et REVOKE.
