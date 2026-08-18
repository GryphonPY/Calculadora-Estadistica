# 📊 Calculadora Estadística y Probabilística con IA

Una suite web interactiva y modular para el análisis de datos, cálculo probabilístico y resolución de problemas estadísticos con soporte inteligente de explicaciones paso a paso.

---

## 🚀 Características Principales

* 📈 **Estadística Descriptiva:**
  * Cálculo instantáneo de medidas de tendencia central (media, mediana, moda).
  * Medidas de dispersión (varianza, desviación estándar poblacional y muestral, coeficiente de variación).
  * Tablas de frecuencias con intervalos de clase y gráficos visuales interactivos.
  * Desglose detallado del procedimiento matemático paso a paso.

* 🎲 **Probabilidad y Combinatoria:**
  * Operaciones de teoría de conjuntos (unión, intersección, diferencia, complemento).
  * Permutaciones, combinaciones y factoriales.
  * Cálculo de probabilidad condicional y **Teorema de Bayes** con árboles de decisión.

* 📉 **Distribuciones de Probabilidad:**
  * Distribución Binomial, Poisson y Geométrica para variables discretas.
  * Distribución Normal y Normal Estándar ($Z$) para variables continuas.

* 🔍 **Inferencia Estadística e Intervalos de Confianza:**
  * Estimación por intervalos de confianza para la media ($\sigma$ conocida y desconocida con distribución $t$-Student).
  * Intervalos de confianza para proporciones poblacionales.

* 🧪 **Simulador de Datos:**
  * Generación y muestreo probabilístico con distribuciones configurables en tiempo real.

---

## 🛠️ Stack Tecnológico

* **Frontend:** React 19 + TypeScript
* **Diseño y Estilos:** Tailwind CSS / Lucide Icons
* **IA y Asistencia:** Integración con Google Gemini API (`@google/genai`) para interpretación y asistencia en problemas matemáticos
* **Empaquetador:** Vite

---

## 💻 Instalación y Ejecución Local

### Prerrequisitos
* [Node.js](https://nodejs.org/) (versión 18 o superior)
* Gestor de paquetes `npm`

### Pasos
1. Clona este repositorio:
   ```bash
   git clone https://github.com/GryphonPY/Calculadora-Estadistica.git
   cd Calculadora-Estadistica
   ```
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. *(Opcional)* Configura tu clave de API de Gemini en un archivo `.env.local`:
   ```env
   GEMINI_API_KEY=tu_api_key_aqui
   ```
4. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
5. Abre en tu navegador `http://localhost:5173`.
