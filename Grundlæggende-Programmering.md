## Målpinde
<details>
<summary>1. Eleven kan anvende et programmeringssprog til at udarbejde mindre konsolprogrammer, herunder fejlfinde og teste dem.</summary>

![Skærmbillede 2023-06-29 130014](https://github.com/Loxtech/H1Opsamling/assets/119638420/06edf5b6-50ea-40b5-bf22-cc06cbfc3ea5)
</details>

2. Eleven kan vælge en hensigtsmæssig datatype til en opgave.

<details>
<summary>3. Eleven kan oprette og gøre brug af både enkelt- og multidimensionelle arrays.</summary>

### Enkelt
```csharp
Bil Fiat = new Bil("Fiat", "Punto", 2010, "");
Bil Alfa = new Bil("Alfa Romeo", "Giulia", 2019, "");

Bil[] fejlbiler = new Bil[2];
fejlbiler[0] = Fiat;
fejlbiler[1] = Alfa;
```
### Multi
```csharp
string[][] multiArray = new string[3][];
        multiArray[0] = new string[4] {
                   "Niels Olesen",
                   "Flemming Sørensen",
                   "Peter Lindenskov",
                   "Henrik Poulsen" };
        multiArray[1] = new string[16] {
                   "Alexander Thamdrup",
                   "Allan Gawron",
                   "Darab Haqnazar",
                   "Felix Berger",
                   "Jamie El-Dessouky",
                   "Jeppe Pedersen",
                   "Joseph Holland-Hale",
                   "Kamil Kulpa",
                   "Loke Bendtsen",
                   "Mark Larsen",
                   "Niklas Jensen",
                   "Rasmus Hjorth",
                   "Sammy Damiri",
                   "Thomas Holmberg",
                   "Tobias Besser",
                   "Tobias Larsen" };
        multiArray[2] = new string[7]{
                   "Studieteknik",
                   "Grundlæggende Programmering",
                   "Database Programmering",
                   "OOP",
                   "Computerteknologi",
                   "Clientside Programmering",
                   "Netværk"
        };
```
</details>

<details>
<summary>4. Eleven kan erklære og anvende simple metoder.</summary>

### Eksempel 1
```csharp
public static bool FejlTjek(string x)
    {
        if (x == "y" || x == "n")
        {
            return true;
        }
        return false;
    }
```
```csharp
FejlTjek = Udregninger.FejlTjek(x);
```
### Eksempel 2
```csharp
public static bool CriteriaCheck(string criteria)
        {
            if (criteria == "1" 
                || criteria == "2" 
                || criteria == "3" 
                || criteria == "4")
            {
                return true;
            }
            else
                return false;

        }
```
```csharp
 bool criteriaCheck = CustomClasses.CriteriaCheck(answer);
            if (criteriaCheck == true)
            {}
```
</details>

5. Eleven kan diagrammere sit arbejde.

<details>
<summary>6. Eleven kan benytte forskellige kontrolstrukturer.</summary>

```csharp
bool SynTjek = Udregninger.DatoSplit(SidstSynet, Årgang);
                    if (SynTjek == true)
                    {
                        Console.WriteLine("Bilen skal til syn");
                        break;
                    }
                    else
                    {
                        Console.WriteLine("Bilen skal ikke synes");
                        break;
                    }
```
```csharp
switch(svar) 
{
  case x:

    break;
  case y:

    break;
  default:

    break;
}
```
</details>

<details>
<summary>7. Eleven kan erklære og bruge variable samt konstanter.</summary>

</details>

8. Eleven kan redegøre for brugen af kodekommentar.

9. Eleven kan versionsstyre sit arbejde.

10. Eleven kan benytte et debugging-værktøj.

11. Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.


<details>
<summary>12. Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.</summary>

```csharp
 public class Methods
    {

        public int addition(int x, int y)
        {   
            return x + y;
        }
        public double addition(double x, double y)
        {
            return x + y;
        }

        public static void numOrText(int x) 
        {
            
            Console.WriteLine($"{x} is a whole number");
        }
        public static void numOrText(double x)
        {

            Console.WriteLine($"{x} is a decimal number");
        }
        public static void numOrText(string x)
        {
            Console.WriteLine($"{x} is a string");
        }
    }
```
</details>

## Beskrivelse
Grundlæggende programmering gik ud på at stifte kendskab til de basale former for programmering i C#. De basale termer er listet under Teori. Vi sluttet hver uge med en Case opgave som skulle sammensætte store dele af ugens teori i en opgave.

## Uge 1 Teori
### Types (klasse programmering)
1. Class
2. Model klasse
3. Datatyper
4. Modifiers
5. Identifiers
6. _Members_  
a. Constructor  
b. Fields/properties  
c. Konstanter  
d. Metoder  

### GitHub
1. Source control
2. Push, Pull, Commit
3. Branching

### Kode kommentering.
### Debug Vsiual Studio

## Uge 2 Teori
1. Arrays vs. Generic List 
2. Multidemsionel array 
3. Queries af array og lister med loop/conditions

## Opgaver og Eksempler
### Case 1 github
https://github.com/Loxtech/BilSynTjekker
### Case 1 Eksempler
<details>
<summary>Opretter klasse</summary>

```csharp
internal class Bil
{
    public string? mærke;
    public string? model;
    public int årgang;
    public string? sidstSynet;
    public Bil(string? Mærke, string? Model, int Årgang, string? SidstSynet)
    {
        mærke = Mærke;
        model = Model;
        årgang = Årgang;
        sidstSynet = SidstSynet;
    }
}
```
</details>

<details>
<summary>Instanser</summary>

```csharp
Bil Fiat = new Bil("Fiat", "Punto", 2010, "");
Bil Alfa = new Bil("Alfa Romeo", "Giulia", 2019, "");

Bil[] fejlbiler = new Bil[2];
fejlbiler[0] = Fiat;
fejlbiler[1] = Alfa;
```
</details>

<details>
<summary>If sætning</summary>

```csharp
if (årForskel >= 5)
{
    if (datoForskel.Days >= 730)
    {
        return true;
    }
    else
    {
        return false;
    }
}
else
{
    return false;
}
```
</details>

<details>
<summary>Metoder</summary>

```csharp
public static bool TjekTegn(string x)
    {
        try
        {
            string[] datoSplit = x.Split('.');
            string dag = datoSplit[0];
            string måned = datoSplit[1];
            string år = datoSplit[2];
            return true;
        }
        catch (Exception)
        {
            return false;
        }
    }

public static bool FejlTjek(string x)
    {
        if (x == "y" || x == "n")
        {
            return true;
        }
        return false;
    }
```
</details>

<details>
<summary>Bruger Input med fejltjek</summary>

```csharp
Console.WriteLine("Vil du søge igen? [y/n]");
bool FejlTjek;
do
{
    string Igen = Console.ReadLine().ToLower();
    FejlTjek = Udregninger.FejlTjek(Igen);
    if (FejlTjek == false)
    {
        Console.WriteLine("Indput venligst y for Ja eller n for Nej");
    }
    else if (Igen == "y")
    {
        Console.Clear();
    }
    else if (Igen == "n")
    {
        flag = false;
    }
} while (FejlTjek == false);
```
</details>



### Case 2 github
https://github.com/Loxtech/TecSearchApp
### Case 2 Eksempler
<details>
<summary>Metode til tjek af bruger input</summary>

```csharp
public static bool TeacherNameCheck(string teacherName)
        {
            if (teacherName == "niels olesen" 
                || teacherName == "flemming sørensen" 
                || teacherName == "peter lindenskov" 
                || teacherName == "henrik poulsen")
            {
                return true;
            }
            else 
                return false;
        }
```
</details>

<details>
<summary>Enums</summary>

```csharp
public enum Options
    {
        Teacher,
        Student,
        Course
    }

Options a = Options.Teacher;
        Options b = Options.Student;
        Options c = Options.Course;
```
</details>

<details>
<summary>multidimensionelt array</summary>

```csharp
string[][] multiArray = new string[3][];
        multiArray[0] = new string[4] {
                   "Niels Olesen",
                   "Flemming Sørensen",
                   "Peter Lindenskov",
                   "Henrik Poulsen" };
        multiArray[1] = new string[16] {
                   "Alexander Thamdrup",
                   "Allan Gawron",
                   "Darab Haqnazar",
                   "Felix Berger",
                   "Jamie El-Dessouky",
                   "Jeppe Pedersen",
                   "Joseph Holland-Hale",
                   "Kamil Kulpa",
                   "Loke Bendtsen",
                   "Mark Larsen",
                   "Niklas Jensen",
                   "Rasmus Hjorth",
                   "Sammy Damiri",
                   "Thomas Holmberg",
                   "Tobias Besser",
                   "Tobias Larsen" };
        multiArray[2] = new string[7]{
                   "Studieteknik",
                   "Grundlæggende Programmering",
                   "Database Programmering",
                   "OOP",
                   "Computerteknologi",
                   "Clientside Programmering",
                   "Netværk"
        };
```
</details>

## Grunddefination for klasse, konstructor og klasse
<details>
<summary> Instantiering af klasse</summary>

```csharp
// Namespace:
// Namespace keyword et brugt til at deklare et scope der indeholder et set af relaterede objekter.
// [namespace keyword] [namespace navn]
namespace ConsoleApp1
{
    // Class: 
    // [Access modifier] [type] [klasse navn]
    public class Program
    {

        // "Main" metode:
        // [[Static]] [retur-type] [metode navn] [(argumenter)]
        static void Main(string[] args)
        {
            // Brugerinputsværdi:
            // [type] [variable-navn] [=] [klasse.metode()]
            string input = Console.ReadLine();

            // Instansering af class:
            // [type] [variable-navn] [=] [[new]] [type(parameter)]
            Navn navn = new Navn(input);

            // Udskrivning til konsol:
            // [klasse.metode(variable-navn.metode())]
            Console.WriteLine(navn.InputCounter());

            // Brugerinputsværdi:
            // [type] [variable-navn] [=] [klasse.metode()]
            string navnMedTal = Console.ReadLine();

            // Udskrivning til konsol:
            // [klasse.metode(klasse.metode(parameter))]
            Console.WriteLine(Navn.LetterOnlyCounter(navnMedTal)); 

        }
    }
}
```
</details>

<details>
<summary> Oprettelse af klasse</summary>

```csharp
// Class:
// [Access modifier] [type] og [klasse navn]
public class Navn
{
    // Field:
    // [Access modifer] [type] og [field navn].
    private string _input;

    // Constructor:
    // [Access modifier] [constructor navn] [(type og parameter navn)]
    public Navn(string input)
    {
        // Field input:
        // [Field navn] [parameter navn]
        _input = input;
    }

    // Metode:
    // [Access modifier] [retur-type] [metode-navn] [()]
    public int InputCounter()
    {
        // Returværdi:
        // [return] [returværdi].[field]
        return _input.Length;
    }

    // Metode:
    // [Access modifier] [[static]] [retur-type] [metode navn] [(input type og inputparameter-navn)]
    public static int LetterOnlyCounter(string input)
    {
        // Returværdi
        // [return] [inputparameter-navn].[metode-navn(struct.metode)]
        return input.Count(Char.IsLetter);
    }

}
```
</details>