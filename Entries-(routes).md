Listes des différentes fonctions appelables par le front et codées dans le back : 

Les méthodes retrieve (=méthode get de l'api.store), destroy prennent des pk.
La méthode update (=méthode put et patch de l'api.store) prend un pk et les nouvelles valeurs des attributs de l'objet.
La méthode create prend un JSON avec les valeurs pour les attributs de l'objet.
La méthode list ne prend rien.

### Chat
* list : liste les chats auxquels on participe
* list_messages : liste les messages d'un chat particulier
* list_members : liste les membres d'un chat particulier 
* create : pas d'attributs particuliers dans le JSON

### Chat_member
* create : le JSON doit contenir un "user" et un "chat"
* destroy  

### Chat_message
* create : le JSON doit contenir un "user", un "chat", et un "message"

### Event
* retrieve : un événement (possible si visible par l'user)
* list : les événements visibles par l'user
* interested : les événements où l'utilisateur a mis "intéressé"
* invited : les événements auxquels l'utilisateur a été invité

### Group
* list : renvoie les groupes que je peux voir
* retrieve : je ne peux récupérer que les groupes que je peux voir
* members : renvoie les membres que je peux voir d'un groupe
* publications
* invitations
* create
* update
* destroy
* my_groups : renvoie uniquement mes groupes

### Group_field
* create
* retrieve
* update
* destroy

### Group_field_value
* create
* retrieve
* update
* destroy

### Group_invitation
* retrieve
* list
* destroy
* accept
* create : le JSON doit contenir un "invitee", un "group", et un booléen "issued_by_invitee" qui est vrai ssi c'est l'user qui essaie de rejoindre le group (et non le group qui propose à l'user de venir)

### Group_member
* list
* retrieve
* update
* destroy  

### Publication
* retrieve (possible si visible par l'user)
* list : toutes les publications visibles par un utilisateur
* likes : les likes d'une publication
* tags : les tags d'une publication
* comments : les commentaires d'une publication

### Search
* groups
* users
* events

### User
* list : tous
* visible_users : seulement ceux avec qui j'ai une connexion (groupe, chat, userconnection en commun)
* retrieve
* publications : celles qu'il a créées
* events_created
* interesting_events
* invitations


### Search
* groups : JSON du type {"word":"hello world"}
* users : Idem
* events : Idem

