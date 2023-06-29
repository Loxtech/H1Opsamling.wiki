## Målpinde
<details>
<summary>2. Lærlingen kan forklare Client-Server modellen, herunder HTTP-protokollen.</summary>

<details>
<summary>Client-Server modellen</summary>

### Client-server modellen
Når en bruger f.eks. går ind på en hjemmeside bliver der sendt en request fra en webpage til serveren som hjemmeside får sine informationer herfra sendes et response tilbage som lade siden loade på brugerens computer.
Det handler altså om at opdele arbejdsbyrden mellem service udbyderne(servers) og klienten(webpage).
![Client-server-model svg](https://github.com/Loxtech/H1Opsamling/assets/119638420/92218052-ddc9-4eec-9c94-68d1f00b7ff3)
</details>

<details>
<summary>HTTP-Protokollen</summary>

### HTTP-Protokollen
Hyper Text Transfer Protocol er en protokol som er til for at hente ressourcer så som html og css dokumenter til at loade hjemmesider. Det er en application lager protokol som er sendt over TCP og kan derfor ikke kun hente HTTP dokumenter men også ting så som scripts, videoer osv.
![fetching_a_page](https://github.com/Loxtech/H1Opsamling/assets/119638420/c11e6729-06d4-4b1f-94df-163b536bfcc2)
</details>

</details>

<details>
<summary>3. Lærlingen kan anvende grundlæggende HTML struktur og semantik.</summary>

```html
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./css/style.css">
</head>
```
```html
<div class="left">
                <h1>
                    The band - Live
                </h1><br>
                <div class="text">
                    <p>
                        Musik skal opleves, og allerhelst live. Vi er booket til at spille koncerter en række steder
                        rundt omkring i Danmark i den kommende tid. Vi planlægger en skandinavisk turné i foråret 2019.
                        Vi offentliggør løbende datoerne i løbet af efteråret. Følg med her på hjemmesiden eller på
                        vores facebook-side.
                    </p><br>
                    <h3>Bookede koncerter</h3>
                    <p>
                        Roskilde hallerne - 26 september 2018 <br>
                        Kolding Musikhus - 4 oktober 2018 <br>
                        Aalborg Koncertus - 23 oktober 2018 <br>
                        Tobakken, Esberg - 12 november 2018 <br>
                        Ringsted Kongrescenter - 27 november 2018 <br>
                        Tømmerup Hallem, Kalundborg - 12 december 2018
                    </p><br>

                </div>

            </div>
```
</details>

<details>
<summary>4. Lærlingen kan anvende lister, links, billeder samt tabeller.</summary>

```html
<header class="page-head">
            <a href="./index.html">
                <img class="logo" src="./img/the_band_logo_header.png">
            </a>
            <nav class="nav-bar">
                <a href="./medlemmer.html" class="nav-item">Medlemmer</a>
                <a href="./live.html" class="nav-item">Live</a>
                <a href="./merchandise.html" class="nav-item">Merchandise</a>
                <a href="./info.html" class="nav-item">Info</a>
            </nav>
        </header>
```
</details>

<details>
<summary>5. Lærlingen kan anvende HTML formularer.</summary>

```html
<form action="" method="get">
                    <table class="formtable" border="0">
                      <tr>
                        <td><label for="Navn">Fulde navn:</label></td>
                        <td><input required type="text" name="Navn" id="Navn" placeholder="Ex. Jones Johnson..."></td>
                      </tr>
                      <tr>
                        <td><label for="Email">Email:</label></td>
                        <td><input required type="email" name="Email" id="Email" placeholder="Ex. example@mail.com..."></td>
                      </tr>
                      <tr>
                        <td><label for="Question">Spørgsmål:</label></td>
                        <td><textarea style="resize: none;" required name="Question" id="Question"
                            placeholder="What is your question?..." cols="30" rows="10"></textarea></td>
                      </tr>
                      <tr>
                        <td class="submit"><button type="submit">Send</button></td>
                        <td class="cancel"><button type="reset" >Cancel</button></td>
                      </tr>
                    </table>
                  </form>
```

</details>

<details>
<summary>6. Lærlingen kan anvende CSS selectors.</summary>

```css
.wrapper{
    min-height: 100vh;
    max-width: 1200px;
    margin: auto;
    background-color: white;
    display: flex;
    flex-direction: column;
}
.page-head{
    height: 220px;
    background-image: url(../img/banner.jpg);
    background-size: cover;
    position: sticky;
    top: 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 0 40px 0;
}
```
</details>

## Beskrivelse
Clientside Programmering handlede om at lave en hjemmeside ved hjælp af både html og css til styling

## Opgaver og Eksempler
[Afsluttende Opgave](https://github.com/Loxtech/H1Opsamling/files/11892868/theBandAfsluttendeOpg.pdf)
## css
<details>
<summary>style</summary>

```css
*{ margin: 0; padding: 0; box-sizing: border-box; }

body{
    background-color: #444;
}

.wrapper{
    min-height: 100vh;
    max-width: 1200px;
    margin: auto;
    background-color: white;
    display: flex;
    flex-direction: column;
}
.page-head{
    height: 220px;
    background-image: url(../img/banner.jpg);
    background-size: cover;
    position: sticky;
    top: 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 0 40px 0;
}
.logo{
    width: 90%;
    height: auto;
    padding: 0px 0px 20px 40px;
}
.nav-bar{
    margin: 210px 0 0 0;
    width: 40%;
    height: 30px;
    display: flex;
    justify-content: space-evenly;
    font-weight: bold;
}

.nav-item{
    margin-top: 5px;
    color: black;
    text-decoration: none;
    font-family: 'Times New Roman', Times, serif;
}

.nav-item:hover{
    text-decoration: underline;
    color: blue;
}
.main-content{
    flex: 1;
    display: flex;
    flex-direction: row;
}
.left{
    flex: 40;
    margin: 40px 20px 40px 40px;
    display: flex;
    flex-direction: column;
    align-items: center;
}
.right{
    flex: 60;
    margin: 40px 0 40px 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    
}
.page-foot{
    background-image: url(../img/banner_footer.jpg);
    background-size: cover;
    height: 80px;
    display: flex;
    align-items: center;
    justify-content: space-evenly;
    position: sticky;
    bottom: 0;
}
.booking{
    flex: 1;
    width: 200px;
    height: 40px;
    font-weight: bolder;
    font-size: xx-large;
    margin: 0 0 0 40px;
}

.nav-bar-foot{
    flex: 1;
    width: 200px;
    height: 40px;
    display: flex;
    justify-content: center;
    margin: 0 0 0 160px;
}
.nav-item-foot{
    margin-left: 20px;
}

.right img{
    max-width: auto;
    max-height: 545px;
}

h1{
    align-self: start;
}

.grid-box{
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr 1fr;
    gap: 20px;
}

.grid-item{
    display: flex;
    align-items: center;
    justify-content: center;
    
}
.right .grid-box img{
    max-width: auto;
    max-height: 260px;
}

.formtable td {
    vertical-align: top;
}

.formtable .submit, .cancel{
text-align: right;
}
```
</details>

## html
<details>
<summary>index</summary>

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./css/style.css">
</head>

<body>
    <div class="wrapper">

        <header class="page-head">
            <a href="./index.html">
                <img class="logo" src="./img/the_band_logo_header.png">
            </a>
            <nav class="nav-bar">
                <a href="./medlemmer.html" class="nav-item">Medlemmer</a>
                <a href="./live.html" class="nav-item">Live</a>
                <a href="./merchandise.html" class="nav-item">Merchandise</a>
                <a href="./info.html" class="nav-item">Info</a>
            </nav>
        </header>

        <div class="main-content">
            <div class="left">
                <h1>
                    The Band spiller op
                </h1><br>
                <div class="text">
                    <p>
                        The Band er et rock band med base i det århusianske musik-miljø som spiller koncerter i hele
                        skandinavien.
                    </p><br>
                    <p>
                        The Band blev etableret i 2007 som ungdomsband i Århus. Vi har udgivet to full-length albums og
                        5
                        ep'er. Vi udgav vores første album i 2013. I 2015 fulgte album nummer to. Det er vores ambition
                        at
                        udgive en ep hvert halve år.
                    </p><br>
                    <p>
                        Vores seneste ep udkom i starten af 2018. Vi elsker at spille live og vi glæder os til at se jer
                        til
                        en af efterårets koncerter.
                    </p>
                </div>

            </div>
            <div class="right">
                <img src="./img/theband.jpg" alt="">
            </div>
        </div>

        <footer class="page-foot">
            <div class="booking">Booking: +45 2143 6587</div>
            <nav class="nav-bar-foot">
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/the_band_logo_footer.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/vimeo-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/facebook-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/instagram-logo-icon.png">
                </a>
            </nav>
        </footer>
    </div>


    </footer>
    </div>
</body>

</html>
```

</details>

<details>
<summary>live</summary>

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./css/style.css">
</head>

<body>
    <div class="wrapper">

        <header class="page-head">
            <a href="./index.html">
                <img class="logo" src="./img/the_band_logo_header.png">
            </a>
            <nav class="nav-bar">
                <a href="./medlemmer.html" class="nav-item">Medlemmer</a>
                <a href="./live.html" class="nav-item">Live</a>
                <a href="./merchandise.html" class="nav-item">Merchandise</a>
                <a href="./info.html" class="nav-item">Info</a>
            </nav>
        </header>

        <div class="main-content">
            <div class="left">
                <h1>
                    The band - Live
                </h1><br>
                <div class="text">
                    <p>
                        Musik skal opleves, og allerhelst live. Vi er booket til at spille koncerter en række steder
                        rundt omkring i Danmark i den kommende tid. Vi planlægger en skandinavisk turné i foråret 2019.
                        Vi offentliggør løbende datoerne i løbet af efteråret. Følg med her på hjemmesiden eller på
                        vores facebook-side.
                    </p><br>
                    <h3>Bookede koncerter</h3>
                    <p>
                        Roskilde hallerne - 26 september 2018 <br>
                        Kolding Musikhus - 4 oktober 2018 <br>
                        Aalborg Koncertus - 23 oktober 2018 <br>
                        Tobakken, Esberg - 12 november 2018 <br>
                        Ringsted Kongrescenter - 27 november 2018 <br>
                        Tømmerup Hallem, Kalundborg - 12 december 2018
                    </p><br>

                </div>

            </div>
            <div class="right">
                <img src="./img/concert.jpg" alt="">
            </div>
        </div>

        <footer class="page-foot">
            <div class="booking">Booking: +45 2143 6587</div>
            <nav class="nav-bar-foot">
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/the_band_logo_footer.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/vimeo-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/facebook-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/instagram-logo-icon.png">
                </a>
            </nav>
        </footer>
    </div>


    </footer>
    </div>
</body>

</html>
```

</details>

<details>
<summary>Medlemmer</summary>

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./css/style.css">
</head>

<body>
    <div class="wrapper">

        <header class="page-head">
            <a href="./index.html">
                <img class="logo" src="./img/the_band_logo_header.png">
            </a>
            <nav class="nav-bar">
                <a href="./medlemmer.html" class="nav-item">Medlemmer</a>
                <a href="./live.html" class="nav-item">Live</a>
                <a href="./merchandise.html" class="nav-item">Merchandise</a>
                <a href="./info.html" class="nav-item">Info</a>
            </nav>
        </header>

        <div class="main-content">
            <div class="left">
                <h1>
                    The band - Live
                </h1><br>
                <div class="text">
                    <p>
                        The Band består fortsat af de fire oprindelige medlemmer. Vi har spillet sammen i mere end ti år
                        og det betyder at vi kender hinanden rigtig godt. Det er en fordel både i studiet og på scenen
                        at vi kender hinandens små finurligheder.
                    </p><br>
                    <h3>Alexander</h3>
                    <p>
                        Alexander er vores bassist og lidt af en practical joker. Så hvis kaffen smager salt eller
                        mælken er blå, så er det stensikkert Alexander der har været på spil.
                    </p><br>
                    <h3>Yasmin</h3>
                    <p>
                        Yasmin spiller trommer på lille del af vores numre og er sanger på de andre. Yasmin har altid
                        sunget og hendes stemme er næsten synonym med The Band.
                    </p><br>
                    <h3>Kristine</h3>
                    <p>
                        Kristine er gruppens guitarist. Det er også Kirstine som synger kor på de fleste af vores
                        studieindspilninger. Kristine er også gruppens barista - hun ved bare alt om kaffe!
                    </p><br>
                    <h3>Johan</h3>
                    <p>
                        Johan er gruppens trommeslager. Han stjæler dog af og til mikrofonen fra Yasmin, når de
                        allermest rockede numre kræver hans rå vokal.
                    </p><br>

                </div>
            </div>
            <div class="right">
                <div class="grid-box">
                    <div class="grid-item"><img src="./img/portrait_alexander.jpg" alt=""></div>
                    <div class="grid-item"><img src="./img/portrait_yasmin.jpg" alt=""></div>
                    <div class="grid-item"><img src="./img/portrait_kristine.jpg" alt=""></div>
                    <div class="grid-item"><img src="./img/portrait_johan.jpg" alt=""></div>
                </div>
            </div>
        </div>

        <footer class="page-foot">
            <div class="booking">Booking: +45 2143 6587</div>
            <nav class="nav-bar-foot">
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/the_band_logo_footer.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/vimeo-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/facebook-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/instagram-logo-icon.png">
                </a>
            </nav>
        </footer>
    </div>


    </footer>
    </div>
</body>

</html>
```

</details>

<details>
<summary>merchandise</summary>

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./css/style.css">
</head>

<body>
    <div class="wrapper">

        <header class="page-head">
            <a href="./index.html">
                <img class="logo" src="./img/the_band_logo_header.png">
            </a>
            <nav class="nav-bar">
                <a href="./medlemmer.html" class="nav-item">Medlemmer</a>
                <a href="./live.html" class="nav-item">Live</a>
                <a href="./merchandise.html" class="nav-item">Merchandise</a>
                <a href="./info.html" class="nav-item">Info</a>
            </nav>
        </header>

        <div class="main-content">
            <div class="left">
                <h1>
                    The band - Live
                </h1><br>
                <div class="text">
                    <p>
                        The Band består fortsat af de fire oprindelige medlemmer. Vi har spillet sammen i mere end ti år
                        og det betyder at vi kender hinanden rigtig godt. Det er en fordel både i studiet og på scenen
                        at vi kender hinandens små finurligheder.
                    </p><br>
                    <h3>Alexander</h3>
                    <p>
                        Alexander er vores bassist og lidt af en practical joker. Så hvis kaffen smager salt eller
                        mælken er blå, så er det stensikkert Alexander der har været på spil.
                    </p><br>
                    <h3>Yasmin</h3>
                    <p>
                        Yasmin spiller trommer på lille del af vores numre og er sanger på de andre. Yasmin har altid
                        sunget og hendes stemme er næsten synonym med The Band.
                    </p><br>
                    <h3>Kristine</h3>
                    <p>
                        Kristine er gruppens guitarist. Det er også Kirstine som synger kor på de fleste af vores
                        studieindspilninger. Kristine er også gruppens barista - hun ved bare alt om kaffe!
                    </p><br>
                    <h3>Johan</h3>
                    <p>
                        Johan er gruppens trommeslager. Han stjæler dog af og til mikrofonen fra Yasmin, når de
                        allermest rockede numre kræver hans rå vokal.
                    </p><br>

                </div>
            </div>
            <div class="right">
                <div class="grid-box">
                    <div class="grid-item"><img src="./img/merchandise_hoodie.jpg" alt=""></div>
                    <div class="grid-item"><img src="./img/merchandise_tshirta.jpg" alt=""></div>
                    <div class="grid-item"><img src="./img/merchandise_tshirtb.jpg" alt=""></div>
                    <div class="grid-item"><img src="./img/merchandise_cap.jpg" alt=""></div>
                </div>
            </div>
        </div>

        <footer class="page-foot">
            <div class="booking">Booking: +45 2143 6587</div>
            <nav class="nav-bar-foot">
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/the_band_logo_footer.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/vimeo-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/facebook-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/instagram-logo-icon.png">
                </a>
            </nav>
        </footer>
    </div>


    </footer>
    </div>
</body>

</html>
```

</details>

<details>
<summary>info</summary>

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./css/style.css">
</head>

<body>
    <div class="wrapper">

        <header class="page-head">
            <a href="./index.html">
                <img class="logo" src="./img/the_band_logo_header.png">
            </a>
            <nav class="nav-bar">
                <a href="./medlemmer.html" class="nav-item">Medlemmer</a>
                <a href="./live.html" class="nav-item">Live</a>
                <a href="./merchandise.html" class="nav-item">Merchandise</a>
                <a href="./info.html" class="nav-item">Info</a>
            </nav>
        </header>

        <div class="main-content">
            <div class="left">
                <h1>
                    The band - Info
                </h1><br>
                <div class="text">
                    <p>
                        For at få mere info omkring The band udfyld formularen på højre side:
                    </p><br>
                </div>

            </div>
            <div class="right">
                <form action="" method="get">
                    <table class="formtable" border="0">
                      <tr>
                        <td><label for="Navn">Fulde navn:</label></td>
                        <td><input required type="text" name="Navn" id="Navn" placeholder="Ex. Jones Johnson..."></td>
                      </tr>
                      <tr>
                        <td><label for="Email">Email:</label></td>
                        <td><input required type="email" name="Email" id="Email" placeholder="Ex. example@mail.com..."></td>
                      </tr>
                      <tr>
                        <td><label for="Question">Spørgsmål:</label></td>
                        <td><textarea style="resize: none;" required name="Question" id="Question"
                            placeholder="What is your question?..." cols="30" rows="10"></textarea></td>
                      </tr>
                      <tr>
                        <td class="submit"><button type="submit">Send</button></td>
                        <td class="cancel"><button type="reset" >Cancel</button></td>
                      </tr>
                    </table>
                  </form>
            </div>
        </div>

        <footer class="page-foot">
            <div class="booking">Booking: +45 2143 6587</div>
            <nav class="nav-bar-foot">
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/the_band_logo_footer.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/vimeo-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/facebook-logo-icon.png">
                </a>
                <a href="./index.html">
                    <img class="nav-item-foot" src="./img/instagram-logo-icon.png">
                </a>
            </nav>
        </footer>
    </div>


    </footer>
    </div>
</body>

</html>
```

</details>