Dans le cadre de ce TFE, en parallèle des différents frameworks et librairies utilisés dans la programmation, je vais utiliser de nombreux différents outils afin de faciliter le développement de ce projet. 

***

# Gestion du backend
## IDE
Pour le développement de mon backend, c'est-à-dire mes API, la mise en place et la liaison de ma base de données, les urls utilisées pour ces requêtes API, ... Je compte utiliser l'IDE Pycharm qui est réputé comme étant l'un des meilleurs IDE dédié au Python, mon backend étant réalisé en Django (framework Python), c'est tout naturellement que je me suis porté sur ce choix d'IDE.
## Testing API
Pour ce qui concerne le fonctionnement de mon API, je souhaite pouvoir tester cette dernière sans forcément devoir d'abord mettre en place le frontend lié à celle-ci. Pour ce faire, j'ai décidé d'utiliser l'outil Postman qui propose de tester des requêtes API, que ce soit en méthode GET, POST, PUT, DELETE, ... Tous les types de requête y sont testables et c'est sans nul doute l'un des meilleurs outils pour tester ses APIs avant la mise en place du frontend.

## Visualisation et gestion des datas pendant la phase de développement
Le framework Django propose dans ces projets la mise en place automatique d'une base de données de type sqlite, parfait pour se lancer dans la production du projet, cette base de données peut même s'avérer pratique et utilisable dans le domaine de la production à petite échelle.<br>
Pour ce qui concerne la visualisation des datas présents sur cette base de données, Django met en place de façon autonome un frontend présentant ces différents éléments, une fois le premier utilisateur créé en ligne de commande, il y est très facile de visualiser ses données et de les gérer.<br>
Cette visualisation n'est pas un affichage à proprement parler d'une base de données, mais pour par exemple visualiser les différentes tables de ce DB, j'utilise l'IDE Pycharm qui propose une visualisation de ces datas.

## Hébergement et visualisation base de données durant la production
J'ai décidé d'utiliser l'hébergeur Azure qui propose de nombreux services sécurisés, ici je vais utiliser la base de données pour serveur de type Postgresql.<br>
Pour la visualisation des données, je compte utiliser le portail Azure et également la page d'administration offerte par Django lors de la mise en route du serveur.


# Gestion du frontend
## Éditeur de code
Pour la gestion de la partie frontend de ce projet, j'ai décidé d'utiliser l'éditeur Visual Studio Code qui est un excellent éditeur proposant bon nombre d'extensions afin d'optimiser au maximum les différents projets envisageables.

## Visualisation sur téléphone
En ce qui concerne la visualisation de l'application sur téléphone, j'ai décidé d'utiliser l'application "Expo Go" qui est une application fonctionnant avec la technologie React Native. Il suffit de lancer une commande dans le terminal qui va générer un QR Code, le scanner avec Expo go et l'application générée s'ouvrira alors et sera mise à jour en temps réel, offrant ainsi un gain de temps certain.  