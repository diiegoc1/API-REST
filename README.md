# ✂️ API de turnos · Tijeras

API REST para reservar turnos en una peluquería: consulta de servicios y horarios libres, reserva sin registro y un panel de administración protegido con login. Corre en un **servidor propio en AWS**, con Docker, HTTPS automático y backups.

![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-API%20REST-000000?logo=express&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-HTTPS-1F88C0?logo=caddy&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)

**🌐 En vivo:** https://turnos-tijeras.duckdns.org
**🌐 URL original en RENDER:** https://api-rest-vzuj.onrender.com
**📖 Documentación interactiva (Swagger):** https://turnos-tijeras.duckdns.org/docs

---

## 📌 Qué es este proyecto

Este repositorio junta dos trabajos de *Prácticas Profesionalizantes II*:

1. **Proyecto 1 · Mi propia API REST:** construir la API (rutas, validación, autenticación, base de datos, documentación y pruebas).
2. **Proyecto 4 · Servidor propio (Linux, Docker y HTTPS):** sacarla de un hosting gratuito y publicarla en un servidor mío, con dominio, certificado y backup.

---

## 🧩 Parte 1 · La API

### Endpoints

| Método | Ruta | Acceso | Qué hace |
|---|---|---|---|
| GET | `/api/v1/servicios` | Público | Lista los servicios con precio y duración |
| GET | `/api/v1/turnos/libres?fecha=AAAA-MM-DD` | Público | Horarios libres de un día |
| POST | `/api/v1/turnos` | Público | Reserva un turno (201, 400 si hay datos inválidos, 409 si el horario está ocupado) |
| POST | `/api/v1/auth/login` | Público | Login del administrador, devuelve un JWT |
| GET | `/api/v1/admin/turnos` | 🔒 JWT | Lista turnos con filtros (`fecha`, `estado`) y paginado |
| PATCH | `/api/v1/admin/turnos/:id` | 🔒 JWT | Cambia el estado (pendiente, confirmado, atendido, cancelado) |
| DELETE | `/api/v1/admin/turnos/:id` | 🔒 JWT | Borra un turno |

### Qué incluye

- **Validación** de los datos de entrada (nombre, teléfono, servicio, fecha futura, horario de atención).
- **Autenticación** con JWT (8 horas) y claves guardadas con **bcrypt**.
- **Seguridad básica:** `helmet`, CORS configurable, límite de pedidos por minuto (`express-rate-limit`) y tamaño máximo del cuerpo.
- **Base de datos en Supabase (PostgreSQL)**, con una restricción única para que no se puedan reservar dos turnos en el mismo horario.
- **Documentación OpenAPI** con Swagger UI en `/docs`.
- **Pruebas automáticas** con Vitest y Supertest: la base de datos se reemplaza por un *mock* en memoria, así que las pruebas no tocan datos reales ni necesitan claves.

---

## 🚀 Parte 2 · Del código al servidor

### Cómo llegué hasta acá

No pude usar Docker Desktop en mi versión de Windows, así que armé el camino en etapas:

1. **Máquina virtual local (VirtualBox + Ubuntu Server):** para practicar Linux y Docker de verdad. Activé la virtualización en la BIOS, configuré el reenvío de puertos y me conecté por **SSH** desde PowerShell.
2. **Servidor en la nube (AWS EC2, Ubuntu 24.04):** para la entrega real, con IP pública. Creé la instancia, el *grupo de seguridad* (puertos 22, 80 y 443) y una **IP elástica** para que la dirección no cambie al reiniciar.
3. **Dominio gratuito (DuckDNS):** un subdominio con un registro A que apunta a la IP elástica.
4. **Despliegue con Docker Compose:** la API y Caddy en contenedores, levantados con un solo comando.

### Arquitectura

```mermaid
flowchart LR
    N[Navegador] -->|HTTPS| D[DuckDNS<br/>subdominio.duckdns.org]
    D --> IP[IP elástica<br/>AWS EC2]
    subgraph Servidor[Servidor Ubuntu en AWS · Docker Compose]
        C[Caddy<br/>:80 / :443] --> A[API Node.js<br/>:3000]
    end
    IP --> C
    A --> S[(Supabase<br/>PostgreSQL)]
```

- **Caddy** atiende los puertos 80 y 443, pide solo el certificado a Let's Encrypt y lo renueva, y le pasa los pedidos a la API.
- La **API** no se publica al exterior: solo Caddy puede llegar a ella dentro de la red de Docker.
- Los datos de Caddy (certificados) y de la API viven en **volúmenes**, así que sobreviven a reinicios y actualizaciones.

### Seguridad del servidor

- Firewall `ufw` activo, permitiendo solo SSH, 80 y 443, y un grupo de seguridad de AWS como segunda capa.
- Acceso por SSH con clave (`.pem`), sin contraseña.
- El archivo `.env` con los secretos **no está en el repositorio**: se crea a mano en el servidor con permisos `600`.
- Todo el tráfico va cifrado con TLS (HTTPS).

### Backup automático

Un script (`backup.sh`) comprime el volumen de datos con la fecha en el nombre y borra los backups de más de 7 días. Corre solo todas las noches a las 3 con `cron`:

```
0 3 * * * /home/ubuntu/backup.sh >> /home/ubuntu/backup.log 2>&1
```

### Imagen publicada automáticamente

Un workflow de **GitHub Actions** construye la imagen de Docker en cada push y la publica en el registro de GitHub (`ghcr.io/diiegoc1/api-rest`). El servidor la descarga ya construida, y actualizar es:

```bash
git pull
docker compose pull
docker compose up -d
```

---

## 🛠️ Cómo correrlo

### Localmente

```bash
git clone https://github.com/diiegoc1/API-REST.git
cd API-REST
npm install
cp .env.example .env     # completá tus valores
npm run dev
```

### Con Docker Compose

```bash
docker compose up -d --build
docker compose ps
```


### Pruebas

```bash
npm test
```

---

## 📁 Estructura

```
API-REST/
├── src/
│   ├── app.js            # la aplicación Express (sin listen, para poder probarla)
│   ├── servidor.js       # arranca el servidor
│   ├── db.js             # acceso a la base de datos (Supabase)
│   ├── validar.js        # reglas de validación y servicios
│   ├── limitadores.js    # límites de pedidos
│   ├── docs.js           # documentación OpenAPI
│   ├── rutas/            # turnos, auth y admin
│   └── middleware/       # verificación del token
├── public/               # página de reservas
├── tests/                # pruebas
├── Dockerfile
├── compose.yaml          # API + Caddy
├── Caddyfile             # dominio y proxy inverso con HTTPS
└── package.json
```

---

## 🎓 Qué aprendí

- Diseñar y documentar una API REST, con validación, autenticación y pruebas.
- Moverme por Linux desde la terminal: archivos, permisos, procesos, puertos y diagnóstico de red.
- Empaquetar una aplicación con Docker y orquestarla con Compose.
- Cómo viaja un pedido: DNS → IP → firewall → proxy inverso → aplicación → base de datos.
- Publicar con HTTPS real (Let's Encrypt), y cuidar los secretos y los accesos.
- Operar un servidor: actualizar sin perder datos, programar tareas con `cron` y hacer backups.
- Resolver problemas concretos: virtualización desactivada en la BIOS, reglas del grupo de seguridad, IP elástica sin asociar, conflictos de puertos y nombres en Docker.

---

## 👤 Autor

**Diego Cabello** · [@diiegoc1](https://github.com/diiegoc1)
Prácticas Profesionalizantes II
