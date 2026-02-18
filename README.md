# 🚀 Portal de inquilinos - GAPSI

Este monorepo implementa una **arquitectura de Microfrontends (MFs)** para desarrollo front y **arquitectura de Microservicios (MSs)** para backend, así mismo, despliegue independiente. Basado en estándares modernos, garantiza escalabilidad, calidad de código y observabilidad.

---

## 💻 Stack Tecnológico Principal

| Componente      | Tecnología                                  | Propósito Estratégico                                                                                                                                                                                                                                                                            |
| --------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🧩 Orquestación | Single-SPA                                  | Gestiona ciclo de vida (montaje/desmontaje) de MFs basado en rutas.                                                                                                                                                                                                                              |
| 💻 Plataforma   | Node.js 22 LTS                              | Entorno estable y LTS para ejecución de MFs.                                                                                                                                                                                                                                                     |
| ⚡ Empaquetador  | Vite                                        | Despliegue rápido en DEV (HMR) y builds optimizados.                                                                                                                                                                                                                                             |
| 🏗 Arquitectura | Patrón MVP                                  | Separación estricta: `/model`, `/view`, `/presenter`.                                                                                                                                                                                                                                            |
| 🎨 UI/UX        | Commons Liverpool                           | Librería compartida de componentes UX (GitHub Packages).                                                                                                                                                                                                                                         |
| 🔗 Comunicación | Import Maps & Custom Events                 | Carga dinámica y comunicación asíncrona entre MFs.                                                                                                                                                                                                                                               |
| 🖥 Backend      | Java 21 + Spring Boot + Microservicios      | Todos los microservicios pasan por `ms-gateway`, quien valida recursos según la tabla `RESOURCES_API`.                                                                                                                                                                                           |
| 📦 Librerías    | Liverpool Commons Maven (Artifact Registry) | Librerías propias publicadas en el registry centralizado: [Liverpool Artifact Registry](https://console.cloud.google.com/artifacts/maven/sit-cicd-images-base/us/liverpool-commons-maven-images-base?cloudshell=false&orgonly=true&project=sit-cicd-images-base&supportedpurview=organizationId) |

---

## 📐 Diagrama Arquitectónico (Single-SPA)

El `mf-host` actúa como **Root Config**, controlando cuándo y dónde se monta cada Microfrontend hijo.

![Arquitectura Microfrontends](./diagrama-mf.svg)


---

## 🚀 Cómo Correr en Local (Modo DEV)

Para asegurar la ejecución fluida en modo desarrollo, se requiere que todos los MFs estén corriendo para que el Host pueda hacer las llamadas al proxy correctamente.

### 1️⃣ Instalar dependencias en cada microfrontend:

(Ejecutar en cada directorio: `mf-host`, `mf-login`, `mf-home`)

```bash
npm login  # (Si aplica, para GitHub Packages)
npm install
```

### 2️⃣ Correr Microfrontends Hijos:

(Para tener los servidores de desarrollo listos)

```bash
cd mf-login && npm run dev  # Puerto 5174
cd ../mf-home && npm run dev  # Puerto 5175
```

### 3️⃣ Correr el Host (Orquestador):

```bash
cd ../mf-host && npm run dev # Puerto 5173
```

El Host utiliza un Proxy de Vite configurado para evitar errores CORS y redirigir peticiones de `/api/v1` al backend local.

---

## 📦 Flujo de Despliegue (Build)

Los MFs se compilan en formato SystemJS para ser cargados dinámicamente por el Host.

### Compilar todos los Microfrontends:

```bash
# Ejecutar en mf-login, mf-home, y mf-host
npm run build
```

### Disponibilizar y probar el Host:

```bash
# Ejecutar solo en mf-host
npm run preview
```

---

## 🛠 Crear Nuevos Módulos

El proyecto incluye scripts automatizados para crear tanto microservicios como microfrontends de forma rápida y estandarizada.

### 🚀 Script Unificado (Recomendado)

Para crear un módulo completo (microservicio + microfrontend) en un solo comando:

```bash
node create.js <nombre> [puerto-ms] [puerto-mf] [autor] [fecha]
```

**Ejemplos:**

```bash
# Autocalcular ambos puertos
node create.js users

# Especificar solo puerto del microservicio (MF se autocalcula)
node create.js users 8091

# Especificar ambos puertos
node create.js users 8091 5183

# Con autor y fecha
node create.js users 8091 5183 "Héctor Ulises" "15/01/2025"
```

El script ejecuta automáticamente:
1. ✅ Crea el microservicio completo (`create-ms.js`)
2. ✅ Crea el microfrontend completo (`create-mf.js`)
3. ✅ Integra ambos en los archivos de configuración necesarios

---

### 🎨 Crear Solo Microfrontend

Si solo necesitas crear un microfrontend:

```bash
node apps/frontend/create-mf.js <nombre> [puerto] [autor] [fecha]
```

**Ejemplo:**

```bash
# Puerto autocalculado
node apps/frontend/create-mf.js users

# Puerto manual
node apps/frontend/create-mf.js users 5183 "Mauricio Rivera" "25/11/2025"
```

**El script genera automáticamente:**

* ✅ Carpeta del microfrontend: `apps/frontend/mf-<nombre>`
* ✅ Estructura `/src/model`, `/src/view`, `/src/presenter`
* ✅ `App.tsx` configurado con Single-SPA
* ✅ `vite.config.ts` con puerto dinámico y entry point
* ✅ `tsconfig.json` con encabezado de autor/fecha
* ✅ `package.json` con scripts `dev`, `build`, `preview`
* ✅ Actualiza `mf-host/public/import-map.json`
* ✅ Actualiza `mf-host/src/root-config.ts`

---

### 🖥 Crear Solo Microservicio

Si solo necesitas crear un microservicio:

```bash
node apps/backend/create-ms.js <nombre> [puerto] [autor] [fecha]
```

**Ejemplo:**

```bash
# Puerto autocalculado
node apps/backend/create-ms.js users

# Puerto manual
node apps/backend/create-ms.js users 8091 "Héctor Ulises" "15/01/2025"
```

**El script genera automáticamente:**

* ✅ Carpeta del microservicio: `apps/backend/ms-<nombre>`
* ✅ Estructura completa de paquetes Java (Models, Controllers, Services, DAOs, Validators, Helpers, etc.)
* ✅ Archivos de configuración (Gradle, properties)
* ✅ Actualiza `scripts/*/01_GATEWAY_ROUTES.sql` (4 entornos)
* ✅ Actualiza `scripts/*/02_API_RESOURCES.sql` (4 entornos)
* ✅ Endpoints CRUD completos configurados

**Ver más detalles:** [apps/backend/README.md](./apps/backend/README.md)

---

## 🔧 Gestión Automática de Puertos

Los scripts incluyen **autocalculo inteligente de puertos**:

- **Microfrontends**: Detecta puertos en `mf-host/public/import-map.json` (base: 5174)
- **Microservicios**: Detecta puertos en `scripts/02_data_local/.../01_GATEWAY_ROUTES.sql` (base: 8080)
- Actualiza automáticamente el archivo `ports.json` en la raíz

Puedes especificar puertos manualmente o dejar que se autocalculen.

---

Desarrollado para el **Monorepo Portal de Inquilinos**, siguiendo los estándares de ingeniería de **GAPSI**.
