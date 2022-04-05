**Voici les différentes technologies que je vais utiliser dans le cadre de ce projet.**

***

# Frontend
## Web
Pour le développement de mon site web, je compte utiliser la technologie React. <br>
D'autres choix de technologies s'offraient à moi lorsque je réfléchissais à laquelle utiliser. J'ai décidé d'utiliser celle-ci car il s'agit une libraire JavaScript full responsive (donc très intéressante pour moi qui avais décidé de rédiger mon frontend en javascript).<br>
Voici une rapide comparaison entre les principaux framework frontend avec lesquels j'ai hésité.
![image](https://user-images.githubusercontent.com/49406566/158581194-ca58ccec-955f-4c9e-b98e-9038a09141ce.png)
Au final, mon choix s'est définitivement porté sur React lorsque j'ai décidé de réaliser une application en parallèle au site. En effet, React dispose également d'un complément fonctionnant plus ou moins de la même façon et permettant la bonne implémentation sur n'importe quel téléphone mobile.
De plus, React est une librairie se mariant parfaitement bien avec mon choix de Backend.
 
Avantages : 
-----------
* Full responsive,
* Très employé avec Django (choix de Backend),
* Suffisament puissant et complet dans le cadre de mon projet,
* Très répandu,
* Fonctionne de la même façon que le React-Native et permet donc une simple implémentation mobile.

## Mobile
Pour le développement de mon application, je me suis porté sur React-Native qui est un complément de React fonctionnant de façon plus ou moin similaire.
Le fait d'utiliser React-Native a pour moi été évident quant au fait qu'il fonctionne de manière similaire à React et offre également une intégration complète, que ce soit sur iOs ou Android.

# Backend
Pour ce qui concerne le développement de mon Backend, je me suis porté vers Django. J'avais décidé depuis le début d'utiliser un framework Python, langage avec lequel je me sens le plus à l'aise et que j'utilise au quotidien dans le cadre de mon stage.<br>
Très bien documenté et relativement simple d'utilisation, cette technologie me semble être un excellent moyen d'implémenter toutes les demandes du client.<br>
Mon choix aurait également pû se porter sur Flask qui est également un autre framework Python mais j'ai décidé d'utiliser Django car toutes les dépendances nécessaires à son bon fonctionnement sont directement importées avec le framework, chose qui n'est pas le cas avec Flask.<br>

Avantages : 
-----------
* Très répandu,
* Très utilisé avec React et React Native,
* Django Rest facilitant l'implémentation de l'API,
* Fonctionne avec la majorité des bases de données (PosgreSql, MySql, Sqlite).

# Base de données
## Développement
Lors de la phase de développement, je compte utiliser la base de données Sqlite auto-générée et proposée par Django. Celle-ci me permettra de gérer facilement mes datas mais sur le long terme cette solution ne pourra pas être conservée pour des raisons de sécurité.
## Production
Lorsque le projet sera mis en production, je compte utiliser une base de données de type PostgreSql hébergée par Azure, offrant ainsi une sécurité certaine à mes informations.
