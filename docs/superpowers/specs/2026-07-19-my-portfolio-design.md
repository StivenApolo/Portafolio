# Diseño de My Portfolio

## Objetivo

Construir un portafolio profesional bilingüe para Stiven Alexander Apolo Parra, orientado a oportunidades laborales. El sitio tendrá contenido público optimizado para buscadores y un panel privado desde el que un único administrador podrá actualizar el perfil, proyectos, habilidades, experiencia, educación, documentos y mensajes sin modificar código.

La primera versión incluirá el MVP completo administrable. Quedan fuera el blog, múltiples administradores, roles avanzados, analítica compleja y aplicaciones móviles.

## Activos iniciales

- `StivenApolo.jpg` será la fotografía inicial del perfil.
- `Apolo_Stiven_CV2026.pdf` será el CV inicial descargable.
- Los datos del CV solo se precargarán después de extraerlos y verificarlos; no se inventará información ausente.
- El repositorio remoto se llamará `StivenApolo/My_Portfolio` y será público.

## Arquitectura

La aplicación será un proyecto Next.js con App Router, TypeScript y Tailwind CSS. Se organizará como un monolito modular: páginas, componentes visuales, lógica de dominio y acceso a datos vivirán en módulos separados dentro del mismo repositorio.

Supabase aportará PostgreSQL, autenticación y almacenamiento. Se usarán clientes separados para navegador, servidor y operaciones administrativas. Resend enviará notificaciones del formulario de contacto. Vercel ejecutará la aplicación y los despliegues automáticos desde GitHub.

Las integraciones externas no bloquearán el desarrollo inicial. El proyecto incluirá migraciones, datos iniciales seguros y `.env.example`; las credenciales reales se configurarán localmente y en Vercel cuando el usuario autorice los servicios.

## Rutas y experiencia pública

El idioma estará explícito en la URL mediante `/es` y `/en`. La ruta raíz detectará o redirigirá al español como idioma predeterminado. Cada idioma incluirá:

- Inicio: presentación, fotografía, disponibilidad, llamadas a proyectos y CV, GitHub y LinkedIn.
- Sobre mí: biografía, experiencia, educación, habilidades, ubicación e intereses.
- Proyectos: listado ordenado y detalles por `slug`.
- Contacto: formulario validado y enlaces alternativos.
- CV: visualización o descarga estable del PDF.

La navegación y los textos del sistema usarán diccionarios versionados. El contenido editorial bilingüe se almacenará en columnas separadas y solo será público cuando ambas traducciones estén completas.

## Diseño visual

La dirección visual será minimalista, sobria y profesional. Usará tipografía legible, espacio amplio, superficies limpias y un único color de acento. La fotografía tendrá protagonismo en la portada sin desplazar el contenido profesional. Las tarjetas de proyectos priorizarán resultados, tecnologías y enlaces.

El sistema será responsive desde móvil, tendrá contraste WCAG AA, foco visible, navegación por teclado, estados de carga y error accesibles. El modo oscuro se considerará secundario: se añadirá solo si no compromete el MVP.

## Modelo de datos

Las tablas principales serán `profile`, `projects`, `skills`, `experiences`, `education` y `contact_messages`. Se conservarán los campos bilingües y de orden/visibilidad definidos en el plan original.

Para soportar el detalle de proyectos se añadirán campos bilingües para problema, solución y descripción extensa, además de una colección de capturas. Experiencia y educación tendrán un indicador de visibilidad consistente con el requisito de ocultar registros. Todas las tablas tendrán marcas de creación y actualización cuando corresponda.

Las migraciones SQL serán la fuente de verdad y `src/types/database.ts` reflejará exactamente su esquema.

## Autenticación y autorización

No habrá registro público. Supabase Auth gestionará correo, contraseña, recuperación y sesión. Un identificador de usuario administrador configurado de forma segura será la única identidad autorizada para escribir contenido.

Row Level Security estará activa en todas las tablas:

- Visitantes: solo lectura de contenido visible y bilingüe.
- Visitantes: inserción validada de mensajes, sin permiso de lectura.
- Administrador: CRUD del contenido y gestión de mensajes.
- Claves de servicio: exclusivamente en módulos de servidor.

Los buckets `profile`, `projects` y `documents` permitirán lectura pública de activos publicados y escritura únicamente al administrador. Se validarán tipo, extensión y tamaño tanto en políticas como en el servidor.

## Panel administrativo

El panel tendrá login, recuperación de contraseña, cierre de sesión y protección de rutas. El dashboard resumirá proyectos visibles, mensajes no leídos y estado del perfil.

Cada módulo administrativo tendrá componentes y validaciones independientes:

- Perfil: textos bilingües, fotografía, contacto, enlaces, CV y disponibilidad.
- Proyectos: CRUD, orden, visibilidad, slug, tecnologías, imágenes y enlaces.
- Habilidades, experiencia y educación: CRUD, orden, visibilidad y traducciones.
- Mensajes: listado, detalle, lectura y eliminación confirmada.

Las mutaciones se ejecutarán en el servidor y devolverán resultados tipados. Los componentes visuales no importarán directamente clientes administrativos de Supabase.

## Formulario de contacto

`POST /api/contact` validará nombre, correo y mensaje mediante un esquema compartido. Aplicará honeypot, límites de longitud, comprobación de origen y rate limiting persistente o compatible con el entorno serverless.

Tras validar, guardará el mensaje y solicitará a Resend una notificación. Si el correo falla después de guardar el mensaje, la respuesta indicará recepción sin exponer detalles internos y el fallo quedará registrado en el servidor. Nunca se aceptará HTML arbitrario ni se devolverán secretos o errores crudos.

## SEO, rendimiento y accesibilidad

Cada idioma tendrá metadata, canonical y alternates correctos. Se generarán Open Graph, tarjetas sociales, sitemap, robots y datos estructurados `Person` y `CreativeWork`. Las imágenes usarán `next/image`; los activos secundarios tendrán carga diferida.

El contenido esencial se renderizará en servidor para SEO. Las páginas públicas usarán caché y revalidación controlada; una edición administrativa invalidará las rutas afectadas.

## Manejo de errores

La aplicación distinguirá errores de validación, autenticación, permisos, red y servicios externos. El usuario verá mensajes seguros y accionables; el servidor conservará contexto técnico sin secretos. Cada listado tendrá estados de carga, vacío y error. Las eliminaciones requerirán confirmación.

Si Supabase no está configurado durante el desarrollo inicial, el build seguirá siendo verificable mediante una capa de repositorio sustituible y datos iniciales controlados. Producción no se publicará con datos simulados.

## Pruebas y criterios de aceptación

Se usarán pruebas unitarias para validaciones y utilidades, pruebas de integración para acceso a datos y seguridad, y pruebas end-to-end para flujos críticos. Antes de publicar deberán pasar lint, tipos, pruebas y build.

El MVP se considerará listo cuando:

- Las rutas `/es` y `/en` sean completas y responsive.
- Foto y CV reales estén integrados.
- El administrador pueda mantener todo el contenido sin editar código.
- Las políticas RLS impidan escrituras y lecturas privadas anónimas.
- El formulario almacene mensajes y envíe notificaciones sin filtrar detalles.
- SEO, navegación por teclado, contraste y layouts móviles hayan sido verificados.
- No existan claves reales, datos de prueba ni registro público en producción.

## Entrega incremental

La implementación seguirá entregas verticales:

1. Base del proyecto, sistema bilingüe, diseño público y activos reales.
2. Esquema Supabase, clientes, migraciones, RLS y almacenamiento.
3. Autenticación y panel administrativo.
4. Contacto, Resend y protección antispam.
5. SEO, accesibilidad, pruebas y optimización.
6. GitHub, Supabase de producción, Vercel y dominio.

Cada entrega deberá quedar probada antes de avanzar. La conexión de cuentas y secretos se solicitará únicamente cuando sea necesaria.
