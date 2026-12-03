# vCards — tarjetas digitales y códigos QR

Aplicación para crear tarjetas de contacto públicas, administrarlas desde un panel y compartirlas mediante URL, QR o archivo `.vcf`.

## Funcionalidades

- Registro e inicio de sesión con Supabase Auth.
- Dashboard con las tarjetas del usuario, enlaces públicos y descarga de QR.
- Formularios para crear y editar datos, tema, biografía, redes sociales y recursos visuales.
- Página pública por slug con accesos rápidos para llamar, escribir por WhatsApp o correo, visitar enlaces y abrir la dirección.
- Descarga de contacto en formato vCard y generación de icono/QR.
- Carga y optimización de imágenes usando Supabase Storage.

## Stack

Next.js App Router, React, TypeScript, Supabase SSR, Tailwind CSS v4 y componentes UI basados en Base UI/shadcn.

## Puesta en marcha

```bash
npm ci
```

Crea `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_clave_publica
```

Ejecuta `supabase_schema.sql` en el editor SQL de Supabase y crea/configura el bucket de Storage `vcard-images` con políticas apropiadas. Configura también las URL permitidas de Supabase Auth para el host local y el de producción.

```bash
npm run dev
```

La aplicación queda en [http://localhost:3000](http://localhost:3000). También puedes usar `npm run lint`, `npm run build` y `npm start`.

## Rutas principales

| Ruta | Uso |
| --- | --- |
| `/login` | Acceso y registro |
| `/dashboard` | Gestión de tarjetas |
| `/dashboard/new` | Crear tarjeta |
| `/dashboard/edit/[id]` | Editar tarjeta |
| `/vcard/[slug]` | Página pública |
| `/api/vcard/[slug]/download` | Descargar `.vcf` |

El esquema permite lectura pública de tarjetas y limita las escrituras al propietario autenticado mediante RLS. Revisa las políticas de la base de datos y de Storage al desplegar; nunca uses una clave `service_role` en el cliente.
