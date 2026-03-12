# AI Bot System

## Overzicht

Het AI-systeem bestuurt bots die door het level navigeren en deelnemen aan de obstacle course.  
De bots gebruiken **NavMesh pathfinding**, kunnen **platforms springen**, **obstacles interacten** en volgen **patrolpunten** om de speler te challengen.

Het doel van dit systeem is om het level levendiger en uitdagender te maken door bots te laten bewegen alsof ze echte spelers zijn.

---

## Class Diagram

![AI Class Diagram](https://raw.githubusercontent.com/IvoBergen/ProefExamenRepo/develop/ReadMEFiles/AIClassDiagram.png)


Het klassendiagram hierboven laat zien hoe de verschillende AI-scripts samenwerken om de bot te laten bewegen, springen en reageren op het level.

---

## Belangrijkste verantwoordelijkheden

### AIMoveNavMesh

Verantwoordelijk voor de **basisbeweging van de AI**.

Taken:

- Laat de AI navigeren via **Unity NavMesh**
- Beweegt de AI tussen **patrol locaties**
- Stuurt animaties aan zoals lopen
- Controleert of de AI kan bewegen of tijdelijk moet stoppen (bijvoorbeeld tijdens springen)

---

### AIPlatformJump

Dit script zorgt ervoor dat de AI **platforms kan springen**.

Taken:

- Detecteert wanneer de AI een **jump trigger** bereikt
- Start een **jump animatie**
- Schakelt tijdelijk de **NavMeshAgent uit**
- Verplaatst de AI naar het doelplatform
- Activeert de agent weer na de landing

Extra functionaliteit:

- Kans dat de AI een sprong **faalt**
- Ondersteuning voor **moving platforms** (parenting)

---

### KnockbackObstacle

Dit script wordt gebruikt voor **obstacles die de speler of AI wegduwen**.

Taken:

- Detecteert wanneer een object een **trigger collider** raakt
- Past een **knockback force** toe
- Wordt gebruikt in obstacle levels om bots van platforms te duwen

---
## Visual Sheet – AI Bot System

![AI Visual Sheet](https://raw.githubusercontent.com/IvoBergen/ProefExamenRepo/develop/ReadMEFiles/Bot-MovementBWP-VWO-Visualsheet.png)

De visual sheet toont de gameplay flow van het AI-systeem.
https://github.com/IvoBergen/ProefExamenRepo/blob/develop/ReadMEFiles/Bot-MovementBWP-VWO-Visualsheet.png
De visual sheet toont de gameplay flow van het AI-systeem.

---

## Gameplay Flow

1. AI spawnt in het level  
2. `AIMoveNavMesh` start en kiest het eerste **patrol punt**  
3. AI beweegt via **NavMesh pathfinding**  
4. AI bereikt een **jump trigger**  
5. `AIPlatformJump` start de **jump animatie**  
6. NavMeshAgent wordt tijdelijk uitgeschakeld  
7. AI springt naar het doelplatform  
8. NavMeshAgent wordt opnieuw geactiveerd  
9. AI vervolgt zijn route door het level  

---

## Functionaliteit: Platform Springen

In de obstacle course moeten bots **platforms kunnen oversteken**.  
Dit gebeurt via speciale **jump triggers** die het `AIPlatformJump` script activeren.

Waarom dit belangrijk is:

- Zorgt ervoor dat bots **complexe levels kunnen navigeren**
- Maakt AI vergelijkbaar met **echte spelers**
- Voorkomt dat bots vastlopen bij gaps of platforms

### Wat gebeurt er bij een jump?

Wanneer een AI een **jump trigger** raakt:

1. Jump animatie start  
2. NavMeshAgent wordt tijdelijk uitgeschakeld  
3. AI beweegt naar het doelplatform via een jump movement  
4. Na landing wordt de NavMeshAgent weer geactiveerd  
5. AI vervolgt zijn patrol route  

---

## Obstacles en Interactie

Bots moeten kunnen reageren op obstacles in het level.

Voorbeelden:

- **Knockback obstacles** duwen bots van platforms
- **Moving platforms** kunnen bots meenemen via parenting
- **Triggers** kunnen specifieke AI acties starten (zoals springen)

Dit zorgt ervoor dat de AI **dynamisch reageert op het leveldesign**.

---

## Waarom dit systeem belangrijk is

Het AI-systeem draagt bij aan:

- Meer **levendige gameplay**
- Extra **uitdaging voor de speler**
- Bots die **realistisch door het level bewegen**
- Ondersteuning voor **obstacle course level design**

Door het combineren van **NavMesh navigatie, jump mechanics en obstacle interacties** ontstaat een AI die het level kan spelen op een manier die lijkt op echte spelers.