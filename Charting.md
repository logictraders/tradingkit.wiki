# PlotServer
El fichero **"plot_server.py"** se debe ejecutar antes de ejecutar la estrategia ya que debe guardar los eventos desde el principio.

En la imagen de abajo se pueden ver los 3 componentes involucrados y el numero que aparece delante del nombre indica el orden de ejecución.

Una vez se a ejecutado la estrategia se puede consultar el gráfico en tiempo real abriendo el fichero **"live.html"**  (habrá que publicarlo).

## Comandos:
1. server: python /tradingkit/display/highstock/server/plot_server.py

2. estrategia: de la manera habitual (tk --help)

3. chart: google-chrome /tradingkit/display/highstock/lib/live.html

Como se puede ver en la imagen el funcionamiento es el siguiente:

> El servidor recibe eventos de HighchartPlotter (Produce), los guarda en la variable **Data** y envía los nuevos eventos a los clientes registrados.

> Cuando se abre navegador (**live.html**) este se conecta al servidor se registra, pide los datos históricos almacenados en la variable **Data** y espera nuevas actualizaciones **New data**. 

El servidor diferencia entre varias acciones: 

1. Produce (evento enviado desde el plotter con datos nuevos)

2. Register (enviado por el browser para registrarse al alas notificaciones)

3. Start (enviado por el browser para pedir el historial al inicio)

![server](https://user-images.githubusercontent.com/15108668/83263535-0dc41080-a1bf-11ea-8ea1-bf9e68bbd2ed.PNG)