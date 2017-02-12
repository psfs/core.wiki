# Directorios PSFS

## html
Carpeta principal en la que se almacenan los recursos estáticos desplegados

## cache
Carpeta en la que se almacena los ficheros de cache generados durante la ejecución de PSFS

## logs
Carpeta en la que se guardan los logs de PSFS en cada uno de los módulos generados.
Cada log se almacena en una estructura organizada por nombre del módulo y por fecha de manera que su acceso sea lo más directo posible.

## config
Carpeta en la que se almacenan las configuraciones necesarias para la ejecución de PSFS

## locale
Carpeta de localización i18n según estándar gettext

## src
Carpeta principal de la implementación

### Api
Carpeta en la que se implementan las clases Api

### Controller
Carpeta en la que se implementan las clases Controller

### Config
Carpeta en la que se implementa la configuración del módulo

## Models
Carpeta en la que se generan las clases del ORM([Propel](http://propelorm.org))
* Models: Modelo o entidad relacionado con table de BD
* Query: Clase para consulta en BD

## Public
Carpeta en la que se guarda todos los recursos estáticos del módulo

## Template
Carpeta en la que se implementan las plantillas [Twig](http://twig.sensiolabs.org/) del módulo

## Test
Carpeta en la que se implementan los [tests](https://phpunit.de/) del módulo
