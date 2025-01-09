
Resumen
Introducción
Hablar de AWK y manejo de scripts

Objetivos
Objetivo general
Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
Objetivos específicos
Automatizar la extracción y visualización de información de texto mediante scripts.
Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.
Desarrollo
Guión 1:
El comando a continuación utilizado awk de acuerdo a su documentación [1]:

awk -F',' '{print $9}' Descargas/logs.csv | sort | uniq# Este es un comentario

Guión 2
Conclusiones
Recomendaciones
Referencias