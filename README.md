<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Kevin%20Villeda&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full%20Stack%20Developer%20%7C%20Guatemala&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/Kvilleda089">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2C5364&center=true&vCenter=true&width=750&lines=Aprendiendo+el+ciclo+completo+del+software+%F0%9F%9A%80;Java+%7C+Spring+Boot+%7C+React+%7C+Angular+%7C+NestJS;Construyendo+proyectos+para+seguir+creciendo+%E2%98%95" alt="Typing SVG" />
</a>

</div>

<br/>

## 👋 Sobre mí

Soy **Kevin Villeda**, Ingeniero en Sistemas y desarrollador full stack, con 4 años como desarrollador. Me gusta construir proyectos propios donde pueda recorrer todo el ciclo de vida del software: desde el análisis y diseño, pasando por el desarrollo, hasta las pruebas y el despliegue.

- 🎓 Ingeniero en Sistemas y Ciencias de la Comunicación — Universidad Mariano Gálvez
- 🎓 Maestría en Informática — Universidad Mariano Gálvez
- 🌱 Aprendiendo constantemente y mejorando con cada proyecto que construyo
- 📫 Contáctame: **struj3884@gmail.com**

<br/>

## 🧰 Stack tecnológico

<div align="center">

<img src="https://skillicons.dev/icons?i=react,nextjs,angular,ts,js,reactnative,tailwind,bootstrap,vite,java,spring,nestjs,nodejs,py,fastapi,cs,prisma,postgres,mysql,mongodb,redis,kafka,docker,aws,gcp,azure,githubactions,git,jest,idea,vscode&theme=dark&perline=11" />

</div>

<br/>

<table align="center">
<tr>
<td valign="top" width="50%">

**Frontend**
```
React · Next.js · Angular · React Native
TypeScript · JavaScript · Vite
Tailwind CSS · Bootstrap
```

**Backend**
```
Java (Spring Boot, MicroProfile)
NestJS / Node.js · Python (FastAPI) · C#
```

</td>
<td valign="top" width="50%">

**Bases de datos & ORM**
```
PostgreSQL · MariaDB · MySQL
Oracle · MongoDB · Redis
Prisma · SQLAlchemy
```

**Herramientas & prácticas**
```
Docker · GitHub Actions (CI/CD) · Git
Azure · Google Cloud Run · AWS S3
Microservicios · CQRS · Kafka · BullMQ
JUnit · Jest · Pytest
SCRUM · UML/C4
UiPath (RPA) · Creatio (BPM)
```

</td>
</tr>
</table>

<br/>

## 🚀 Proyectos destacados

<table align="center">
<tr>
<td width="100%">

### 🏟️ Sistema de Reservas de Canchas y Salones

Plataforma para gestionar reservas de dos canchas deportivas y salones de eventos. La pantalla principal muestra el listado de reservaciones con filtros por cliente, hora, fecha y estado.

Backend desplegado en Render · Base de datos en Neon (PostgreSQL)

<img src="https://img.shields.io/badge/CQRS-4B0082?style=for-the-badge" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />

<br/><br/>

<a href="https://github.com/Kvilleda089/api-reservation">
  <img src="https://img.shields.io/badge/Ver_repositorio-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/><br/>

#### 🔧 Despliegue y flujo de trabajo

El proyecto se despliega en **Render** a partir de un `Dockerfile`, con dos ramas conectadas a sus propios servicios (`quality-assurance` para pruebas y `master` para producción), compartiendo una base de datos en **Neon**.

<p align="center">
  <img src="assets/projects/reservation-api/ReservaFacil-Diagrama Despliegue.jpg" width="48%" alt="Configuración de despliegue en Render"/>
  &nbsp;
  <img src="assets/projects/reservation-api/flujo de trabajo.png" width="48%" alt="Flujo de trabajo: develop, quality-assurance y master"/>
</p>

<p align="center">
  <sub><b>Izquierda:</b> configuración del despliegue en Render · <b>Derecha:</b> flujo de ramas de GitHub hacia Render y Neon</sub>
</p>

<br/>

#### 🖥️ Frontend — ReservaFácil (reservation-web)

Interfaz web construida con **Next.js (App Router)**, organizada por features (agenda, auth, dashboard, employee, statistics, client). Maneja el login y la sesión del empleado con `AuthContext`, y protege las rutas según el rol (`COURT_MANAGER`, `ADMINISTRATOR`, `SUPER_ADMINISTRATOR`) con un componente de ruta protegida. Se comunica con la API mediante un cliente Axios con interceptor que agrega el token automáticamente.

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" />

<br/><br/>

<a href="https://github.com/Kvilleda089/reservation-web">
  <img src="https://img.shields.io/badge/Ver_repositorio-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/><br/>

<p align="center">
  <img src="assets/projects/reservation-web/arquitectura_frontend_reservation_web.svg" width="70%" alt="Arquitectura del frontend reservation-web"/>
</p>

<p align="center">
  <sub>Arquitectura del frontend: organización por features, autenticación y rutas protegidas</sub>
</p>

</td>
</tr>
</table>

<br/>

<table align="center">
<tr>
<td width="100%">

### 🔐 Secure File Platform

Plataforma para **gestionar archivos de forma segura**, con acceso según el rol y el área de cada usuario. Permite subir, buscar, ver, descargar y eliminar archivos, y guarda un historial de accesos y operaciones.

- **Permisos por rol y área**: estándar, jefe de área, gerente y administrador.
- **Sesión en cookie `HttpOnly`** de 8 horas; en base de datos solo se guarda el hash del token.
- **Contraseñas con argon2** y bloqueo de 30 minutos tras 5 intentos fallidos.
- **Validación del contenido real** de cada archivo (PDF, PNG, JPG, DOCX y XLSX, hasta 20 MB).
- **Auditoría** de inicios de sesión, cargas, descargas, eliminaciones y accesos denegados.

#### ⚙️ API (secure-file-platform-api)

<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
<img src="https://img.shields.io/badge/CQRS-4B0082?style=for-the-badge" />
<img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" />
<img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" />

<br/><br/>

<a href="https://github.com/Kvilleda089/secure-file-platform-api">
  <img src="https://img.shields.io/badge/Ver_repositorio-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/><br/>

<p align="center">
  <img src="assets/projects/secure-file-platform-api/arquitectura-api.svg" width="80%" alt="Arquitectura de Secure File Platform API"/>
</p>
<p align="center">
  <sub>Arquitectura: guards, controllers, CQRS, políticas de acceso, base de datos y almacenamiento</sub>
</p>

<br/>

<p align="center">
  <img src="assets/projects/secure-file-platform-api/despliegue-api.svg" width="80%" alt="Diagrama de despliegue de Secure File Platform API"/>
</p>
<p align="center">
  <sub>Despliegue: GitHub Actions, VM de Azure, Docker Compose y volúmenes</sub>
</p>

<br/>

#### 🖥️ Frontend (secure-file-platform-web)

<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />

<br/><br/>

<a href="https://github.com/Kvilleda089/secure-file-platform-web">
  <img src="https://img.shields.io/badge/Ver_repositorio-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/><br/>

<p align="center">
  <img src="assets/projects/secure-file-platform-web/arquitectura-web.svg" width="80%" alt="Arquitectura de Secure File Platform Web"/>
</p>
<p align="center">
  <sub>Arquitectura: rutas protegidas, features, hooks compartidos y cliente de la API</sub>
</p>

<br/>

<p align="center">
  <img src="assets/projects/secure-file-platform-web/despliegue-web.svg" width="80%" alt="Diagrama de despliegue de Secure File Platform Web"/>
</p>
<p align="center">