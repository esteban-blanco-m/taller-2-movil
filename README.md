# Taller 2 – Computación Móvil

App Android en Kotlin y Jetpack Compose que trabaja con permisos y recursos del teléfono:

- **Contactos:** pide permiso y muestra la lista de contactos del dispositivo.
- **Galería y cámara:** carga una imagen desde la galería o toma una foto.
- **Mapa:** busca una dirección, la convierte en coordenadas con Geocoder y la muestra en el mapa.

```mermaid
flowchart LR
    H[Home] --> C[Contactos]
    H --> I[Galería / Cámara]
    H --> M[Mapa]
    C -. permiso .-> P1[READ_CONTACTS]
    I -. permiso .-> P2[CAMERA]
    M -. dirección .-> G[Geocoder]
```

**Ejecución:** abrir el proyecto en Android Studio y ejecutar la configuración `app`.

---

Taller de Computación Móvil, Pontificia Universidad Javeriana.
**Integrantes:** Sophie Mejía · Esteban Blanco
