# Aplicación para testear clean arquitecture en Codeigniter 4

Esta aplicación nace con la idea de testear e implementar el uso de clean arquitecture en codeigniter 4, es solo un repositorio de prueba. eventualmente podría convertirse en un repositorio de ejemplo.

## Levantar proyecto

1. Clona el repositorio con 
```console
git clone <repositorio>
```

2. Instala las dependencias de desarrollo
```console
composert install
```

3. Levanta el servidor de desarrollo con spark
```console
php spark serve
```

4. Accede a la aplicación en tu navegador en la url http://localhost:8080


## Proyecto a producción

1. Sigue los pasos anteriores para levantar el proyecto en tu entorno local
2. Ejecuta el comando de producción para generar los archivos optimizados
```console
php spark build
```