Un calcul du rendement interne peut être fait via une commande info, J'y ai ajouté une condition simple pour l'été où les chiffres n'auraient aucun sens. Dans ce cas le rendement est mis à 100%. 


`#[home][VMC maico][saison]# == "Hiver" ? (#[home][VMC maico][T° air entrant]#-#[home][VMC maico][T° entrée ext]#)/(#[home][VMC maico][T° air sortant]#-#[home][VMC maico][T° entrée ext]#)*100 : 100`

Pour obtenir un chiffre plus pertinent, j'ai mis une sonde de température xiaomi `T° bouche ch1` dans une sortie de bouche. Je prend donc en compte la perte de chaleur dans le grenier : 

`#[home][VMC maico][saison]# == "Hiver" ? (#[home][VMC maico][T° bouche ch1]#-#[home][VMC maico][T° entrée ext]#)/(#[home][VMC maico][T° air sortant]#-#[home][VMC maico][T° entrée ext]#)*100 : 100`

![](https://user-images.githubusercontent.com/11537542/174459940-9e515e53-9bd0-49d3-bbcd-765a3241ea3a.png)