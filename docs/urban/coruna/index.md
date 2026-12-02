# Urbano de A Coruña

El transporte urbano de A Coruña consiste en un servicio de autobuses urbanos prestado por [Tranvias Coruña](https://tranviascoruna.com), en régimen de concesión por parte del Concello de A Coruña, en precario desde 2025.

## Datos estáticos

Los datos de las líneas de autobuses urbanos de A Coruña se pueden obtener en formato GTFS desde el [NAP](../other/nap.md) del Ministerio de Transportes y Movilidad Sostenible. La URL del dataset es <https://nap.transportes.gob.es/Files/Detail/1376>.

Además, el Concello dispone de un servidor FTP con el historial de feeds GTFS para el ayuntamiento, al que se puede acceder a través de `ftp://tranviasro:TR4nV14S.ro@ftp.coruna.es/`.

El feed GTFS solo incluye los archivos obligatorios `agency.txt`, `routes.txt`, `trips.txt`, `stops.txt`, `stop_times.txt`, `calendar.txt` y `calendar_dates.txt` y, también, `shapes.txt`.

## Datos en tiempo real

Esta página documenta la API que utiliza la página [iTranvías](https://itranvias.com) de la [Compañía de Tranvías de **La** Coruña](https://tranviascoruna.com).

!!! warning "Aviso"
    Es posible que no se hayan descubierto todas la funcionalidades, o que haya maneras diferentes de utilizar los parámetros para obtener otros resultados o información adicional. Esta es la mejor apuesta sobre el funcionamiento de la API según lo observado a través de la página de *iTranvias* y una pequeña investigación

### Contenidos

- [Información general]: Datos generales sobre el sistema de transporte
    - [Líneas]: Líneas y sus recorridos
    - [Paradas]: Paradas y las rutas que pasan por las mismas
    - [Enlaces]: Enlaces permitidos y su coste
    - [Precios]: Tarifas disponibles
- [Paradas]: Próximos buses para una parada
- [Líneas]: Información sobre una línea
    - Posición de los buses sobre el recorrido
    - Posición geográfica de los buses
    - Horas de salida
    - Trazado de una línea
