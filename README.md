# Hanout POS & Créditos

**Sistema POS para tiendas pequeñas en Marruecos** - React Native + FastAPI

## Arquitectura

### Stack Tecnológico
- **Frontend**: React Native (Expo SDK), NativeWind, TanStack Query, MMKV
- **Backend**: Python 3.11 (FastAPI), PostgreSQL, Prisma ORM
- **Seguridad**: JWT + PIN local + biometría, OWASP ASVS L3
- **Idiomas**: Arabic (RTL), French (LTR), Spanish (LTR)
- **Infra**: Docker, GitHub Actions, PostgreSQL

### Estructura de Repositorios
```
hanout-systems/
├── hanout-auth-service/          # Autenticación JWT/PIN/biometría
├── hanout-customers-service/     # Créditos/fiado con CQRS
├── hanout-sales-service/         # POS y ventas (Saga pattern)
├── hanout-inventory-service/     # Inventario y stock
├── hanout-pos-gateway/           # API Gateway + service mesh
├── frontend-hanout/              # React Native app
└── docs/
```

### Arquitectura Hexagonal DDD/CQRS
```
[Web/API] → [Controllers] → [Use Cases] → [Domain] → [Repositories]
                                          ↓
                                   [Events → RabbitMQ/Redis]
```

## Documentación

- [PLAN_DESARROLLO.md](PLAN_DESARROLLO.md) - Roadmap técnico con skills y ISO
- [MASTER.md](MASTER.md) - Design system UI/UX con NativeWind
- [ARCHITECTURE.md](docs/ARCHITECTURE.md) - Patrones Hexagonal DDD
- [SECURITY.md](docs/SECURITY.md) - Threat model OWASP ASVS L3

## Cómo Empezar

### Requisitos
- Node.js >= 18
- Python >= 3.11
- PostgreSQL >= 15
- Docker + Docker Compose

### Instalación
```bash
# Clone el repositorio
git clone <repo-url>
cd hanout-systems

# Instalar dependencias (cada servicio)
cd hanout-customers-service
npm install

# Configurar variables de entorno
cp prisma/.env.example prisma/.env
# Editar DATABASE_URL

# Ejecutar migraciones
npx prisma migrate dev
```

### Scripts
```bash
# Desarrollo
npm run dev          # Expo dev server
npm run test         # Jest tests
npm run typecheck    # TypeScript strict
npm run lint         # ESLint
```

## ISO 27001 Compliance

| Control | Implementación |
|---------|----------------|
| A.9.2.1 | Autenticación múltiple (password + biometric) |
| A.9.2.3 | Argon2id password hashing |
| A.10.1.1 | ChaCha20-Poly1305 encryption |
| A.12.3.1 | Encrypted automated backups |
| A.14.2.5 | Secure SDLC (SAST, DAST, dependency scanning) |

## Seguridad OWASP ASVS L3

- JWT con refresh token rota (15 min access, 7 días refresh)
- Rate limiting + brute force protection
- Tenant isolation (IDOR/BOLA protection)
- Audit logging sin PII
- CSP `nonce`, HSTS `preload`, `X-Frame-Options: DENY`

## Formato Marroquí

- **Prefijos de precio**: `1 234,56 MAD` (espacio mil, coma decimal)
- **Fechas**: `dd/MM/yyyy HH:mm` zona Rabat
- **WhatsApp sharing**: Share intents sin API externa

## Contribución

Sigue las reglas de `CLAUDE.md`:
1. Zero Hardcoding
2. Validate Always (Zod/Pydantic)
3. Security First (OWASP ASVS L3)
4. TDD (Red-Green-Refactor)

## Licencia

Proprietario - Hanout Systems
