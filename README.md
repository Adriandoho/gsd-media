# GSD Media · portofoliu video

Producție video cu AI și 3D: reclame, video AI controlat dintr-un previz 3D, film animat 3D și explainere animate. Cinci proiecte, cinci tipuri diferite.

> [!IMPORTANT]
> **Playerele din această pagină NU sunt la calitatea originală.**
>
> GitHub acceptă în README doar video-uri de maximum 10 MB, așa că toate au fost comprimate puternic ca să încapă. Calitatea din playere e considerabil mai slabă decât a fișierelor noastre: se pierd detalii, apar artefacte de compresie pe gradiente, pe zonele întunecate și în mișcările rapide. Tickle e redus în plus la 720p și 30 fps.
>
> **Pentru evaluare, vă rugăm să descărcați originalele** din coloana „Original” de mai jos sau din folderul [`videos/`](videos).

> **De știut**
> - Reclamele de aici (Valusis și Clip Farm) sunt **concept ads**, făcute de noi. Nu sunt reclame reale ale brandurilor.
> - Clip Farm e **animaticul v4**: o previzualizare la 540×960, cu muzică provizorie, nu la calitatea finală.
> - Ce e marcat „generat cu AI” e făcut cu instrumente AI generative. Personajele umane sunt fictive.

| # | Video | Tip | Format | Original |
|---|---|---|---|---|
| 1 | [Valusis](#1-valusis) | Reclamă de produs realistă (concept ad) | 9:16 · 13 s | [Descarcă (10,0 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/01-valusis.mp4) |
| 2 | [Supercars](#2-supercars) | Video AI dintr-un previz 3D | 9:16 · 16 s | [Descarcă (15,0 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/02-supercars.mp4) |
| 3 | [WICK](#3-wick) | Scurtmetraj animat 3D | 2,39:1 · 22 s | [Descarcă (15,5 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/03-wick.mp4) |
| 4 | [Clip Farm](#4-clip-farm) | Reclamă 3D (concept ad, animatic) | 9:16 · 23 s | [Descarcă (15,0 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/04-clipfarm-animatic-v4.mp4) |
| 5 | [Tickle](#5-tickle) | Explainer animat | 9:16 · 74 s | [Descarcă (28,3 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/05-tickle.mp4) |

Video-urile pornesc direct în pagină, dar comprimate. Originalele, la calitate maximă, se descarcă din coloana „Original”.

---

## 1. Valusis

**Reclamă de produs realistă · concept ad, nu e o reclamă reală a brandului**

Generat cu AI · personaj fictiv · 9:16 · 13 s · fără sunet

https://github.com/user-attachments/assets/aec70775-80fc-45a8-ad62-f2925468f4eb

> [!WARNING]
> Playerul de mai sus e comprimat ca să încapă în limita GitHub de 10 MB: calitate considerabil mai slabă decât originalul.
>
> **[Descarcă originalul (10,0 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/01-valusis.mp4)**

Reclamă pentru ceasul Valusis Volt Skeleton, cu un personaj fotorealist pe o terasă cu vedere spre Dubai. Omul nu există: e un personaj creat cu AI, fără nicio filmare, iar ceasul rămâne fidel produsului real.

Cum l-am făcut:
1. Am ales fața din mai multe variante generate, apoi am făcut fișa personajului (față și costum) și fișa mâinilor, ca să arate la fel în toate cadrele.
2. Ceasul vine din modelul 3D al produsului, pus pe mâna unui manechin, cu brățara ajustată pe încheietură.
3. Fiecare mișcare (nodul cravatei, reverul, mâneca, privirea în cameră) e un previz 3D în Blender, randat pe GPU.
4. Video-ul e generat cu Seedance 2.5 din previz, personaj, locație și o imagine-etalon de lumină, ca lumina să fie aceeași în toate cadrele.
5. Montajul, gradingul de culoare (un LUT făcut în cod) și logo-ul sunt făcute de noi.

Ce arată: putem face reclame realiste, cu un om care pare filmat pe bune, fără filmare.

---

## 2. Supercars

**Video AI dintr-un previz 3D**

Generat cu AI · 9:16 · 16 s

https://github.com/user-attachments/assets/54083e09-b70a-4d3a-964e-689b3f52583b

> [!WARNING]
> Playerul de mai sus e comprimat ca să încapă în limita GitHub de 10 MB: calitate considerabil mai slabă decât originalul.
>
> **[Descarcă originalul (15,0 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/02-supercars.mp4)**

Am refăcut cadru cu cadru un video de referință, cu patru supercaruri și finalul GSD Media. Mișcarea camerei vine dintr-un previz 3D, iar imaginea finală e generată cu AI pe baza lui.

Cum l-am făcut:
1. Am urmărit camera din referință pe fiecare cadru (488 de poziții) și am potrivit lentila fisheye.
2. Am făcut planșe de referință pentru fiecare mașină și pentru locație, cu Seedream 5.5.
3. Am construit previzul 3D în Blender și l-am randat pe GPU.
4. Am generat video-ul cu Seedance 2.5, ghidat de previz, și l-am verificat automat față de el: toate cele 30 de opriri ale camerei se potrivesc.
5. Finalul e făcut de noi, în cod: flash, cursor, textul GSD MEDIA tastat.

Ce arată: camera și ritmul unui video AI nu sunt lăsate la noroc. Vin dintr-un previz pe care îl corectăm înainte să plătim generarea.

---

## 3. WICK

**Scurtmetraj animat 3D**

Făcut integral în Blender · 2,39:1 · 2048×858 · 22 s

https://github.com/user-attachments/assets/e710111e-7247-4ede-9f6b-73c24864edc3

> [!WARNING]
> Playerul de mai sus e comprimat ca să încapă în limita GitHub de 10 MB: calitate considerabil mai slabă decât originalul.
>
> **[Descarcă originalul (15,5 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/03-wick.mp4)**

Într-o noapte geroasă, o lumânare aproape își pierde flacăra din cauza curentului de la fereastră, apoi găsește în colț o lumânare nouă, neaprinsă, și îi dă prima ei lumină.

Cum l-am făcut:
1. Povestea și lista de cadre, scrise de noi.
2. Personajele, rig-urile, animația, materialele și lumina: totul în Blender.
3. Randarea finală pe mai multe mașini GPU în paralel.
4. Verificare automată pe toate cadrele, sunet mixat și master ProRes.

Ce arată: partea cinematică, un film scurt cu personaje și poveste, făcut cap-coadă în 3D.

---

## 4. Clip Farm

**Reclamă 3D fotorealistă · concept ad, nu e o reclamă reală · animatic v4, previzualizare care nu e la calitatea finală**

9:16 · 23 s · 540×960 · muzică provizorie

https://github.com/user-attachments/assets/8117f0bc-1373-45d0-8c4a-feb63bdffa7e

> [!WARNING]
> Playerul de mai sus e comprimat ca să încapă în limita GitHub de 10 MB: calitate considerabil mai slabă decât originalul. Atenție: chiar și originalul e o previzualizare la 540×960, nu randarea finală.
>
> **[Descarcă originalul (15,0 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/04-clipfarm-animatic-v4.mp4)**

Concept de reclamă pentru o platformă de clipping, construit pe metafora unei ferme: „plantezi” un link, „culegi” clipuri, ești plătit per vizualizare.

Cum l-am făcut:
1. Totul e 3D în Blender: camera cu soare prin jaluzele, un personaj 3D la birou, ecranele cu interfața, lanul de grâu de la final și end card-ul.
2. Un singur cursor 3D trece prin tot filmul, cu dâră, unde și confetti la fiecare click.
3. Camera se mișcă tot timpul, cu tranziții whip și push între cadre.
4. Previzualizările sunt randate pe GPU în cloud. Randarea finală la calitate mare nu e făcută încă.

Ce arată: reclame de produs 100% 3D, cu mișcare de cameră și tranziții reale.

---

## 5. Tickle

**Explainer animat · „Your Brain Won't Let You Tickle Yourself”**

Voce generată cu AI · 9:16 · 74 s · în engleză

https://github.com/user-attachments/assets/b2645462-a491-46d9-ac36-eb289527e29b

> [!WARNING]
> Playerul de mai sus e comprimat ca să încapă în limita GitHub de 10 MB: calitate considerabil mai slabă decât originalul. Playerul e redus și la 720p, 30 fps; originalul e 1080p, 60 fps.
>
> **[Descarcă originalul (28,3 MB)](https://github.com/Adriandoho/gsd-media/raw/main/videos/05-tickle.mp4)**

De ce nu te poți gâdila singur: creierul prezice ce vei simți și dă volumul jos. Video-ul explică experimentul cu robotul din 1999 și de ce certurile se înăspresc.

Cum l-am făcut:
1. Scriptul are cifrele verificate în studiile originale (Blakemore, Frith & Wolpert 1999; Shergill et al. 2003, *Science*).
2. Regie și storyboard pe 15 cadre, apoi vocea generată cu AI.
3. Animația e desenată în cod, cu un motor de animație propriu în JavaScript. Cadrele au fost scrise în paralel de mai mulți agenți AI.
4. Muzică de pe Epidemic Sound, 66 de efecte sonore și mixul, făcute de noi.

Ce arată: explainere animate, de la script cu surse până la video gata de postat.

---

**Unelte:** Blender (scriptat în Python), randare pe GPU în cloud, Seedance 2.5, Seedream 5.5, voce AI, Python, JavaScript, ffmpeg.
