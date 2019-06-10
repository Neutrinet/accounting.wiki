L'outil est composé de 2 interfaces, une dite "publique" et une dite "d'admin".

## Interface publique

Elle est accessible ici: https://accounting.neutrinet.be.

Elle permet à tout le monde de voir toutes les transactions bancaires (anonymisées) du compte de Neutrinet.
Il est possible de filtrer les transactions par année.

XXX (capture d'écran de l'interface publique)

Lors de l'impression de la partie public (via la commande Fichier > Imprimer) du navigateur, le menu sera masqué et l'adresse du siège social de Neutrinet sera affiché en en-tête.

XXX (capture d'écran de la version imprimée)

## Interface privée

Elle est accessible ici: https://accounting.neutrinet.be/admin.

Elle affiche ces mêmes transactions, mais de manière non-anonymisées. Elle permet également de filtrer les transactions par année, mais aussi par "type" de transaction (cotisation VPN, commande de brique, ...).

XXX (capture d'écran de l'interface d'admin)

Elle permet:
- d'importer des transactions à partir du fichier CSV fourni par ING
- manuellement ajouter/modifier/effacer une transaction

### Import de nouvelles transactions

Il faut d'abord se rendre sur le Home Bank ING et exporter les transactions passées.

XXX (capture de l'interface d'ING pour télécharger le CSV)

Cliquez ensuite sur le menu "Imports". Là, sélectionnez le fichier CSV et cliquez sur le bouton "Upload".

XXX (capture de l'écran d'upload).

L'outil détecte les transactions déjà présentes, et ne les uploade pas 2 fois.
Si le CSV que vous importez contient des transactions qui ont déjà été créées lors d'un précédent import, l'outil ne les importera pas.

L'outil détecte le type de la plupart des transactions, mais il arrive que certaines transactions ne soient pas identifiables par l'outil.

Pour n'afficher que les transactions "inconnues", cliquer sur "Tous les mouvements > Inconnu".

XXX (capture filtrer inconnu)

### Modifier une transaction

Pour manuellement assigner un "type" à une transaction, il faut l'éditer en cliquant sur le lien qui est sur la date de chaque transaction.

XXX (capture du lien d'édition).

Il est alors possible de choisir un autre "type" pour la transaction. Si vous souhaitez choisir un type qui n'est pas présent dans la liste, choisir "Type > Custom Label" et utiliser le champs "Custom Label" juste en dessous.

### Manuellement ajouter une transaction

Il peut être utile de manuellement ajouter une transaction qui ne serait pas présente sur le compte (par exemple pour corriger une différence entre les transactions et l'argent qui est réellement présent sur le compte).

Pour cela, il faut cliquer sur le bouton "New":

XXX (capture de lien new)

Une fois sur le formulaire, remplir les champs et cliquer sur le bouton "Create".

**Remarque**: il ne peut pas y avoir 2 transactions avec le même numéro de transaction le même jour.

XXX (capture formulaire new)

