## Introduction

Encryption er vítt hugtak og á við ýmis mismunandi reiknirit, en í grunninn sinn, encryption er það að taka einhvern texta og að "þýða" hann yfir í einhverja óskyljanlega runu fyrir örrygis ástæður. Encryption er ekki nýtt í eðli sínu, fyrsta encryption reikniritið sem við vitum um var búið til fyrir þúsundi ára á tíma Cesars og grikkjanna og þaðan af er búið að hanna ýmis önnur dæmi um góð reiknirit. Reiknirit eru í raun ekkert annað en "cipher" eða einhverskonar tungumál, sem hefur key, sem er notaður til að breyta venjuleg gögn og texta yfir í eitthvað óskiljanlegt og er annað hvort sami key notaður til að þýða rununa til baka, eða annar sem er hæfur þess

## Dæmigerð Encryption reiknirit

Eru ýmsar gerðir af encryption forritum til í heiminum sem eru notuð við mismunandi tilvik upp á security þörfum, t.d. er að finna blowfish, serpent, AES og fleira

## Munurinn milli asymmetrical of symmetrical algorithma

First og fremst skal nefna tvær týpur encryption algorithma sem eru til í dag og eru almennt notuð. Symmetrical algorithmar og asymmetrical algorithmar. Firsta gerðin eru þau sem nota sama key bæði til að encrypta og þýða, meðan asymmetrical gerðin þarf tvo sér keys til að framkvæma það og örrygislega séð er asymmetrical mun hentugra. Þar sem maður þarf ekki að gefa af sér gögn sem annar gæti sennilega notað, er mun öruggar að senda ákveðin gögn yfir netið, þar sem þá er ekki hægt að stela þeim léttilega, ef einhver annar skilda ná þeim, heldur en áætlaði einstaklingurinn eða serverinn

## Hlutverk encryption algorithma í dag

Algorithmar gegna ýmsum hlutverkum, en helsta sem við nýtum þau í eru fyrir öryggi. Með þróun netsins og aukalega notkun þess er orðin meiri og meiri þörf til að vernda upplýsingar manns þegar þú sendir það í hendur annarra. Browser-ar t.d encrypta alltaf beiðnir þeirra til server-a vefsíða til að koma í veg fyrir að mikilvægar upplýsingar hjá notendum gæti lent í höndum annarra, eða ef maður sendir mikilvægan email sem aðeins einn einstaklingur á að sjá, er skilaboðið encryptað í miðri ferð svo að það getur aðeins verið lesið af þeim sem á að fá það 