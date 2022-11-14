Le standard [DATEX II](https://docs.datex2.eu/) peut être un peu intimidant à première vue. Cette documentation a pour objectif de vous l'approprier.

[[toc]]

## Généralités

DATEX II est un standard de format d'échange de données au format XML pour le trafic routier.

La version 3.2 du standard a ajouté une modélisation de la réglementation routière : [TrafficRegulation].

## Démarrer avec le XML

DATEX II définit essentiellement un format **XML**.

Si, comme nous, vous aviez plutôt l'habitude d'échanger des données JSON, cela pourrait vous intimider : arrive-t-on sur le territoire de SOAP, J2E et autres technologies vues comme "anciennes" ? Restons calmes. Car même si DATEX II baigne effectivement dans cet environnement-là, pour nos besoins, vous n'aurez pas besoin de vous reconvertir au Java.

Il va en revanche vous falloir quelques **bases sur le XML**.

### Les bases de XML

Commencez par ici : [Learn XML in Y Minutes](https://learnxinyminutes.com/docs/xml).

* Cette petite page vous montrera les bases de la syntaxe XML.
* Vous devriez en sortir à l'aise sur ces notions :
  * Elément
  * Attribut
  * Noeuds enfants, _nesting_
  * Document bien formé (_wellformed document_).

#### Exemple

Vous avez les bases ? Alors voici un exemple de document XML. Que décrit-il ?

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bookstore>
  <book category="COOKING">
    <title lang="en">Everyday Italian</title>
    <author>Giada De Laurentiis</author>
    <year>2005</year>
    <price>30.00</price>
  </book>
  <book category="CHILDREN">
    <title lang="en">Harry Potter</title>
    <author>J K. Rowling</author>
    <year>2005</year>
    <price>29.99</price>
  </book>
  <book category="WEB">
    <title lang="en">Learning XML</title>
    <author>Erik T. Ray</author>
    <year>2003</year>
    <price>39.95</price>
  </book>
</bookstore>
```

On pourrait dire qu'il décrit une bibliothèque contenant 3 livres. Chaque livre a une catégorie, ainsi qu'un titre, un auteur, une année de publication, et un prix.

#### Eléments vs attributs (Données vs métadonnées)

Pourquoi la catégorie est-elle un attribut de `<book>`, plutôt qu'un noeud enfant, par exemple `<category>CHILDREN</category>` ?

C'est une très bonne question. Il s'agit de la zone parfois floue entre **données** et **métadonnées** (_data and metadata_). Il se trouve que tout cela a été âprement discuté par le passé... Voir par exemple [cette discussion StackOverflow](https://stackoverflow.com/questions/33746/xml-attribute-vs-xml-element) en 2009.

Le HTML est un cas où cette séparation est très nette. Considérons cet exemple : `<p class="alert">Une erreur est survenue.</p>`. Il ne vous viendrait pas à l'idée d'écrire `<p><class>alert</alert>Une erreur est survenue.</p>`, n'est-ce pas ? Ce serait insérer une balise disant "alert", alors qu'on voulait qu'elle dise seulement "Une erreur est survenue", et que cette balise soit présentée comme une `alert`. Ici `class="alert"` est bien une propriété de l'élément (métadonnée : donnée sur la donnée), et non pas une propriété du paragraphe (donnée).

Avouons-le, tout ça peut donner quelques noeuds au cerveau.

Alors résumons :

* Pour décrire la donnée à transporter, XML utilise un élément ;
* Pour décrire un élément lui-même, XML utilise un attribut ;
* Dans la pratique, la frontière peut rester floue selon la rigueur des formats d'échange utilisés.

### Utiliser XML dans son éditeur de texte

On passe à la pratique.

Démarrez votre éditeur de texte favori. Assurez-vous qu'il dispose d'outils ou d'extensions adéquates pour travailler avec XML.

Collez le XML ci-dessous dans un fichier `bookstore.xml`. 

Voici quelques petits exercices :

* Essayez d'ajouter un 4ème livre de votre choix.
* Comment pourrait-on ajouter une information sur la maison d'édition des livres ?

Suivez alors le [XML Tutorial](https://www.w3schools.com/xml/default.asp) du W3C.

Vu de loin, XML ressemble à HTML. Mais [XML est différent de HTML](https://www.geeksforgeeks.org/html-vs-xml/). Contrairement à HTML, XML ne décrit pas comment afficher des données ; il décrit les données elles-mêmes.

XML fournit en fait un cadre complet pour le transport de données sur le Web. Voyons-en quelques composantes.

### Schémas XSD

Vous connaissez peut-être OpenAPI, JSONSchema autres standards du monde JSON.

XML a un équivalent : les schémas XSD, pour XML Schema Definition. C'est un système qui permet de définir le schéma que doit

Pour vous familiariser avec ce[XML Schema Tutorial](https://www.w3schools.com/xml/schema_intro.asp du W3C.

#### DATEX II fournit des schémas XSD

Une fois ces notions assimilées, il s'avère que DATEX II nous fournit _fondamentalement_ un format de données XML formalisé par des schémas XSD.

Nous écrivons bien _des_ schémas XSD, car DATEX II se décompose en ce que le standard nomme des "packages", chacun attachés à un domaine métier du trafic routier.

## Références

Ces différentes ressources vous permettront d'en savoir plus sur DATEX II et les composants utilisés dans le cadre de DiaLog.

### XML

Tutoriels

* [XML Tutorial](https://www.w3schools.com/xml/default.asp), W3Schools.

### DATEX II

Introductions

* [La Norme Européenne DATEX II](http://trafic-routier.data.cerema.fr/la-norme-europeenne-datex-ii-a58.html), Cerema, publié le 30/01/2019.

Documentation officielle

* [Documentation de DATEX II](https://docs.datex2.eu/)

[TrafficRegulation]: https://docs.datex2.eu/trafficregulation/index.html