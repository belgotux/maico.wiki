## explications
Sur la page principale en mode utilisateur, une page est rafraîchie souvent par l'interface web : http://IP:details.cgx
C’est un fichier au format XML.
Il faudra donc créer un virtuel avec des commandes de type info.

Il faudra mettre à jour ces données. Cela se fera via un script qui parse le fichier XML pour prendre les bonnes données toutes les minutes.
Ces données seront mises à jour dans jeedom via son API.

## Tests

Test de la réception de données : 
```
curl -s --basic --user admin: http://192.168.X.X/details.cgx -o details.xml
iconv -f ISO-8859-1 -t utf8 details.xml
curl -s --basic --user admin: http://192.168.X.X/details.cgx | iconv -f ISO-8859-1 -t utf8 > details.xml
```

Les données peuvent donc être utilisées de cette façon avec remplacement des données françaises d’état par un état binaire 0 ou 1.
```
curl -s --basic --user admin: http://192.168.X.X/details.cgx | iconv -f ISO-8859-1 -t utf8 | sed -e 's/marche/1/g' -e 's/arrêt/0/g' -e 's/fermé/0/g' -e 's/ouvert/1/g' > details-bin.xml
```
Rechercher une valeur dans le fichier XML :
```
xmllint --xpath "string(//form/text[1]/value)" details.xml
```
[source pour le parseur xmllint](https://danielmiessler.com/blog/extract-xml-elements-using-xmllint/)

## tableau
Voici donc une liste de valeurs et commandes associées pour les données les plus pertinantes du fichier XML : 
| --- | --- | --- |
| Nom | Unité | Commande |
| --- | --- | --- |
| Niveau |     | xmllint --xpath "string(//form/text\[1\]/value)" details.xml |
| Débit d’air | m³/h | xmllint --xpath "string(//form/text\[3\]/value)" details.xml \| awk '{printf $1}' |
| Vitesse air entrant | rpm | xmllint --xpath "string(//form/text\[4\]/value)" details.xml \| awk '{printf $1}' |
| Vitesse air sortant | rpm | xmllint --xpath "string(//form/text\[5\]/value)" details.xml \| awk '{printf $1}' |
| Remplacement fitre interne | J   | xmllint --xpath "string(//form/text\[6\]/value)" details.xml \| awk '{printf $1}' |
| Remplacement filtre externe | J   | xmllint --xpath "string(//form/text\[8\]/value)" details.xml \| awk '{printf $1}' |
| T° référence pièce | °c  | xmllint --xpath "string(//form/text\[12\]/value)" details.xml \| awk '{printf $1}' |
| T° entrée ext | °c  | xmllint --xpath "string(//form/text\[14\]/value)" details.xml \| awk '{printf $1}' |
| T° air entrant | °c  | xmllint --xpath "string(//form/text\[15\]/value)" details.xml \| awk '{printf $1}' |
| T° air sortant | °c  | xmllint --xpath "string(//form/text\[16\]/value)" details.xml \| awk '{printf $1}' |
| T° sortie ext | °c  | xmllint --xpath "string(//form/text\[17\]/value)" details.xml \| awk '{printf $1}' |
| Humidité | %   | xmllint --xpath "string(//form/text\[18\]/value)" details.xml \| awk '{printf $1}' |
| Etat Ventilateur d'air entrant | Bool | xmllint --xpath "string(//form/text\[25\]/value)" details.xml |
| Etat Ventilateur d'air sortant | Bool | xmllint --xpath "string(//form/text\[26\]/value)" details.xml |
| Bypass | Bool | xmllint --xpath "string(//form/text\[27\]/value)" details.xml |
| Registre de chauffe | Bool | xmllint --xpath "string(//form/text\[28\]/value)" details.xml |
| Contact sec | Bool | xmllint --xpath "string(//form/text\[29\]/value)" details.xml |

## remarque
La seule information qui n’est pas donnée par details.cgx est le mode (manuel, ECO air sortant, ECO air entrant, Auto détecteur, Auto Temps, Arrêt), il faut interroger index.cgx et remplacer les espace si besoin
```
curl -s --basic --user admin: http://192.168.X.X/index.cgx | iconv -f ISO-8859-1 -t utf8 | xmllint --xpath "string(//form/text[1]/value)" - | sed -e 's/ /%20/g'
```