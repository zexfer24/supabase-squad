# Supabase self-hosted · SBK Motorcycles

La base y la API de autenticación del [CRM de WhatsApp](https://github.com/zexfer24/sbk-crm-evolved),
corriendo en el mismo VPS que el CRM, bajo Dokploy.

Sale del compose oficial de [supabase/supabase](https://github.com/supabase/supabase),
commit `a18253f7c7d3a967bf91599c9dcf8ae704b7d686` (2026-08-22). Los ficheros de
`volumes/` son copia literal del oficial; los cambios están todos en
`docker-compose.yml`, marcados con comentarios `# SBK:`.

## Qué corre y qué no

| Servicio   | Estado | Por qué |
|---|---|---|
| `db`       | ✅ | Postgres 17. Es la base del CRM. |
| `api-gw`   | ✅ | Envoy. La única puerta de entrada desde fuera. |
| `auth`     | ✅ | GoTrue. Las sesiones del equipo. |
| `rest`     | ✅ | PostgREST. Por acá habla el CRM. |
| `realtime` | ✅ | La bandeja se actualiza sola. |
| `storage`  | ✅ | Multimedia de WhatsApp. |
| `imgproxy` | ✅ | Miniaturas de ese multimedia. |
| `meta`     | ✅ | Lo consume el Studio. |
| `studio`   | ✅ | Corre, pero **no se publica**. Ver abajo. |
| `functions`  | ❌ | El CRM es Next.js y resuelve lo suyo en sus rutas de API. |
| `supavisor` | ❌ | El CRM llega por PostgREST sobre HTTP; el pooler no aporta y son ~300 MB de Elixir. |

## Decisiones que parecen errores y no lo son

**`DISABLE_SIGNUP=true`**, al revés que el oficial. Este CRM no tiene registro
público: las cuentas del equipo se crean por invitación. Con `false`, cualquiera
que llegue a `/auth/v1/signup` podría abrirse una.

**El Studio no se publica.** Es el panel de administración de la base entera y
solo lleva basic auth delante. Se entra por túnel SSH:

```bash
ssh -L 3000:localhost:3000 usuario@servidor
# y después http://localhost:3000 en el navegador
```

**`SITE_URL` y el CRM comparten dominio.** `SITE_URL`, `API_EXTERNAL_URL` y
`SUPABASE_PUBLIC_URL` apuntan todas a `https://crm.sbk.motorcycles`. Supabase y
el CRM se reparten ese dominio por ruta: `/auth/v1`, `/rest/v1`, `/realtime/v1`
y `/storage/v1` entran al gateway de Supabase, y todo lo demás lo atiende el
CRM. Está verificado que no hay colisión con las rutas del CRM.

**SMTP vacío.** El stack levanta sin correo. Hasta que se completen esas
variables, auth no manda invitaciones ni recuperaciones de contraseña. Son
variables de servidor: llenarlas después no obliga a reconstruir nada.

## Desplegar

Dokploy → Create Service → **Compose**, Provider **Git**, apuntando a este
repositorio. Las variables van en la pestaña **Environment**, tomando
`.env.example` como plantilla; de ahí Dokploy arma el `.env` que lee el stack.

El dominio va en **Domains**, apuntando al servicio **`api-gw`**, puerto
**8000**. Ningún otro servicio se publica.

Antes de desplegar, dos condiciones:

- La red `dokploy-network` tiene que existir. El compose la declara como
  `external`: si no está, el stack no levanta.
- El DNS del dominio tiene que resolver ya al servidor, porque el certificado
  se emite al arrancar.

## Los datos

Viven en dos volúmenes nombrados, no en el directorio del proyecto:

- `supabase_db_data` — la base entera
- `supabase_storage_data` — los ficheros de Storage

Se hizo así para que los respalde Dokploy y para que un redespliegue que mueva
el directorio no se lleve nada por delante. **Borrar `supabase_db_data` borra la
base**: no hay otra copia dentro de este repositorio.

## Aplicar las migraciones

Las migraciones del esquema del CRM no están acá: viven en
`supabase/migrations/` del repositorio del CRM. Se aplican desde ese
repositorio, apuntando a la IP **bridge** del contenedor de la base:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' supabase-db
supabase db push --db-url postgresql://postgres:<POSTGRES_PASSWORD>@<ip-bridge>:5432/postgres
```

**No hace falta publicar ningún puerto para esto**, y no se debe. Aunque el
compose no tenga `ports:`, el contenedor es alcanzable en el 5432 desde el
propio host por su IP de red bridge. La IP de una red *overlay* no responde;
las de las bridge sí. Anotado porque la premisa contraria —"hay que agregar
`ports: 127.0.0.1:5432:5432`"— ya circuló una vez y llevó a proponer un cambio
al compose que habría expuesto la base sin ninguna necesidad.

Después de aplicarlas, la comprobación:

```sql
select count(*) from supabase_migrations.schema_migrations;   -- 30
select public from storage.buckets where id = 'whatsapp-media'; -- false
select public.agent_can_run();                                 -- true
```

Contá también los ficheros de `supabase/migrations/` del CRM y comparalos con
ese 30: si no coinciden, quedaron migraciones sin aplicar.

Dos cosas que **no** se corren nunca contra esta base: `supabase db reset`
(borra todo) y `supabase/seed.sql` (crea usuarios de demostración con una
contraseña publicada en un repositorio público).
