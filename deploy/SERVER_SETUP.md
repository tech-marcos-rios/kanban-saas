# Configuración inicial del servidor de deploy

Ejecutar una sola vez al preparar el servidor. **Ya ejecutado** — este documento queda como referencia operativa. Los valores reales del servidor (IP, hostname, usuarios y claves SSH) viven únicamente en GitHub Secrets y en la documentación privada de infraestructura, no en este repositorio público.

## 1. Clonar el repositorio

```bash
sudo mkdir -p /opt/kanban && sudo chown deploy:deploy /opt/kanban
git clone https://github.com/tech-marcos-rios/kanban-saas.git /opt/kanban
```

## 2. Crear el archivo de secretos

```bash
cat > /opt/kanban/deploy/.env << 'EOF'
DB_PASSWORD=CAMBIAR_POR_PASSWORD_SEGURO
JWT_KEY=CAMBIAR_POR_CLAVE_MINIMO_32_CARACTERES_ALEATORIA
CORS_ORIGINS=https://TU_FRONTEND.vercel.app
EOF
chmod 600 /opt/kanban/deploy/.env
```

**Nota:** `Cors:AllowedOrigins` se lee separado por comas si hace falta permitir más de un origen (ver `Program.cs`) — importante que SignalR pueda hacer `negotiate` con credenciales, no usar `*`.

## 3. Primer deploy

```bash
cd /opt/kanban
docker compose -f deploy/docker-compose.yml up --build -d
```

## 4. Verificar

```bash
docker compose -f deploy/docker-compose.yml ps
curl http://localhost:5020/health
```

## Secrets requeridos en GitHub Actions

Ir a: `Settings → Secrets and variables → Actions → New repository secret`

| Secret | Qué va acá |
|--------|------------|
| `HETZNER_HOST` | IP o hostname del servidor (valor real solo en el secret, no documentado acá) |
| `HETZNER_USER` | Usuario de deploy sin privilegios root |
| `HETZNER_SSH_KEY` | Clave privada SSH dedicada para este deploy, sin passphrase |

La clave pública correspondiente vive en `~/.ssh/authorized_keys` del usuario de deploy en el servidor. El login por SSH como `root` está deshabilitado y solo se acepta autenticación por clave.
