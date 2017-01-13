
## Nødvendige filer
1. `angular-cli` Denne må installerast global. Brukast av `client` mappa for å transpilere frontend filene
2. `nodejs v7.4.0` Vi holder det så nytt som mulig under utvikling. `v6.9.0` fungere nok også, der denne også støttar ES6
3. `mongodb` Under initielle utvikling akkurat no, brukar vi lokal database, slik at vi unngår kødd med opplasting/sletting av filer.
4. Hugs å køyre `npm install` både i rot-mappa, og i `client` mappa. Angular og ExpressJS brukar kvar sin eigen instans av `package.json`