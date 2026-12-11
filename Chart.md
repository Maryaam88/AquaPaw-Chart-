# AquaPaw Chart

## Chart & veckans lärdomar   

Chart används för att presentera information och data i form av diagram.  
Det gör det enklare att förstå, jämföra och analysera olika värden.   Det finns olika typer av diagram, till exempel stapeldiagram, linjediagram och cirkeldiagram.  
Med hjälp av HTML, CSS och JavaScript kan man skapa och anpassa diagram.  
Under veckan har vi lärt oss grunderna i Chart och hur man använder det för att presentera data på ett tydligt och visuellt sätt.  



## Verktyg och kodstruktur 
 
## CDN 

CDN gör att vi kan hämta färdiga bibliotek utan att installera dom lokalt.
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.6.3/dist/chart.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chartjs-plugin-annotation@3.1.0/dist/chartjs-plugin-annotation.min.js"></script>
```

## HTML

Skapar platsen där diagrammet visas med ett canvas element. 
```html
<canvas id="myChart"></canvas>
```
## JavaScript 

Skapa diagrammet, lägga in data och bestämma dess utseende.
```const ctx = document.getElementById("myChart");
const myType = "bar";
const myValues = [200, 160, 175, 200, 150, 155, 180];
```

## Chart.js

Vi använde oss av chart.js för att skapa stapeldiagrammet. 
```javascript
new Chart(ctx, myChartConfig);
```
## Chart.js Annotation Plugin

Vi använde tillägget för att skapa ett referensområde mellan 100 och 250 ml.
```javascript
referensomrade: {
    type: 'box',
    yMin: 100,
    yMax: 250
}
```

## CSS

Vi använde CSS för att anpassa diagrammets storlek, placering och utseende.
```css
.chart-container {
    position: relative;
    width: 90%;
    max-width: 600px;
    aspect-ratio: 1;
    height: auto;
    margin: 20px auto;
    padding: 8px;
    box-sizing: border-box;
    background-color: #FBF3EA;
    border-radius: 7px;
}
```

## Kod


Kod för diagrammet

``` javascript
const ctx = document.getElementById("myChart");

const myType = "bar";

const myLabels = ["MÅN", "TIS", "ONS", "TOR", "FRE", "LöR", "SÖN"];

const myValues = [200, 160, 175, 200, 150, 155, 180];

const myChartConfig = {
  type: myType,

  data: {
    labels: myLabels,

    datasets: [{
      label: 'Vattenintag ml',
      data: myValues,
      backgroundColor: '#8D7DBD',
      borderRadius: 4
    }]
  },

  options: {
    plugins: {
      annotation: {
        annotations: {
          referensomrade: {
            type: 'box',
            yMin: 100,
            yMax: 250,
            backgroundColor: 'rgba(0, 107, 104, 0.15)',
            borderColor: '#006B68',
            borderWidth: 1,
            drawTime: 'beforeDatasetsDraw'
          }
        }
      }
    },

    scales: {
      y: {
        min: 0,
        max: 300,
        ticks: {
          stepSize: 50
        }
      }
    }
  }
};

new Chart(ctx, myChartConfig);
```


## Vårt diagram 

<img width="605" height="603" alt="Diagram" src="https://github.com/user-attachments/assets/ed0ba405-8209-4393-a1d7-dcc17949f4a6" />
