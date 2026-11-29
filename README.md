
<div align="center">

# 🪢 KhipuX · QUIPU LAB
### Descifrando el Quipu

**[Hackatón Global del Quipu 2026](https://hackatonquipu.com/) · Cusco · Pregunta 2**

*Una "escritura" andina hecha de cuerdas y nudos, comparada con la ciencia de datos.*

[![Hackatón](https://img.shields.io/badge/Hackat%C3%B3n-Quipu%202026-d9653b?style=for-the-badge)](https://hackatonquipu.com/)
[![Bases](https://img.shields.io/badge/Bases-del%20reto-c4581f?style=for-the-badge)](https://hackatonquipu.com/bases)
[![Zenodo](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.18025748-4f8a8b?style=for-the-badge)](https://zenodo.org/records/18025748)


### 👉 [**Ver el proyecto en vivo**](https://psiconeurociencia.github.io/KhipuX/) 👈

<img src="docs/img/portada.png" alt="Portada de KhipuX" width="90%">

</div>

---

## 📖 ¿Qué es un quipu (khipu / qhipu)?

Un **quipu** es un sistema andino de registro hecho con **cuerdas y nudos**. De una cuerda principal cuelgan muchas cuerdas finas:

| Elemento | Qué significa |
|---|---|
| 🧵 **Cuerdas** | Se agrupan con espacios, como si fueran párrafos. |
| 🔢 **Nudos = números** | Sistema **decimal posicional**: arriba miles y centenas, abajo decenas y unidades. Cada nudo suma 1 en su fila. |
| 🎨 **Colores** | El color de cada cuerda también guarda información. No sabemos qué significa cada uno, **y no lo suponemos**. |

<div align="center">
<img src="docs/img/que-es-un-quipu.png" alt="Anatomía de un quipu" width="80%">
</div>

---

## 🎯 ¿De qué trata este proyecto?

**KhipuX / Quipu Lab** responde a la **Pregunta 2** del [Hackatón Global del Quipu 2026](https://hackatonquipu.com/) (ver las [bases del reto](https://hackatonquipu.com/bases)):

> Un documento colonial de **1549 (Huánuco)** anotó lo que los chupaychos daban al Inca: cultivar, construir y tejer. ¿Qué quipus del corpus mundial se parecen más a ese registro?

Comparamos **587 quipus** contra el modelo de Huánuco (**QU1001**), que propone **dos bloques casi iguales**:

| 🏛 Servicios del Estado | 🏘 Servicios locales |
|:---:|:---:|
| 800 · 700 · 500 = **2.000** | 800 · 580 · 500 = **1.880** |

Buscamos quipus con esa misma "forma": **dos bloques parecidos, cada uno con dos grupos y una cuerda de cierre casi la cuarta parte del bloque.**

<div align="center">
<img src="docs/img/modelo-huanuco.png" alt="Modelo de Huánuco 1549" width="80%">
</div>

---

## ✨ Qué encontrarás en la página

Un recorrido interactivo en **7 pasos**:

1. **Un quipu en 60 segundos**: escribe un número y míralo hecho cuerdas y nudos.
2. **El modelo**: el registro de Huánuco (1549).
3. **Lo que aportan los archivos**: yupana, tawa, bipartición y perfil de cuerdas.
4. **Comparador**: el original de Huánuco frente al candidato, cuerda por cuerda.
5. **Segundo método**: ¿se parece el perfil de cuerdas? y el **Top 5** más parecidos.
6. **Todas las opciones evaluadas**: tabla completa con puntaje y compatibilidad.
7. **¿Es casualidad?**: preguntas frecuentes y glosario.

Además incluye un **🌍 Mapa mundial de quipus** con museos custodios, sitios de origen y arcos de procedencia.

<div align="center">
<img src="docs/img/comparador.png" alt="Comparador de quipus" width="46%">
<img src="docs/img/top5.png" alt="Top 5 más parecidos" width="46%">
<br>
<img src="docs/img/mapa-mundial.png" alt="Mapa mundial de quipus" width="46%">
<img src="docs/img/tabla-opciones.png" alt="Tabla de opciones evaluadas" width="46%">
</div>

---

## 🔬 Metodología

Cada quipu recibe un **puntaje** combinando cinco criterios:

- ⚖️ **Balance** entre bloque A y bloque B
- 🧩 **Subdivisión**: dos grupos dentro de cada bloque
- 🧵 **Cuerda de cierre** (≈ ¼ del bloque, en naranja)
- ✅ **Valores completos** (sin cuerdas vacías)
- 🎨 **Colores**

Como **segundo método**, convertimos el bloque local de Huánuco (cuerdas 7 a 21) en un **perfil porcentual** y lo deslizamos por todos los quipus en ventanas de 15 cuerdas.

**Resultado destacado:** el quipu **#1** es **QU0342 (UR118)**, con procedencia *Paracas*, conservado en el Världskulturmuseet de Gotemburgo, Suecia.

> ⚠️ **El lugar NO entra en el puntaje.** Subió por sus cuerdas, nudos y colores. Que un quipu costeño encaje con un modelo de la sierra es **una pista a investigar, no una prueba**.

---

## 🧰 Herramientas y fuentes

| Recurso | Uso |
|---|---|
| 🗄️ **[Zenodo · Open Khipu Repository v2.1.0](https://zenodo.org/records/18025748)** | Repositorio de datos (DOI `10.5281/zenodo.18025748`) |
| 📊 **Corpus Open Quipu** | Datos oficiales del reto (licencia MIT) |
| 📜 **[Bases del hackatón](https://hackatonquipu.com/bases)** | Reglas, límites y licencias del reto |
| 📚 **Libro / PDF de Dhavit Prem** | *Yupana Inka Tawa Pukllay*: yupana, "tawa" (cuatro) y bipartición |
| 🤖 **Claude (Anthropic)** | IA usada para escribir el código y la página |
| 🗺️ **Leaflet 1.9.4** | Mapa interactivo |
| 🔤 **Google Fonts** | Cinzel y Nunito Sans |
| 🌐 **HTML + CSS + JavaScript** | Una sola página (`index.html`), sin servidor ni instalación |

---

## 🚀 Cómo usarlo

**Opción 1: en línea**
Abre 👉 https://psiconeurociencia.github.io/KhipuX/

**Opción 2: en tu computador**
```bash
git clone https://github.com/Psiconeurociencia/KhipuX.git
cd KhipuX
```
Abre `index.html` con tu navegador (doble clic). No necesita instalar nada.

> 💡 El mapa y las fuentes necesitan conexión a internet.

**Publicar en GitHub Pages:** *Settings → Pages → Branch: `main` / carpeta `/ (root)` → Save.*

---

## 🔭 VERSE · Visualizador

Este repositorio incluye el **VERSE**, un visualizador complementario para explorar los resultados. Se encuentra en la carpeta [`VERSE/`](VERSE/).

---

## 📁 Estructura del repositorio

```
📦 KhipuX
 ┣ 📄 index.html        ← proyecto completo (datos + código + diseño)
 ┣ 📁 VERSE/            ← visualizador
 ┣ 📁 docs/img/         ← capturas usadas en este README
 ┗ 📄 README.md
```

---

## 🏆 Equipo

| | Autor |
|:---:|---|
| 👨‍💻 | **Yonathan Ciro Mendoza Castillo** |
| 👩‍💻 | **Julia Graciela Sarcca Champi** |

**[Hackatón Global del Quipu 2026](https://hackatonquipu.com/) · Cusco, Perú**

---

## ⚖️ Límites y honestidad científica

- Usamos **solo el corpus oficial Open Quipu**; no se usaron datos externos al reto.
- Solo cuerdas de **nivel 1**.
- Los **pesos y umbrales** son decisiones del equipo.
- **Un parecido no es una traducción.**
- La **yupana y el quipu son objetos distintos**: solo comparamos cómo escriben números.
- Afirmaciones del PDF como "primer computador analógico" son **propuestas del autor**; no las necesitamos ni las probamos aquí.
- Las cuerdas sin dato se tratan como **vacío, no como cero**.

---

## 📜 Licencia y créditos

- Datos: **Open Khipu Repository v2.1.0** / Open Quipu (MIT). Ver [Zenodo](https://zenodo.org/records/18025748) y la sección 8 de las [bases del reto](https://hackatonquipu.com/bases).
- Código y diseño: © 2026 Yonathan Ciro Mendoza Castillo y Julia Graciela Sarcca Champi.
- Desarrollado con la ayuda de **Claude** (Anthropic).

<div align="center">

**🪢 Honrando la escritura de los Andes con datos abiertos 🪢**

⭐ *Si te gustó el proyecto, regálale una estrella al repositorio* ⭐

</div>
