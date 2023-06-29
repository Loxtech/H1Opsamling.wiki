## Målpinde
<details>
<summary>1. Eleven kan anvende SELECT til at foretage forespørgsler op imod en tabel, herunder sortering, gruppering, filtrering, aggregering, funktioner.</summary>

```sql
--- Query for hvor mange elever der er tilmeldt fag
SELECT E.CourseID AS 'Course', COUNT(*) AS 'Antal Elever' FROM Enrollment AS E
JOIN Course AS C ON E.CourseID = C.CourseID 
GROUP BY E.CourseID ORDER BY COUNT(*);
```
</details>

<details>
<summary>2. Eleven kan anvende INSERT, UPDATE, DELETE til at foretage manipulationer af en tabel.</summary>

```sql
--- Indsætter værdier i "course" table
INSERT INTO Course (CourseName, CourseTeacher)
VALUES          ('Grundlæggende programmering', 1),
		('Database programmering', 1),
		('Studieteknik', 1),
		('Clientside programmering', 2);
```
</details>

<details>
<summary>3. Eleven kan oprette, redigere og slette tabeller samt dokumentere vha. E/R-diagram.</summary>

```sql
--- Opretter table "course"
CREATE TABLE Course (
	CourseID int IDENTITY(1,1) PRIMARY KEY,
	CourseName nvarchar(50) NOT NULL,
	CourseTeacher int FOREIGN KEY REFERENCES Teacher(TeacherID)
```
![Diagram](https://github.com/Loxtech/H1Opsamling/assets/119638420/715c8194-763f-474f-bc5f-72eb4749b69e)

</details>

<details>
<summary>
4. Eleven kan anvende relationstyperne 1:mange, mange:mange og 1:1 med tilhørende nøgler.</summary>

```sql
--- Opretter en tabel med flere slags relationer
CREATE TABLE Enrollment (
TildmeldingID int IDENTITY(1,1) PRIMARY KEY,
StudentID int FOREIGN KEY REFERENCES Student(StudentID),
CourseID int FOREIGN KEY REFERENCES Course(CourseID),
```
</details>

<details>
<summary>5. Eleven kan implementere konsistenskrav, referenceintegritet, relationer og forskellige constraints.</summary>

```sql
--- Opretter table med forskellige constraints, så som primary/foreign key, NOT NULL og referencer
CREATE TABLE Course (
	CourseID int IDENTITY(1,1) PRIMARY KEY,
	CourseName nvarchar(50) NOT NULL,
	CourseTeacher int FOREIGN KEY REFERENCES Teacher(TeacherID)
```
</details>

<details>
<summary>6. Eleven kan anvende JOIN og SUBQUERIES til at foretage forespørgsler fra flere tabeller.</summary>

```sql
--- Querys for at udskrive elever for valgte fag, bruger flere tabeller
	SELECT
	CONCAT(S.FirstName, ' ', S.Lastname) AS 'Elever Tilmeldt til Grundlæggende programmering'
FROM Enrollment AS E
	JOIN Student AS S ON E.StudentID = S.StudentID 
	JOIN Course AS C ON E.CourseID = C.CourseID AND C.CourseName = 'Grundlæggende programmering'
	ORDER BY S.StudentID ASC
```
</details>

<details>
<summary>7. Eleven kan oprette og slette en database.</summary>

```sql
--- Tjekker om en database med navnet TEC allerede eksister, hvis den gør bliver den slettet
use master;
if DB_ID ('TEC') is not null
BEGIN
drop database [TEC];
END;

--- Laver databasen med navnet TEC
create database [TEC];
go
use [TEC];
```
</details>

<details>
<summary>8. Eleven kan oprette Views og begrunde sikkerhedsaspektet.</summary>

```sql
CREATE VIEW teachernames AS
SELECT teacherFirstName, teacherLastName, 
FROM teachers
WHERE status='TN';
```
### Brugbarhed og Sikkerhed
Views kan simplificere outputtet til en end-user og dermed formindske chancen for at de bliver forvirret.  
Udover det er views også med til en slags sikkerhed da de forhindre brugere i at se at info fra et table.
</details>

## Beskrivelse
Database programmering gik ud på at stifte kendskab med SQL (MSSQL).  
Vi skulle oprette databaser og tabeller, samt at kunne udfylde dem med data.  
Udover dette skulle vi også kunne bruger queries til at lave forespørgsler fra tabellerne
## Opgaver og Eksempler
[Case opgaverformulering](https://github.com/Loxtech/H1Opsamling/files/11891015/Case.pdf)

<details>
<summary>SQL Case</summary>

```sql
use master;
if DB_ID ('TEC') is not null
BEGIN
drop database [TEC];
END;

-- Laver databasen med navnet TEC
create database [TEC];
go
use [TEC];

--- Opretter server login for bruger: Niels med password 'Niels1'.  
CREATE LOGIN Niels   
    WITH PASSWORD = 'Niels1';  

--- Opretter database login for bruger: Niels.  
CREATE USER Niels FOR LOGIN Niels;  
ALTER SERVER ROLE sysadmin ADD MEMBER Niels;
ALTER ROLE db_owner ADD MEMBER Niels;

--- Opretter server login for bruger: Henrik med password 'Henrik1'.  
CREATE LOGIN Henrik   
    WITH PASSWORD = 'Henrik1';  

--- Opretter database login for bruger: Henrik.  
CREATE USER Henrik FOR LOGIN Henrik;  
ALTER ROLE db_datareader ADD MEMBER Henrik;

--- We Create the Teacher table and insert the values
CREATE TABLE Teacher (
	TeacherID int IDENTITY(1,1) PRIMARY KEY,
	TeacherFirstName nvarchar(50) NOT NULL,
	TeacherLastName nvarchar(50) NOT NULL
);
INSERT INTO Teacher (TeacherFirstName, TeacherLastName)
VALUES ('Niels', 'Olesen'),
		('Peter', 'Suni');

--- We create the Course table and insert the values
CREATE TABLE Course (
	CourseID int IDENTITY(1,1) PRIMARY KEY,
	CourseName nvarchar(50) NOT NULL,
	CourseTeacher int FOREIGN KEY REFERENCES Teacher(TeacherID)
);
INSERT INTO Course (CourseName, CourseTeacher)
VALUES ('Grundlæggende programmering', 1),
		('Database programmering', 1),
		('Studieteknik', 1),
		('Clientside programmering', 2);

--- We create the Student table and insert the values
CREATE TABLE Student (
	StudentID int IDENTITY(1,1) PRIMARY KEY,
	FirstName nvarchar(50) NOT NULL,
	LastName nvarchar(50),
);
INSERT INTO Student (FirstName,LastName)
VALUES ('Martin', 'Jensen'),
		('Patrik', 'Nielsen'),
		('Susanne', 'Hansen'),
		('Thomas', 'Olsen');

--- We create the Tilmelding table and insert the values
CREATE TABLE Enrollment (
TildmeldingID int IDENTITY(1,1) PRIMARY KEY,
StudentID int FOREIGN KEY REFERENCES Student(StudentID),
CourseID int FOREIGN KEY REFERENCES Course(CourseID),
);
INSERT INTO Enrollment (StudentID, CourseID)
VALUES (1,1),
(1,2),
(1,3),
(2,1),
(2,2),
(2,3),
(3,1),
(3,2),
(3,3),
(4,2)

--- Query for hvor mange elever der er tilmeldt fag
SELECT E.CourseID AS 'Course', COUNT(*) AS 'Antal Elever' FROM Enrollment AS E
JOIN Course AS C ON E.CourseID = C.CourseID 
GROUP BY E.CourseID ORDER BY COUNT(*);

--- Query for at tjekke hvor mange fag en lære er tilmeldt
SELECT C.CourseTeacher AS 'Teacher', COUNT(*) AS 'Antal Fag' FROM Course AS C
JOIN Teacher AS T ON C.CourseTeacher = T.TeacherID 
GROUP BY C.CourseTeacher ORDER BY COUNT(*);

--- Querys for at udskrive elever for valgte fag
	SELECT
	CONCAT(S.FirstName, ' ', S.Lastname) AS 'Elever Tilmeldt til Grundlæggende programmering'
FROM Enrollment AS E
	JOIN Student AS S ON E.StudentID = S.StudentID 
	JOIN Course AS C ON E.CourseID = C.CourseID AND C.CourseName = 'Grundlæggende programmering'
	ORDER BY S.StudentID ASC

	SELECT
	CONCAT(S.FirstName, ' ', S.Lastname) AS 'Elever Tilmeldt til Database Programmering'
FROM Enrollment AS E
	JOIN Student AS S ON E.StudentID = S.StudentID 
	JOIN Course AS C ON E.CourseID = C.CourseID AND C.CourseName = 'Database Programmering'
	ORDER BY S.StudentID ASC

	SELECT
	CONCAT(S.FirstName, ' ', S.Lastname) AS 'Elever Tilmeldt til Studieteknik'
FROM Enrollment AS E
	JOIN Student AS S ON E.StudentID = S.StudentID 
	JOIN Course AS C ON E.CourseID = C.CourseID AND C.CourseName = 'Studieteknik'
	ORDER BY S.StudentID ASC

	SELECT
	CONCAT(S.FirstName, ' ', S.Lastname) AS 'Elever Tilmeldt til Clientside programmering'
FROM Enrollment AS E
	JOIN Student AS S ON E.StudentID = S.StudentID 
	JOIN Course AS C ON E.CourseID = C.CourseID AND C.CourseName = 'Clientside programmering'
	ORDER BY S.StudentID ASC
```
</details>

<details>
<summary>Diagram for Case</summary>

![Diagram](https://github.com/Loxtech/H1Opsamling/assets/119638420/79e6c08e-4bf6-4619-8ee5-13cb8a716eaa)
</details>