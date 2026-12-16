# GESTOR INFODEYV

Aplicación .NET MAUI para Android destinada a autorizar equipos que envían respaldos de aplicaciones INFODEYV. CASAS es la primera aplicación del catálogo.

Abre `INFODEYV_GESTOR.sln` en Visual Studio con el SDK de .NET 11 y la carga de trabajo MAUI para Android. El identificador de la app es `com.infodeyv.gestor`.

## Configuración acordada para CASAS

- El administrador SQL dará de alta el primer gestor con un código de un solo uso y con vencimiento. El Gestor lo canjeará conectado a ZeroTier y guardará su propia credencial en SecureStorage.
- Cada instalación identificará la aplicación, su destino SQL y la red ZeroTier. El Gestor podrá emitir un QR de activación, consultar el equipo autorizado y solicitar su reemplazo.
- El QR de activación llevará la aplicación, la instalación, los datos para llegar al servidor y un código temporal de un solo uso. CASAS lo canjeará para obtener la credencial del equipo operativo, que guardará en SecureStorage.
- SQL Server aplicará el permiso de gestor y admitirá un solo origen activo por instalación. Al completar una activación de reemplazo, revocará el permiso del equipo anterior.
- La incorporación de equipos a ZeroTier seguirá a cargo del administrador de la red.

## Estado inicial

La solución ya muestra CASAS en el catálogo. La configuración del servidor se completará cuando estén definidos los procedimientos de alta, canje y reemplazo en SQL Server. El QR de prueba de conexión implementado en CASAS corresponde al flujo anterior. Mantén las credenciales reales y las imágenes QR exportadas fuera del repositorio.
