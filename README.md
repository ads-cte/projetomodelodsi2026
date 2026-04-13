# Projeto Modelo DSI 2026 - Etapa 1
## Configuração do Ambiente de Desenvolvimento e Servidor/Rotas

### 1. Visão Geral: Por que a ordem importa?
A construção de um servidor robusto não é um ato aleatório de escrita de código, mas sim um processo de engenharia que segue a lógica rigorosa de **"fundação antes do acabamento"**. Como Arquiteto de Sistemas, afirmo: a ordem em que você inicializa seu projeto dita a facilidade com que você o manterá no futuro.
---

### 2. A Estrutura de Pastas (O Esqueleto)
Manter o projeto organizado desde o primeiro comando é vital para a separação de responsabilidades. Ao isolar o código fonte em um diretório `src` e subdividir as rotas, garantimos que o crescimento da aplicação não resulte em caos.

**Representação da Árvore de Diretórios:**
```text
projeto/
├── src/
│   ├── routes/
│   │   └── routes.api.ts
│   └── server.ts
├── .env
├── Dockerfile
├── docker-compose.yml
├── package.json
└── tsconfig.json
```

---

### 3. Configuração do Ambiente e Dependências
O uso do `ts-node-dev` é uma escolha estratégica: ele provê execução nativa de TypeScript em desenvolvimento com *hot-reload*, otimizando o ciclo de feedback.

**Comandos iniciais no terminal:**
```bash
npm init -y                   # Cria o manifesto do projeto
npm i -D typescript ts-node-dev # Instala ferramentas de desenvolvimento
npx tsc --init                # Gera a configuração do compilador
```

| Arquivo | Função Principal | Item Crítico de Configuração |
| :--- | :--- | :--- |
| **package.json** | Manifesto de dependências e scripts. | `"dev": "ts-node-dev --respawn --transpile-only src/server.ts"` |
| **tsconfig.json** | Regras de compilação do TypeScript. | `esModuleInterop: true` (Compatibilidade de módulos). |

**Configuração recomendada para `tsconfig.json`:**
```json
{ 
  "compilerOptions": {
    "target": "ES2020", 
    "module": "commonjs", 
    "rootDir": "./src", 
    "outDir": "./dist",
    "esModuleInterop": true, 
    "forceConsistentCasingInFileNames": true, 
    "strict": true, 
    "skipLibCheck": true,
    "verbatimModuleSyntax": false    
  }
}
```

---

### 4. Dockerização (O Container de Isolamento)
O Docker garante a paridade de ambiente, eliminando o erro "na minha máquina funciona".

**Dockerfile**
```dockerfile
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

**docker-compose.yml**
```yaml
services:
  backend:
    build: .
    container_name: backend_express
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    env_file:
      - .env
    environment:
      - NODE_ENV=development
```

---

### 5. Codificação e Ponto de Entrada

#### A. O Contrato (`src/routes/routes.api.ts`)
Define os endpoints e como a API deve responder ao mundo externo.
```typescript
import { Router, Request, Response } from 'express';
const router = Router();

router.get('/', (req: Request, res: Response) => {
    res.json({ message: "Hello World! Servidor Node.js com TypeScript rodando." });
});

router.get('/status', (req: Request, res: Response) => {
    res.json({ status: "Rota Ativa", timestamp: new Date() });
});

export default router;
```

#### B. O Orquestrador (`src/server.ts`)
Ponto de entrada que instancia o servidor e consome o contrato de rotas.
```typescript
import express from 'express';
import cors from 'cors';
import * as dotenv from 'dotenv';
import router from './routes/routes.api';

dotenv.config();
const app = express();
const PORT = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());
app.use('/api', router);

app.listen(PORT, () => {
    console.log(`🚀 Servidor rodando em http://localhost:${PORT}`);
});
```

---

### 6. Execução e Validação do Fluxo
A finalização exige uma sequência rigorosa para validar a carga operacional.

**Checklist de Validação do Arquiteto:**
- [ ] **Variáveis de Ambiente:** Criar arquivo `.env` na raiz com `PORT=3000`.
- [ ] **Provisionamento:** Executar no terminal `docker-compose up`.
- [ ] **Rota Raiz:** Acessar `http://localhost:3000/api/` (Resposta 200 OK).
- [ ] **Health Check:** Acessar `http://localhost:3000/api/status` para confirmar a saúde.

---
