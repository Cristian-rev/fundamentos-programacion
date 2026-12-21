# Fundamentos de Programación: OVA y guías

Objetos virtuales de aprendizaje (OVA) y guías del curso **Fundamentos de Programación** del programa Técnico Profesional en Programación Web de la Universidad de Córdoba, sede Lorica. En el curso, los algoritmos se trabajan primero en pseudocódigo (PSeInt) y luego en Python.

Sitio publicado: https://cristian-rev.github.io/fundamentos-programacion/

## Estructura

```
index.html                     Portada del curso (unidades y temas)
comun/                         Recursos compartidos por todos los OVA (estilos y logotipo)
u1/t1 … u1/t3                  Unidad 1: concepto de algoritmo, análisis de problemas, estructuras secuenciales y condicionales
u2/t1-bucles-iterativos/       Unidad 2, Tema 1: Bucles iterativos
u2/t2-control-ciclos/          Unidad 2, Tema 2: Control de ciclos
u2/t3-resolucion-problemas/    Unidad 2, Tema 3: Resolución de problemas con ciclos (OVA y guía en PDF)
u3/t1 … u3/t3                  Unidad 3: estándares de representación, pruebas de escritorio, modularidad y patrones
```

Cada tema tiene su `index.html` y su carpeta `img/`. Los estilos (`comun/tailwind.css`) y el logotipo están en `comun/`; un cambio allí se aplica a todos los OVA.

## Versiones

| Etiqueta | Contenido |
|---|---|
| `v1.0` | OVA de la Unidad 2 en su versión original, reorganizados en este repositorio |
| `v1.1` | Unidad 2, temas 1, 2 y 3: puente PSeInt → Python con enlaces a Python Tutor, retroalimentación por pregunta en la evaluación, orientación sobre el tutor de IA y declaración de uso |
| `v1.2` | Unidades 1 y 3: seis OVA reconstruidos en la plantilla CINTIA con las mismas mejoras (ejemplos en Python, Python Tutor, retroalimentación por pregunta, tutor de IA) |
| `v1.2.1` | Tutor socrático de IA (habilidad de Gemini) enlazado desde la portada y desde cada OVA: Actividades, ejemplos en Python y Evaluación; se invoca con @ |

Las mejoras derivadas de la validación se registran como *issues* y se cierran con el cambio que las resuelve.

## Publicación

GitHub Pages, desde la rama `main` y la carpeta raíz. El aula de Moodle enlaza las direcciones de cada tema.

## Autoría y licencia

Contenido: Ing. Cristian Camilo Revueltas Correa, Universidad de Córdoba, Facultad de Ingenierías.
Plantilla y diseño de los OVA: Centro de Innovación en TIC para el apoyo de la Docencia (CINTIA), Universidad de Córdoba.

Licencia: pendiente de confirmar con CINTIA y la Universidad de Córdoba antes de declarar el repositorio como recurso educativo abierto.
