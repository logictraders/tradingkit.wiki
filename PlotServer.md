El fichero **"plot_server.py"** se debe ejecutar antes de ejecutar la estrategia ya que debe guardar los eventos desde el principio.

Una vez se a ejecutado la estrategia se puede consultar el grafico en tiempo real abriendo el fichero **"/tradingkit/display/highstock/lib/live.html"** (habra que publicarlo).

El funcionamiento es el siguiente:

> El servidor recibe eventos de HighchartPlotter y los guarda y envia los nuevos eventos a los clientes registrados.

> Cuando se abre navegador (**live.html**) este se conecta al servidor se registra y pide los datos historicos almacenados. 

El servidor diferencia entre varias acciones: 

1. Produce (evento enviado desde el plotter con datos nuevos)

2. Register (enviado por el browser para registrarse al alas notificaciones)

3. Start (enviado por el browser para pedir el historial al inicio)