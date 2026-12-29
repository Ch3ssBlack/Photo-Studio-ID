# Photo Studio ID v1.8

Generador de fotografías de identificación y plantillas listas para imprimir a **300 DPI**, 100% local y privado. Disponible como aplicación de escritorio para **Linux** y **Windows**, así como en versión web.

Desarrollado por **José Serapio Mariano Arellano** — **CodixSoft**.

## Características principales

- **Formatos oficiales exactos (a 300 DPI):**
  - Infantil (25 × 30 mm)
  - Cartilla Militar de México (35 × 45 mm)
  - Pasaporte Mexicano (35 × 45 mm)
  - Credencial (30 × 40 mm)
  - Visa USA (51 × 51 mm)
  - Diploma (50 × 70 mm, recorte ovalado)
  - Título (60 × 90 mm, recorte ovalado)
  - **Formatos personalizados:** crea, guarda y elimina tus propias medidas en milímetros.
- **Encuadre y fondo:**
  - Arrastrar y soltar (o pegar con `Ctrl+V`).
  - Zoom rápido con rueda del ratón o teclas `+` / `-`, y centrado con `0`.
  - Guía visual de coronilla, línea de ojos y mentón.
  - Detección automática de rostro (si el navegador/entorno soporta `FaceDetector`).
  - Eliminación y reemplazo de fondo local con gotero, tolerancia y suavizado de borde.
- **Procesamiento fotográfico:**
  - 7 variantes automáticas (Original equilibrada, Estudio suave, Alta nitidez, Piel cálida, Luz fría, Blanco y negro clásico y Profundidad sutil).
  - Ajuste fino de brillo, contraste, saturación, temperatura y calidad JPG.
- **Plantillas para impresión:**
  - Papel **Carta**, **1/2 Carta** y **4×6 pulgadas**.
  - Orientación **Vertical** y **Horizontal**.
  - Guías de corte rectangulares u ovaladas.
  - Descarga individual JPG (con metadatos DPI reales), **PDF a escala real**, plantilla JPG e impresión directa.
- **Personalización:**
  - 10 temas de color (Claro, Oscuro, Azul, Amarillo, Naranja, Rosa, Verde militar, Violeta, Marrón y Turquesa).
  - Exportación e importación de toda la configuración y formatos personalizados en archivo `.json`.

## Instalación

### Linux (Ubuntu, Linux Mint, Debian)
Descarga el archivo `photo-studio-id_1.8.0_amd64.deb` desde la sección **Releases** y ejecuta:

```bash
sudo dpkg -i photo-studio-id_1.8.0_amd64.deb
sudo apt-get install -f
