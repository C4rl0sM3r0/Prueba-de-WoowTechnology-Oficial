# Sistema de Gestión de Citas Médicas

##  Descripción

Aplicación web para la gestión de citas médicas.
Permite crear, editar, eliminar y consultar citas, además de actualizar su estado.                                        

Desarrollada con arquitectura separada:

* Backend: Node.js, Express, TypeScript, SQLite
* Frontend: React + TypeScript

---

##  Objetivo

Desarrollar una aplicación completa que consuma una API REST, implementando validaciones, persistencia de datos y una interfaz moderna y responsiva.

---

### Descarga la carpeta oficial

Usa la carpeta --- citas-medicas --- como la versión oficial (la más actualizada).

---
La carpeta citas-medicas 0.1 quedará como versión menor o de prueba.
---

##  Tecnologías utilizadas

### Backend

* Node.js
* Express
* TypeScript
* SQLite
* sqlite3
* CORS
* dotenv
* Jest
* ts-jest
* ts-node-dev

### Frontend

* React
* TypeScript
* React Router DOM
* Axios
* React Toastify
* CSS

---

##  Funcionalidades

### Backend

* Crear citas médicas
* Listar todas las citas
* Actualizar citas
* Eliminar citas
* Cambiar estado de citas
* Validación de fechas y horarios
* Prevención de citas duplicadas
* Persistencia con SQLite
* Pruebas unitarias

### Frontend

* Interfaz responsiva
* Panel de control con estadísticas
* Formulario de creación y edición
* Tabla de citas
* Vista de detalle
* Búsqueda de citas
* Notificaciones con toast
* Estados de carga (loading)
* Navegación con React Router

---

##  Estructura del proyecto

```bash
citas-medicas/
│
├── backend/
│   ├── src/
│   │   ├── utils/
│   │   │   ├── validators.ts
│   │   │   └── validators.test.ts
│   │   ├── app.ts
│   │   └── database.ts
│   ├── database.sqlite
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.tsx
│   │   └── App.css
│   ├── package.json
│   └── tsconfig.json
│
└── README.md
```

---

##  Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/C4rl0sM3r0/WoowTechnology-Oficial.git
cd citas-medicas
```

---

### 2. Backend

```bash
cd backend
npm install
npm run dev
```
si salta algun error puede ser algun conficlto de versiones lo solucionamos con este comando
---
npm install --legacy-peer-deps
---
---

### 3. Frontend

```bash
cd frontend
npm install
npm start
```

---

##  Pruebas

```bash
cd backend
npm test
```

---

##  Puertos

* Frontend: http://localhost:3000
* Backend: http://localhost:4000

---

##  Endpoints

### Obtener citas

```http
GET /appointments
```

### Crear cita

```http
POST /appointments
```

### Actualizar cita

```http
PUT /appointments/:id
```

### Eliminar cita

```http
DELETE /appointments/:id
```

### Cambiar estado

```http
PATCH /appointments/:id/status
```

Estados permitidos:

* pendiente
* confirmada
* cancelada

---

##  Validaciones implementadas

* Campos obligatorios
* Nombre mínimo de paciente y doctor
* Motivo mínimo de consulta
* Fechas no pueden ser pasadas
* Horarios entre 08:00 y 17:00
* No duplicar citas en misma fecha y hora
* Estados válidos

---

##  Persistencia

Se utiliza SQLite para almacenar los datos:

```bash
backend/database.sqlite
```

---

Al momento de modificar datos en la pagina deberemos actualizar la base de datos para que los datos aparezcan en la misma

##  Scripts

### Backend

```json
"scripts": {
  "dev": "ts-node-dev src/app.ts",
  "test": "jest"
}
```

### Frontend

```json
"scripts": {
  "start": "react-scripts start"
}
```

---

## Posibles mejoras

* Despliegue en la nube (Render / Vercel)
* App móvil con React Native
* Autenticación de usuarios
* Filtros avanzados
* Paginación

---

##  Autor

Carlos Andres Mero Alban
