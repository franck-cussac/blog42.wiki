# La Big Data avec MapR

## L'open source c'est la vie !

Quand on parle Big Data, on pense souvent aux outils encadrés par la fondation Apache. Hadoop, Spark, HBase... Leurs avantages c'est qu'ils font tous parti du monde de l'open source. C'est à dire libre de droit. Les outils open source sont très appréciés par nous développeurs. Cependant il existe aussi des outils propriétaires dont on entend souvent moins parler mais qui peuvent remplir la même fonction. Ces outils sont payants et le code source n'est pas accessible. Cela parait ajouter que des contraintes, alors pourquoi souhaiterait-on partir sur ce type de solution ? C'est ce que nous allons voir avec MapR.

## La compatibilité de l'écosystème MapR avec les APIs Apache
### Apache par MapR
On commence direct par le sujet qui fâche. Lorsqu'on travaille avec MapR, on peut oublier sur tout ce qui existe autour de Hadoop. Kafka, Spark, HBase et j'en passe... Mais on peut plus rien faire ? Qu'est-ce qu'il me reste comme outil ? En faite ils ne sont pas inexistant à proprement parlé. Tous ces outils sont présents et utilisable dans l'écosystème MapR, mais ont entièrement ou partiellement été réécrits par MapR. Est-ce que ça veut dire qu'il faut tout réapprendre et retaper tout son code quand on passe sous MapR ? Oui et non, on verra ça plus tard mais commençons d'abord par comprendre ensemble pourquoi MapR réécrit toutes les APIs Apache.

### HDFS vs MapR-FS
HDFS on connait bien. C'est Hadoop Distributed file System, la brique principale de Hadoop qui permet de stocker les données de notre cluster et de gérer tous les problèmes de résilience, disponibilité etc... pour nous.

Sauf qu'un jour, quelqu'un est arrivé, a regardé le code du HDFS, a dit "c'est nul moi je fais mieux", et hop MapR est né. MapR part du postulat que Java c'est lent, HDFS est fait en Java, donc HDFS c'est lent. C'est donc l'intégralité du HDFS que MapR a refait en C++ pour créer MapR-FS.

Le problème c'est qu'en changeant le système de fichier, toutes les APIs Apache qui se basaient dessus ne peuvent plus fonctionner. C'est la raison pour laquelle MapR réécrit toutes ces APIs, pour l'adapter à son propre système de fichier.

#### C'est bien beau tout ça mais moi en tant que dev, est-ce que je vais devoir apprendre à réutiliser tous mes outils sous MapR ?
Et bien ça dépend ! Certains outils vont s'utiliser de manière transparentes que se soit une version MapR ou Apache. C'est le cas de Spark.

D'autres n'existent plus et sont entièrement remplacées par un outil exclusivement MapR avec de nouvelles fonctionnalités. C'est le cas de HBase qui devient MapR-DB. Cependant l'API reste la même qu'HBase et vous pourrez donc sans problème migrer votre projet HBase sous MapR-DB.

Enfin il y en a qui se comportent comme un mix des deux premiers comportements. Dans notre code on ne fait aucune différence entre la version MapR et Apache, mais derrière l'outil Apache a totalement été remplacé et le fonctionnement n'est plus du tout le même. C'est le cas de Kafka qui devient MapR-Streaming que je détaillerai plus tard.

## MapR-Streaming vs Kafka
Comme déjà dit précédemment, pour un développeur travailler avec MapR-Streaming ne change rien. L'API Kafka est toujours utilisée. Ce qui change c'est toute l'infrastructure physique.

Contrairement à l'utilisation d'un Kafka classique qui nécessite la mise en place de machines dédiées pour faire tourner le bestio, l'infrastructure MapR-Stream est directement intégrée au cluster MapR. Cela signifie que les messages envoyées ainsi que le partitionnement et la réplication de ceux-ci sont directement gérés par MapR-FS. L'avantage est que l'on se retrouve avec un seul cluster à gérer au lieu de 2.

Pour ce qui est des différences de performances, de scalabilités et de limites, je vous invite à regarder [cette article](https://mapr.com/blog/kafka-vs-mapr-streams-why-mapr/).

## Conclusions
Ce qu'il faut retenir, c'est que MapR a totalement réécrit le système de fichier Hadoop afin d'en améliorer les performances. Les conséquences de ce choix les oblige également à rajouter des interfaces pour adapter chaque outil basé sur HDFS à MapR-FS. Dans l'ensemble tout est fait pour que l'utilisation de ces outils soient la même pour un développeur, qu'il soit sur MapR ou Hadoop.

Après 6 mois à travailler avec MapR, les deux outils que je retiens le plus sont : 
* MapR-Streaming
* MapR-DB

Ces deux outils étant basés sur MapR-FS, ils profitent des performances de ce nouveau système de fichier conçu par MapR.
Les principaux défauts que je retiendrais sont : 
* Le retard sur les versions des APIs comme Spark, HBase, kafka... Par exemple la dernière version de Spark proposée par MapR est la version 2.1 alors qu'à l'heure où j'écris cet article, Spark 2.3 vient de sortir.
* La non compatibilité Windows. Nous avons beaucoup cherché. même depuis que Docker est supporté par Windows, impossible de travailler avec un cluster MapR depuis Windows. Cela oblige quelqu'un qui a un poste Windows à devoir déployer l'application sur le cluster pour pouvoir la lancer et la tester.

Bien sur pour ce dernier défaut se règle facilement en passant sous Linux. Mais si vous êtes comme moi et que vous travaillez chez un client qui ne fournit pas de poste Linux, c'est la galère. Utiliser une VM est possible, mais c'est beaucoup moins sexy.

Donc, à la question _**pourquoi utiliser MapR, licence propriétaire, plutôt qu'une distribution Open Source ?**_ je répondrais que c'est principalement pour des raisons de performances et de support. Plutôt que d'être dépendant d'une multitude de projets open source utilisés, vous n'avez plus qu'un seul interlocuteur : MapR qui vous fournira le support pour toutes les APIs qu'ils ont réécrit.