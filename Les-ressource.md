# Utilisation d'une ressource

Premièrement, il faudra dans chaque fichier importer une unique fois
```python
from sigma_api.importer import load_ressource
```
Puis ensuite, nous pouvons charger chaque ressource en enchaînant avec
```python
MaRessource = load_ressource("MaRessource")
```
Chaque ressource définit un certain nombre de champs permettant d'accéder aux divers éléments de la ressource.
* `MaRessource.model` = modèle de la ressource
* `MaRessource.objects` = manager de la ressource (identique à `MaRessource.model.objects`)
* `MaRessource.serializers` = serializer set de la ressource
* `MaRessource.serializer` = serializer par défaut de la ressource (identique à `MaRessource.serializers.default`)
* `MaRessource.entries` = entry set de la ressource

# Création d'une ressource
Nous supposerons que la ressource que nous voulons créer est `MaRessource`
Nous noterons sa traduction en snake case : `ma_ressource`

Une ressource est composée d'au plus trois éléments. Chaque élément est dans un fichier nommé `ma_ressource.py` dans un dossier différent : 
* Le modèle, obligatoire, dans `mon_appli/models/`
* Les serializers, facultatifs, dans `mon_appli/serializers/`
* Les entrées, facultatives, dans `mon_appli/entries/`
Après avoir créer ces fichiers, nous allons voir comment les remplir.

## Le modèle
Le modèle constitue le cœur de la ressource. Elle définit les différents champs qui le composent.
Pour plus d'informations sur les [Modèles](https://docs.djangoproject.com/fr/1.10/topics/db/models/), voir la documentation django.
Le modèle doit obligatoirement avoir pour nom `MaRessource`
Voici la liste de choses à savoir pour suivre le standard de Sigma : 

### Les Queryset
Pour récupérer les instances d'un modèle, dans la base de donnée, tout passe par les queryset.
Pour plus d'informations sur les [QuerySet](https://docs.djangoproject.com/en/1.10/topics/db/queries/), voir la documentation django.

Chaque modèle se doit d'être indépendant. Une ressource n'a pas à connaître les champs d'une autre ressource, et ne peut donc se permettre de faire des appels standard sur les queryset.
Il est donc très souvent utile de créer une Queryset personnalisé comme suivi : 
```python
class MaRessourceQuerySet(models.QuerySet):
    def for_user(self, user):
        return self.filter(user=user)
```
Une fois fait, il faut ajouter une ligne dans le modèle indiquant le queryset à utiliser. Il s'agit de : 
```python
class MaRessource(models.Model):
    [...]

    objects = MaRessourceQuerySet.as_manager()
```
De cette manière, une autre ressource pourra effectuer des opérations spécifiques sur MaRessource en effectuant par exemple `qs = MaRessource.objects.for_user(user1)`. Si un jour, l'opération for_user doit être implémentée différement (autres champs, requêtes croisées), cela se fera ainsi dans la nouvelle queryset, et rien ne change dans le reste du code.

### Les permissions
Nous le verrons lors du paragraphe sur les entrées, mais pour chaque action que nous définirons sur la ressource, nous pouvons (si nous ne le faisons pas, la permission est toujours donnée) définir une fonction de permission. Elle doit retourner vrai (si la permission est donnée) ou faux (si la permission est refusée).
Sa signature est toujours du type : 
```python
class MaRessource(models.Model):
    [...]

    def can_monaction(self, user):
        [...]
```

## Les sérializers
Le serializer permet de transformer les instances de modèles en données à envoyer, et réciproquement à partir des données de requêtes. Nous utiliserons le plus souvent les ModelSerializer de Django-rest-framework qui nous permettent de déduire un sérializer du modèle qui lui correspond.
Le serializeur pour la ressource `MaRessource` doit obligatoirement s'appeler `MaRessourceSerializerSet`.
Pour plus d'informations sur les [Sérializeurs](http://www.django-rest-framework.org/api-guide/serializers/), voir la documentation drf.

Afin de pouvoir sérializer des données de manières différentes (par exemple en fonction de si l'utilisateur est un membre ou un administrateur d'un groupe), il peut être utile de définir plusieurs sérializer pour une même ressource. D'où la notion de SerializerSet. Un SerializerSet doit toujours définir une propriété `default` qui définit le sérializeur à utiliser par défaut.

Voici un exemple d'implémentation :
```python
from sigma_api.importer import load_ressource
from sigma_api import serializers
MaRessource = load_ressource("MaRessource')

@serializers.set
class MaRessourceSerializerSet(serializers.drf.ModelSerializer):
    class Meta:
        model = MaRessource.model
        fields = ([...])

    @serializers.sub
    class NonAdmin:
        class Meta:
            fields = ([...])
```
* Le décorateur `serializers.set` permet de déclarer la classe comme un set de sérializeur. Il n'est pas obligatoire mais sans ça, le décorateur sub ne fonctionne pas. Ce décorateur permet de donner définir le sérializeur par défaut au SerializerSet lui même.
* Le décorateur `serializers.sub` s'utilise avec set, et permet de faire hériter le sous-sérializeur du sérializeur, et leur classes Meta respectives. Dans l'exemple du dessus, `NonAdmin` hérite automatiquement de `MaRessourceSerializerSet`, et `NonAdmin.Meta`, de `MaRessourceSerializerSet.Meta`
* Enfin, `serializers.drf` permet d'accéder directement au module de sérializer de Django-rest-framework

## Les entrées
Enfin, pour réellement interagir avec la ressource, il faut lui définir des entrées.
De la même manière que pour le `SerializerSet`, nous allons définir ici un `EntrySet`.
Pour la ressource `MaRessource` son nom est obligatoirement `MaRessourceEntrySet`.

Premièrement, pour construire le set : 
```python
from sigma_api import entries, response
from sigma_api.importer import load_ressource
MaRessource= load_ressource("MaRessource")

class MaRessourceEntrySet(entries.EntrySet):
    pass
```

Nous allons ensuite définir les entrées une à une, comme propriétés de classe.
Pour cela il existe plusieurs méthodes.

### Première méthode : Définition explicite
On utilise pour cela deux décorateurs :
```python
class MaRessourceEntrySet(entries.EntrySet):
    
    @entries.global_entry()
    def mon_entree(user, data):
        pass

    @entries.detailed_entry()
    def mon_autre_entree(user, data, pk):
        pass
```

Il existe deux types d'entrée : 
* Les entrées globales sont celles qui ne portent pas sur une instance particulière. Elles donnent lieu à une route de type `maressource/monaction`
* A l'inverse, les entrées détaillées sont celles qui portent sur une instance particulière, identifiée par sa clé primaire. Elles donnent lieu à une route du type `maressource/id/monaction`

Il est possible de passer l'argument `bind_set=True` aux deux décorateurs afin d'obtenir une `@classmethod`, c'est-à-dire que le premier paramètre de l'entrée est l'ActionSet dans lequel l'entrée est définie.
```python
@entries.global_entry(bind_set=True)
def mon_entree(actionset, user, data):
    pass
```

Si vous souhaitez utiliser d'autres décorateurs pour l'entrée, il est important que ces décorateurs soient appelés __après__ le décorateur de d'entrée, e.g.
```python
@entries.global_entry()
@monautredecorateur
def mon_entree(user, data):
    pass
```

### Fonctionnement d'une entrée
Une entrée prend deux ou trois paramètres, si c'est une entrée détaillée : 
* Le première paramètre, `user` est l'utilisateur qui essaie d'accéder à l'entrée.
* Le second paramètre, `data` correspond aux données passées à la requête. Il est déjà parsé et donné sous la forme d'un dictionnaire python
* Le dernier paramètre, `pk` correspond à la clé primaire de l’élément sur lequel on appelle l'entrée. Par exemple si l'on accède à `maressource/3/test`, l'entrée test sera appelée avec `pk=3`

Une entrée doit toujours retourner une `sigma_api.response.Response`.
C'est un objet très simple qui contient un code de réponse, et un contenu.

Les codes de réponses définis dans le même module : 
```python
Success = 0
Success_Retrieved = 1
Success_Created = 2
Success_Updated = 3
Success_Deleted = 4

Unauthenticated = 10
Unauthorized = 11
InvalidLocation = 12
InvalidRequest = 13
```
Le contenu de la réponse quant à lui doit toujours être donné sous forme brute (ex: `str`, mais aussi `dict`, ou `list`). La suite du processus se chargera de convertir automatiquement les données avant de les envoyer.

Exemple : 
```python
return response.Response(response.Success, {foo: 'bar'})
```

Afin de faciliter l'interruption en cas d'erreur (mais pas que), une réponse peut aussi être levée telle une exception.
Cela sert particulièrement pour les erreurs, qui ont d'ailleurs leur classes pré-définies.
On peut ainsi faire : 
```python
# Sans contenu
raise response.UnauthenticatedException
# Ou alors
raise response.UnauthenticatedException("Cette page est réservée aux utilisateurs connectés")
```

### Deuxième méthode : Les entrées pré-définies

Il est à noter qu'il existe certaines action particulières : 
* `list` permet de définir l'entrée pour la route `maressource/` de type GET
* `retrieve` permet de définir l'entrée pour la route `maressource/id/` de type GET
* `create` permet de définir l'entrée pour la route `maressource/` de type POST
* `update` permet de définir l'entrée pour la route `maressource/id/` de type PUT
* `destroy` permet de définir l'entrée pour la route `maressource/id/` de type DELETE

L'objectif de ces entrées est assez explicite et pour nous faciliter la tâche, il existe donc une seconde méthode qui est d'utiliser les entrées pré-définies. Il en existe une pour chacune de ces actions.

Les entrées existantes sont : 
* `entries.list(queryset, serializer, action_name="list")` va lister les éléments du queryset donné en utilisant le sérializeur donné.
* `entries.retrieve(queryset, serializer, action_name="retrieve")` va aller chercher l'élément dont la clé primaire est donné, dans le queryset et le sérializer
* `entries.create(serializer, action_name="create")` va dé-sérializer les données de requête pour en faire une instance de modèle, puis va ajouter ladite instance dans la base de donnée.
* `entries.update(serializer, action_name="update")` va dé-sérializer les données de requête, et les injecter dans l'instance de modèle portant la clé primaire donnée.
* `entries.destroy(queryset, action_name="destroy")` va supprimer de la base de donnée, l'instance de modèle de clé primaire donnée, dans le queryset donné.

Le paramètre queryset peut être : 
* Soit un `QuerySet`
* Soit un `Manager`
* Soit une fonction qui prend en paramètre `user`, et doit retourner un queryset
Le paramètre `action_name` permet de préciser le nom à utiliser pour générer la route liée à l'action.

Ces fonctions retournent des entrées. Elle s'utilisent donc en s'affectant à des variables de classes : 
```python
class MaRessourceEntrySet(entries.EntrySet):
    list = entries.list()
    retrieve = entries.retrieve()
```

Comme vous le voyez, afin d'éviter les répétitions, vous n'êtes pas obligés de toujours préciser les valeurs de `queryset` et `serializer`.
Si vous les omettez, l'entrée les cherchera d'abord respectivement dans les variables de classe `default_queryset` et `default_serializer`. Enfin, si ces dernières sont omises aussi, l'entrée utilisera respectivement `MaRessource.objects` et `MaRessource.serializers.default`.