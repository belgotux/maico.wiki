Cela se fait au moyen du plugin script de Jeedom qui va exécuter les commandes suivantes : 
## Niveau
- Arret
`http://192.168.9.16/empty.htm?P[225][0]=0`
- Protection contre l'humidité
`http://192.168.9.16/empty.htm?P[225][0]=1&P[229][0]=0`
- réduit
`http://192.168.9.16/empty.htm?P[225][0]=2&P[229][0]=0`
- Normal
`http://192.168.9.16/empty.htm?P[225][0]=3&P[229][0]=0`
- Intense
`http://192.168.9.16/empty.htm?P[225][0]=4&P[229][0]=0`
- Ventilation intermittente
`http://192.168.9.16/empty.htm?P[229][0]=1`
`http://192.168.9.16/empty.htm?P[229][0]=0` ?? rien seul mais besoin de le mettre à 0 pour repasser un réduit/normal/etc

## Mode
- Arrêt complet
`http://192.168.9.16/empty.htm?P[522][0]=0`
- Manuel (intensive)
`http://192.168.9.16/empty.htm?P[522][0]=1`
- Temps auto (normal)
`http://192.168.9.16/empty.htm?P[522][0]=2`
- Détecteur Auto (normal)
`http://192.168.9.16/empty.htm?P[522][0]=3`
- ECO air entrant (intensive)
`http://192.168.9.16/empty.htm?P[522][0]=4`
- ECO air sortant (intensive)
`http://192.168.9.16/empty.htm?P[522][0]=5`

![image](https://user-images.githubusercontent.com/11537542/121787682-d062d300-cbc7-11eb-9531-b228fc14aff4.png)
![image](https://user-images.githubusercontent.com/11537542/121787685-d35dc380-cbc7-11eb-8ede-ba6651f45097.png)
![image](https://user-images.githubusercontent.com/11537542/121787696-e53f6680-cbc7-11eb-8778-62bef1797944.png)
![image](https://user-images.githubusercontent.com/11537542/121787688-d9ec3b00-cbc7-11eb-8a33-381fb598f5c9.png)