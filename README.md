# Code Challenge: Front-End + UX/UI Angular

## Entrega
- Resolver o desafio (code challenge)
- Enviar link do repositório Git público (GitHub/GitLab) incluindo link do Figma
- Após envio, será avaliado e agendada uma entrevista técnica

### Entrevista Técnica:
A entrevista durará até 45 minutos.
- 10-15 minutos de introdução / revisão de currículo
- Code review / navegação pelo código do desafio
- Perguntas e Respostas

## Desafio (Code Challenge)

Resolver um desafio hipotético de modernização de um módulo de lançamentos contábeis para uma empresa de grande porte.

O sistema atual é legado e apresenta dificuldades de usabilidade. A missão é criar uma solução moderna, intuitiva e performática.

### Problema a Resolver
- Sistema legado com interface desatualizada
- Dificuldade para visualizar e filtrar milhares de lançamentos
- Processo de cadastro lento e propenso a erros
- Falta de feedback visual claro para o usuário

### Solução Esperada
Interface Angular moderna que permita ao contador:
- Visualizar resumo financeiro (balancete) de forma clara
- Consultar lançamentos com filtros e paginação eficiente
- Cadastrar e editar lançamentos com validações robustas
- Ter feedback visual claro de todas as operações

---

## Parte 1: Design UX/UI

### Entrega: Protótipo Navegável com 2 Telas

#### Tela 1: Dashboard de Lançamentos
- **Cards de Resumo**
  - Total de Débitos
  - Total de Créditos
  - Saldo (Créditos - Débitos)
  - Quantidade de lançamentos

- **Lista de Lançamentos**
  - Tabela responsiva com colunas: Data, Tipo, Conta, Valor, Status
  - Paginação (50 itens por página)
  - Indicadores visuais de tipo (cores para débito/crédito)
  - Badges de status (provisório, confirmado, cancelado)

- **Filtros**
  - Busca por texto (histórico/documento)
  - Filtro por tipo (débito/crédito)
  - Filtro por período (data início/fim)

- **Ações**
  - Botão "Novo Lançamento" (destaque visual)
  - Ações por linha: editar, excluir

#### Tela 2: Formulário de Lançamento
**Elementos obrigatórios:**
- **Campos do Formulário**
  - Data (date picker, validação: não futura)
  - Tipo (radio buttons: débito/crédito)
  - Conta Contábil (autocomplete com busca)
  - Valor (input numérico, formatação monetária)
  - Histórico (textarea, mínimo 5 caracteres)
  - Documento (input texto, opcional)
  - Status (select: provisório/confirmado)

- **Validações Visuais**
  - Indicadores de campo obrigatório
  - Mensagens de erro por campo
  - Mensagem de sucesso após salvar

- **Ações**
  - Botão "Salvar" (primário)
  - Botão "Cancelar" (secundário)
  - Modal de confirmação ao excluir

**Entrega:** Link do Figma público + arquivo `docs/figma-handoff.md` explicando decisões de design

---

## Parte 2: Desenvolvimento Angular 20

### Funcionalidades Obrigatórias

#### Dashboard de Lançamentos
- Listagem paginada (server-side pagination)
- Filtros múltiplos (tipo, status, período, conta, busca)
- Ordenação por colunas
- Cards de resumo financeiro (balancete)

#### Formulário de Lançamento
- Validações customizadas
  - Data não futura
  - Valor > 0
- Formatação de valores monetários
- Toast de sucesso/erro
- Modal de confirmação para exclusão

### Requisitos Técnicos

#### Clean Code
- Nomenclatura descritiva e consistente
- Separação de responsabilidades (SRP)
- Componentes pequenos e focados
- Services para lógica de negócio
- Tipagem TypeScript forte (evitar `any`)
- Constantes e enums para valores fixos

#### HTTP & API
- Interceptor de autenticação (Bearer token)
- Interceptor de erro (tratamento global)
- Interface de tipos para responses
- Environment variables

#### Testes Unitários
- Cobertura Mínima: 70%

---

## Setup e Execução

### 1. Iniciar API Mock

- Baixar este repositório para obter o diretório `/api-mock`
- Executar servidor mock:

```bash
cd api-mock
npm install
npm run seed  # Gera 5000 lançamentos
npm start     # Inicia servidor em localhost:3000
```

### 2. Testar API (Postman)

1. Importe `api-mock/postman-collection.json`
2. Configure variável `base_url`: `http://localhost:3000`
3. Execute o request "Login" para obter o token
4. Teste os demais endpoints

> Documentação da API em: [API-DOCS](/api-mock/API-DOCS.md)

---

## Estrutura de Entrega

```
sistema-contabil/
├── docs/
│   ├── figma-handoff.md          # Link + specs do Figma
│   ├── decisoes-tecnicas.md      # Decisões de arquitetura
│   └── screenshots/              # Prints das telas
├── src/
│   └── app/
│       ├── core/
│       ├── shared/
│       └── features/
├── coverage/                     # Relatório de testes
├── .github/
│   └── workflows/
│       └── ci.yml                # CI/CD (opcional)
├── README.md                     # Instruções completas
└── .gitignore
```
---

## Diferenciais (não obrigatórios)

### Funcionalidades Extras
- Gráfico de evolução do saldo (Chart.js)
- Exportação para Excel/PDF
- Modo escuro
- Testes E2E (Cypress/Playwright)

### Documentação
- Storybook dos componentes
- Docker/Docker Compose
---
