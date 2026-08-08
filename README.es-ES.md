

> :warning: **ADVERTENCIA:** Este paquete no funciona y no debería utilizarse ya que Yahoo! cerró YQL. Por favor, considere usar [rss-parser](https://github.com/rbren/rss-parser).



[![GitHub version](https://badge.fury.io/gh/andretf%2Fnanofeed.svg)](https://badge.fury.io/gh/andretf%2Fnanofeed)
[![Code Climate](https://codeclimate.com/github/andretf/nanofeed/badges/gpa.svg)](https://codeclimate.com/github/andretf/nanofeed)
[![Build Status](https://travis-ci.org/andretf/nanofeed.svg?branch=master)](https://travis-ci.org/andretf/nanofeed)
[![Test Coverage](https://codeclimate.com/github/andretf/nanofeed/badges/coverage.svg)](https://codeclimate.com/github/andretf/nanofeed/coverage)

# nanofeed

#### Cliente minimalista para análisis de feeds RSS construido en JavaScript.

Sin dependencias de bibliotecas.<br>
Solicitudes asíncronas.<br>
Múltiples fuentes de feeds.<br>
Múltiples llamadas sucesivas e independientes.<br>
Utiliza la [Plataforma Yahoo! YQL](https://developer.yahoo.com/yql).<br>
Ampliamente soportado por los navegadores.

## ADVERTENCIA

nanofeed es una biblioteca de frontend que depende de la API de Yahoo Query para obtener contenido RSS. Actualmente no funciona ya que Yahoo cerró el servicio. Requiere algunas modificaciones para utilizar otros servicios y permitir al usuario cambiarlos.

## Instalación

Se recomienda usar un CDN:

```HTML
<script src="https://www.jsdelivr.com/package/npm/nanofeed@1/dist/nanofeed.min.js"></script>
```

o un gestor de paquetes:

    $ yarn add nanofeed
    $ pnpm i -D nanofeed

## Ejemplos

```javascript
// mínimo
nanofeed.fetch(url, function(items) {
  console.log(items)
})

// Múltiples fuentes de feeds
nanofeed.fetch([socialFeedUrl, newsFeedUrl], addFeedItems)

// Llamadas sucesivas
nanofeed
  .fetch([socialFeedUrl, newsFeedUrl], addFeedItems)
  .fetch(weatherFeedUrl, addWeatherFeedItems)

// La función de devolución de llamada recibe un array de elementos obtenidos del feed
function callback(items) {
  items.forEach(function(x) {
    var newItemHtml = '<li>' + items.title + ' - ' + item.date + '</li>'
    document.getElementById('feed').innerHTML += newItemHtml
  })
}

// Establecer opciones para una llamada a función
nanofeed.fetch(
  url,
  {
    fields: ['title', 'date'],
    qty: 15
  },
  callback
)

// o globalmente para todas las llamadas a función
nanofeed.options = {
  fields: ['title', 'date'],
  qty: 15
}
nanofeed.fetch(url, callback)
nanofeed.fetch(weatherFeedUrl, addWeatherFeedItems)
```

## Documentación

#### `nanofeed.fetch(feed_url, [options,] success_callback)`

| parámetro        | tipo                   | requerido | descripción                                                |
| ---------------- | ---------------------- | --------- | ---------------------------------------------------------- |
| feed_url         | string \| string array | sí        | URL(s) absoluta(s) del(os) feed(s) RSS.                    |
| options          | object                 | no        | Opciones sobre el formato del resultado devuelto por las fuentes de feed. |
| success_callback | function(data)         | sí        | Función de devolución de llamada invocada al tener éxito.  |

#### Parámetros de opciones

| atributo | tipo         | predeterminado    | acepta                                                           | descripción                                |
| -------- | ------------ | ----------------- | ---------------------------------------------------------------- | ------------------------------------------ |
| fields   | string array | ['title', 'link'] | title, link, date, description                                   | Campos a devolver de la(s) fuente(s) de feed. |
| qty      | integer      | 5                 | enteros positivos <br>(limitados por la fuente de feed o la API de Yahoo Feed) | Cantidad de entradas de feed a devolver.   |

#### Función de devolución de llamada invocada al tener éxito:<br>

Devuelve como parámetro la lista de entradas del feed ordenadas por fecha de publicación más reciente.
Array de objetos:

| atributo    | tipo   |
| ----------- | ------ |
| title       | string |
| link        | string |
| pubDate     | date   |
| description | string |

Para más documentación, consulte las especificaciones.

## Especificaciones y Pruebas

- en el proyecto:
  - [spec/specs.js](https://github.com/andretf/nanofeed/blob/master/spec/specs.js) (código fuente)
  - [spec/specRunner.html](https://github.com/andretf/nanofeed/blob/master/spec/specRunner.html) (interfaz HTML)
- en línea:
  - https://andretf.github.io/nanofeed/spec
  - https://andretf.github.io/nanofeed/spec/specs.js

La cobertura detallada del código está disponible en https://andretf.github.io/nanofeed/spec/coverage.

## Autoría

- Andre Figueiredo \<andretf.inf@gmail.com\>
