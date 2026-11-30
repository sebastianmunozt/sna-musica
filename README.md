# Introducción de SNA aplicado al estudio de la música

**Sebastián Muñoz Tapia · Noviembre de 2026**

Dos clases para introducir el análisis de redes sociales (SNA) en la investigación musical y practicar con R en Google Colab. No se requiere experiencia previa en programación.

## Calendario

| Clase | Fecha | Contenidos | Materiales |
|:---:|:---|:---|:---|
| **1** | Lunes **23 de noviembre de 2026** | Música urbana chilena: categorías y redes. Mundos musicales, cooperación y convenciones. Capital social, gustos y homofilia. Conceptos básicos del SNA. | [Ver presentación](https://sebastianmunozt.github.io/sna-musica/clases/clase-1.html) · [Descargar HTML](clases/clase-1.html?raw=true) |
| **2** | Lunes **30 de noviembre de 2026** | Bases de redes y R básico. Grafos completos y egocentrados. Componentes, grado medio y densidad. Centralidades. Homofilia por generación y género sexo-genérico. Comunidades Leiden y contraste con Louvain. Comparación de P1 y P2. | [Ver presentación](https://sebastianmunozt.github.io/sna-musica/clases/clase-2.html) · [Descargar HTML](clases/clase-2.html?raw=true) · [Cuadernos](#cuadernos-de-la-clase-2) · [Bases de datos](#bases-de-datos) |

## Cuadernos de la clase 2

Dos versiones de la misma clase: la resuelta permite revisar el código y sus resultados; la versión para completar mantiene las consignas y deja espacios mínimos en los ejercicios de P2. Las comparaciones incluyen preguntas de interpretación.

| Versión | Descargar cuaderno (.ipynb) | Ejecutar online en Colab |
|:---|:---|:---|
| **Resuelta** | [Descargar cuaderno resuelto](cuadernos/clase-2-resuelto.ipynb?raw=true) | [Abrir Colab resuelto](https://colab.research.google.com/drive/1ldoio6VcMNgALIY9ep1l4rvlDKA5yaxI?usp=sharing) |
| **Para completar** | [Descargar cuaderno para completar](cuadernos/clase-2-para-completar.ipynb?raw=true) | [Abrir Colab para completar](https://colab.research.google.com/drive/11H2YGVDtZNKw6jCgHeVLW02JXoNSEV8J?usp=sharing) |

Ambas versiones están disponibles online en Google Colab y también pueden descargarse desde el repositorio. Los enlaces abren el cuaderno sin anclaje a una celda específica.

## Bases de datos

Ambos cuadernos utilizan estos mismos archivos. Descárgalos sin cambiar sus nombres:

| Base | Descargar Excel | Contenido |
|:---|:---|:---|
| **Sociocéntrica: colaboraciones mu-ch** | [base_mu_ch_binaria.xlsx](datos/base_mu_ch_binaria.xlsx?raw=true) | Nodos, atributos y vínculos de dos periodos. Red completa dentro del universo delimitado: cada vínculo representa al menos una canción compartida. |
| **Egocéntrica ficticia: Pablo Chill-e** | [ego_pablo_ficticio.xlsx](datos/ego_pablo_ficticio.xlsx?raw=true) | Ego, alters, funciones y relaciones entre alters en dos momentos. Todos los contactos y vínculos son inventados; se utiliza para construir y visualizar grafos. |

La clase conserva vínculos **binarios y no dirigidos**. La recodificación de generaciones en cinco cohortes se realiza dentro del cuaderno y conserva la variable original. El bloque de comunidades analiza el componente mayor: **7 comunidades Leiden en P1 y 8 en P2**, con tablas de caracterización por atributos.

## Cómo realizar la clase práctica

1. Abre la versión elegida con su enlace de Colab o descarga el cuaderno. Descarga también los dos Excel.
2. Para abrir una descarga, entra en Google Colab y selecciona **Archivo → Subir cuaderno**. Guarda una copia en tu Drive.
3. Comprueba que el lenguaje del entorno sea **R**. Sube ambos Excel al panel **Archivos**, manteniendo sus nombres.
4. Ejecuta las celdas en orden. En la versión para completar, escribe únicamente lo indicado en cada consigna antes de ejecutar el ejercicio.

La primera celda de paquetes comprueba e instala lo necesario antes de cargarlo. Los Excel subidos al entorno de Colab son temporales: si se reinicia, tendrás que volver a subirlos.

## Material de apoyo

[Ver el video desde el inicio](https://www.youtube.com/watch?v=jTeJViWKDxw).

## Organización

```text
sna-musica/
├── README.md
├── clases/
│   ├── clase-1.html
│   └── clase-2.html
├── cuadernos/
│   ├── clase-2-resuelto.ipynb
│   └── clase-2-para-completar.ipynb
└── datos/
    ├── base_mu_ch_binaria.xlsx
    └── ego_pablo_ficticio.xlsx
```

Las presentaciones HTML incluyen sus imágenes y recursos de visualización. Para verlas online, GitHub Pages debe publicar la rama correspondiente desde la raíz del repositorio. También puedes descargar cada HTML y abrirlo en tu navegador.
