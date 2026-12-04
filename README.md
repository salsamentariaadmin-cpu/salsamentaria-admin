# Salsamentaria Admin — versión independiente

## Antes de publicar
1. En la aplicación anterior, exporte un respaldo JSON de los datos de Salsamentaria (si existen). Guarde también el ZIP original. No borre datos del navegador ni documentos de Firebase.
2. Confirme que Firebase Console muestra el proyecto `salsamentaria-admin`, que Authentication tiene habilitado correo/contraseña y que existe la cuenta autorizada.
3. En Firestore, publique las reglas de `firestore.rules` únicamente en ese proyecto. Si otras aplicaciones usan ese mismo proyecto, integre el bloque nuevo con sus reglas existentes en vez de sustituirlas. Las reglas de este paquete solo permiten acceso al documento propio en `salsamentariaData/{uid}`. No se necesita crear la colección manualmente.
4. Descomprima este ZIP y suba sus archivos a la raíz del repositorio, reemplazando los correspondientes. Retire del repositorio los recursos antiguos de peces (aquarium-portada-mobile.png, aquarium-portada-wide.png, portada.png, splash-v7.png, splash.png), patch.py, top.txt, MIGRACION_FIREBASE.md y ETAPA*_CAMBIOS.md si ya no los necesita. No ejecute patch.py antiguo.
5. Espere el despliegue de GitHub Pages y recargue con Ctrl+F5. Si persiste la versión anterior, en DevTools > Application > Service Workers, actualice o desregistre solo el worker de este sitio; no use Clear site data.

## Datos
La nueva versión empieza con inventario vacío. Usa una clave local por UID y una colección nueva; no importa automáticamente datos de Aquarium Fish ni elimina los anteriores. Para recuperar datos propios, revise el JSON exportado y confirme que corresponde exclusivamente a Salsamentaria. En una copia del JSON, cambie el campo superior `app` a `Salsamentaria Admin` y restaure desde la aplicación nueva. No importe un respaldo del negocio de peces. La restauración reemplaza los registros actuales; haga respaldo antes.

## Pruebas pendientes en el entorno real
Iniciar sesión, crear un producto de prueba, recargar, comprobar documento por UID en Firebase, verificar desde otro dispositivo, probar venta, cotización, JARVIS y exportación. No se han probado credenciales ni conexión real. Se conserva el mecanismo de sincronización de documento completo del original; evite ediciones simultáneas desde varios dispositivos hasta validar conflictos. La caché local no garantiza inicio de sesión sin conexión. Las categorías y el logo son provisionales.
