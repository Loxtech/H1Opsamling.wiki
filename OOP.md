## Målpinde
1. Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP konceptet.
2. Eleven har en grundlæggende viden om det valgte programmeringssprog/framework.
<details>
<summary>3. Eleven kan definere og designe egne klasser.</summary>

```csharp
public class Person
    {
        public string Fornavn { get; set; }
        public string Efternavn { get; set; }
        public string Adresse { get; set; }
        public int Tlfnr { get; set; }

        public Person(string fornavn, string efternavn, string adresse, int tlfnr)
        {
            Fornavn = fornavn;
            Efternavn = efternavn;
            Adresse = adresse;
            Tlfnr = tlfnr;
        }
    }
```
</details>

<details>
<summary>4. Eleven kan erklære og instantiere objekter.</summary>

```csharp
Person Abraham = new Person("Abraham", "Lincoln", "Lincoln Monument", 15041865);
```
</details>

<details>
<summary>5. Eleven kan redegøre for typer af collections og kan udpege hensigtmæssigt i forhold til et behov.</summary>

```csharp
        Bil Fiat = new Bil("Fiat", "Punto", 2010, "");
        Bil Alfa = new Bil("Alfa Romeo", "Giulia", 2019, "");

        Bil[] fejlbiler = new Bil[2];
        fejlbiler[0] = Fiat;
        fejlbiler[1] = Alfa;
```
```csharp
 List<Animal> animalList = new List<Animal>()
            {
                new Animal(){ Id=1, Age=5, Color="red", Name="Hansi"},
                new Animal(){ Id=2, Age=15, Color="blue", Name="Bo"},
                new Animal(){ Id=3, Age=25, Color="yellow", Name="Søren"},
                new Animal(){ Id=4, Age=95, Color="red", Name="Søren"},
                new Animal(){ Id=5, Age=1029, Color="green", Name="Jens"},
                new Animal(){ Id=6, Age=720, Color="yellow", Name="Loke"},
                new Animal(){ Id=7, Age=1, Color="yellow", Name="Hansi"},
                new Animal(){ Id=8, Age=329, Color="purple", Name="Shaq"},

            };
```
</details>

6. Eleven kan anvende en given kodestandard for det pågældende sprog.

<details>
<summary>7. Eleven kan håndtere "exception handling".</summary>

```csharp
try 
{
}
catch (Exception e)
{
}
```
</details>

<details>
<summary>8. Eleven kan redegøre for OOP konceptet såsom indkapsling, polymorfi og arv.</summary>

### Indkapsling
Indkapsling er en måde at gemme internal detaljer ved brug af access modifiers såsom Private og Protected
Dette hjælper med sikkerheden og stabiliteten af et system/service.

### Polymorfi
Polymorfi går ud på at lade flere classer bruge den samme metode fra det sted de arver den fra med forskellige udkom.

### Arv
Arv går ud på at en "child" klasse arver metoder og fields fra en anden "parent" klasse
</details>

9. Eleven kan udarbejde en applikation som gør brug af OOP konceptet.

<details>
<summary>10. Eleven kan implementere abstrakte klasser og metoder.</summary>

## Det abstrakte nøgleord bruges til klasser og metoder:

### Abstrakt klasse: 
Er en begrænset klasse, der ikke kan bruges til at oprette objekter (for at få adgang til den skal den nedarves fra en anden klasse).

### Abstrakt metode: 
Kan kun bruges i en abstrakt klasse, og den har ikke en krop. Kroppen er leveret af den "child" klasse (nedarvet fra).
</details>

<details>
<summary>11. Eleven kan skelne mellem override og overload af metoder.</summary>

### Overload
Metode overloading er at skabe flere metoder i en klasse med samme navn men forskellige parameter (int, string, etc.)
Kompileren vil automatisk tage fat i den metode hvor de indtastede parameter matcher

### Override
Metode overriding betyder at have to metoder med samme navn og samme parametre en skal være i "parent" klassen, og en den anden metode skal være i en "child" klasse. Du kan override funktionaliteten af ​​en "parent" for at oprette den samme metode med de samme parametre i en "child" klasse. 
</details>

<details>
<summary>12. Eleven kan skelne mellem valget af "access modifiers"/virkefelter.</summary>

### public
Koden er synlig for alle klasser

### private
Koden er kun synlig i samme klasse

### protected
Koden er kun synlig i samme klasse, eller en klasse der nedarver fra den originale klasse

### internal
Koden er kun synlig i dens egen assembly 

</details>

## Beskrivelse
OOP er en model for programmering der går ud på at organisere strukturen omkring data og objekter i stedet for funktioner og logic
Der er meget fokus på klasser, metoder, indkapsling, polymorfi, arv og abstraktion 

## Opgaver og Eksempler
https://github.com/Loxtech/c-Klasseopgaver   
https://github.com/Loxtech/Tirsdag1605
