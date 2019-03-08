## /product

get /product/{id}

get /product/asso/{id}

get /product/tags/{id}

## /user

get /user/{id}

put /user/ + user (create or update)

## /association

get /association/{id}

post /association/ + association

delete /association/{id}

## /comment

put /comment/{idAsso}/ + comment (create or update)

## /vote

put /vote/asso/ + vote {id_user, idAsso, valeur du vote}

put /vote/comment/ + vote {id_user, idComment, valeur du vote}

## /tag

post /tag/{idProduit}/ + tag

## /sub
put /sub/{idUserA}/{idUserB}

delete /sub/{idUserA}/{idUserB}


