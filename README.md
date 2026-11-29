# Taller de GitHub

Vas a hacer tu primera **Pull Request**: añadir tu propia página a esta web.
Cuando la fusionemos, saldrás en https://gtalex1.github.io/taller-github/

## Antes de empezar
1. Una cuenta de GitHub: https://github.com/signup
2. Activa la verificación en dos pasos (2FA): https://github.com/settings/security

## Pasos
1. **Fork**: pulsa el botón **Fork** arriba a la derecha. Es tu copia del repositorio.
2. En tu fork, abre un entorno de trabajo. Elige una opción:
   - **Sin instalar nada**: **Code → Codespaces → Create codespace on main**.
   - **En tu ordenador** (necesitas Git y VS Code):
     ```bash
     git clone https://github.com/TU_USUARIO/taller-github.git
     cd taller-github
     code .
     ```
3. En la terminal (cambia `TU_USUARIO` por tu usuario de GitHub):
   ```bash
   git switch -c pagina-TU_USUARIO
   cp participantes/_plantilla.html participantes/TU_USUARIO.html
   ```
4. Abre `participantes/TU_USUARIO.html`, cambia tus datos y guarda.
5. Sube tus cambios:
   ```bash
   git status
   git add participantes/TU_USUARIO.html
   git commit -m "Añade la página de TU_USUARIO"
   git push -u origin pagina-TU_USUARIO
   ```
6. En GitHub pulsa **Compare & pull request** y crea la Pull Request.
7. Espera la revisión. Si te piden cambios, edita, haz otro `commit` y `git push`: la PR se actualiza sola.

## Reglas
- El archivo se llama como **tu usuario de GitHub**: `participantes/TU_USUARIO.html`.
- Toca **solo tu archivo**. Así no hay conflictos con nadie.

## Si algo falla
- `git status` te dice en qué rama estás y qué has cambiado.
- Si `git push` te da error, comprueba que estás en tu fork (`git remote -v`) y no en el original.

## Para quien organiza
- Activa Pages: **Settings → Pages → Deploy from a branch → main / (root)**.
- La Action de `.github/workflows/lista.yml` regenera `participantes.json` al fusionar una PR.
- No protejas `main` exigiendo PR para todo, o el bot no podrá guardar la lista.
