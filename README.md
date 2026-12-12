# GUACHE: descargas para Windows

Aquí se publica el instalador de GUACHE (caja, inventario y ventas) para Windows 10/11.
Este repositorio solo contiene el instalador; no tiene el código del programa.

## Cómo instalar
1. En la página [Releases](../../releases/latest) descarga `GUACHE-Instalador-….exe`.
2. Ábrelo. Windows mostrará «Windows protegió su PC» porque el instalador aún no tiene firma de código (cuesta dinero). Pulsa **Más información** y luego **Ejecutar de todas formas**.
3. Se instala solo para tu usuario, sin pedir contraseña de administrador, y abre GUACHE.

Funciona sin internet. Los datos quedan en `%LOCALAPPDATA%\GUACHE`, con un respaldo automático al cerrar.

## Verificar la descarga (opcional)
En PowerShell: `Get-FileHash .\GUACHE-Instalador-….exe` y compara con el SHA-256 de la página de la versión.

## Aviso
Esta versión de pruebas trae **datos y usuarios ficticios** (`admin` / `admin-demo-2026`, `vendedora` / `vendedora-demo-2026`). No la uses con datos reales del negocio.
