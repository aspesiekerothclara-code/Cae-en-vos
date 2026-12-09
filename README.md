# CAE EN VOS – Estudio de Belleza

Primera versión del sitio de reservas para desplegar en Netlify. Incluye interfaz adaptable a celular, acceso de clientas, panel administrador, calendario mensual, turnos, catálogo editable, bloqueos y enlaces de WhatsApp con texto preparado.

## Antes de publicar
Esta entrega contiene el código y la estructura de la aplicación. **Para que las reservas y los dos paneles funcionen con datos reales hay que conectar tu propio proyecto Supabase**. No puedo activarlo sin las credenciales de tu cuenta.

## 1. Crear la base de datos
1. Creá un proyecto en https://supabase.com.
2. En SQL Editor ejecutá todo el archivo `supabase/schema.sql`.
3. En Authentication > Providers habilitá Email.
4. En Authentication > URL Configuration agregá la URL que te dará Netlify y `http://localhost:5173`.
5. En Authentication > Users, registrá tu cuenta desde la web. Copiá su UUID y ejecutá en SQL Editor:
   `update public.profiles set role='admin' where id='TU-UUID';`
6. En Database > Publications habilitá Realtime para `appointments`, `services` y `availability_blocks`.

## 2. Configurar el proyecto
1. Copiá `.env.example` como `.env`.
2. En Supabase > Project Settings > API copiá Project URL y la clave `anon`/publishable.
3. Pegalas en `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.
4. Instalá dependencias y probá:
   `npm install`
   `npm run dev`
5. Para comprobar la compilación: `npm run build`.

## 3. Publicar en Netlify
1. Subí el contenido de esta carpeta a un repositorio GitHub.
2. En Netlify elegí Add new site > Import an existing project y conectá ese repositorio.
3. Build command: `npm run build`; Publish directory: `dist`.
4. En Site configuration > Environment variables agregá `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.
5. Volvé a desplegar.

También podés arrastrar la carpeta `dist` a Netlify Drop después de ejecutar `npm run build`, pero para cambios futuros es más cómodo conectar GitHub.

## Reglas configuradas
- Lunes a viernes: 08:00–20:00.
- Sábados alternados: 08:00–17:00. El sábado 12/12/2026 queda cerrado y el 19/12/2026 abierto, alternando desde esa referencia.
- Domingos cerrados.
- Anticipación de reserva: hasta 60 días.
- Cancelación: la interfaz inicial permite cancelar desde el panel; todavía falta aplicar el límite estricto de 24 horas en una función segura de base de datos antes de producción.
- Los servicios de ejemplo son demostrativos: editá precios, duraciones y nombres desde el panel administrador.
- WhatsApp abre el chat con el mensaje escrito; la persona debe tocar Enviar. No envía mensajes automáticamente.

## Importante antes de usar con clientas reales
Esta es una primera versión base, no un servicio ya desplegado ni una auditoría de seguridad. Antes de compartirla públicamente conviene probar registro, roles, disponibilidad y cancelaciones. El calendario muestra disponibilidad según turnos y bloqueos cargados; los intervalos iniciales de turnos se generan cada 15 minutos. La validación de superposición en base de datos impide duplicar reservas.
