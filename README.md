# Personna — CRUD Dashboard

![React](https://img.shields.io/badge/Frontend-React%2019-149eca?logo=react)
![Vite](https://img.shields.io/badge/Build-Vite-646cff?logo=vite)
![Express](https://img.shields.io/badge/Backend-Express-444444?logo=express)

Aplicação web para gestão de funcionários e visualização de informações de RH. O sistema oferece cadastro, consulta, edição e remoção de funcionários, exportação em CSV, indicadores com gráficos e um assistente que responde perguntas sobre dados de RH usando o Gemini.

## Arquitetura e Estrutura de Pastas

O projeto é dividido entre uma API Express e uma aplicação React servida em desenvolvimento pelo Vite:

```text
.
├── server/
│   ├── server.js                 # API Express, integração Gemini e acesso ao banco Turso
│   ├── package.json              # Dependências e scripts do backend
│   ├── package-lock.json         # Versões instaladas do backend
│   ├── .env                      # Configuração local (não publicar credenciais)
│   └── database.db               # Arquivo existente; não é aberto pelo server.js
└── public/
    └── frontend/
        ├── package.json          # Dependências e scripts do frontend
        ├── vite.config.js         # Configuração do Vite e plugin React
        └── src/
            ├── App.jsx            # Rotas da aplicação
            ├── components/
            │   ├── Header/        # Cabeçalho, data, título e busca
            │   └── Navbar/        # Navegação lateral
            ├── Pages/
            │   ├── Landing/      # Página de entrada
            │   ├── Home/         # Diretório e operações de funcionários
            │   ├── Dashboard/    # Indicadores e gráficos de RH
            │   ├── Register/     # Cadastro e edição de funcionários
            │   └── Chat/         # Interface do assistente
            └── utils/
                └── validacao.js  # Validação de campos de formulário
```

O backend usa `@libsql/client` com `TURSO_DATABASE_URL` e `TURSO_AUTH_TOKEN`. Embora exista um arquivo `server/database.db` no repositório, `server.js` não o abre: a tabela é criada no banco configurado no Turso quando o servidor inicia.

## Tecnologias Utilizadas

### Frontend

- React `^19.2.4` e React DOM `^19.2.4`
- Vite `^5.4.10` e `@vitejs/plugin-react`
- React Router DOM `^7.13.1`
- Chart.js `^4.5.1` e `react-chartjs-2` `^5.3.1`
- `react-hot-toast` `^2.6.0`
- `react-icons` `^5.6.0` e `lucide-react` `^0.577.0`
- ESLint `^9.39.4` e plugins React Hooks e React Refresh

### Backend

- Node.js com Express `^5.2.1`
- `cors` `^2.8.6`
- `dotenv` `^17.4.2`
- `@libsql/client` `^0.17.3`
- `@google/generative-ai` `^0.24.1`

### Banco de Dados

- Turso acessado por meio do cliente libSQL.
- A tabela `funcionarios` é criada com `CREATE TABLE IF NOT EXISTS`:

| Coluna | Tipo | Regra definida no código |
|---|---|---|
| `id` | `INTEGER` | Chave primária com incremento automático |
| `nome` | `TEXT` | Obrigatório (`NOT NULL`) |
| `email` | `TEXT` | Obrigatório (`NOT NULL`) |
| `cargo` | `TEXT` | Opcional |
| `departamento` | `TEXT` | Opcional |
| `salario` | `REAL` | Opcional |
| `data_admissao` | `TEXT` | Opcional |
| `status` | `TEXT` | Opcional |

### APIs e Bibliotecas Externas

- Google Gemini, por meio de `@google/generative-ai`, usando o modelo `gemini-2.5-flash-lite`.
- Turso/libSQL, por meio de `@libsql/client`.
- O frontend faz requisições HTTP à API hospedada em `https://backend-sag-50g0.onrender.com`.

## Funcionalidades por Módulo/Página

| Módulo | Responsabilidade |
|---|---|
| **Landing** (`/`) | Apresenta a proposta da aplicação e oferece navegação para `/home`. O exemplo visual de conversa e gráfico é estático. |
| **Home** (`/home`) | Lista funcionários em cartões, filtra por nome, cargo ou departamento, pagina os resultados, permite iniciar cadastro/edição, excluir com confirmação e exportar CSV. |
| **Dashboard** (`/dashboard`) | Busca funcionários e calcula totais, ativos/inativos, folha, média e maior salário, além do cargo mais frequente. Exibe gráficos por departamento, status, folha e admissões. |
| **Register** (`/cadastro`) | Cria um funcionário ou edita um existente. A edição é selecionada pelo parâmetro de consulta `id`; o formulário envia os dados para a API e retorna à Home. |
| **Chat** (`/chat`) | Mantém a conversa na interface, apresenta sugestões de perguntas e envia mensagens ao endpoint `/chat` para obter respostas do assistente. |
| **`utils/validacao.js`** | Exporta `valida(input)`: verifica `input.validity`, alterna a classe `input-container--invalido` e preenche a mensagem de erro correspondente em `.input-mensagem-erro`. O utilitário não é importado pelas páginas/componente verificados; o formulário Register usa atributos nativos como `required`. |

O `Header` mostra o título conforme a rota, a data atual e a busca na Home. O `Navbar` navega entre Dashboard, Funcionários e Assistente IA; seu botão de saída retorna à Landing.

## Documentação da API (Backend)

As rotas abaixo são definidas em `server/server.js`. Os campos do registro de funcionário são `nome`, `email`, `cargo`, `departamento`, `salario`, `data_admissao` e `status`.

| Método | Endpoint | Parâmetros/Body | Descrição |
|---|---|---|---|
| `GET` | `/` | — | Retorna estado do serviço, nome e timestamp. |
| `POST` | `/chat` | JSON: `{ "mensagem": "..." }` | Envia a mensagem ao Gemini. Mensagem vazia retorna `400`; para consultas de RH o modelo pode chamar `getDadosRH`, que consulta até 500 funcionários. |
| `GET` | `/funcionarios` | — | Retorna todos os registros da tabela. |
| `POST` | `/funcionarios` | JSON com os campos do funcionário | Cria um registro e retorna `201` com o ID e uma mensagem. |
| `GET` | `/funcionarios/:id` | `id` na rota | Retorna um funcionário; se não existir, retorna `404`. |
| `PUT` | `/funcionarios/:id` | `id` na rota e JSON com os campos do funcionário | Atualiza os campos do registro com o ID informado. |
| `DELETE` | `/funcionarios/:id` | `id` na rota | Remove o registro com o ID informado. |
| `GET` | `/exportar` | — | Retorna os funcionários em CSV como anexo `funcionarios.csv`. |

As rotas de funcionário consultam a tabela `funcionarios`. Erros de execução tratados pelas rotas retornam JSON com a propriedade `erro` e status `500`.

## Como Executar o Projeto Localmente

É necessário ter Node.js e npm instalados. Não há versão mínima especificada nos arquivos do projeto.

1. **Configure o backend.** No terminal, entre na pasta e instale as dependências:

   ```bash
   cd server
   npm install
   ```

2. **Configure as variáveis do servidor.** Crie `server/.env` com as credenciais necessárias:

   ```dotenv
   GEMINI_API_KEY=sua_chave_gemini
   TURSO_DATABASE_URL=sua_url_turso
   TURSO_AUTH_TOKEN=seu_token_turso
   # Opcional; o padrão no código é 3000
   PORT=3000
   ```

   As três primeiras variáveis são obrigatórias; o servidor encerra a inicialização com erro se alguma estiver ausente. Não compartilhe nem versione valores reais dessas credenciais.

3. **Inicie o backend**, mantendo esse terminal aberto:

   ```bash
   npm start
   ```

   O script executa `node server.js`. Por padrão, a API escuta na porta `3000` (ou na porta definida por `PORT`).

4. **Inicie o frontend em outro terminal:**

   ```bash
   cd public/frontend
   npm install
   npm run dev
   ```

   Abra no navegador o endereço local exibido pelo Vite. Outros scripts declarados no frontend são `npm run build`, `npm run preview` e `npm run lint`.

**Integração local:** as páginas do frontend têm a URL da API hospedada escrita diretamente no código; não há variável de ambiente ou proxy do Vite configurado para apontar automaticamente ao backend local. Portanto, iniciar os dois processos não altera por si só o destino das requisições do frontend.
