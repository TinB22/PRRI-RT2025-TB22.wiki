<!DOCTYPE html>
<html lang="hr">
<head>
  <meta charset="UTF-8">
  <title>Antivirus: Cyber Hack Cleanup</title>
  <style>
    body { font-family: Arial, sans-serif; line-height: 1.6; margin: 20px; }
    h1, h2, h3 { color: #333; }
    ul { margin-left: 20px; }
    table { border-collapse: collapse; margin-top: 10px; }
    table, th, td { border: 1px solid #555; padding: 6px 12px; }
  </style>
</head>
<body>

<h1>1. Naslovna stranica</h1>
<p><strong>Naziv igre:</strong> Antivirus: Cyber Hack Cleanup <br>
<strong>Datum:</strong> 25.07.2025 <br>
<strong>Inačica:</strong> 1.0 <br>
<strong>Članovi tima:</strong> Tin Barbarić</p>

<h1>2. Sadržaj</h1>
<p>Ovaj dokument pruža cjelovit pregled igre Antivirus: Cyber Hack Cleanup. 
Sadrži informacije o konceptu igre, igrivosti, narativu, vizualima, tehničkim aspektima i planu razvoja. 
Služi kao referenca za razvoj igre i buduće proširenje.</p>

<h1>3. Sažetak</h1>
<p><strong>Koncept igre:</strong> Igrač preuzima ulogu antivirusnog programa koji ulazi u zaraženi računalni sustav kako bi eliminirao prijetnje – trojance, crve i malware. 
Igra se odvija kroz 3 levela-labirinta, svaki s različitim neprijateljima i mehanikama. Završni cilj je doći do matične ploče i uništiti glavnog malware bossa.</p>

<p><strong>Jedinstvenost:</strong></p>
<ul>
  <li>Pixel-art retro cyberpunk estetika</li>
  <li>Kombinacija FPS shoot ‘em up gameplaya i labirint strukture</li>
  <li>Svaki neprijatelj ima vlastite animacije (attack, damage, death)</li>
  <li>Boss fight na kraju igre s posebnim napadima</li>
</ul>

<p><strong>Ciljna publika:</strong></p>
<ul>
  <li>Ljubitelji retro pucačina i arcade FPS igara</li>
  <li>Igrači koji vole pixel art i cyber-teme</li>
  <li>Casual i mid-core publika (kraće sesije, 3 levela)</li>
</ul>

<h1>4. Igranje</h1>
<p><strong>Osnovne mehanike:</strong></p>
<ul>
  <li>Igrač se kreće kroz 3D labirint (raycasting FPS)</li>
  <li>Puca i eliminira neprijatelje (trojance, crve, malware)</li>
  <li>Na početku svakog levela postoje kratke upute za cilj i mehanike</li>
  <li>Nakon svakog levela, igrač prelazi na sve teži level s novim neprijateljem</li>
</ul>

<p><strong>Leveli:</strong></p>
<ul>
  <li>Level 1: Trojanac – osnovni neprijatelj</li>
  <li>Level 2: Worm – brži i agresivniji</li>
  <li>Level 3: Malware Boss – završni boss fight na matičnoj ploči</li>
</ul>

<p><strong>Progresija igre:</strong></p>
<ul>
  <li>Igra ima 3 levela i završni boss fight</li>
  <li>Svaki level ima checkpointe (spawn pozicije)</li>
  <li>Nakon svakog levela, igrač dobiva kratki briefing za sljedeći</li>
</ul>

<p><strong>Izazovi i nagrade:</strong></p>
<ul>
  <li>Svaki neprijatelj ima drugačiji način napada</li>
  <li>Boss ima faze napada (plavi udar iz usta, spawn manjih virusa)</li>
  <li>Igrač na kraju dobiva ekran pobjede ili game over screen</li>
</ul>

<h1>5. Priča i okružje</h1>
<p><strong>Narativ:</strong> Računalni sustav je zaražen malwareom koji prijeti uništiti sve podatke. Antivirus (igrač) se pokreće kako bi očistio sve prijetnje i na kraju eliminirao malware bossa.</p>

<p><strong>Postavke svijeta:</strong></p>
<ul>
  <li>Radnja je unutar računalnog sustava (labirint – pločice, žice, čipovi)</li>
  <li>Neprijatelji su digitalni entiteti u cyberpunk pixel stilu</li>
</ul>

<h1>6. Vizuali</h1>
<p><strong>Vizualni stil:</strong></p>
<ul>
  <li>Pixel-art cyberpunk/glitch estetika</li>
  <li>Boje: neon plava, magenta, ljubičasta</li>
</ul>

<p><strong>Dizajn likova i objekata:</strong></p>
<ul>
  <li>Igrač: antivirusni program (FPS perspektiva)</li>
  <li>Neprijatelji: trojanac, worm, malware boss (spriteovi za attack, damage, death)</li>
  <li>Efekti: plavi i zeleni projektili, cyber "vatre"</li>
</ul>

<h1>7. Zvuk i glazba</h1>
<p><strong>Glazba:</strong></p>
<ul>
  <li>Glavna tema: synthwave/cyberpunk soundtrack</li>
  <li>Victory jingle: energičan zvuk pobjede</li>
  <li>Game over jingle: glitchy porazni ton</li>
</ul>

<p><strong>Zvukovi:</strong></p>
<ul>
  <li>Pucnjevi</li>
  <li>Damage efekti</li>
  <li>Death efekti za neprijatelje</li>
</ul>

<h1>8. Tehnički opis</h1>
<p><strong>Engine:</strong> Python + Pygame (raycasting FPS) <br>
<strong>Resursi:</strong> pixel art spriteovi (napadi, smrti, animacije) <br>
<strong>Platforma:</strong> Windows/Linux/Mac</p>

<h1>9. Plan razvoja</h1>
<table>
  <tr><th>Tjedan</th><th>Aktivnosti</th></tr>
  <tr><td>1</td><td>Planiranje, definiranje mehanika i spriteova</td></tr>
  <tr><td>2–3</td><td>Izrada osnovne raycasting igre (kretanje, pucanje)</td></tr>
  <tr><td>4–5</td><td>Dodavanje neprijatelja i AI ponašanja</td></tr>
  <tr><td>6</td><td>Dodavanje levela i osnovne logike progresije</td></tr>
  <tr><td>7</td><td>Dodavanje boss fight mehanika i animacija</td></tr>
  <tr><td>8</td><td>Završno poliranje, testiranje i dokumentacija</td></tr>
</table>

<h1>10. Izlazi projekta</h1>
<ul>
  <li>Igra (FPS pucačina u cyberpunk stilu)</li>
  <li>GitHub repozitorij (kod + spriteovi)</li>
  <li>Prezentacija s gameplay prikazom</li>
</ul>

</body>
</html>
