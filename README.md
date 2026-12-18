# StableBTC

Protocolo DeFi de préstamos sobrecolateralizados con Bitcoin tokenizado (tBTC) sobre **Starknet**. El usuario deposita tBTC como colateral y emite **sUSD**, una stablecoin propia, sin custodios intermedios.

Lo construí para una hackatón de Starknet y está desplegado en **Starknet Sepolia** (testnet).

**Demo:** [stablebtc.vercel.app](https://stablebtc.vercel.app)

## Qué hace

- **Depositar y retirar colateral** (tBTC) en un vault por usuario.
- **Emitir y devolver sUSD** contra ese colateral, con control de LTV en el contrato.
- **Liquidar** posiciones que caen por debajo del ratio mínimo, con penalidad para el deudor.
- **Swap de sUSD a USDT** desde la interfaz, contra un router mock o un DEX (JediSwap / Ekubo).
- **Dashboard** con LTV, salud del vault e historial de transacciones con links a Voyager.

### Parámetros del protocolo

Se definen al desplegar `VaultManager`. Valores de referencia:

| Parámetro | Valor |
|-----------|-------|
| LTV máximo | 66% |
| Ratio de liquidación | 150% |
| Penalidad de liquidación | 10% |

## Stack

| Capa | Tecnología |
|------|------------|
| Contratos | Cairo 1, Scarb 2.12, Starknet Foundry |
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Web3 | starknet.js 8, starknetkit (Argent X / Braavos) |
| Estado | TanStack Query |
| Entorno | Dev Container (Docker) |
| Deploy | Vercel |

## Estructura

```
.
├── contracts/
│   ├── vault_manager/   # Vault: depósito, retiro, mint, repay, liquidación y oráculo mock
│   ├── stable_token/    # Token sUSD (ERC-20 que solo emite el vault)
│   └── mock_router/     # Router de swap mock para la demo
├── frontend/
│   ├── app/(site)/      # Landing pública (/)
│   ├── app/app/         # dApp (/app)
│   ├── components/      # Componentes de UI
│   ├── lib/             # ABIs y utilidades
│   └── src/             # Hooks, servicios de swap y secciones de la landing
├── .devcontainer/       # Entorno con Starknet Foundry
└── snfoundry.toml       # Config de sncast para desplegar en Sepolia
```

## Cómo correrlo

### Frontend

Requiere Node 22.

```bash
cd frontend
cp .env.example .env.local   # completá RPC y direcciones de contratos
npm install
npm run dev
```

Abrí http://localhost:3000. La landing está en `/` y la dApp en `/app`. Para usar la dApp hace falta una wallet de Starknet (Argent X o Braavos) en Sepolia.

Otros scripts: `npm run build`, `npm run lint`, `npm run typecheck`.

### Contratos

La forma más simple es abrir el repo en VS Code con **Dev Containers: Reopen in Container**. Con [Scarb](https://docs.swmansion.com/scarb/) instalado:

```bash
cd contracts/vault_manager
scarb build
```

Lo mismo en `contracts/stable_token` y `contracts/mock_router`.

## Variables de entorno

Están en [`frontend/.env.example`](frontend/.env.example). Son todas públicas (`NEXT_PUBLIC_*`): RPC de Sepolia y direcciones de contratos.

| Variable | Para qué |
|----------|----------|
| `NEXT_PUBLIC_RPC` | RPC de Starknet Sepolia |
| `NEXT_PUBLIC_VAULT` | Contrato VaultManager |
| `NEXT_PUBLIC_STABLE` | Token sUSD |
| `NEXT_PUBLIC_COLLATERAL` | Token de colateral (tBTC) |
| `NEXT_PUBLIC_ORACLE` | Oráculo de precio BTC/USD |
| `NEXT_PUBLIC_DEX_KIND` | `mock`, `jedi` o `ekubo` |
| `NEXT_PUBLIC_DEX_ROUTER` | Router del swap |
| `NEXT_PUBLIC_USDT` | Token USDT |

### Contratos desplegados en Sepolia

| Contrato | Dirección |
|----------|-----------|
| VaultManager | `0x00117cf9260c1915add213a42b43e23a2b57ad478616689da82cda660fec8b9b` |
| sUSD | `0x0599d31548a3bf381aeba06a2416efb578aecc57eaca955924a79d44d132ea6d` |
| Colateral (tBTC) | `0x0158cd90167c92bf1a3c610e1ca06e39f964b74207f0bf8ecf724c0cd933ebb7` |
| Oráculo | `0x07ad6fd716d4ef496d0aecf4430fe4dfe36f17208c0653146065bba4a9793afa` |

## Estado y próximos pasos

Es un MVP de hackatón. Queda pendiente:

- Tests de los contratos con snforge.
- Cobrar la stability fee (el parámetro existe en el contrato pero todavía no se aplica).
- Un bot keeper que ejecute liquidaciones.
- Reemplazar el oráculo mock por un feed de precios real.

## Autor

Santino Martins · [@santi-ms](https://github.com/santi-ms)
