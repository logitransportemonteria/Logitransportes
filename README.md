# Logitransportes

Aplicación inicial Next.js + Supabase para rastreo de envíos y panel administrativo.

## Configuración
1. Crea el proyecto Supabase.
2. Ejecuta `supabase/schema.sql` en SQL Editor.
3. En Authentication > Users crea el usuario administrador y copia su UID.
4. Ejecuta en SQL Editor: `insert into public.admin_users(user_id) values ('UID_DEL_ADMIN') on conflict do nothing;`
5. En Vercel configura `NEXT_PUBLIC_SUPABASE_URL` y `NEXT_PUBLIC_SUPABASE_ANON_KEY` usando la Project URL y Publishable key.
6. Despliega desde la raíz del proyecto.

No incluyas claves secretas ni `service_role` en variables públicas. Antes de producción, prueba el acceso de administrador y el rastreo público con datos ficticios; revisa las vistas públicas y las políticas RLS.
