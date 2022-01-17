## Onbekende bronnen Toestaan

Belangrijk is om voordat je gaat beginnen op de VR onbekende bronnen toe te staan. Dit doe je door met de telefoon te verbinden met de Quest 1 via de Oculus app. Wanneer je bent verbonden kun je naar je apparaten gaan, de oculus quest aanklikken en hier onbekende bronnen toestaan.

## Unity VR klaar zetten
Wanneer je Unity hebt gedownload en je zo de app kan bouwen zijn er een aantal dingen die je moet doen voor je kunt beginnen met het ontwikkelen van je applicatie/game. (Unity 2019)

### Stap 1: VR Ready
Om te beginnen moet je in **Window > Package Manager > Packages: Unity Registry > XR Plugin Management** en installeer je deze. Vervolgens ga je naar **edit > project settings > XR Plug-In Management** de providers Oculus en Windows Mixed Reality aanvinkt.

### Stap 2: Camera
Om te zorgen dat je in VR kan kijken en niet gewoon een plat beeld krijgt op je VR moet je de camera aanpassen. Dit doe je door op de rechter muisknop te klikken en 'create empty' te selecteren. Noem deze **XR Rig**. Voeg in XR Rig nog een Create Empty toe en noem deze **Floor Offset**. ze bij beide de positie op **0, 0, 0**. Sleep vervolgens de Main Camera in Floor Offset en voeg een component toe genaamd **Tracked Posed Driver**

### Stap 3: Handen!
Na het goed zetten van de camera is het tijd om handen toe te voegen. De handen die ik heb gebruik heb ik gedownload van de officiele Oculus website. [https://developer.oculus.com/downloads/package/oculus-hand-models/?locale=nl_NL](https://developer.oculus.com/downloads/package/oculus-hand-models/?locale=nl_NL). 

Na het downloaden kun je deze in een map in de assets plaatsen. Voeg een **Left hand** en **Right Hand** toe als 'Create Empty'. Voeg in deze nog een keer een Create toe genaamd **Hand**. Sleep nu de rechter en linker hand naar het game object hand toe. Voeg nu bij beide handen het component **Tracked Posed Driver** toe. Pas **Device** aan naar XR Controller en **Pose Source** naar Left controller en Right controller.

### Stap 4: Testen!
Door boven in het menu op play te klikken kun je nu testen wat je ziet. Tot nu toe kun je in de omgeving rondlopen (Nog niet met de controllers, maar wel in je gebied.) en je handen zien die met de controller mee gaan.