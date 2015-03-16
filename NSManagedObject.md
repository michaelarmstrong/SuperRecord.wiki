# Contents
 - [Entity Creation](#entity-creation)
 - [Entity Deletion](#entity-deletion)
 - [Entity Search](#entity-search)

Assuming that you have the following class
```swift
@objc(Pokemon)
class Pokemon: NSManagedObject {
	@NSManaged var level: NSNumber
	@NSManaged var name: String
	@NSManaged var id: NSNumber
	@NSManaged var type: Type
}

@objc(Type)
class Type: NSManagedObject {
	@NSManaged var id: NSNumber
	@NSManaged var name: String
	@NSManaged var pokemons: NSSet
}
```
# Entity Creation

### Create an Entity
```swift
 let fireType = Type.createNewEntity(context: managedObjectContext) as Type;
 fireType.name = "Fire";

 let Charizard = Pokemon.createNewEntity(context: managedObjectContext) as Pokemon;

 Charizard.id = "4"
 Charizard.name = "Charizard"
 Charizard.level = 36
 Charizard.type = fireType
```
### Create an Entity of find one if exists
If you think that the Entity already exists or you don't want duplicates, you can search it using one of its attributes
```swift 
 let sameCharizardOfBefore = Pokemon.findFirstOrCreateWithAttribute("name", value: "Charizard", 
context: managedObjectContext) // returns the previously created Charizard
 let newCharmender = Pokemon.findFirstOrCreateWithAttribute("name", value: "Charmender", context: managedObjectContext) // returns a new NSManagedObject
```
	
Or using a NSPredicate
```swift  
 let predicate =  NSPredicate(format: "%K = %@", "name","Charizard")
 let anotherCharizard  = Pokemon.findFirstOrCreateWithPredicate(predicate, context: managedObjectContext) as Pokemon
```

# Entity Deletion

SuperRecord makes NSManagedObject deletion very simple
### Delete all Entities

```swift
 Pokemon.deleteAll(context: managedObjectContext);  
```
### Delete all Entities matching a NSPredicate
```swift 
 var predicate = NSPredicate (format: "level == %d", 36)
 Pokemon.deleteAll(predicate, context: managedObjectContext)
```

# Entity Search  


### Find all Entities

```swift 
Pokemon.findAll(context: managedObjectContext)
```

### Find all Entities with matching one attribute

```swift 
// Assuming you have previously created 3 pokemon
// Charmender -> Fire
// Charmeleon -> Fire
// Charizard -> Fire
// Blastoise -> Water

Pokemon.findAllWithAttribute("name", value: charizard.name, context: managedObjectContext)
//Returns [Charizard]
Pokemon.findAllWithAttribute("type", value: fireType, context: managedObjectContext)
//Returns [Charmender, Charmeleon, Charizard]
Pokemon.findAllWithAttribute("type.name", value: fireType.name, context: managedObjectContext)
//Returns [Charmender, Charmeleon, Charizard]
```

### Find all Entities matching a predicate
If you have to search entities matching more than one attribute you have to use a predicate. (Take a look to [PredicateBuilder](https://github.com/michaelarmstrong/SuperRecord/wiki/NSPredicate#predicatebuilder))
```swift 
// Assuming you have previously created 3 pokemon
var predicate = NSPredicate (format: "level == %d", 36)
Pokemon.findAllWithPredicate(predicate, context: managedObjectContext)
//Returns [Charizard]
```