# La Big Data avec MapR

Et oui vous avez bien lu, aujourd'hui on va parler Big Data et surtout de MapR.

## L'open source c'est la vie !

Alors que Big Data rime souvent avec open source et Apache, et que nous, développeurs, aimons bien l'open source, il existe certaines boites plus excentriques qui décident de partir vers des logiciels propriétaires au code source caché. Pourquoi me direz-vous ? L'open source est tellement formidable ! Pourquoi ne pas vouloir faire comme tout le monde ? C'est ce que nous allons voir.

## La compatibilité de l'écho système MapR avec les APIs Apache
### Apache par MapR
On commence direct par le sujet qui fâche. Lorsqu'on travaille avec MapR, on peut s'assoir sur tout ce qui existe autour de Hadoop. Kafka, Spark, HBase et j'en passe... Bye-bye. Wait what ? Mais comment on fait pour travailler sans Spark quand on est Data Engineer ? Ouais bon j'ai peut être un peu exagéré. Tous ces outils sont présents et utilisable dans l'écho système MapR, mais ont entièrement été retapé par MapR. Est-ce que ça veut dire qu'il faut tout réapprendre et retaper tout son code quand on passe sous MapR ? Oui et non, on verra ça plus tard mais commençons d'abord par comprendre ensemble pourquoi MapR s'embête à réécrire toutes les APIs Apache.

### HDFS vs MapR-FS
HDFS on connait bien. C'est Hadoop file System, la brique principale de Hadoop qui permet de stocker les données de notre cluster et de gérer tous les problèmes de résilience, disponibilité etc... pour nous. On aime, c'est beau, ça marche bien, c'est open source bla bla bla...

![morpheus](https://raw.githubusercontent.com/franck-cussac/blog42/master/morpheus%20hdfs.PNG)

Un jour, quelqu'un est arrivé, a regardé le code du HDFS, a dit "c'est nul moi je fais mieux", et hop MapR est né. 