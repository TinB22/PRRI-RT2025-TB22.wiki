<!DOCTYPE html>
<html lang="hr">
<body>

<h1>1. Naslovna stranica</h1>
<p><strong>Naziv igre:</strong> Antivirus: Cyber Hack <br>
<strong>Datum:</strong> 30.07.2025 <br>
<strong>Inačica:</strong> 1.1 <br>
<strong>Članovi tima:</strong> Tin Barbarić</p>
<p>itch.io stranica: </p> <a>https://tinb22.itch.io/cyberhack-prri2025/devlog/1003199/cyber-hack</a>

<h1>2. Sadržaj</h1>
<p>Ovaj dokument opisuje konačnu verziju igre Antivirus: Cyber Hack Cleanup, uključujući mehanike, razine, neprijatelje, tehničku implementaciju, umjetnički stil i plan razvoja. Dokument služi kao referenca za razvoj igre, evaluaciju i moguća buduća proširenja.</p>

<h1>3. Sažetak</h1>
<p><strong>Koncept igre:</strong> Igrač preuzima ulogu antivirusnog programa koji se infiltrira u zaraženi računalni sustav s ciljem eliminacije digitalnih prijetnji — trojanaca, crva i završnog malware bossa. Gameplay je podijeljen u tri razine-labirinta, s progresivnom težinom i unikatnim mehanikama po razini.</p>

<p><strong>Jedinstvenost igre:</strong></p>
<ul>
  <li>Raycasting FPS engine pisan u Pythonu</li>
  <li>Kombinacija FPS shoot ‘em up gameplaya i labirint strukture</li>
  <li>Animirani neprijatelji s različitim fazama (idle, walk, attack, pain, death)</li>
  <li>Ključ/firewall mehanika za otključavanje razina</li>
  <li>Infinite ammo oružje na 3. levelu</li>
  <li>Vizualno privlačan pixel-art cyberpunk stil i animirani spriteovi</li>
  <li>Korištenje health prikaza, win/game over ekrana, reload animacije i glavnog izbornika</li>
</ul>

<p><strong>Ciljna publika:</strong></p>
<ul>
  <li>Ljubitelji retro i indie pucačina</li>
  <li>Casual i mid-core igrači</li>
  <li>Entuzijasti Python programiranja i pixel-art estetike</li>
</ul>

<h1>4. Igranje</h1>
<p><strong>Osnovne mehanike:</strong></p>
<ul>
  <li>Kretanje kroz 3D raycasting labirinte</li>
  <li>Borba pomoću različitih oružja s animacijama pucanja i reloadanja</li>
  <li>Prikupljanje ključeva za otključavanje firewall-a</li>
  <li>Svaka razina ima vlastitog neprijatelja i tematske teksture</li>
  <li>Pauziranje igre (tipka P)</li>
  <li>Glavni izbornik sa slikom u pozadini</li>
</ul>

<p><strong>Leveli:</strong></p>
<ul>
  <li>Level 1 – Trojanac: osrednji neprijatelj, sporiji, visok HP</li>
  <li>Level 2 – Worm: brži, slabiji, ali agresivniji</li>
  <li>Level 3 – Malware Boss: završni boss fight s posebnim fazama</li>
</ul>

<p><strong>Progresija igre:</strong></p>
<ul>
  <li>3 razine sa sve većom težinom i posebnim neprijateljima</li>
  <li>Kada svi neprijatelji umru i igrač uzme ključ, može otključati firewall</li>
  <li>Nakon 3. razine pojavljuje se pobjednički ekran s tematskom slikom</li>
</ul>

<p><strong>Izazovi i nagrade:</strong></p>
<ul>
  <li>Svaki neprijatelj ima drugačiji način ponašanja</li>
  <li>Boss koristi specijalne napade</li>
  <li>Dodane animacije oružja i reloadanja</li>
  <li>Povratna vizualna informacija za svaki pogodak</li>
</ul>

<h1>5. Priča i okružje</h1>
<p><strong>Narativ:</strong> Sustav je zaražen malicioznim kodom. Antivirus se pokreće kako bi iznutra očistio prijetnje i spasio podatke.</p>

<p><strong>Okruženje:</strong></p>
<ul>
  <li>Unutrašnjost računala u pixel-art cyber stilu</li>
  <li>Zidovi su čipovi, teksture PCB-a, firewall barijere</li>
  <li>Svjetlosni efekti, animirani spriteovi, cyber detalji</li>
</ul>

<h1>6. Vizuali</h1>
<p><strong>Stil:</strong></p>
<ul>
  <li>Pixel-art u retro cyberpunk stilu</li>
  <li>Boje: neon plava, cyan, ljubičasta, crvena</li>
</ul>

<p><strong>Dizajn likova i objekata:</strong></p>
<ul>
  <li>Igrač: antivirus (FPS perspektiva)</li>
  <li>Neprijatelji: trojanac, worm, malware boss</li>
  <li>Efekti: ključ, firewall vrata, svjetlosne animacije</li>
</ul>

<h1>7. Zvuk i glazba</h1>
<p><strong>Glazba:</strong></p>
<ul>
  <li>Glavna tema: isti soundtrack kao što je bio i u početnoj verziji</li>
</ul>

<p><strong>Efekti:</strong></p>
<ul>
  <li>Pucnjevi i reload zvuk</li>
  <li>Efekti boli i smrti za NPC-e</li>
  <li>Napadi bossa i zvuk primanja štete</li>
</ul>

<h1>8. Tehnički opis</h1>
<p><strong>Engine:</strong> Python + Pygame (raycasting FPS) <br>
<strong>Tehnike:</strong> Sprite layering, animacije s deque, health i ammo prikaz, glavni izbornik, automatsko generiranje levela <br>
<strong>Platforma:</strong> Windows</p>

<h1>9. Plan razvoja</h1>
<table border="1">
  <tr><th>Tjedan</th><th>Aktivnosti</th></tr>
  <tr><td>1</td><td>Planiranje, definiranje ideje i mehanika</td></tr>
  <tr><td>2–3</td><td>Raycasting engine, HUD, oružje i health mehanike</td></tr>
  <tr><td>4–5</td><td>Implementacija NPC-a, AI i animacija</td></tr>
  <tr><td>6</td><td>Dodavanje level dizajna i spawn mehanizama</td></tr>
  <tr><td>7</td><td>Implementacija boss fighta, firewalla i ključeva</td></tr>
  <tr><td>8</td><td>Glavni izbornik, win/lose ekran, završno testiranje i dokumentacija</td></tr>
</table>

<h1>10. Izlazni rezultati</h1>
<ul>
  <li>Raycasting FPS igra s 3 razine</li>
  <li>Unikatni neprijatelji i oružja</li>
  <li>Kompletna dokumentacija i GDD</li>
  <li>Prezentacija s prikazom gameplaya</li>
  <li>GitHub repozitorij (kod + spriteovi)</li>
</ul>

</body>
</html>
