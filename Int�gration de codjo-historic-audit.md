## Installation

Cette page décrit comment installer et configurer la librairie d'export dans votre application.

### Configuration datagen
Inclusion de la définition ```datagen``` du module dans le ```pom.xml``` du projet
```xml
<build>
  <plugins>
    <plugin>
      <groupId>net.codjo.maven.mojo</groupId>
      <artifactId>maven-datagen-plugin</artifactId>
      <configuration>
        <includes>
          <include>
            <groupId>net.codjo.historic-audit</groupId>
            <artifactId>codjo-historic-audit-server</artifactId>
            <classifier>datagen</classifier>
        </includes>
        ...
      </configuration>
    </plugin>
  </plugins>
</build>
```

### Configuration SQL
Il ne faut pas oublier de mettre les grants sur les tables de configuration : 
{noformat}
grant select, insert, delete, update, references on AP_DATA_AUDIT to ...
{noformat}

### Configuration client
Déclaration de la dépendance dans le ```pom.xml``` du projet
```xml
<dependency>
  <groupId>net.codjo.historic-audit</groupId>
  <artifactId>codjo-historic-audit-gui</artifactId>
</dependency>
```

Et utiliser l'écran liste et détail de la table des logs (AP_DATA_AUDIT).
