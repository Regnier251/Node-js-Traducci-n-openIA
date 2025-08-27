# 🌍 Traductor con OpenAI (GPT-3.5 Turbo)

Una API de traducción construida con **Node.js**, **Express** y la API de **OpenAI**, que traduce textos a cualquier idioma especificado por el usuario.  
Este servicio funciona como un traductor profesional que devuelve **solo la traducción** sin explicaciones adicionales.

---

## 📌 Descripción

Este proyecto expone un endpoint `/api/traducir` que recibe texto y un idioma destino, y responde con una traducción directa generada por **GPT-3.5-Turbo**.  
Está diseñado para usarse como microservicio o backend de una aplicación de traducción.

---

## 🎯 Características

- ✅ Traducción directa sin explicaciones ni diálogo adicional
- ✅ Restricciones de uso: solo acepta texto para traducir (modo estricto)
- ✅ Compatible con cualquier idioma reconocido por GPT-3.5
- ✅ Fácil integración en proyectos frontend o backend

## ✨ Características Principales
- Traducción en tiempo real usando GPT
- Soporte para 4+ idiomas
- Traducción directa de las palabra
- Interfaz CLI o Web (según tu implementación)
- Limitar tokes

---

## 📡 Endpoint principal
POST /api/traducir

Traduce un texto al idioma indicado utilizando la API de OpenAI.

---

## 📨 Cuerpo de la solicitud (JSON):
```
{
  "text": "Hola, ¿cómo estás?",
  "targetLang": "inglés"
}
```

---

## 📤 Respuesta esperada:
```
{
  "translatedText": "Hello, how are you?"
}
```

---

## 🚫 Restricciones del sistema

No responde preguntas no relacionadas con traducción.
Solo devuelve el texto traducido. Nada más.

---

## 🧰 Tecnologías utilizadas

- **Node.js** – Entorno de ejecución en JavaScript.
- **Express** – Framework de servidor para construir APIs.
- **dotenv** – Gestión de variables de entorno.
- **OpenAI SDK** – Cliente oficial para conectarse con los modelos GPT.

---

## 📁 Estructura del proyecto
```
traductor-openai/
├── public/               # Archivos estáticos (opcional)
├── index.js              # Código principal del servidor
├── .env                  # Variables de entorno (API key)
├── package.json
└── README.md             # Este archivo
```

---

## ⚙️ Requisitos

- Node.js (v16 o superior)
- Clave API de OpenAI

---

## 🚀 Instalación y ejecución

### 1. Clona el repositorio:

```bash
git clone https://github.com/tu-usuario/traductor-openai.git
cd traductor-openai
```

### 2. Instala las dependencias:
``` bash
npm install
```

### 3. Configura tu clave API:

Crea un archivo .env en la raíz del proyecto y añade tu clave API:
```
OPENAI_API_KEY=tu_clave_api_aquí
PORT=3000
```

### 4. Inicia el servidor:
``` bash
npm start
El servidor estará disponible en http://localhost:3000
```

---

## 🔧 Posibles mejoras

- Detectar automáticamente el idioma del texto de entrada.
- Agregar historial de traducciones.
- Crear una interfaz web para interactuar con el traductor.

---

## 📜 Licencia

Este proyecto es de código abierto bajo la licencia MIT.
