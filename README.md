# EPK web de Joaquín Fénix

Una sola página (`index.html`) con bio, cifras, música, vídeo, directo, prensa, fotos y contacto.

## Qué falta por rellenar
Todo se edita en el bloque `EPK = {...}` al final de `index.html`. Un valor vacío oculta su bloque.

1. **Fotos**: los originales están en `fotos/` (1.JPG a 5.JPG) y las versiones ligeras para la web en `fotos/web/`. Si añadís fotos nuevas, subid el original y pedid que se genere su versión web.
2. **Cifras**: tres datos resumidos de Spotify (diciembre de 2026) en `facts`. Actualizadlos cada pocos meses.
3. **Ficha del directo**: set de 45 minutos y rider 2026 enlazado desde Drive ("Booking/RIDER JOAQUIN FÉNIX 2026.pdf"). El archivo de Drive tiene que estar compartido como "cualquiera con el enlace". Sin caché orientativo, a propósito.
4. **Descargas**: fotos en alta (carpeta del repo), dossier y rider (Drive, compartidos con "cualquiera con el enlace"). Si cambiáis un PDF en Drive, usad "Gestionar versiones → Subir nueva versión" para que el enlace no cambie.
5. **Vídeo**: la sección se quitó hasta tener un directo grabado con calidad. Se puede recuperar del historial de git (commit "Primera versión del EPK web").
6. **Teléfono** del contacto, solo si Aharón quiere que salga.

## Dónde está publicada
GitHub Pages sirve la rama `main` de este repositorio en https://losjoaquin.github.io/joaquin-fenix-epk/
Cada cambio que se sube a `main` se publica solo en uno o dos minutos.

Para editar sin instalar nada: abre `index.html` en github.com, pulsa el lápiz, cambia el bloque `EPK = {...}` y haz commit. Las fotos se suben a la carpeta `fotos/` con "Add file → Upload files".

Si algún día tenéis dominio propio, se configura en Settings → Pages → Custom domain.

Usad esa URL en la firma y en cada mail de booking: el mail corto, y el EPK con todo lo demás.
