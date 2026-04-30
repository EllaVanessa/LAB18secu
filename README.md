##  Résumé du Challenge – FireStorm

Ce challenge consiste à analyser une application Android afin de récupérer un mot de passe caché et accéder à une base Firebase.

L’analyse statique avec Jadx a permis d’identifier une méthode `Password()` qui génère un mot de passe en combinant des chaînes statiques et une partie issue d’une fonction native (JNI). Cette méthode n’est jamais appelée dans le flux normal de l’application, ce qui constitue une logique cachée.

Pour contourner cela, l’outil Frida a été utilisé afin d’exécuter dynamiquement cette méthode à runtime et récupérer le mot de passe généré.

Une fois le mot de passe obtenu, une authentification Firebase a été réalisée à l’aide des informations extraites (email, API key, database URL). Cela a permis d’accéder à la base de données et de récupérer le flag.

###  Compétences utilisées :

* Analyse statique (Jadx)
* Analyse dynamique (Frida)
* Reverse engineering Android
* Interaction avec Firebase API

###  Conclusion :

Le challenge met en évidence l’importance de ne pas laisser de logique sensible non utilisée dans le code, ainsi que les risques liés à l’exposition d’informations sensibles dans les ressources de l’application.



<img width="1411" height="699" alt="image" src="https://github.com/user-attachments/assets/26d7e135-1ee0-4661-bcc1-8b8f856d298e" />
