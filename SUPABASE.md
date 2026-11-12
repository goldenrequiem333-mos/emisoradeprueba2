# Configuración de Supabase

1. Crea un proyecto en Supabase y ejecuta `supabase-setup.sql` en **SQL Editor**.
   Si ya habías ejecutado una versión anterior, vuelve a ejecutar el SQL actualizado para añadir el género y el propietario de cada emisora, y activar los límites y permisos nuevos.
2. En **Authentication → Users**, invita o crea el usuario que administrará las emisoras.
3. **Autoriza el usuario antes de iniciar sesión en la web.** Ejecuta en SQL Editor esta consulta, sustituyendo el correo por el mismo que usarás en el panel. Copia únicamente el SQL, sin las líneas de tres acentos graves:

   ```sql
   insert into public.radio_admins (user_id)
   select id from auth.users where lower(email) = lower('admin@ejemplo.com')
   on conflict (user_id) do nothing;
   ```

4. Copia la URL del proyecto y la clave pública `anon`/`publishable` desde **Project Settings → API** a `supabase-config.js`.
   No pongas nunca la clave `service_role` en el navegador.
5. Si quieres que los usuarios puedan crear sus propias cuentas, activa el registro por correo en **Authentication → Sign In / Providers → Email**. Decide si quieres exigir confirmación del correo.
6. Abre la web con Live Server y entra en **Panel admin**. Los administradores autorizados podrán gestionar todas las emisoras; cualquier usuario que inicie sesión podrá crear y borrar las suyas, hasta un máximo de 5.

Para que funcionen el inicio de sesión y la recuperación de contraseña:

- Comprueba que **Authentication → Sign In / Providers → Email** esté habilitado y que el usuario exista en **Authentication → Users**. Si está activa la confirmación de correo, cada usuario debe confirmar su dirección antes de iniciar sesión.
- Configura el envío de correos en **Authentication → SMTP Settings** (o el proveedor de correo habilitado en tu proyecto). Sin un servicio de correo válido, los enlaces de confirmación y recuperación no llegarán.
- En **Authentication → URL Configuration**, configura **Site URL** con la dirección pública de tu web y agrega también esa dirección a **Redirect URLs**. En desarrollo, agrega la URL exacta que uses, por ejemplo `http://127.0.0.1:5500/index.html`. La aplicación devuelve el enlace de recuperación a la página actual; el dominio y la ruta tienen que estar permitidos.
- Si aparece que el enlace de recuperación no está permitido, revisa la URL exacta en **Redirect URLs**. Si el correo no llega, revisa también spam, los límites del proveedor y su configuración SMTP.

Iniciar sesión no concede por sí solo permisos de administrador. Si el panel dice que la cuenta no está autorizada, comprueba que:

- El usuario existe en **Authentication → Users** y su correo coincide con el de la consulta.
- Ejecutaste la consulta en el mismo proyecto Supabase cuya URL aparece en `supabase-config.js`.
- La consulta añadió una fila a `public.radio_admins`. Puedes comprobarlo con:

  ```sql
  select u.email, r.user_id is not null as es_admin
  from auth.users u
  left join public.radio_admins r on r.user_id = u.id
  where lower(u.email) = lower('admin@ejemplo.com');
  ```

Cuando la web indique que has iniciado sesión, pulsa **Volver a comprobar** después de autorizar la cuenta.

El límite de 5 se aplica de forma atómica en Supabase, no solo en el formulario. Las cuentas normales solo pueden borrar sus propias emisoras. La galería pública muestra 12 emisoras por página y ofrece paginación numerada cuando hay emisoras. Los administradores pueden buscar todas las emisoras por nombre o género y recorrerlas desde el panel con su propia paginación numerada; desde ahí también pueden publicar y borrar emisoras. El género musical aparece en una etiqueta en cada ficha. Las emisoras y las imágenes subidas se guardan en Supabase; las imágenes se sirven desde el bucket público `radio-images`. Solo los usuarios incluidos en `radio_admins` pueden gestionar todas las emisoras.
