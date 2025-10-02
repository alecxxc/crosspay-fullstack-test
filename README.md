# 🏦 Mini Pasarela de Pagos – Prueba Técnica Crosspay Solutions

Este proyecto corresponde a la **prueba técnica Fullstack Developer** solicitada por Crosspay Solutions S.A.S.  

La solución se construyó separando en **tres repositorios independientes** cada parte del sistema, con el objetivo de mantener una arquitectura clara y desacoplada.

---

## 📂 Arquitectura del Proyecto

El sistema se compone de 3 partes principales:  

| Componente | Tecnologías | Funcionalidad | Repositorio | Despliegue |
|------------|-------------|---------------|-------------|------------|
| **Formulario de Pagos** | HTML, CSS, JS | Registro de transacciones | 🔗 [Repo Formulario](https://github.com/alecxxc/c-p-frontend) | 🌐 [Vercel Formulario](https://c-p-frontend.vercel.app/) |
| **Login + Panel Admin** | HTML, CSS, JS | Login + listado de transacciones | 🔗 [Repo Admin](https://github.com/alecxxc/c-p-login-admin) | 🌐 [Vercel Admin](https://c-p-login-admin.vercel.app/) |
| **Backend (API REST)** | Node.js + Express, MongoDB Atlas | Registro de transacciones y autenticación | 🔗 [Repo Backend](https://github.com/alecxxc/c-p-backend) | 🌐 [Render Backend](https://c-p-backend.onrender.com) |

---

## ⚙️ Stack Tecnológico

- **Frontend:** HTML, CSS y JavaScript puro  
- **Backend:** Node.js con Express  
- **Base de datos:** MongoDB Atlas  
- **Autenticación:** JWT + bcrypt  
- **Testing:** Postman para probar endpoints  
- **Despliegue:**  
  - Vercel → Frontend (Formulario y Panel Admin)  
  - Render → Backend  

---

## 📝 Razones de la elección

1. **Separación de proyectos** → facilita despliegue independiente y escalabilidad.  
2. **HTML, CSS y JS en el frontend** → simplicidad y rapidez para prototipar.  
3. **Node.js + Express** → ligero, rápido y con librerías estándar para autenticación y persistencia.  
4. **MongoDB Atlas** → flexible, escalable y fácil de integrar.  
5. **Vercel + Render** → servicios gratuitos, rápidos de configurar y compartir.  

---

## 💡 Valor agregado

- Se agregó un campo adicional en el formulario: **Número de documento** (además del tipo de documento).  
- Esto mejora la coherencia de la información registrada.  

---

## 🚀 Posibles mejoras

1. **Exportación de transacciones en Excel/CSV** desde el panel administrativo.  
2. **Mejoras en seguridad:** validaciones más estrictas y manejo avanzado de roles.  
3. **UI/UX más moderna:** uso de frameworks como React + TailwindCSS.  
4. **Pruebas automatizadas:** unitarias e integración con Jest/Mocha.  

---
