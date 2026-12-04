# Microservicio de Predicción (`prediction-service`)

**Asignatura:** Sistemas Operativos y Distribuidos  
**Grado:** Ingeniería en Inteligencia Artificial

---

## 1. ¿Qué hace este servicio?
`prediction-service` es el encargado de **ejecutar las inferencias de Deep Learning** para predecir el consumo eléctrico a partir de un vector de 7 características (*features*), además de gestionar el historial de predicciones en MongoDB.

Expone una API REST en el puerto **`3002`** con los siguientes endpoints:
* `GET /health`: *liveness probe* que indica si el servidor HTTP está levantado.
* `GET /ready`: *readiness probe* que verifica si el modelo ONNX está cargado en memoria y la conexión con MongoDB está activa (`200 OK` o `503 Service Unavailable`).
* `GET /features`: devuelve los nombres y el orden exacto de las 7 variables esperadas (`consumo_t`, `consumo_t-1`, `consumo_t-2`, `hora`, `dia_semana`, `mes`, `dia_mes`).
* `POST /predictions`: valida y normaliza las 7 `features`, ejecuta la predicción con el modelo ONNX, guarda el resultado en MongoDB y devuelve `{ predictionId, prediction, timestamp, latencyMs, dataId }`.
* `GET /predictions`, `GET /predictions/:id`, `DELETE /predictions/:id`: consulta y eliminación del historial de predicciones almacenadas.

---

## 2. ¿Cómo lo hace?
Sigue una arquitectura modular por capas (`routes` → `controllers` → `services` → `models`):

1. **Precarga del modelo al arrancar (`server.js` / `initModel`):** antes de aceptar peticiones, carga `modelo/modelo.onnx` en una sesión de **ONNX Runtime** y lee los parámetros estadísticos de `modelo/normalizacion.json` (`mean` y `scale`).
2. **Validación de entrada (`prediction.service.js`):** comprueba que `features` sea un array de exactamente 7 números finitos.
3. **Preprocesamiento (Normalización Z-score):** transforma cada variable aplicando $(x - \text{mean}) / \text{scale}$ con los mismos parámetros del entrenamiento.
4. **Inferencia ONNX:** construye un tensor `Float32`, ejecuta la red neuronal multicapa (MLP) mediante `onnxruntime-node` y mide la latencia en milisegundos.
5. **Persistencia:** almacena en MongoDB (colección `predictions`) el valor predicho, `predictionId`, `dataId`, `timestamp` y `latencyMs`.

---

## 3. Tecnologías utilizadas
* **Runtime:** Node.js (CommonJS)
* **Framework web:** Express (`^5.3.0`)
* **Motor de inferencia IA:** `onnxruntime-node` (`^1.31.1`) ejecutando un modelo MLP exportado en formato **ONNX** (`modelo.onnx`)
* **Base de datos y ODM:** MongoDB (`^7.9.1`) + Mongoose (`^9.12.3`)
* **Configuración:** `dotenv` (`^18.0.10`) mediante variables de entorno (`PORT`, `MONGO_URI`)
* **Contenerización:** Docker (`Dockerfile`) y Docker Compose

---

## 4. Relación con el resto del proyecto
Dentro de la arquitectura distribuida de 3 microservicios:
* **Recibe peticiones de:** `orquestator-service` (que llama a `POST http://prediction-service:3002/predictions` enviando las `features` y `meta.dataId`).
* **Consume los artefactos de IA:** generados en el Sprint 1 (`modelo.onnx` y `normalizacion.json`).
* **Se conecta con:** **MongoDB** (`mongodb://mongodb:27017/prediction` en Docker) para guardar y consultar el registro de predicciones.
* **Responsabilidad exclusiva:** `acquisition-service` entrega las variables sin normalizar; la normalización Z-score y la inferencia pertenecen únicamente a `prediction-service`.

---

## 5. Diagramas de Arquitectura y Flujo

### Pipeline de inferencia (`POST /predictions`)

```mermaid
flowchart TD
    Req["POST /predictions (features[7], meta)"] --> Val["Validación: array de 7 números finitos"]
    Val --> Norm["Normalización Z-score (mean y scale)"]
    Norm --> Tensor["Construcción de Tensor Float32"]
    Tensor --> ONNX["Inferencia MLP (ONNX Runtime)"]
    ONNX --> Save["Guardar en MongoDB (predictions)"]
    Save --> Res["201 Created { predictionId, prediction, timestamp, latencyMs }"]
```

### Posición en el sistema distribuido

```mermaid
flowchart LR
    Orq["orquestator-service (:8080)"] -->|POST /predictions| Pred["prediction-service (:3002)"]
    Model["modelo.onnx + normalizacion.json"] -->|Precarga en memoria| Pred
    Pred -->|Guarda predicción| Mongo[("MongoDB (:27017)")]
```
