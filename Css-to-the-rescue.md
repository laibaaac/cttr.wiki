**Welkom bij mijn wiki voor het vak CTTR!**

Hier ga ik de aankomende weken mijn proces vastleggen en verschillende experimenten uitvoeren met css.

# Opdracht
Wij mochten uit 3 opdrachten kiezen, bij alle opdrachten mogen we alleen css gebruiken, geen js. Ik heb voor de opdracht interactief vuurwerkshow gekozen. Daar moeten wij een interactief vuurwerkshow animeren, maar het mag niet de basic vuurwerkshow zijn, het moet iets aparts zijn. Daarnaast moeten wij ook met de nieuwe features van css experimenteren. 

De aankomende weken ga ik aan deze opdracht werken, hoe ik een leuke out of ordinary vuurwerkshow kan maken. 

# Concept
Na lang onderzoeken welke soort vuurwerk ik kan uitwerken, heb ik een eureka moment gehad. 
Ik ga voor deze opdracht een vuur danser uitwerken, zij zien er ook heel gaaf uit en er komen verschillende vonken vanuit de fakkels.
Ik ga de vuurdanser laten dansen met de fakkels en verschillende bewegingen laten uitvoeren, waardoor het interactief blijft. 

# Storyboard
Om het concept beter te begrijpen en makkelijker te animeren heb ik een storyboard gemaakt. 
![Frame 1](https://user-images.githubusercontent.com/94360732/219032183-60b324dc-1cda-42f1-871f-c46a18b40938.png)

# CSS elementen & leerdoelen
De volgende css elementen ga ik gebruiken voor mijn project:
* gradient
* Vormen maken 
* positioneren
* has selector / checkbox (interactief)
* box shadow 
* Advanced keyframes

Ik ga voor het eerst gebruik maken van sommige elementen (zoals vormen maken, gradients, has selector, etc) en ook elementen die ik eerder heb gebruikt maar niet zo goed erin was (keyframes, positioneren. De aankomende weken ga ik hierop focussen. 

# Error
Tijdens het maken van dit project kwam ik een paar problemen tegen. Hier geef ik een korte samenvatting;

* Het maken van de vuurballen (een vuur maken)
> Het maken van de vuurballen vond ik nog wel wat lastig, er waren verschillende manieren om het vuur te maken (op de balletjes), ik heb er uiteindelijk gekozen om linear gradients en box shadows te gebruiken om een niet zo realistische vuur te maken. Tijdens het toepassen van de gradients en box shadows heb ik ontzettend veel geleerd.

* Animatie van de stokjes (wanneer ze naar boven gaan) 
> Dit was best wel moeilijk voor mij, ik begreep maar niet hoe ik de stokjes omhoog en omlaag moest bewegen. Na wat piekeren kwam ik op het idee om keyframes te gebruiken (dus een animatie) om de stokjes verschillende animaties te laten doen. Ik heb eerder alleen keyframes gebruikt om een button te animeren. Dit was de eerste keer dat ik zo geavanceerd met keyframes ging werken. 

* Meerdere animaties op 1 object
> Na het maken van verschillend keyframes wist ik alleen hoe je 1 keyframe op een object zet, hoe zet je dan verschillende keyframes op 1 object? Dan hebben we te maken met het nesten van keyframes, zo heb ik het in mijn code toegepast

`body > div:nth-of-type(2){
    left: 50%;
    transform: translate(-30px, 20px) rotate(50deg);
    animation-name: naarBovenRechts, draaiRechts;
  }`


* Verschillende gradients gebruiken
> Dit brengt mij op nog een probleem, hoe kan ik nou verschillende gradients gebruiken op 1 object. 
Voor mijn project gebruik ik 2 soorten gradients, de 1e is het stokje met vuur en bij de 2e wordt het vuur geblust. 

Ik heb het zo in mijn code toegepast
`body:has(#play-animatie:checked) > div div:nth-of-type(1),
  body:has(#play-animatie:checked) > div div:nth-of-type(3){
    animation-name: vlammetje, brandBlussen;
    animation-duration: 2s, 3s;
    animation-delay: 0s, 4s;
    animation-direction: alternate;
    animation-play-state: running;
    animation-fill-mode: forwards, forwards;
  }`

`@keyframes brandBlussen {
  0%{
    background-image: linear-gradient(to right, #600101, #8a1202 60%, #aa2600 100%);
      box-shadow: 
        0 0 30px 5px rgba(244,110,28,0.8),
        0 0 20px 10px rgba(244,110,28,0.6),
        0 0 30px 15px rgba(244,110,28,0.3);
  }
  25% {
    background-image: linear-gradient(to right, #bababa, #8a1202 70%, #aa2600 100%);
    box-shadow: 
      0 0 30px 5px rgba(244,110,28,0.8),
      0 0 20px 10px rgba(244,110,28,0.6),
      0 0 30px 15px rgba(244,110,28,0.3);
  }
  50% {
    background-image: linear-gradient(to right, #bababa, #8a1202 80%, #aa2600 100%);
    box-shadow: 
      0 0 30px 5px rgba(244,110,28,0.8),
      0 0 30px 15px rgba(244,110,28,0.3);
  }
  75%{
    background-image: linear-gradient(to right, #bababa, #8a1202 98%, #aa2600 100%);
    box-shadow: 
      0 0 30px 5px rgba(244,110,28,0.8),
      0 0 30px 15px rgba(244,110,28,0.3);
  }
  100%{
    background: #bababa;
    box-shadow: unset;
  }
}
`
# Could have
Als ik nog meer de tijd had, zou ik willen focussen op het creëren van realistische objecten. Ik wou graag een realistische vuur maken tijdens dit project, maar het makkelijk gezegd dan gedaan. Ik was best wel een aantal dagen ermee bezig, voordat ik besloot om het met gradients en box shadow te maken. Als ik de tijd had zou ik zeker dit willen uitwerken

# Reflectie 
De afgelopen heb ik ontzettend veel geleerd op verschillende gebieden van css!
Ik heb voor het eerst gewerkt met de has property (de nieuwste property van 2023), dit vond ik heel interessant, namelijk ipv de > kan je has gebruiken om je code wat overzichtelijker te houden. 
Verder ben ik gaan verdiepen in keyframes, ik heb meer complexe keyframes kunnen bouwen animation timing function, gradient en box shadows. Dit was nog goed puzzelen, maar gelukkig heb ik goed werkende animaties!
Al met al ben ik ontzettend blij met het eindproduct en ga ik zeker mijn opgebouwde kennis in toekomstige projecten toepassen (portfolio en minor)! 
<img width="1439" alt="Schermafbeelding 2023-03-09 om 03 35 29" src="https://user-images.githubusercontent.com/94360732/223901303-cd24f594-c02a-426a-b4d1-27e8d90295e8.png">



# bronnen
* https://freefrontend.com/css-fire-animation/
* https://www.matuzo.at/blog/2022/100daysof-day6/
* https://webkit.org/blog/13096/css-has-pseudo-class/
* htmlcolorcodes.com 
* https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations
* https://developer.mozilla.org/en-US/docs/Web/CSS/animation-fill-mode
* https://matthewlein.com/tools/ceaser



