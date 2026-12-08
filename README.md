# STREAMHUB

Página web estática (GitHub Pages).

- `index.html` – la página, el panel de administración y el asistente.
- `data.json` – todo el contenido editable (apps, precios, textos, FAQ, ajustes del asistente). Lo actualiza el panel solo.
- `img/` – imágenes de cada app (también se suben desde el panel).

## Panel de administración
Toca 5 veces el logo (o abre `/#admin`). Conecta GitHub una sola vez con un token de acceso personal
(*fine-grained*, solo este repositorio, permiso **Contents: Read and write**). El token se guarda únicamente en el
dispositivo del administrador. Desde entonces cada cambio se guarda solo en `data.json` y la web se actualiza en ~1 minuto.
