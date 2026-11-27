# Hotel Connect

Sistema para la gestión operativa y reservación hotelera en línea.
Proyecto integrador de **Desarrollo de Aplicaciones Móviles** · Grupo 4C · UTEZ
Docente: Derick Axel Lagunes Ramírez

## Integrantes

| Nombre | Matrícula |
|--------|-----------|
| Kevin Rios Robles | 20253ds063 |
| Luis Felipe Jimenez Quintero | 20253ds69 |
| Pedro Gael Bahena Hernández | 20253ds072 |

## Descripción de la solución

Hotel Connect centraliza las reservaciones de un hotel y elimina los problemas de la reservación telefónica (esperas, errores al capturar datos y falta de control operativo). Está formado por dos partes:

- **App Android (`HotelConnect`)**: Kotlin con Jetpack Compose. Usa Room para almacenamiento local, Retrofit para consumir la API y WorkManager para sincronización y notificaciones.
- **API REST (`HotelConnectServerspr`)**: Java 21 con Spring Boot, Spring Data JPA y MySQL. Entidades: `Usuario`, `Habitacion` y `Reservacion`.

Roles:

- **Cliente**: se registra e inicia sesión, consulta habitaciones, realiza y cancela reservaciones, y edita su perfil.
- **Administrador**: da de alta y baja habitaciones, realiza el check-out y consulta el estado general del sistema.

## Requisitos

- JDK 21
- MySQL en `localhost:3306` (la base `hotelData` se crea automáticamente)
- Android Studio con SDK 37 (minSdk 29)
- Emulador o dispositivo Android en la misma red que el servidor

## Instrucciones de ejecución

### 1. API (servidor)

1. Inicia MySQL. La configuración está en `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/hotelData?createDatabaseIfNotExist=true
   spring.datasource.username=root
   spring.datasource.password=root
   spring.jpa.hibernate.ddl-auto=update
   ```
   Ajusta usuario y contraseña si tu MySQL usa otros.
2. Ejecuta el servidor:
   ```bash
   cd HotelConnectServerspr
   ./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
   ```
3. La API queda en `http://localhost:8080/api/v1`. Para comprobar que funciona, abre `http://localhost:8080/api/v1/estado`.

### 2. App Android

1. Abre la carpeta `HotelConnect` en Android Studio y espera la sincronización de Gradle.
2. En `data/remote/RetrofitClient.kt` cambia `BASE_URL` por la IP de la computadora donde corre la API:
   - Dispositivo físico: `http://<IP-de-tu-PC>:8080/api/v1/` (misma red Wi-Fi)
   - Emulador: `http://10.0.2.2:8080/api/v1/`
3. Ejecuta la app (`Run ▶`).

## Endpoints

Base URL: `http://localhost:8080/api/v1`

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/habitaciones` | Lista todas las habitaciones |
| POST | `/habitaciones` | Crea una habitación (estado `DISPONIBLE` por defecto) |
| DELETE | `/habitaciones/{id}` | Elimina una habitación |
| PUT | `/habitaciones/{id}/checkout` | Check-out: habitación `DISPONIBLE` y reserva `FINALIZADA` |
| POST | `/usuarios/registro` | Registra un usuario |
| POST | `/usuarios/login` | Inicia sesión (`correoElectronico` y `contrasena`) |
| PUT | `/usuarios/{id}` | Actualiza nombre, correo, contraseña y foto de perfil |
| POST | `/reservaciones` | Crea una reservación (`CONFIRMADA`) y marca la habitación `OCUPADA` |
| PUT | `/reservaciones/{folio}/cancelar` | Cancela por folio y libera la habitación |
| GET | `/estado` | Estado del servidor con habitaciones, reservaciones y usuarios |

Ejemplo de login:

```bash
curl -X POST http://localhost:8080/api/v1/usuarios/login \
  -H "Content-Type: application/json" \
  -d '{"correoElectronico":"cliente@correo.com","contrasena":"1234"}'
```

## Estructuras de datos utilizadas

- **Lista enlazada**: habitaciones, clientes y reservaciones.
- **Pila**: bitácora de movimientos operativos.
