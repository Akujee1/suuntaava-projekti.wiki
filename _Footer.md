Tehtävänä oli toteuttaa client, joka toimii itsenäisesti pilvessä ja jolla saadaan anturidata välitettyä Mongodb Atlakseen. Liitin havainnollistavia kuvia repoon.

heroku logs --tail.png näyttää pitkän aikavälin jatkuvaa sensoridatan tallentumista, kun sovellus on jatkuvasti käynnissä.
Heroku logs 1.png näyttää, kuinka Heroku-sovellus käynnistyy ja ottaa käyttöön mqtt_mongo.js-tiedoston. 
heroku logs 2.png näkyy tallennuksen ohjaus Node-REDin kautta. Kuvassa havainnollistetaan ilmoitus kun tallennus on päällä. 
heroku logs 3.png näkyy ilmoitus, joka tulee kun tallennus on pois päältä. 
cicd.bat.png näkyy cicd.bat toiminta. 
Nodered flow.png esitetään toteutettu flow. 
mongodb.png näkyy mongodb collection. 
heroku metrics.png esittää sovelluksen suorituskykymittareita. 
pCount.png esittää mongodb kuvaajan, jossa dataa on otettu talteen vuorokauden ajan. 
CO2.png esittää mongodb kuvaajan, jossa dataa on otettu talteen vuorokauden ajan. 
T.png esittää mongodb kuvaajan, jossa dataa on otettu talteen vuorokauden ajan. 
H.png esittää mongodb kuvaajan, jossa dataa on otettu talteen vuorokauden ajan. 
DP.png esittää mongodb kuvaajan, jossa dataa on otettu talteen vuorokauden ajan.