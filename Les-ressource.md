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

