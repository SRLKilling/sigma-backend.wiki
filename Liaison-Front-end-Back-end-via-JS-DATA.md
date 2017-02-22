Les commandes à utiliser : 


La classe service.ts fait la liaison entre le back et le front :
 - C'est là où on définit clairement qu'il doit y avoir liaison entre django et JS-data.
 - Les classes du back y sont mappées.

La seule chose à faire sur service.ts est donc de mapper les nouvelles classes, c'est-à-dire grosso modo les modèles qu'on crée sur le back, sinon il n'y a pas besoin d'y toucher.

Les imports : ``` import {APIService} from '../../../services/api.service'; ```

Puis : 

Pour lancer une requête get : ``` this.api.store.find('nom_de_la_classe', id) ```

Pour lancer une requête list : ``` this.api.store.findAll('post', {nom_d'une_variable_pour_filtrer:
'valeur_desiree') ```

Pour lancer une requête create (exemple) : 
``` this.api.store.create('post', {
      title: this.title,
      content: this.content
    } ```

Pour une requête put (exemple) : 
``` this.api.store.update('nom_classe', id, {
  content: 'Updated content'
}) ```


Pour une requête patch (exemple) : 
``` this.api.store.update('user', 1, { name: 'Johnny' }, { method: 'PATCH' }) ```

Pour une requête destroy (exemple) :
``` this.api.store.destroy('nom_classe', id); ```

Pour une requête personnalisée : 
``` adapter.REQUETE('/user/1/fonction', ['key', 'value']) ```




