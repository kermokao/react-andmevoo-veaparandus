# Reacti andmevoo veaparandus

Väike Reacti + Vite'i kursuste kataloog. Rakendus sisaldab tahtlikult mitut andmete edastamise ja oleku haldamise viga.

## Käivitamine

Vajalik on Node.js.

```bash
npm install
npm run dev
```

Ava terminalis kuvatud kohalik aadress.

## Ülesanne

Uuri kõigepealt rakenduse failistruktuuri ja komponentide omavahelisi seoseid. Seejärel leia ja paranda vead.

### 1. Kursusekaart

- Kursusekaart peab kuvama kursuse nimetuse, kategooria, kestuse ja taseme.
- Leia, miks osa kursuse andmeid ei ilmu õigesti.

Leitud viga: `src/components/CourseList.jsx` andis kursuse nimetuse edasi prop'ina
`courseName`, kuid `src/components/CourseCard.jsx` ootas nimega `name`. Kestus
anti edasi nimega `duration`, kuid kaart ootas nimega `length`. React ei seo
erineva nimega prop'e automaatselt, seega olid kaardil nimetuse ja kestuse
väärtused `undefined` ning neid ei kuvatud. Ühtlustasin nimed: loend edastab nüüd
`title` ja `duration` ning kaart kasutab samu prop'e. Kategooria ja tase olid
juba õigete nimedega ning neid see viga ei mõjutanud.

### 2. Filtreerimine

- Otsinguväli peab filtreerima kursusi nime järgi.
- Kategooria valimine peab filtreerima kursusi kategooria järgi.
- Otsing ja kategooriafilter peavad töötama samaaegselt.

Leitud viga: `src/App.jsx` otsinguvälja `onChange` uuendas `category`-olekut,
mitte `search`-olekut. Seetõttu muutus otsinguteksti sisestamisel kategooria
filtri väärtus, samal ajal kui nime järgi filtreeriv `matchesSearch` kasutas
tühjaks jäänud otsingut. Parandasin sündmuse `setSearch`-ile suunamisega.
Kategooriafilter kasutab jätkuvalt omaette `category`-olekut ning kursuste
valik nõuab korraga nii nime- kui kategooriatingimuse täitmist, nii et filtrid
töötavad koos.

### 3. Lemmikud

- Päises kuvatav lemmikute arv peab vastama kursusekaartidel valitud lemmikutele.
- Kursusekaardil lemmikuks märkimine ja eemaldamine peab muutma sama ühist lemmikute nimekirja.

Leitud vead: `src/App.jsx` paigutas `FavoritesProvider`-i ainult päise ümber,
nii et kursusekaardid jäid Provider'ist välja ja said Context'i vaikimisi tühja
lemmikute loendi ning mittetoimiva muutmisfunktsiooni. Seetõttu ei muutunud
kaartidel lemmikuks märkimisel päise loendur. Tõstsin Provider'i kogu rakenduse
sisu ümber, nii et päis, rakendus ja kursusekaardid kasutavad sama olekut.
Lisaks filtreeris lemmikute vaade kursusi tingimusega, mis oli alati väär.
Nüüd näitab see kursusi, mille ID leidub Context'i `favorites` loendis; lemmiku
lisamine ja eemaldamine toimub endiselt sama Context'i funktsiooniga.

### 4. Rakenduse struktuur

- Uuri üle rakenduse failide ning komponentide struktuur.
- Rakenda kõik parandused/muudatused, mida teeksid.

### 5. Kontroll ja selgitus

Testi vähemalt järgmisi olukordi:
1. Otsi kursust nime osa järgi.
2. Vali kategooria ja kasuta samal ajal otsingut.
3. Lisa kaks kursust lemmikuks.
4. Eemalda üks kursus lemmikutest.
5. Ava ainult lemmikkursuste vaade.
6. Kontrolli, kas päises kuvatav lemmikute arv muutub õigesti.

Esita parandatud projekt, kus README.md failis asub põhjalik selgitus iga leitud vea kohta:
- millises failis viga asus;
- milles probleem seisnes;
- miks see põhjustas vale tulemuse;
- kuidas vea parandasid.

Ole valmis näitama koodis props'ide liikumist, oleku loomist ja muutmist ning Context'i Provider'i ja kasutamist.

Rakendus on meelega vigane. Kõik vead ei pruugi olla ühes failis ning mõned vead mõjutavad teineteist. Kontrolli rakendust pärast iga parandust uuesti.
