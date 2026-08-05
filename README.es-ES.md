

# gocache

[![Go Report Card](https://goreportcard.com/badge/github.com/alejandro-carstens/gocache)](https://goreportcard.com/report/github.com/alejandro-carstens/gocache)
[![Build Status](https://travis-ci.org/alejandro-carstens/gocache.svg?branch=master)](https://travis-ci.org/alejandro-carstens/gocache)
[![GoDoc](https://godoc.org/github.com/alejandro-carstens/golavel-cache?status.svg)](https://godoc.org/github.com/alejandro-carstens/gocache)
[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/alejandro-carstens/golavel-cache/blob/master/LICENSE)

Inspirado en la implementación de [Laravel Cache](https://github.com/laravel/framework/tree/9.x/src/Illuminate/Cache), este paquete proporciona un sistema de caché agnóstico al almacén mediante una interfaz expresiva y unificada que permite una capa de abstracción entre diferentes controladores de almacén de datos y tu aplicación. Esto permite que cada almacén se use indistintamente sin ningún cambio de código, aparte de la configuración programática del(los) almacén(es) deseado(s).

## Tabla de Contenidos
- [Instalación](#installation)
- [Configuración](#configuration)
- [Uso](#usage)
    - [Obtener una instancia de caché](#obtaining-a-cache-instance)
    - [Recuperar elementos de la caché](#retrieving-items-from-the-cache)
    - [Almacenar elementos en la caché](#storing-items-in-the-cache)
    - [Eliminar elementos de la caché](#removing-items-from-the-cache)
- [Etiquetas de caché](#cache-tags)
    - [Almacenar elementos con etiquetas de caché](#storing-cache-tagged-items)
    - [Acceder a elementos con etiquetas de caché](#accessing-cache-tagged-items)
    - [Eliminar elementos de caché con etiquetas](#removing-tagged-cache-items)
- [Bloqueos atómicos](#atomic-locks)
- [Limitador de tasa](#rate-limiter)
    - [Uso](#usage-1)
- [Contribuir](#contributing)
- [Licencia](#liscense)

## Instalación
Para comenzar a usar este paquete en tu aplicación, simplemente ejecuta:`go get -u github.com/alejandro-carstens/gocache`

## Configuración

Este paquete admite 3 backends de forma nativa: [Redis](https://redis.io), [Memcached](https://memcached.org) y Local (vía [go-cache](https://github.com/patrickmn/go-cache)). Cada almacén tiene una configuración específica cuyos parámetros pueden consultarse fácilmente en las siguientes secciones de [GoDoc](https://pkg.go.dev/github.com/alejandro-carstens/gocache):
- [RedisConfig](https://pkg.go.dev/github.com/alejandro-carstens/gocache#RedisConfig)
- [MemcacheConfig](https://pkg.go.dev/github.com/alejandro-carstens/gocache#MemcacheConfig)
- [LocalConfig](https://pkg.go.dev/github.com/alejandro-carstens/gocache#LocalConfig)

## Uso

### Obtener una instancia de caché
Para instanciar una implementación de caché, simplemente llama a ```gocache.New``` con la configuración y el codificador deseados: 
```go
// Redis
cache, err := gocache.New(&gocache.RedisConfig{
    Prefix: "gocache:",
    Addr:   "localhost:6379",
}, encoder.JSON{})
// handle err

// Memcache
cache, err := gocache.New(&gocache.MemcacheConfig{
    Prefix:  "gocache:",
    Servers: []string{"127.0.0.1:11211"},
}, encoder.Msgpack{})
// handle err

// Local
cache, err := gocache.New(&gocache.LocalConfig{
    Prefix:          "gocache:",
    DefaultInterval: time.Second,
}, encoder.JSON{})
// handle err
```

### Recuperar elementos de la caché

Todos los métodos que incluyen el prefijo `Get` se utilizan para recuperar elementos de la caché. Si un elemento no existe en la caché para la clave proporcionada, se generará un error del tipo ```gocache.ErrNotFound```. Consulta los siguientes ejemplos:

```go

v, err := cache.GetFloat32("temperature")
// handle err

v, err := cache.GetFloat64("height")
// handle err

v, err := cache.GetInt("score")
// handle err

v, err := cache.GetInt64("counter")
// handle err

v, err := cache.GetString("username")
// handle err

v, err := cache.GetUint64("id")
// handle err

// GetBool will return false in the event of the cache entry being
// the string 'false', empty string, boolean false, string '0' or
// the number 0. The value v will be true otherwise.
v, err := cache.GetBool("active")
// handle err

// Get any type e.g. Movie{Name string, Views int64}
var m Movie
err := cache.Get("e.t.", &m)
// handle err

// Handle missed entry for key
v, err := cache.GetString("entry-not-found-key")
if errors.Is(gocache.ErrNotFound, err) {
    // handle err
}
```
El método ```Many``` también está disponible para recuperar múltiples registros de caché con una sola llamada. Los resultados de la invocación de ```Many``` se devolverán en un mapa de instancias de [gocache.Item](https://pkg.go.dev/github.com/alejandro-carstens/gocache#Item) indexadas por las claves de las entradas de caché recuperadas. Consulta el siguiente ejemplo:

```go
items, err := cache.Many("string", "uint64", "int", "int64", "float64", "float32", "any", "bool")
// handle err

for key, item := range items {
    switch key:
    case "string":
        v, err := item.String()
        // handle err
    case "uint64":
        v, err := item.Uint64()
        // handle err
    case "int":
        v, err := item.Int()
        // handle err
    case "int64":
        v, err := item.Int64()
        // handle err
    case "float64":
        v, err := item.Float64()
        // handle err
    case "float32":
        v, err := item.Float32()
        // handle err
    case "any":
        var m Movie
        err := item.Unmarshal(&m)
        // handle err
    case "bool":
        // Bool will return false in the event of the cache entry being
        // the string 'false', empty string, boolean false, string '0' 
        // or the number 0. The value v will be true otherwise.
        v, err := item.Bool()
        // handle err
    }
}

```
### Almacenar elementos en la caché
Puedes usar el método ```Put``` para almacenar elementos en la caché con un tiempo de vida (TTL) específico:
```go
err := cache.Put("key", "value", 10 * time.Second)
// handle err

// You can store any value
err := cache.Put("most_watched_movie", &Movie{
    Name:  "Avatar",
    Views: 100,
}, 60 * time.Minute)
// handle err
```
Para agregar una entrada a la caché de forma atómica si la clave para dicha entrada no existe, puedes usar ```Add```:
```go
added, err := cache.Add("key", 2, time.Minute)
// handle err
if !added {
    // do something
}
```

Para almacenar un valor indefinidamente (sin expiración), simplemente usa el método ```Forever```:
```go
err := cache.Forever("key", "value")
// handle err
```

Para almacenar varios valores a la vez puedes usar ```PutMany```:
```go
var entries = []gocache.Entry{
    {
        Key:   "string",
        Value: "whatever",
        Duration: time.Minute,
    },
    {
        Key:   "any",
        Value: Movie{
          Name:  "Star Wars",
          Views: 10,
        },
        Duration: time.Minute,
    },
}
err := cache.PutMany(entries...)
// handle err
```
Para incrementar y decrementar valores (por ahora solo puedes incrementar y decrementar usando valores ```int64```), simplemente usa ```Increment``` y ```Decrement```. Ten en cuenta que si no hay una entrada para la clave que se incrementa, el valor inicial será 0 más el valor que se haya pasado y la entrada se configurará para que no expire:
```go
val, err := cache.Increment("a", 1) // a = 1
// handle err

val, err := cache.Increment("a", 10) // a = 11
// handle err

val, err := cache.Decrement("a", 2) // a = 9
// handle err

val, err := cache.Decrement("b", 5) // b = -5
// handle err
```

### Eliminar elementos de la caché
Puedes eliminar elementos de la caché usando los métodos ```Forget``` o ```ForgetMany```:
```go
// Note that res will be true if the cache entry was removed and false 
// if no entry was for the given key
res, err := cache.Forget("key") 
// handle err

// If no error is returned you can assume all keys where deleted. Not present keys will be
// ignored
err := cache.ForgetMany("key1", "key2", "key3")
// handle err
```
Si deseas borrar todas las entradas de la caché, puedes usar el método ```Flush```:
```go
err := cache.Flush()
// handle err
```
## Etiquetas de caché

### Almacenar elementos con etiquetas de caché
Las etiquetas de caché te permiten marcar elementos relacionados en la caché y luego eliminar todos los valores en caché que hayan sido asignados a una etiqueta dada. Puedes acceder a una caché con etiquetas pasando una porción ordenada de nombres de etiquetas. Por ejemplo, accedamos a una caché con etiquetas y coloquemos un valor en la caché:
```go
err := cache.Tags("person", "artist").Put("John", "Doe", time.Minute)
// handle err

err := cache.Tags("person", "accountant").Put("Jane", "Doe", time.Minute)
// handle err
```
### Acceder a elementos con etiquetas de caché
Para recuperar un elemento de caché con etiqueta, pasa la misma lista ordenada de etiquetas al método ```Tags``` y luego llama a cualquiera de los métodos mostrados en la sección [Recuperar elementos de la caché](#retrieving-items-from-the-cache) anterior:
```go
v, err := cache.Tags("person", "artist").GetString("John")
// handle err

v, err := cache.Tags("person", "accountant").GetString("Jane")
// handle err
```
### Eliminar elementos de caché con etiquetas
Puedes eliminar todos los elementos que tengan asignada una etiqueta o una lista de etiquetas. Por ejemplo, esta declaración eliminaría todas las cachés etiquetadas con ```person```, ```accountant```, o ambas. Así, tanto ```Jane``` como ```John``` serían eliminados de la caché:
```go
err := cache.Tags("person", "accountant").Flush()
// handle err
```
En contraste, esta declaración eliminaría solo los valores en caché etiquetados con ```accountant```, por lo que ```Jane``` sería eliminada, pero no ```John```:
```go
err := cache.Tags("accountant").Flush()
// handle err
```

Además, también puedes llamar a ```Forget```:
```go
res, err := cache.Tags("person", "accountant").Forget("Jane")
// handle err
```

<b>Nota importante:</b> con la excepción del controlador [Redis](https://redis.io), al llamar a `Flush` con etiquetas, las entradas subyacentes no se eliminarán, así que asegúrate de establecer valores de expiración al usar etiquetas y realizar la limpieza.

### Acceder a etiquetas
Para interactuar directamente con las etiquetas, puedes llamar a ```TagSet``` en una caché con etiquetas:
```go
// Obtain the underlying tagged cache TagSet instance
ts := cache.Tags("person", "accountant").TagSet()

// Hard deletes cache entries used to hold tag set tags
err := ts.Flush()
// handle err

// Returns the tag ids associated with the provided tag set tags 
ids, err := ts.TagIds()
// handle err

// Resets all the tag set tags
err := ts.Reset()
```

## Bloqueos atómicos

Los bloqueos atómicos permiten la manipulación de bloqueos distribuidos sin preocuparse por condiciones de carrera. Un ejemplo de esto sería que solo deseas que un proceso trabaje en un objeto a la vez, como que el mismo archivo solo debe subirse uno a la vez (no queremos que el mismo archivo se suba más de una vez en ningún momento). Puedes crear y administrar bloqueos mediante el método ```Lock```:
```go
var (
    lock          = cache.Lock("merchant_1", "pid_1", 30 * time.Second)
    acquired, err = lock.Acquire()
)
if err != nil {
    // handle err
}
if acquired {
    defer func() {
        // released will be true if the lock was released before expiration
        released, err := lock.Release()
        // handle err
    }
    // do something here
}
```
El método ```Get``` del bloqueo acepta una función anónima (closure). Después de que se ejecute la función, el bloqueo se liberará automáticamente:
```go
acquired, err := cache.Lock("merchant_1", "pid_1", 30 * time.Second).Get(func() error {
    // do something cool here
})
// handle err
if !acquired {
    // do something
}
```
Si el bloqueo no está disponible en el momento en que lo solicitas, puedes indicar al bloqueo que espere durante un período determinado utilizando un intervalo de espera específico y el método ```Block```. Si no se puede adquirir el bloqueo dentro del límite de tiempo especificado, se generará un ```gocache.ErrBlockWaitTimeout```:
```go
var (
    lock          = cache.Lock("merchant_1", "pid_1", time.Minute)
    acquired, err = lock.Block(time.Second, 30 * time.Second, func() error {
        // do something cool here
    })
)
// handle err
if !acquired {
    // do something
}
```
## Limitador de tasa
Este paquete incluye una implementación de limitador de tasa fácil de usar que, junto con una instancia de ```gocache.Cache```, proporciona una manera sencilla de limitar cualquier conjunto de operaciones durante una ventana de tiempo predeterminada.

La lógica subyacente de la implementación del Limitador de Tasa permite un número máximo de intentos ```x``` para una duración dada ```y```. Si se supera ```x``` durante el periodo ```y```, el Limitador de Tasa limitará las acciones adicionales hasta que la duración ```y``` expire. Una vez que la duración ```y``` expire, el número de intentos ```x``` se reiniciará a 0. 

### Uso
El uso más básico del Limitador de Tasa es regular una acción dada. Para hacerlo, puedes llamar al método ```Throttle``` en una instancia del Limitador de Tasa de la siguiente manera:
```go
    var (
        // new a RateLimiter instance
        rateLimiter = gocache.NewRateLimiter(cache) // where cache is a gocache.Cache instance
        maxAttempts = 100
        window      = 2 * time.Second
        res, err    = rateLimiter.Throttle("some-key", maxAttempts, window, func() error {
            // Do something here
        })
    )
    // handle err
    // check if request is throttled
    if !res.IsThrottled() {
        // check for remaining attempts
        remaining := res.RemainingAttempts()
        // ...
    } else {
        // check how much you need to wait
        wait := res.RetryAfter()
        // ...
    }    
```

Para una funcionalidad más flexible, puedes llamar a los siguientes métodos individualmente:
```go
    // new a RateLimiter instance
    rateLimiter := gocache.NewRateLimiter(cache) // where cache is a gocache.Cache instance

    // increment the number of hits for a given key for a given time decay
    hits, err := rateLimiter.Hit("some-key", time.Minute)
    // handle err
    
    // get the number of hits for a given key
    hits, err = rateLimiter.Attempts("some-key")
    // handle err
    
    // get the number of hits left
    remaining, err := rateLimiter.AttemptsLeft("some-key")
    // handle err
    
    // check if number of hits has been exceeded
    exceeded, err := rateLimiter.TooManyAttempts("some-key", maxAttempts) // maxAttempts = 100
    // handle err
    
    // reset the number of attempts for a given key
    err = rateLimiter.Clear("some-key")
    // handle err
```

## Contribuir

Encuentra un área en la que puedas ayudar y hazlo. El código abierto se trata de colaboración y participación abierta. Intenta que tu código se parezca a lo que ya existe o, idealmente, mejóralo, y envía una solicitud de extracción (pull request). Además, si tienes alguna idea sobre cómo mejorar el código o ampliar su alcance y funcionalidad, por favor abre un issue (incidencia) y haré lo posible por atenderla de manera oportuna.

## Licencia

MIT.
