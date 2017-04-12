Listes des différentes fonctions appelables par le front et codées dans le back : 

Les méthodes retrieve (=méthode get de l'api.store), destroy prennent des pk.
La méthode update (=méthode put et patch de l'api.store) prend un pk et les nouvelles valeurs des attributs de l'objet.
La méthode create prend un JSON avec les valeurs pour les attributs de l'objet.
La méthode list ne prend rien.

### Chat
* list : liste les chats auxquels on participe
* retrieve : récupère un chat
* destroy  
* list_messages : liste les messages d'un chat particulier
* list_members : liste les membres d'un chat particulier 
* create : pas d'attributs particuliers dans le JSON

### Chat_member
* create : le JSON doit contenir un "user" et un "chat"
* retrieve
* destroy  

### Chat_message 
* create : le JSON doit contenir un "user", un "chat", et un "message"

### Event

* retrieve : un événement (possible si visible par l'user)
* list : les événements visibles par l'user
* interested : les événements où l'utilisateur a mis "intéressé"
* invited : les événements auxquels l'utilisateur a été invité

### Group
* list
* retrieve
* create
* destroy
* print_invitations

### Group_invitation
* retrieve
* list
* create : le JSON doit contenir un "invitee", un "group", et un booléen "issued_by_invitee" qui est vrai ssi c'est l'user qui essaie de rejoindre le group (et non le group qui propose à l'user de venir)

### Group_member
* create : prend un JSON avec un "name", une "description" (facultatif), un "can_anyone_ask" (facultatif), un "need_validation_to_join" (facultatif)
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

### Search : 
* print_list : a besoin d'un JSON avec un attribut word

### User : 
* list
* retrieve 

