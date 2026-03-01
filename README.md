# Leveling: JPA / Hibernate

This repository contains leveling studies on Object-Relational Mapping (ORM) for Java systems.

## Overview
The project addresses the historical difficulty of communication between object-oriented programming and relational databases. According to Martin Fowler, the effort of manually transporting data between tables and objects can consume approximately 30% of a system's development.

## Concepts and Components
* **JPA (Java Persistence API)**: The standard Java platform specification (javax.persistence package) for object-relational mapping and data persistence.
* **Hibernate**: An implementation of the API required for the JPA specification to be functional within the project.
* **EntityManagerFactory**: An object used to instantiate EntityManager objects, typically maintained as a single instance for the entire application.
* **EntityManager**: Encapsulates a database connection and performs data access operations (insertion, removal, deletion, update) on monitored entities.
* **Object-Relational Mapping**: The use of annotations such as @Entity, @Id, and @GeneratedValue to link Java classes to SQL tables.
* **Persistence and Cache**: Management of the persistence context, identity map (cache of loaded objects), and lazy loading.

## Configuration Structure
The project configuration was structured via Maven through the following steps:
1. **Local Environment**: Use of Xampp to manage Apache and MySQL services.
2. **Dependencies**: Inclusion of hibernate-core, hibernate-entitymanager, and the mysql-connector-java driver in the pom.xml file.
3. **Persistence.xml**: File located in src/main/resources/META-INF/ containing JDBC connection properties, the database dialect, and the schema generation strategy.


#
<br></br>
<div align="Center">

### Potuguês

</div>

<br></br>


# Nivelamento: JPA / Hibernate
Este repositório contém os estudos de nivelamento sobre mapeamento objeto-relacional (ORM) para sistemas Java.

## Visão Geral
O projeto aborda a solução para a dificuldade histórica de comunicação entre a orientação a objetos e bancos de dados relacionais. Segundo Martin Fowler, o esforço de transporte manual de dados entre tabelas e objetos pode consumir cerca de 30% do desenvolvimento de um sistema.



## Conceitos e Componentes
* **JPA (Java Persistence API)**: Especificação padrão do Java para mapeamento objeto-relacional e persistência de dados, localizada no pacote `javax.persistence`.
* **Hibernate**: Implementação da API necessária para que a especificação JPA seja funcional no projeto.
* **EntityManagerFactory**: Objeto utilizado para instanciar o `EntityManager`, mantendo tipicamente uma instância única para toda a aplicação.
* **EntityManager**: Encapsula uma conexão com o banco e executa operações de acesso a dados (inserção, remoção, deleção, atualização) em entidades monitoradas.
* **Mapeamento Objeto-Relacional**: Uso de anotações como `@Entity`, `@Id` e `@GeneratedValue` para vincular classes Java a tabelas SQL.
* **Persistência e Cache**: Gerenciamento do contexto de persistência, mapa de identidade (cache de objetos) e carregamento tardio (*lazy loading*).

## Estrutura de Configuração
A configuração do projeto foi estruturada via Maven através das seguintes etapas:
1. **Ambiente Local**: Utilização do **Xampp** para gerenciar os serviços do Apache e MySQL.
2. **Dependências**: Inclusão do `hibernate-core`, `hibernate-entitymanager` e o driver `mysql-connector-java` no arquivo `pom.xml`.
3. **Persistence.xml**: Arquivo localizado em `src/main/resources/META-INF/` contendo as propriedades de conexão JDBC, o dialeto do banco de dados e a estratégia de geração do esquema.

---
### Este projeto foi desenvolvido por [Júlio Elias de Sousa Rocha](https://github.com/Juliowk).