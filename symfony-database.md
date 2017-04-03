## Créer une entité symfony

```shell
> php bin/console doctrine:generate:entity
```

1. Première étape, le nom :

```shell
>   Welcome to the Doctrine2 entity generator
> 
> This command helps you generate Doctrine2 entities.
> 
> First, you need to give the entity name you want to generate.
> You must use the shortcut notation like AcmeBlogBundle:Post.
> 
> The Entity shortcut name:_
```

Grâce à ce que le générateur vous dit, vous l'avez compris, il faut entrer le nom de l'entité sous le formatNomBundle:NomEntité. Dans notre cas, on entre doncOCPlatformBundle:Advert.

2. Configuration :
```shell
> The Entity shortcut name: OCPlatformBundle:Advert
> 
> Determine the format to use for the mapping information.
> 
> Configuration format (yml, xml, php, or annotation) [annotation]:_
```

Comme je vous l'ai dit, nous allons utiliser les annotations, qui sont d'ailleurs le format par défaut. Appuyez juste sur la touche Entrée.

3. Définition d'un champ

```shell
> Configuration format (yml, xml, php, or annotation) [annotation]:
> 
> Instead of starting with a blank entity, you can add some fields now.
> Note that the primary key will be added automatically (named id).
> 
> Available types: array, simple_array, json_array, object,
> boolean, integer, smallint, bigint, string, text, datetime, datetimetz,
> date, time, decimal, float, blob, guid.
> 
> New field name (press <return> to stop adding fields):_
```

On commence à saisir le nom de nos champs. Lisez bien ce qui est inscrit avant : Doctrine2 va ajouter automatiquement l'id, de ce fait, pas besoin de le redéfinir ici. On entre donc notre date :date.

## Modifier une Entité

Pour modifier une entité, il suffit de lui créer un attribut et de lui attacher l'annotation correspondante. 
```shell
> php bin/console doctrine:generate:entities OCPlatformBundle:Advert
```
C'est une commande qui génère les entités en fonction du mapping que Doctrine connaît. Lorsque vous faites votre mapping en YAML, il peut générer toute votre entité. Dans notre cas, nous faisons notre mapping en annotation, alors nous avons déjà défini l'attribut et son annotation. La commande va donc générer ce qu'il manque : le getter et le setter !
Vous pouvez voir qu'il a sauvegardé l'ancienne version de votre entité dans un fichier nommé Advert.php~: vérifiez toujours son travail, et si celui-ci ne vous convient pas, vous avez votre sauvegarde. Si tout est OK, vous pouvez supprimer ce fichier.php~ 

Il faudra répéter ces commandes
```shell
> php bin/console doctrine:schema:update --dump-sql
> php bin/console doctrine:schema:update --force
```
pour mettre à jour la base de données.

## Ajouter une entity dans la base de donnée
```php
// On récupère l'EntityManager
$em = $this->getDoctrine()->getManager();

// Étape 1 : On « persiste » l'entité
$em->persist($advert);

// Étape 2 : On « flush » tout ce qui a été persisté avant
// Ajout des élements en BD
$em->flush();
```

## Créer ou mettre à jour une table
```shell
> php bin/console doctrine:schema:update --dump-sql
```

Compare l'état actuel de la base de données avec ce qu'elle devrait être en tenant compte de toutes nos entités. Puis, elle affiche les requêtes SQL à exécuter pour passer de l'état actuel au nouvel état.
Pour l'instant, rien n'a été fait en base de données, Doctrine nous a seulement affiché la ou les requêtes qu'il s'apprête à exécuter. 

Mais maintenant, il est temps de passer aux choses sérieuses, et d'exécuter concrètement cette requête ! Lancez la commande suivante :

```shell
> php bin/console doctrine:schema:update --force
```
