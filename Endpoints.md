# /product

## get /product/{id}

## get /product/asso/{id}

## get /product/tags/{id}

# /user

## get /user/{id}

## put /user/ + user (create or update)

# /association

## PUT create /association/create
https://hicjv4.azurewebsites.net/association/create?idProductA=tt0448115&idfournA=film&idProductB=tt3498820&idfournB=film

## get /association/{id}

## post /association/ + association

## delete /association/{id}

## get /association/last
TOP 5 des associations: https://hicjv4.azurewebsites.net/association/last
Attention les associations remontent par paires seules les association impaires sont a considerer, les autres ont les asso symetriques


# commentaire

## By User ID: GET /commentaire/ByUserId/?userId=1
https://hicjv4.azurewebsites.net/commentaire/ByUserId/?userId=1

## By Asso Pair Id: **GET** /ByAssoPairId/?pairId=3
https://hicjv4.azurewebsites.net/ByAssoPairId/?pairId=3

## new: **POST**
https://hicjv4.azurewebsites.net/commentaire/new Body type { "commentaire":"blablabla", "idUser":1, "idPair":12 } retourne le commentaire persisté


## hide et update
https://hicjv4.azurewebsites.net/commentaire/hide
https://hicjv4.azurewebsites.net/commentaire/update
peuvent être appelées avec un POST comme celui ci: { "id": 14, "commentaire": "texte", "note": 3, "idUser": 2, "idPair": 23, "status": 1, "createdat": "2019-06-06T15:43:56.880+0000", "updatedAt": "2019-06-06T15:43:56.880+0000" }

hide result:(status updated) { "id": 14, "commentaire": "blablablaUPDATED6", "note": 3, "idUser": 2, "idPair": 23, "status": 4, "createdat": "2019-06-06T15:43:56.880+0000", "updatedAt": "2019-06-06T15:47:33.263+0000" }

# /vote

## put /vote/asso/ + vote {id_user, idAsso, valeur du vote}

## put /vote/comment/ + vote {id_user, idComment, valeur du vote}

# /tag

## post /tag/{idProduit}/ + tag

# /sub
## put /sub/{idUserA}/{idUserB}

## delete /sub/{idUserA}/{idUserB}


