# Insertaos Awards · cómo ponerla en marcha

Archivos: `index.html`, `logo.jpg`, `robots.txt` y `firestore.rules`.

## 1. Crear la base de datos (Firebase, gratis)

1. Entra en https://console.firebase.google.com y pulsa **Crear proyecto** (Analytics no hace falta).
2. **Build → Authentication → Comenzar → Método de acceso → Anónimo → Habilitar**.
3. **Build → Firestore Database → Crear base de datos** (ubicación `eur3` o `europe-southwest1`, modo producción).
4. En Firestore, pestaña **Reglas**: borra lo que haya, pega el contenido de `firestore.rules` y pulsa **Publicar**.
5. **Configuración del proyecto (rueda dentada) → General → Tus apps → icono `</>`** (app web). Ponle un nombre, no marques Hosting. Te enseña un bloque `firebaseConfig`.
6. Copia `apiKey`, `authDomain`, `projectId` y `appId` en el bloque `firebase` de `index.html`.

La `apiKey` de Firebase no es secreta: está pensada para ir en la web. Lo que protege los votos son las reglas.

## 2. Subirla a GitHub Pages

1. Crea un repositorio nuevo en GitHub con un nombre poco obvio (por ejemplo `ia-2026-x7k`).
2. Sube los 4 archivos (**Add file → Upload files**).
3. **Settings → Pages → Branch: main / (root) → Save**. En un minuto tendrás la URL `https://tuusuario.github.io/ia-2026-x7k/`.
4. En Firebase, **Authentication → Configuración → Dominios autorizados → Agregar dominio**: `tuusuario.github.io`.
5. Manda la URL por el grupo.

## Cómo se vota

- Al entrar, cada uno elige **su nombre de la lista** y se pone un **PIN de 4 números**. Solo se puede votar con los nombres de la lista.
- **Nadie puede votarse a sí mismo**: a cada uno no le sale su propio nombre en los premios a personas.
- Cada nombre vota **una sola vez**: si alguien elige un nombre que ya está cogido, le pide el PIN de esa persona.
- Con su PIN, cada uno puede volver a entrar desde otro móvil y cambiar su voto hasta el cierre.
- El PIN no se puede recuperar. Si alguien lo olvida, se borra su nombre en Firebase (Firestore → `voters` → su nombre) y vuelve a entrar.
- En la pestaña Votar todos ven **quién ha votado** y cuántos premios lleva cada uno, pero no **qué** ha votado.
- Si alguien te dice "yo no he votado" y aparece como que sí, alguien ha cogido su nombre: borra en Firestore su documento de `voters`, `participants` y `ballots` y que entre él.

## Los dos contadores

1. **Votación** hasta el **13 de diciembre a las 23:59**. Se vota premio a premio (uno por pantalla) y al final, en "Revisar y enviar", se pulsa **Enviar mis votos**. Se puede cambiar y reenviar hasta el cierre. Si alguien deja cambios sin enviar con la web abierta, se envían solos en el último minuto.
2. **Gala** el **25 de diciembre a las 23:59**. Entre las dos fechas los votos están guardados bajo llave: no se puede votar ni verlos.

## Gala sin spoilers

- Antes de que empiece la gala, la base de datos **no deja leer ningún voto**, ni a ti. No hay manera de ver resultados antes de tiempo.
- Los premios salen **de uno en uno**. En cada sobre: el 4º aparece y se cae a la papelera, luego suben al podio el 3º y el 2º, redoble, y el ganador con confeti. Después, "Siguiente premio". Al final sale el palmarés completo.
- Los empatados comparten puesto.

## Privacidad

- La web no aparece en Google (`noindex` y `robots.txt`). Solo entra quien tenga el enlace.
- Con un repositorio público el código es visible en GitHub, pero no contiene votos ni PINs. Para que el repositorio sea privado y aun así tener Pages hace falta GitHub Pro.

## Cambiar cosas

Todo está en el bloque `CONFIGURACIÓN` al principio de `index.html`: las dos fechas (`votacionCierra` y `galaEmpieza`), amigos y listas de vídeos, fotos, equipos y fiestas.

Si cambias alguna **fecha** o la lista de **amigos**, cámbialas también en `firestore.rules` (la fecha va en milisegundos) y vuelve a publicar las reglas en Firebase.

## Probar sin Firebase

Abre `index.html` con la configuración de Firebase vacía: funciona en modo prueba. Añade `?cerrada` al final de la URL para ver cómo queda entre los dos contadores, o `?gala` para ver la gala con votos inventados.
