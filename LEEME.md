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
- Si alguien te dice "yo no he votado" y aparece como que sí, alguien ha cogido su nombre: borra en Firestore su documento de `voters`, `participants`, `ballots` y `ballots2` y que entre él.

## Las dos votaciones

1. **Primera votación**, hasta el **13 de diciembre a las 23:59**. Se vota premio a premio (uno por pantalla) a cualquiera de la lista. En los tres últimos premios (**Equipo del año, Fiesta del año y Mejor personaje secundario**) no hay lista: cada uno **escribe** su respuesta. Al final, en "Revisar y enviar", se pulsa **Enviar mis votos**.
2. **Votación final**, del 13 al **25 de diciembre a las 23:59**. Pasan a la final los **4 más votados de cada premio** (también en los premios escritos). Si hay empate en el 4º puesto, pasan todos los empatados. Los finalistas salen en la pestaña Gala, en orden alfabético, y se vuelve a votar entre ellos.
3. **Gala**, desde el 25 a las 23:59, con los resultados de la votación final.

**Foto del año y Vídeo del año:** en la primera votación cada uno **manda su foto y su vídeo** desde su premio. Las fotos se reducen solas; los vídeos pueden pesar hasta unos 17 MB (si pesa más, que lo pase antes por WhatsApp para comprimirlo). Hasta el 13 solo los ve quien los manda. Desde el 13 se ven todos (en Votar y en la pestaña Gala) y en la final se vota entre todos los mandados. Nadie puede votar su propia foto o vídeo. En la gala, al salir el ganador se enseña en grande.

Los archivos se guardan en la propia base de datos (Firestore) troceados, porque Firebase Storage obliga a poner tarjeta (plan Blaze). Con el plan gratis caben de sobra (1 GB). El plan gratis deja descargar 10 GB al mes: los vídeos solo se descargan si alguien pulsa "Ver vídeo".

En las dos votaciones se puede cambiar y reenviar hasta el cierre. Si alguien deja cambios sin enviar con la web abierta, se envían solos en el último minuto.

En los premios escritos, las respuestas que solo cambian en mayúsculas, tildes o espacios cuentan como la misma ("Fiesta de Leo" = "fiesta de léo"). Si alguien lo escribe distinto ("Fiesta Leo"), cuenta aparte.

## Gala sin spoilers

- Los votos de la **final** no se pueden leer hasta que empieza la gala, ni siquiera tú. Los de la **primera votación** sí se pueden leer desde el 13, porque cada móvil los necesita para calcular los finalistas. La web no los enseña, pero alguien que sepa de Firebase podría verlos.
- Los premios salen **de uno en uno**. En cada sobre: el 4º aparece y se cae a la papelera, luego suben al podio el 3º y el 2º, redoble, y el ganador con confeti. Después, "Siguiente premio". Al final sale el palmarés completo.
- Los empatados comparten puesto.

## Privacidad

- La web no aparece en Google (`noindex` y `robots.txt`). Solo entra quien tenga el enlace.
- Con un repositorio público el código es visible en GitHub, pero no contiene votos ni PINs. Para que el repositorio sea privado y aun así tener Pages hace falta GitHub Pro.

## Cambiar cosas

Todo está en el bloque `CONFIGURACIÓN` al principio de `index.html`: las dos fechas (`votacionCierra` y `galaEmpieza`), amigos y listas de vídeos y fotos.

Si cambias alguna **fecha** o la lista de **amigos**, cámbialas también en `firestore.rules` (la fecha va en milisegundos) y vuelve a publicar las reglas en Firebase.

## Probar sin Firebase

Abre `index.html` con la configuración de Firebase vacía: funciona en modo prueba. Añade `?final` al final de la URL para ver la votación final con votos inventados, o `?gala` para ver la gala con votos inventados.
