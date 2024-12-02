## 1. Parking.vehicules_entry(vehicule)
Gère l'entrée d'un véhicule dans le parking.

### PRE :

* vehicule est une instance valide de la classe Vehicule.
* Le parking contient au moins un emplacement disponible.
### POST :

* Le véhicule est ajouté à la liste des véhicules actuellement stationnés (self._parking).
Un emplacement disponible est marqué comme occupé (is_available devient False).
* Le champ entry_time du véhicule est mis à jour avec l'heure actuelle.
* Si aucun emplacement n'est disponible, un message "Pas de places disponibles." est affiché.

### RAISES :

*TypeError : Si vehicule n'est pas une instance de la classe Vehicule.
*RuntimeError : Si le parking est plein.

## 2. Parking.vehicules_leave(vehicule)
Gère la sortie d'un véhicule du parking.

### PRE :

* vehicule est une instance valide de la classe Vehicule.
* Le véhicule doit être présent dans la liste des véhicules stationnés (self._parking).
### POST :

* Le véhicule est retiré de la liste des véhicules stationnés.
* L'emplacement utilisé est marqué comme disponible (is_available devient True).
* Le coût total est calculé en fonction de la durée de stationnement et du tarif horaire, puis affiché.
* Un enregistrement de paiement est ajouté à la liste des paiements (self.payements).

### RAISES :

* TypeError : Si vehicule n'est pas une instance de la classe Vehicule.
* ValueError : Si le véhicule n'est pas présent dans le parking.

## 3. Event.alert(current_capacity, max_capacity)
Déclenche une alerte basée sur l'occupation du parking.

### PRE :

* current_capacity et max_capacity sont des entiers.
* current_capacity doit être inférieur ou égal à max_capacity.
### POST :

* Si current_capacity atteint ou dépasse 80% de max_capacity, un message "Le parking est bientôt plein (80%)." est affiché.
* Si current_capacity atteint ou dépasse 95% de max_capacity, un message "Le parking est presque plein (95%) !" est affiché.
* Aucun changement d'état n'est effectué sur le parking.

### RAISES :

* TypeError : Si current_capacity ou max_capacity n'est pas un entier.
* ValueError : Si current_capacity est supérieur à max_capacity.

## 4. Vehicule.create_random_vehicule()
Crée un véhicule avec des informations générées aléatoirement.

### PRE :

Aucune donnée en entrée n'est requise.
* Le format d'immatriculation suit le modèle : L-NNN-L, où L est une lettre et NNN un nombre à trois chiffres.
### POST :

Retourne une instance de la classe Vehicule avec :
* Une immatriculation aléatoire (par exemple, "A-123-B").
* Un type aléatoire parmi "voiture", "moto", "camion".
* is_parked initialisé à False.

### RAISES :

* RuntimeError : Si la génération aléatoire échoue (rare mais possible).

## 5. Parking.generate_report()
Génère un rapport sur l'occupation et les paiements du parking.

### PRE :

* La liste des paiements (self.payements) et la liste des véhicules stationnés (self._parking) doivent être à jour.
### POST :

* Affiche le nombre total de véhicules encore stationnés dans le parking.
* Calcule et affiche le montant total des paiements enregistrés depuis la création du parking.
* Ne modifie pas l'état du parking ni des paiements.

### RAISES :

* RuntimeError : Si les données des paiements ou des véhicules sont corrompues ou manquantes.
* ZeroDivisionError : Si aucun paiement n'a été enregistré et que le rapport tente de diviser un total.
