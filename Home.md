# Verkefni 5 (10%)

## 5.1

1. Hnappurinn var hvort sem er tengdur í 5V, svo ef að hann er tengdur við 5V í tvo staði getur hann ekki breytt straumnum í neina leið, svo ljósið verður alltaf kveikt.
2. Hnappurinn er tengdur við GND og 5V, og með því var hann partur af hringinum af rafmagni og gat byrjar og stöðvað straum í gegnum hringinn, en ef það var bara tengt við 5V þá getur það ekkert breytt lengur í straumnum.
3. [kóði](https://github.com/ghrafn/VERK-Verkefni6/blob/master/verk1.ino)
 
[![Pushbutton] (https://img.youtube.com/vi/KueqF9VWbYA/0.jpg) (https://www.youtube.com/watch?v=KueqF9VWbYA)]

## 5.2

1. 10 bit ADC tekur við ákveðin straum og getur convertað það í tölu frá 0-1023 (1023 í Binary er 1111111111, og 1111111111 er 10 bit)
2. Digital skynjari tekur inn ákveðnar upplýsingar (hve mikið ljós er, hitastig, input frá notanda með rofa o.s.f.v.), breytir það í ákveðinn straum og sendir það í Arduino brettið í analog, og analog breytir því í tölu frá 0-1023
 
[![Potentiometer] (https://img.youtube.com/vi/r1iHNC0lMBo/0.jpg) (https://www.youtube.com/watch?v=r1iHNC0lMBo)

## 5.3
1. baud er bit hraði, sem er hve mörg bit það tekur á sekúndu, ef að bit hraðinn er ekki sama og það sem tengist við analog-ið þá virkar það ekki. Alveg eins og þegar 2 men eru að hlaupa hlið við, þá þurfa þeir að hlaupa á sama hraða til að geta spjallað, annars verða þeir of langt í burtu frá hvort öðru og geta ekki heyrt í hvort öðrum


## 5.4
1. AnalogRead er 10-bit vél, svo það getur fengið hluti frá 0-1023, en AnalogWrite er 8-bit, svo það getur bara fengið hluti frá 0-255, svo AnalogRead tekur inn eitthvað frá 0-1023 og map breytir því í eitthvað sem er frá 0-255 fyrir AnalogWrite.

## 5.5
1. [kóði](https://github.com/ghrafn/VERK-Verkefni6/blob/master/verk2.ino)
2. pulsein() býður eftir t.d. HIGH straum, svo það býður eftir að straumurinn verður LOW, svo HIGH, telur hve lengi það er HIGH, svo verður LOW aftur, ef að það verður ekki LOW aftur fyrir timeout-ið þá skilar það inn 0, timeout er þá hve lengi það bíður fyrir LOW aftur áður en það annaðhvort skilar inn 0 eða skilar inn venjulega inputinu.
 
[![Ultrasonic] (https://img.youtube.com/vi/Z3bgS269umA/0.jpg) (https://www.youtube.com/watch?v=Z3bgS269umA)

## 5.6
1. Rafþéttirnir jafna spennuna við upphafs hreyfingu á servo motor. Það þarf samt að passa sig á að tengja það við   réttar snúrur, annars geta rafþéttir sprungið og eyðilagst.
2. Servó mótor er ákveðin tegund mótor sem hefur upphaf og enda punkt sem nær bara hálfan hring, það er hægt að segja mótorinum nákvæmlega hvaða staðsetningu það á að fara í þessum hálfa hring.

## 5.7
1. Duty Cycle segir um hlutfall tíðninar frá arduino-inu, það er með ákveðin tíðni (segjum 500hz) og það getur gefið t.d. 50% af því (sem er þá 250hz)	
2. Hertz mælir tíðni sveifla, t.d. ljós/hljóð-tíðni
