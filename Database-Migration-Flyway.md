You can think of Flyway as version control for your database. It lets you evolve your database schema easily and reliably across all your instances.

# Installation 
In ```gradle.build``` add the following dependencies and plugin:
```
plugins {
id 'org.flywaydb.flyway' version '9.22.1'
}

dependencies {
implementation "org.flywaydb:flyway-core:11.0.
implementation 'org.flywaydb:flyway-database-postgresql'
}
```

in ```application.properties``` add:
```
spring.flyway.user=user
spring.flyway.password=password
spring.flyway.locations=classpath:db/migration
spring.flyway.url=jdbc:postgresql://localhost:5432/integrapaydb
```
**make sure you set hibernate tables to none or just delete**

<br>

# Creating a Migration File
in ```resources/db/migration``` you can create the Migration Files

The standard format for a migration file is ```V[number]__[short description].sql```.
Examples:
```
V1__initial_setup.sql
V2_1__add_table_user.sql
V2_2__add_dummy_data_user.sql
```

## Creating a Migration File with Intellij
go to ```View/Tool Window/Persistence```

![PersistenceLocation](https://github.com/user-attachments/assets/08b6f1fe-38c1-484f-a4c7-5f512eb4d3dd)


Now in Persistence, ```right click a model -> New -> Flyway Migration...``` then follow the instructions, I think the default are OK. 

