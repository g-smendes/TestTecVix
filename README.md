---

## Modificações Implementadas

### Funcionalidades Core Implementadas

#### Autenticação e Autorização
- Sistema completo de autenticação JWT
- Tela de login com validação de credenciais
- Tela de registro com validações de email e senha
- Proteção de rotas baseada em autenticação
- Controle de acesso por níveis de permissão (admin, manager, member)
- Middleware de autenticação e autorização no backend

#### Gerenciamento de Máquinas Virtuais

**Operações de VM:**
- Start/Stop de VMs pela Home Page
- Start/Stop de VMs pela página My VMs (tabela)
- Start/Stop de VMs pelo modal de edição
- Exclusão de VMs (restrito a usuários admin)
- Criação de VMs com seleção de sistema operacional via modal
- Edição completa de VMs (nome, senha, recursos, backup)

**Visualização e Monitoramento:**
- Gráficos animados de uso de CPU com thresholds (70% e 90%)
- Gráficos animados de uso de Memória com threshold (80%)
- Atualização automática dos gráficos a cada 3 segundos
- Indicadores visuais de status (Ativo/Inativo)

**Filtros (My VMs):**
- Filtro por nome da VM (busca em tempo real)
- Filtro por status (Running/Stopped/Todos)
- Filtro por MSP/BrandMaster
- Checkbox "Apenas minhas VMs" (filtra por brandMaster do usuário)

#### Cadastro de Funcionários
- Formulário completo de cadastro de usuários
- Lista de usuários registrados com informações detalhadas
- Filtros por empresa e nível de permissão
- CRUD completo via API REST
- Controle de acesso (admin e manager)
- Validações de email e senha
- Interface responsiva seguindo design system

#### Banco de Dados
- Coluna `pass` adicionada na tabela VM (senha da máquina virtual)
- Coluna `location` adicionada na tabela VM (localização do datacenter)
- Coluna `hasBackup` adicionada na tabela VM (backup automático)
- Migrations implementadas e aplicadas

#### Backend APIs Implementadas
- CRUD completo de usuários (`/api/v1/users`)
- Endpoints protegidos com autenticação JWT
- Validações de permissões por role
- Soft delete de usuários
- Listagem com filtros e paginação

### Melhorias Técnicas

#### Qualidade de Código
- Placeholder profissional para logos ausentes
- Tratamento de erros consistente
- Validações client-side e server-side
- Prevenção de requisições desnecessárias
- Estados de loading em todas as operações assíncronas

#### Experiência do Usuário
- Toasts informativos para todas as ações
- Modais de confirmação para ações críticas
- Interface responsiva em todos os breakpoints
- Feedback visual em botões e ações
- Máscaras e validações em tempo real nos formulários

### Credenciais de Teste

```
Administrador:
  Email: admin@vituax.com
  Senha: Admin@123
  Permissões: Leitura, Criação, Edição, Exclusão

Gerente:
  Email: manager@vituax.com
  Senha: Manager@123
  Permissões: Leitura, Criação, Edição

Membro:
  Email: member@vituax.com
  Senha: Member@123
  Permissões: Somente Leitura
```

### Tecnologias Utilizadas

**Frontend:**
- React 18 com TypeScript
- Material-UI (MUI) para componentes
- Zustand para gerenciamento de estado
- React Router para roteamento
- i18next para internacionalização
- Axios para requisições HTTP
- React-Toastify para notificações
- Vite como build tool

**Backend:**
- Node.js com Express
- Prisma ORM
- MySQL 8
- JWT para autenticação
- TypeScript
- Docker para containerização

### Estrutura de Commits

O projeto segue o padrão Conventional Commits com as seguintes categorias:
- `feat:` - Novas funcionalidades
- `fix:` - Correções de bugs
- `refactor:` - Refatorações de código
- `docs:` - Atualizações de documentação
- `chore:` - Tarefas de manutenção

### Como Executar em Produção (Docker)

**Backend:**
```bash
cd backend-node-vix-test
docker compose up -d --build
```

**Frontend:**
```bash
cd frontend-react-vix-test
docker compose up -d --build
```

A aplicação estará disponível em:
- Frontend: http://localhost:3000
- Backend: http://localhost:3001

### Observações Importantes

- Todas as funcionalidades obrigatórias foram implementadas
- O cadastro de funcionários foi implementado como funcionalidade adicional
- A aplicação está completamente funcional tanto em modo desenvolvimento quanto em Docker
- Todos os testes manuais foram realizados e validados
- O código segue os padrões estabelecidos no projeto original

---
