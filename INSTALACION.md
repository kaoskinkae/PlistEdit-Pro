# PlistEdit Pro 1.10 en castellano

**Desarrollo de la aplicación** · [Fat Cat Software](https://www.fatcatsoftware.com/plisteditpro/)  
**Traducción y prueba de uso** · [kaoskinkae](https://github.com/kaoskinkae)

El 13 de diciembre de 2026 se solicitó a Fat Cat Software que estudiara incorporar el castellano a la distribución oficial. La solicitud está pendiente de respuesta. [Aquí se documentará la versión oficial si se incorpora](README.md#official-inclusion).

## Instalación en una copia de prueba

1. Descarga [PlistEdit-Pro-1.10-es-r1.zip](https://github.com/kaoskinkae/PlistEdit-Pro-es/releases/download/es-1.10-r1/PlistEdit-Pro-1.10-es-r1.zip). Descomprímelo con doble clic. Debes obtener una carpeta llamada `es.lproj`.
2. Cierra PlistEdit Pro. En Finder, selecciona la aplicación y pulsa ⌘D. Trabaja únicamente en el duplicado.
3. Haz clic derecho en el duplicado y selecciona **Mostrar contenido del paquete**. Abre `Contents/Resources`.
4. Si ya hay una carpeta `es.lproj`, guarda antes una copia fuera de la aplicación. Sustituye solo esa carpeta. Conserva intactas `Base.lproj`, `en.lproj` y las demás.
5. Comprueba que la ruta termina en `Contents/Resources/es.lproj/MainMenu.strings`. Evita anidar dos carpetas `es.lproj`.
6. Con el español como idioma preferido, abre la copia. Prueba los menús, las preferencias y la edición con un documento de prueba.

**Si algo falla**, vuelve a la aplicación original. Modificar el paquete puede invalidar su firma. Si macOS impide abrir la copia, mantén activadas las protecciones. Las actualizaciones pueden reemplazar la traducción.

El ZIP solo contiene archivos de idioma. La aplicación y la licencia se obtienen directamente de Fat Cat Software.

## Verificación opcional

En Terminal, escribe `shasum -a 256 `, arrastra el ZIP a la ventana y pulsa Intro. El resultado para la revisión r1 debe ser

```text
e3f7745b68c74d24f8fd321702e7af4655bdde11a8fde60bbc116094e0755bf4
```
