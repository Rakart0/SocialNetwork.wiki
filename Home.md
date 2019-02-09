**Notes 09/02 (Michaël) :**

Au cas où quelqu'un prend le projet avant ce lundi et que je ne peux expliquer le bordel :
J'ai viré l'identity context dans le data layer (comme Tristan le voulait), ça me semble au final moyennement nécessaire mais comme ça c'est fait. Du coup c'était bien con, la doc est dans le wiki.

Si jamais vous voulez update une DB/add une migration il va vous envoyer chier parce qu'il y a deux context (identity et le socialnetwork). Il faut préciser le context dans la console (exemple : "Update-Database -context SocialNetworkContext").

J'ai fait un scaffold des pages relatives à l'identity pour l'insertion en db des users (ça par contre c'est pas encore fait), c'est un peu l'bordel dans "Identity/Pages" et pour le moment j'ai juste ajouté un champ "username" dans la page de register pour éviter d'avoir un Username = email de merde.

L'iOC pour le SocialNetworkContext devrait marcher sans problèmes.
J'ai juste fait un getall de merde dans le repo (si vous voulez entrez des datas bidon dans votre table user et check sur Home/Users).