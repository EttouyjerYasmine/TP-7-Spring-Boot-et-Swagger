# TP Spring Boot – Gestion des étudiants

## Résumé pédagogique
Ce TP guide pas à pas la création d’une application Spring Boot complète permettant de gérer des étudiants. Les principales étapes incluent :

1. Génération du projet : Création d’un projet Maven Spring Boot avec les dépendances nécessaires (Spring Web, Spring Data JPA, MySQL, Lombok, Spring Boot Test, Swagger).
2. Configuration MySQL : Paramétrage de la connexion à la base de données studentdb dans application.properties.
3. Développement de la couche modèle, service, et contrôleur :
   - Modèle : Entité Student avec ses attributs et annotations JPA.
   - Service : Logique métier pour gérer les étudiants.
   - Contrôleur : Points d’API REST pour créer, supprimer, lister et compter les étudiants.
4. Tests unitaires : Vérification du fonctionnement du contrôleur avec JUnit 5 et Mockito, indépendamment de la base de données.
5. Documentation automatique : Intégration de Swagger/OpenAPI pour visualiser et tester les endpoints via une interface web.

## Prérequis
- Java 21
- Maven 3.9+
- MySQL 8+
- IDE (IntelliJ IDEA, Eclipse, VS Code, etc.)

## Installation et exécution
1. Cloner le projet :
   git clone <lien-du-repo>
   cd student-management
2. Configurer la base de données MySQL :
   CREATE DATABASE studentdb;
3. Modifier src/main/resources/application.properties avec vos identifiants MySQL :
   spring.datasource.url=jdbc:mysql://localhost:3306/studentdb?serverTimezone=UTC
   spring.datasource.username=root
   spring.datasource.password=
   spring.jpa.hibernate.ddl-auto=update
4. Compiler et lancer l’application :
   mvn clean install
   mvn spring-boot:run
5. Accéder à Swagger UI pour tester les endpoints :
   http://localhost:8080/swagger-ui.html

## Structure du projet
student-management/
├─ src/main/java/com/example/demo/
│  ├─ controllers/   # Contrôleurs REST
│  ├─ entities/      # Entités JPA
│  ├─ services/      # Services métiers
├─ src/main/resources/
│  ├─ application.properties  # Configuration DB
├─ src/test/java/   # Tests unitaires
└─ pom.xml          # Dépendances Maven


## Execution du travail
-![1](https://github.com/user-attachments/assets/69e31bce-f97f-4824-86c6-874eafaa9c08)
-![2](https://github.com/user-attachments/assets/ef17f405-a678-4486-9864-d3eb759a98e4)
-![3](https://github.com/user-attachments/assets/e3f66b2c-d4ef-462d-a6be-932fb52e5221)
-![4](https://github.com/user-attachments/assets/adb0983e-177c-4695-89f5-d88819887775)
-![5](https://github.com/user-attachments/assets/d4a0a2f8-9b99-4d47-838e-f8224ec2f005)
-![6](https://github.com/user-attachments/assets/76be4c92-6bb0-452f-be64-c50b16aae767)
-![7](https://github.com/user-attachments/assets/5b9ff72f-c16c-47cb-9dc4-7d876f700b50)
-![8](https://github.com/user-attachments/assets/a76d2178-ff4d-4da6-9043-d6583be5e412)

## Auteur
- Yasmine Ettouyjer
