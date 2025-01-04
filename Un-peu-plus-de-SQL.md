## Principaux Composants de SQL

### 1. DDL (Data Definition Language)

Les commandes DDL sont utilisées pour définir et gérer la structure de la base de données.

- **CREATE :** Crée une nouvelle table ou une base de données.
  ```sql
  CREATE TABLE Employees (
      ID INT PRIMARY KEY,
      Name VARCHAR(100),
      Age INT,
      Department VARCHAR(50)
  );
  

- **ALTER :** Modifie la structure d'une table existante.
  ```sql
  ALTER TABLE Employees ADD COLUMN Salary DECIMAL(10, 2);
  

- **DROP :** Supprime une table ou une base de données.
  ```sql
  DROP TABLE Employees;
  

### 2. DML (Data Manipulation Language)

Les commandes DML sont utilisées pour manipuler les données dans la base de données.

- **INSERT :** Insère de nouvelles données dans une table.
  ```sql
  INSERT INTO Employees (ID, Name, Age, Department) VALUES (1, 'John Doe', 30, 'IT');
  

- **UPDATE :** Met à jour les données existantes dans une table.
  ```sql
  UPDATE Employees SET Age = 31 WHERE ID = 1;
  

- **DELETE :** Supprime des données d'une table.
  ```sql
  DELETE FROM Employees WHERE ID = 1;
  

### 3. DQL (Data Query Language)

Les commandes DQL sont utilisées pour interroger les données dans la base de données.

- **SELECT :** Récupère des données d'une ou plusieurs tables.
  ```sql
  SELECT * FROM Employees WHERE Department = 'IT';
  

### 4. DCL (Data Control Language)

Les commandes DCL sont utilisées pour contrôler l'accès aux données dans la base de données.

- **GRANT :** Accorde des privilèges à un utilisateur.
  ```sql
  GRANT SELECT, INSERT ON Employees TO user1;
  

- **REVOKE :** Révoque des privilèges d'un utilisateur.
  ```sql
  REVOKE SELECT, INSERT ON Employees FROM user1;
  ```sql