# KeyPulse

Autenticador TOTP local para escritorio, basado en Tauri 2 y en la interfaz web de KeyPulse.

## Compilar sin instalar herramientas localmente

En GitHub Actions, abre **Build KeyPulse** y ejecuta **Run workflow**. Descarga los instaladores en Releases cuando estén disponibles. Los paquetes no están firmados.

## Desarrollo local (opcional)

Instala los requisitos de Tauri 2, ejecuta `npm install`, `npm run tauri -- icon src/logo.svg` y `npm run tauri -- dev`.

## Aviso de seguridad — v0.1.0

El instalador Windows NSIS v0.1.0 recibió 7/68 detecciones en VirusTotal. La causa no está confirmada. No ejecutes ni distribuyas ese instalador mientras se investiga. Las nuevas compilaciones incluyen auditorías de dependencias npm y Rust y permanecen como borrador. Estas comprobaciones no certifican que un binario esté libre de malware.

## Seguridad

La bóveda de escritorio es independiente de la web. No publiques secretos TOTP ni contraseñas en el repositorio. Conserva tus códigos de recuperación. La opción de recordar dispositivo reduce la protección ante acceso local. Proyecto experimental sin auditoría de seguridad; prueba con cuentas de prueba primero.

Web: https://keypulsegithub.vercel.app/
