1. Installation des dépendances : 
```
apt-get install curl libc-bin libxml2-utils 
```
2. Copie du script maico.sh dans `/var/www/html/plugins/script/data/` (ce répertoire est backupé par jeedom ne mettez pas cela ailleurs)
3. On crée/copie le fichier `maico.conf` en s’inspirant du fichier `maico.conf.example`.
4. On récupère l’IP de la maico (à fixer dans le dhcp de votre routeur ou lui mettre une IP fixe!)
5. On récupère l’API key du virtuel jeedom (pas besoin de l’API key principale car on a pas besoin de tous ses droits)
6. On les remplace dans le fichier `maico.conf` : 
```
#url maico
ip_maico=XXX.XXX.XXX.XXX
#url jeedom
jeedom_ip=127.0.0.1
jeedom_apikey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
7. On va changer les ID des commandes dans le fichier `mapping_virtual_jeedom.conf` comme expliqué précédemment :
```
#Nom,Unité,ligne,jeedom_id
list_details="Niveau,,1,854
Débit d’air,m³/h,3,855
Vitesse air entrant,rpm,4,856
Vitesse air sortant,rpm,5,857
Remplacement fitre interne,J,6,858
Remplacement filtre externe,J,8,859
T° référence pièce,°c,12,860
T° entrée ext,°c,14,861
T° air entrant,°c,15,862
T° air sortant,°c,16,863
T° sortie ext,°c,17,864
Humidité,%,18,865
Etat Ventilateur d'air entrant,Bool,25,866
Etat Ventilateur d'air sortant,Bool,26,867
Bypass,Bool,27,868
Registre de chauffe,Bool ,28,869
Contact sec,Bool,29,870"
list_index="Mode,,1,896
Saison,,9,900
Alarme,,14,1181"
```

8. Lancer le script manuellement `/var/www/html/plugins/script/data/maico.sh`

Voici les résultats « bruts » du plugin une fois le script /var/www/html/plugins/script/data/maico.sh exécuté manuellement, il suffit d’afficher uniquement les éléments que l’on souhaite.

![image](https://user-images.githubusercontent.com/11537542/121786633-5f202180-cbc1-11eb-87c4-f7e362cbb7d6.png)

Le script est mis en cron via jeedom par la suite afin que tout soit inclus dans le backup. Pas de cron manuel sur le côté.