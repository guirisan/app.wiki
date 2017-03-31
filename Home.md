Welcome to the app wiki!


Helpers added:
http://stackoverflow.com/questions/23396138/laravel-eloquent-model-attributes

## forms
### form-validation
En compte de validar amb javascript i després enviar al servidor i tornar a validar, permitir enviar al servidor i usar $errors per a mostrar els errors a l'usuari. A més amb form::model() podem associar el formulari al model i que els camps mantinguen el valor anterior old()

### mass-upload
Amb elements els quals els usuaris esperen tractar com a coleccions (images, tasques), **MAI FEM UNA PETICIÓ AL SERVIDOR AMB TOTS ELS ELEMENTS**, sino una petició ajax independent per a cadascun, de tal manera que només hem de tindre la lògica per a pujar una imatge/tasca i reutilitzar-la amb múltiples peticions.

#Polymporhpic relations


## User
### create
### update
### destroy

## Planta
La planta és la planta sense les imatges ni les tasques, osiga que encara que donem la opció de pujar una foto al crear una planta, les imatges i les tasques es tracten per separat. Una vegada creada la planta, podem afegir tantes images i tasques com vulgam.
### create
Es pot afegir una imatge que s'associarà a la planta. Una vegada creada podran afegir-se més
No es pot afegir cap tasca
### update
### destroy

## Grup
### create
### update
### destroy

## Familia
### create
### update
### destroy

## Plaga
Té imatges igual que planta
### create
### update
### destroy


## Remei
Té imatges igual que planta
Al crear deurien poder afegir-se tasques perque té tot el trellat del món crear un remei i indicar la forma de ús...
### create
### update
### destroy

## Bancal
### create
### update
### destroy

## Parcela
### create
### update
### destroy

## Cultiu
### create
### update
### destroy

## Events
### create
### update
### destroy

## Tasca (poly)
### create
### update
### destroy

## Image (poly)
### create
### update
### destroy
