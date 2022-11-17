<h1>1. Mitä tarkoittaa kryptojärjestelmä? Millaisista erilaisista 
algoritmeista kryptojärjestelmä koostuu? Mikä on kunkin algoritmin 
tehtävä kryptosysteemissä? (engl. Cryptosystem)</h1>
<p>Kryptojärjestelmä on malli/rakenne, joka salaa tietoa lähettäjältä 
vastaanottajalle. Se koostuu algoritmeistä: yksi salausavaimen 
generointiin (encrypt) ja viestin salaukseen ja yksi viestin purkamiseen
 (decryption).</p>
<p>Kryptaus muuntaa tekstin ns. salatekstiksi (ciphertext), eli 
tavallinen selkokielinen teksti salataan matemaattisen algoritmin 
avulla.</p>
<p><img src="https://user-images.githubusercontent.com/111054156/202388019-bbe2b1cc-96c6-4a86-8536-a3fc91cae039.png" alt="Untitled Diagramm drawio"></p>
<p><img src="https://user-images.githubusercontent.com/111054156/202390801-3400aa1e-d79d-4695-9c7d-b2bc3851bba9.png" alt="image"></p>
<h1><a id="user-content-2-millaisia-erilaisia-kryptojärjestelmiä-historian-saatossa-on-ollut-mitä-samaa-ja-mitä-eriä-niissä-on-mitä-eroa-on-esimerkiksi-symmetrisessä-ja-epäsymmetrisessä-salauksessa" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#2-millaisia-erilaisia-kryptojärjestelmiä-historian-saatossa-on-ollut-mitä-samaa-ja-mitä-eriä-niissä-on-mitä-eroa-on-esimerkiksi-symmetrisessä-ja-epäsymmetrisessä-salauksessa"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h1><h1>2.
 Millaisia erilaisia kryptojärjestelmiä historian saatossa on ollut? 
Mitä samaa ja mitä eriä niissä on? Mitä eroa on esimerkiksi 
symmetrisessä ja epäsymmetrisessä salauksessa?</h1>
<h3><a id="user-content-caesar-shift" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#caesar-shift"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Caesar Shift</h3>
<p>Rooman armeija käytti Caesar Shift -salausta eli kirjain korvataan 
toisella kirjaimella. Vastaanottajalla täytyy olla tieto siitä, että 
mikä kirjain korvataan milläkin kirjaimella.</p>
<p>Salakirjoitus on tavallinen aakkosto, jota on käännetty vasemmalle 
tai oikealle tietyn määrän. Esimerkiksi tässä on Caesar-salaus, joka 
käyttää kolmen paikan kiertoa vasemmalle, mikä vastaa 23:n siirtoa 
oikealle.</p>
<p><img src="https://user-images.githubusercontent.com/111054156/202394317-f4cb9c4c-ed5c-4934-aa0c-cd6bb9e62a1f.png" alt="image"></p>
<h3><a id="user-content-the-enigma-code" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#the-enigma-code"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>The Enigma Code</h3>
<p>Enigma oli salauslaite, jota natsi-Saksan sotilaskomento käytti 
koodaamaan strategisia viestejä ennen toista maailmansotaa ja sen 
aikana.</p>
<p>Enigma-kone tuotti koodattuja viestejä. Kirjoituskoneen kaltaisen 
näppäimistön sähköiset signaalit ohjattiin useiden pyörivien pyörien 
sekä liitäntälevyn läpi, jotka salasivat lähtöä, mutta tekivät sen 
tavalla, joka oli tulkittavissa oikeilla asetuksilla. Kaikilla koneen 
käyttäjillä piti olla joka aamu samat asetukset sillä salausta 
muutettiin päivittäin.</p>
<p>Matemaatikko Marian Rejewski päätteli Enigman pyörien sisällä olevan 
johdotuskuvion Ranskan salaisen palvelun toimittamien Enigman 
käyttöohjeiden avulla.</p>
<p><img src="https://user-images.githubusercontent.com/111054156/202400221-a681d678-e85f-4362-bb4c-cc333f1ceac6.png" alt="image">
<img src="https://user-images.githubusercontent.com/111054156/202400293-f4450a9a-28d0-4065-841e-b33650d77cb9.png" alt="image"></p>
<h2><a id="user-content-erot-ja-yhtäläisyydet" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#erot-ja-yhtäläisyydet"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Erot ja yhtäläisyydet</h2>


Erot | yhtäläisyydet
-- | --
salaustekniikka | pystyy murtamaan
Eri purkutapa | vastaanottajalla purkuavain


<ul>
<li>Symmetrinen avaimen salaus: Käyttää samaa avainta viestin salaukseen ja salauksen purkamiseen.</li>
<li>Epäsymmetrisen avaimen salaus: Käyttää kahta eri avainta viestin salaamiseen ja salauksen purkamiseen.</li>
</ul>
<blockquote>
<p>Vanhat salaustekniikat käyttävät yleensä symmetristä salausta.</p>
</blockquote>
<h1><a id="user-content-3-mihin-perustuu-väite-että-jokin-kryptosysteemi-on-turvallinen-tai-turvaton" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#3-mihin-perustuu-väite-että-jokin-kryptosysteemi-on-turvallinen-tai-turvaton"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h1><h1>3. Mihin perustuu väite, että jokin kryptosysteemi on turvallinen tai turvaton?</h1>
<p>Väite perustuu siihen, että kryptosysteemi on turvaton, jos se on 
helppo murtaa (käytetään heikkoa salausta ja salausavaimia) ja 
turvallinen jos se on vaikea murtaa (käytetään esim. epäsymmetristä 
salausta).</p>
<h1><a id="user-content-4-mitä-tarkoittaa-yksisuuntainen-funktio-ja-miten-se-toimii-miksi-ja-mihin-yksisuuntaisia-funktioita-käytetään" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#4-mitä-tarkoittaa-yksisuuntainen-funktio-ja-miten-se-toimii-miksi-ja-mihin-yksisuuntaisia-funktioita-käytetään"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h1><h1>4. Mitä tarkoittaa yksisuuntainen funktio ja miten se toimii? Miksi ja mihin yksisuuntaisia funktioita käytetään?</h1>
<p>Yleisesti sanottuna funktio on yksisuuntainen, jos funktio X:n on helppo toteuttaa Y, mutta vaikea invertoida sitä.</p>
<p>Niitä käytetään viestien todentamisessa ja digitaalisissa allekirjoituksissa.</p>
<h1><a id="user-content-5-millaisia-erilaisia-hyökkäyksiä-kryptosysteemejä-kohtaan-voidaan-tehdä-mitä-seuraavat-hyökkäystyypit-ovat-mitä-ja-mihin-niitä-käytetään-crypto-itnetengattacks-ja-httpswwwopensourceforucom201305cyber-attacks-explained-cryptographic-attacks-" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#5-millaisia-erilaisia-hyökkäyksiä-kryptosysteemejä-kohtaan-voidaan-tehdä-mitä-seuraavat-hyökkäystyypit-ovat-mitä-ja-mihin-niitä-käytetään-crypto-itnetengattacks-ja-httpswwwopensourceforucom201305cyber-attacks-explained-cryptographic-attacks-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h1><h1>5.
 Millaisia erilaisia hyökkäyksiä kryptosysteemejä kohtaan voidaan tehdä?
 Mitä seuraavat hyökkäystyypit ovat? Mitä ja mihin niitä käytetään? 
(crypto-it.net/eng/attacks ja <a href="https://www.opensourceforu.com/2013/05/cyber-attacks-explained-cryptographic-attacks/" rel="nofollow">https://www.opensourceforu.com/2013/05/cyber-attacks-explained-cryptographic-attacks/</a> )</h1>
<ul>
<li>known-plaintext attack</li>
</ul>
<p>KPA on salausanalyysin hyökkäysmalli, jossa hyökkääjällä on pääsy 
sekä selkeään tekstiin että sen salattuun versioon (salateksti).Sitä 
käytetään paljastamaan lisää salaisia ​​tietoja, kuten salaisia 
​​avaimia ja koodikirjoja.</p>
<ul>
<li>chosen-plaintext attack</li>
</ul>
<p>CPA on salausanalyysin hyökkäysmalli, joka olettaa, että hyökkääjä 
voi saada salaustekstit selväkielisille teksteille. Hyökkäyksen 
tavoitteena on saada tietoa, joka vähentää salausjärjestelmän 
turvallisuutta.</p>
<ul>
<li>ciphertext-only attack</li>
</ul>
<p>COA on salausanalyysin hyökkäysmalli, jossa hyökkääjällä oletetaan olevan pääsy vain salatekstien joukkoon.</p>
<ul>
<li>
<p>chosen-key attack</p>
</li>
<li>
<p>Brute force</p>
</li>
<li>
<p>DoS/DDoS</p>
</li>
<li>
<p>man-in-the-middle</p>
</li>
<li>
<p>attack on two-time pad</p>
</li>
<li>
<p>KRACK attack</p>
</li>
<li>
<p>Frequency analysis</p>
</li>
<li>
<p>Meet-in-the-middle attack</p>
</li>
<li>
<p>Replay attack</p>
</li>
<li>
<p>Homograph attack</p>
</li>
<li>
<p>Dictionary attack</p>
</li>
</ul>
<h3><a id="user-content-sources" class="anchor" aria-hidden="true" href="https://github.com/FFagerlund/kyberturvallisuuden-dokumentaatio-ja-harjoitukset/wiki/Teht%C3%A4v%C3%A4#sources"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Sources</h3>
<ul>
<li><a href="https://interestingengineering.com/innovation/11-cryptographic-methods-that-marked-history-from-the-caesar-cipher-to-enigma-code-and-beyond" rel="nofollow">Salauksen historia</a></li>
<li><a href="https://www.secmeter.com/salakirjoitusmenetelmat.html" rel="nofollow">salakirjoitusmenetelmät</a></li>
</ul>1. Mitä tarkoittaa kryptojärjestelmä? Millaisista erilaisista algoritmeista kryptojärjestelmä koostuu? Mikä on kunkin algoritmin tehtävä kryptosysteemissä? (engl. Cryptosystem)

Kryptojärjestelmä on malli/rakenne, joka salaa tietoa lähettäjältä vastaanottajalle. Se koostuu algoritmeistä: yksi salausavaimen generointiin (encrypt) ja viestin salaukseen ja yksi viestin purkamiseen (decryption).

Kryptaus muuntaa tekstin ns. salatekstiksi (ciphertext), eli tavallinen selkokielinen teksti salataan matemaattisen algoritmin avulla.

Untitled Diagramm drawio

image
2. Millaisia erilaisia kryptojärjestelmiä historian saatossa on ollut? Mitä samaa ja mitä eriä niissä on? Mitä eroa on esimerkiksi symmetrisessä ja epäsymmetrisessä salauksessa?
Caesar Shift

Rooman armeija käytti Caesar Shift -salausta eli kirjain korvataan toisella kirjaimella. Vastaanottajalla täytyy olla tieto siitä, että mikä kirjain korvataan milläkin kirjaimella.

Salakirjoitus on tavallinen aakkosto, jota on käännetty vasemmalle tai oikealle tietyn määrän. Esimerkiksi tässä on Caesar-salaus, joka käyttää kolmen paikan kiertoa vasemmalle, mikä vastaa 23:n siirtoa oikealle.

image
The Enigma Code

Enigma oli salauslaite, jota natsi-Saksan sotilaskomento käytti koodaamaan strategisia viestejä ennen toista maailmansotaa ja sen aikana.

Enigma-kone tuotti koodattuja viestejä. Kirjoituskoneen kaltaisen näppäimistön sähköiset signaalit ohjattiin useiden pyörivien pyörien sekä liitäntälevyn läpi, jotka salasivat lähtöä, mutta tekivät sen tavalla, joka oli tulkittavissa oikeilla asetuksilla. Kaikilla koneen käyttäjillä piti olla joka aamu samat asetukset sillä salausta muutettiin päivittäin.

Matemaatikko Marian Rejewski päätteli Enigman pyörien sisällä olevan johdotuskuvion Ranskan salaisen palvelun toimittamien Enigman käyttöohjeiden avulla.

image image
Erot ja yhtäläisyydet
Erot 	yhtäläisyydet
salaustekniikka 	pystyy murtamaan
Eri purkutapa 	vastaanottajalla purkuavain

    Symmetrinen avaimen salaus: Käyttää samaa avainta viestin salaukseen ja salauksen purkamiseen.
    Epäsymmetrisen avaimen salaus: Käyttää kahta eri avainta viestin salaamiseen ja salauksen purkamiseen.

    Vanhat salaustekniikat käyttävät yleensä symmetristä salausta.

3. Mihin perustuu väite, että jokin kryptosysteemi on turvallinen tai turvaton?

Väite perustuu siihen, että kryptosysteemi on turvaton, jos se on helppo murtaa (käytetään heikkoa salausta ja salausavaimia) ja turvallinen jos se on vaikea murtaa (käytetään esim. epäsymmetristä salausta).
4. Mitä tarkoittaa yksisuuntainen funktio ja miten se toimii? Miksi ja mihin yksisuuntaisia funktioita käytetään?

Yleisesti sanottuna funktio on yksisuuntainen, jos funktio X:n on helppo toteuttaa Y, mutta vaikea invertoida sitä.

Niitä käytetään viestien todentamisessa ja digitaalisissa allekirjoituksissa.
5. Millaisia erilaisia hyökkäyksiä kryptosysteemejä kohtaan voidaan tehdä? Mitä seuraavat hyökkäystyypit ovat? Mitä ja mihin niitä käytetään? (crypto-it.net/eng/attacks ja https://www.opensourceforu.com/2013/05/cyber-attacks-explained-cryptographic-attacks/ )

    known-plaintext attack

KPA on salausanalyysin hyökkäysmalli, jossa hyökkääjällä on pääsy sekä selkeään tekstiin että sen salattuun versioon (salateksti).Sitä käytetään paljastamaan lisää salaisia ​​tietoja, kuten salaisia ​​avaimia ja koodikirjoja.

    chosen-plaintext attack

CPA on salausanalyysin hyökkäysmalli, joka olettaa, että hyökkääjä voi saada salaustekstit selväkielisille teksteille. Hyökkäyksen tavoitteena on saada tietoa, joka vähentää salausjärjestelmän turvallisuutta.

    ciphertext-only attack

COA on salausanalyysin hyökkäysmalli, jossa hyökkääjällä oletetaan olevan pääsy vain salatekstien joukkoon.

    chosen-key attack

    Brute force

    DoS/DDoS

    man-in-the-middle

    attack on two-time pad

    KRACK attack

    Frequency analysis

    Meet-in-the-middle attack

    Replay attack

    Homograph attack

    Dictionary attack

Sources

    [Salauksen historia](https://interestingengineering.com/innovation/11-cryptographic-methods-that-marked-history-from-the-caesar-cipher-to-enigma-code-and-beyond)
    [salakirjoitusmenetelmät](https://www.secmeter.com/salakirjoitusmenetelmat.html)
