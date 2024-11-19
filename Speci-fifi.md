## 6. Parking.get_vehicule_info(immatriculation)
Retourne les informations d'un véhicule garé.

### PRE :

* immatriculation est une chaîne représentant une immatriculation valide.
### POST :

* Retourne un dictionnaire contenant les informations du véhicule (immatriculation, type, heure d'entrée).
### RAISES :

* KeyError : Si aucun véhicule avec cette immatriculation n'est trouvé.

## 7. Parking.check_availability()
Vérifie s'il reste des places disponibles dans le parking.

### PRE :

* Aucun paramètre requis.
### POST :

* Retourne un booléen : True si des places sont disponibles, False sinon.
### RAISES :

Aucune exception.

## 8. Event.change_horaires(parking, new_horaires)
* Change les horaires d'ouverture du parking.

### PRE :

* parking est une instance valide de la classe Parking.
new_horaires est une chaîne au format valide (ex. : "8h-20h").

### POST :

* Met à jour l'attribut horaires du parking avec la nouvelle valeur.
* Affiche un message confirmant le changement.
### RAISES :

* ValueError : Si new_horaires est vide ou au format incorrect.
9. Vehicule.is_eligible_for_parking(type)
Vérifie si un véhicule est éligible pour se garer dans le parking.

### PRE :

* type est une chaîne représentant le type du véhicule ("voiture", "moto", "camion").
### POST :

* Retourne True si le type est supporté par le parking, False sinon.
### RAISES :

* ValueError : Si le type du véhicule n’est pas une chaîne valide.
10. Parking.clear_parking()
Vide tout le parking en forçant la sortie des véhicules.

### PRE :

* Aucun paramètre requis.
### POST :

* Retire tous les véhicules de la liste self._parking.
* Tous les emplacements sont marqués comme disponibles.
* Affiche un message pour chaque véhicule retiré.