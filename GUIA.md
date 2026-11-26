# JALIMA EXPRESS – Guía de puesta en marcha

App web (PWA) de pedidos y entregas en tiempo real. Un solo archivo: `index.html`.

## 1. Cómo funciona

| Rol | Qué hace |
|---|---|
| **Negocio** | Crea pedidos (cliente, dirección, referencia, link de Maps, productos, monto, envío, forma de pago), puede asignarlos a un repartidor o dejarlos abiertos, ve el estado en vivo, cancela, repite pedidos, descarga CSV. |
| **Repartidor** | Recibe los pedidos nuevos con sonido y vibración, acepta (solo uno puede tomarlo), marca "Salí a entregar" → "Entregado" o "No se pudo", llama / WhatsApp / abre el mapa. Ve sus ganancias y el efectivo que debe entregar al negocio. |

Flujo de estados: **Nuevo → Aceptado → En camino → Entregado** (o Cancelado / No entregado). Todo queda con historial y hora.

## 2. Firebase (una sola vez, ~10 min)

1. Entra a https://console.firebase.google.com → **Agregar proyecto**.
2. **Configuración del proyecto → Tus apps → Web (`</>`)** → registra la app y copia el bloque `firebaseConfig`.
3. **Authentication → Comenzar → Correo electrónico/contraseña → Activar**.
4. **Firestore Database → Crear base de datos** (modo producción, región cercana).
5. Firestore → pestaña **Reglas** → pega las reglas de abajo → **Publicar**.
6. Abre la app; en la primera pantalla pega el `firebaseConfig` y toca **Guardar**. (Si prefieres, pégalo dentro del archivo en `EMBEDDED_CONFIG` y listo para todos los dispositivos.)

### Reglas de seguridad

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function myRole() { return get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role; }

    match /users/{uid} {
      allow read: if signedIn();
      allow create: if signedIn() && request.auth.uid == uid
                    && request.resource.data.role in ['negocio','repartidor'];
      allow update: if signedIn() && request.auth.uid == uid
                    && request.resource.data.role == resource.data.role;
    }

    match /orders/{orderId} {
      allow read: if signedIn() && (
        resource.data.businessId == request.auth.uid ||
        resource.data.driverId == request.auth.uid ||
        (myRole() == 'repartidor' && resource.data.status == 'nuevo'));
      allow create: if signedIn() && myRole() == 'negocio'
                    && request.resource.data.businessId == request.auth.uid;
      allow update: if signedIn() && (
        resource.data.businessId == request.auth.uid ||
        (myRole() == 'repartidor' &&
          (resource.data.driverId == request.auth.uid || resource.data.status == 'nuevo')));
      allow delete: if false;
    }
  }
}
```

## 3. Publicarla para usarla en varios dispositivos

Necesita estar en internet con **HTTPS** (así funcionan sonido, instalación y notificaciones). Opciones gratis:

- **GitHub Pages** (se puede hacer desde el celular): crea un repositorio, sube `index.html`, activa Pages en *Settings → Pages*.
- **Netlify Drop** (https://app.netlify.com/drop): arrastra la carpeta con `index.html`.
- **Firebase Hosting**: `firebase init hosting` y `firebase deploy` (requiere computadora).

**Importante:** después de publicar, agrega tu dominio en Firebase → *Authentication → Configuración → Dominios autorizados*, o el inicio de sesión dará error.

Luego en cada teléfono: abre el link → menú del navegador → **Agregar a pantalla de inicio** (o botón "Instalar app" dentro del menú de la app).

## 4. Recomendaciones profesionales

**Seguridad**
- Las reglas de arriba ya impiden que un negocio vea pedidos de otro. Mantén el modo producción; nunca uses reglas `allow read, write: if true`.
- Activa **Firebase App Check** y restringe la API key al dominio de tu app (Google Cloud → Credenciales).
- Cada negocio nuevo debería ser aprobado por ti. Mejora futura: campo `approved` en `users` y regla que lo exija.

**Operación**
- Usa siempre el **link de ubicación de Google Maps** además de la referencia: en Nicaragua las direcciones por referencia fallan mucho.
- Define una tarifa de envío fija por zona para evitar discusiones; la app recuerda el último envío usado.
- Haz el **cierre de caja** diario: la pestaña Historial muestra cuánto efectivo debe entregar cada repartidor.

**Alertas**
- Con la app abierta, suena y vibra al llegar un pedido. Para avisar con la **app cerrada** hace falta Firebase Cloud Messaging + una Cloud Function (requiere plan Blaze, con capa gratuita amplia). Es la mejora de mayor valor.

**Siguientes versiones**
- Panel de administrador (ver todos los negocios y repartidores, comisiones).
- Marcar "efectivo rendido" por repartidor.
- Foto de comprobante de entrega (Firebase Storage).
- Seguimiento de ubicación del repartidor en mapa.
- Respaldo semanal: exportar Firestore o descargar el CSV del Historial.

**Costos:** el plan gratuito de Firebase (Spark) alcanza para cientos de pedidos diarios. Vigila el uso en la consola.
