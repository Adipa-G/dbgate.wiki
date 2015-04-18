# News #
09-Sep-2012 :
Configuration can be overridden in entity level for dirty checks, verify before write and column update options. Also it's possible to globally configure fetching strategy for individual relationships.

02-Sep-2012 :
No longer required to have separate column for each related items (e.g. currently if class A has reference to B, then A has to have both private int bId; and private B b fields in class A.)

31-Aug-2012 :
Now it's possible to use dbgate with multiple databases at the same time.

26-Aug-2012 :
eying for future `java.sql.Connection` usage in data access is replaced with new `ITransaction`, this will prove to be invaluable when it comes to improving performance (as my friend Johannes mentioned) via batching this will come in handy.
Those who are using the library have to brace for some changes in their code base once they start to use the new release. I know it's a pain but its for the future good :).

25-Aug-2012 :
Added the Ability to define relationship with base class and enable to related classes instead  of defining individual relationships for sub classes

12-Aug-2012 : dbgate 2.0.0 is released.

# Introduction #
In short dbgate is an object relational mapping framework. What it differs from other ORM frameworks is that it gives the complete control over how the persistence/retrieval takes place at entity level. This is achieved by means of overriding/implementing methods provided in the base entity classes.

Also it can be configured to be smart, where it can handle core functions of a modern ORM like data integrity checks/change tracking.

## Features ##
  1. Core relationships (One to One, One to Many, Inheritance)
  1. Change tracking
  1. Data verification on persisting
  1. Lazy loading
  1. Data migration
  1. Strong query language
  1. parallel operation with multiple databases
  1. easily used with legacy databases

## Using the library ##
Run time following dependencies are needed
  1. cglib-nodep-2.2.2

# Quick Start #
## Define Entities ##
There are 3 ways to define entities
  1. Use annotations
  1. Extending an abstract class
  1. Registering entities manually
However for ease of understanding here only the annotations based approach would be used.All the entities has to be implemented the interface `IEntity`. The class `DefaultEntity` is designed to used as super class for any entity.
```
   @TableInfo(tableName = "simple_entity")
   public class SimpleEntity  extends DefaultEntity
   {
       @ColumnInfo(columnType = ColumnType.INTEGER,key = true)
       private int id;
       @ColumnInfo(columnType = ColumnType.VARCHAR)
       private String name;

       public SimpleEntity()
       {
       }

       public int getId()
       {
           return id;
       }

       public void setId(int id)
       {
           this.id = id;
       }

       public String getName()
       {
           return name;
       }

       public void setName(String name)
       {
           this.name = name;
       }
   }
```
Above class is a entity definition for a class with only 2 columns, first is named id and is a key, latter is a varchar column. Annotation `@TableInfo` is used to define the name of the table the class supposed to be mapped. `@ColumnInfo` is used to define the table column which the field is supposed to mapped.

## Persisting ##
Persisting is straightforward
```
SimpleEntity entity = new SimpleEntity();
//set values to the entity
entity.persist(tx);  //tx is dbgate.ITransaction which created using dbgate.ITransactionFactory 
```

## Retrieving ##
To retrieve an entity from the database without using dbgate queries, there must be a resultset pointing to the record to fetch.
```
SimpleEntity entity = new SimpleEntity();
//set values to the entity
entity.retrieve(rs,tx);  //use the java.sql.ResultSet to the record and tx is dbgate.ITransaction which created using dbgate.ITransactionFactory
```

## Data Migration ##
Data migration pretty easy
```
Collection<Class> entityTypes = new ArrayList<Class>();
entityTypes.add(SimpleEntity.class);
DbGate.getSharedInstance().patchDataBase(tx,entityTypes,false); //if the last parameter is true it would drop all the existing tables
```

## Strong queries ##
Strong queries have support for many complex scenarios like sub queries, unions and group conditions. However for simplicity only a basic example is listed below
```
ISelectionQuery query = new SelectionQuery()
                .from(QueryFrom.type(SimpleEntity.class))
                .select(QuerySelection.type(SimpleEntity.class));
Collection entities = query.toList(tx);
```

More examples can be found in the wiki. Also there is a sample project using the library available in the sources named ermanagementtestapp.

# Setting up for development #
If you are interested in contributing please drop an email

Fastest way to setup the system is to
  1. checkout the project,
  1. generate the ant build from the IDE
  1. run the build.xml script

## Checking out sources ##
Sources can be checked out anonymously over HTTP.
svn checkout http://dbgate.googlecode.com/svn/trunk/ dbgate-read-only

## Compile From Sources ##
The editor used is Intellij IDEA Community Edition. An ant script is included to run the unit tests. Compilation ant script needed to be re-generated from the editor to run the build. Required libraries are included in the lib folder.

## Things to be done ##
  1. Basic performance tests
  1. Support for batching
  1. Fluent interface for manual entity registration
  1. Ability to switch between fields/methods to set values to objects (instead of calling  setter, setting value directly to the field)
  1. Get rid of requirement of super class (support for POJO entities)
  1. Ability to add events
  1. Ability to use a discriminator column to determine the sub class type when loading entities form different tables
  1. Conventions to automatically configure the mappings
  1. Add support for more data types such as clob/blob
  1. Library currently supports limited no of database types at sql generation level (specially queries for db meta data), so that part need to be expanded for more databases.