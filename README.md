# Integração WordPress para Google Sheets (apiwordpressform)

## Descrição

Este projeto é uma API intermediária desenvolvida em Node.js que recebe dados de formulários do WordPress (geralmente via Contact Form 7 ou webhooks) e os insere automaticamente em uma planilha do Google Sheets. A solução utiliza o framework Express para gerenciar as requisições HTTP e a biblioteca oficial `googleapis` para a comunicação segura com a API do Google.

## Funcionalidades Principais

- **Recebimento de Dados via Webhook**: Endpoint `/receber-dados` configurado para aceitar requisições POST com dados de formulário.
- **Integração com Google Sheets**: Inserção automática de novas linhas em planilhas específicas.
- **Autenticação Segura**: Utiliza uma conta de serviço do Google (`wordpress-sheets.json`) para autenticação via OAuth2.
- **Mapeamento de Campos**: Organiza os campos recebidos (Nome, E-mail, Telefone) nas colunas correspondentes da planilha.
- **Exposição Local com ngrok**: Inclui o executável do ngrok para facilitar a exposição do servidor local para a internet durante o desenvolvimento e testes com o WordPress.

## Estrutura do Projeto

```
apiwordpressform/
├── .gitignore              # Arquivos ignorados pelo Git
├── ngrok.exe               # Executável para túnel HTTP (exposição do servidor local)
├── package.json            # Dependências e scripts do Node.js
├── server.js               # Código principal do servidor Express e lógica da API
└── wordpress-sheets.json   # Credenciais da conta de serviço do Google (Arquivo Sensível)
```

## Tecnologias Utilizadas

- **Node.js**: Ambiente de execução.
- **Express**: Framework web para criação da API.
- **Googleapis**: Biblioteca oficial para integração com serviços Google.
- **ngrok**: Ferramenta para exposição de portas locais.

## Configuração e Uso

### 1. Pré-requisitos
- Node.js instalado.
- Uma conta de serviço configurada no Google Cloud Console com acesso à API do Google Sheets.
- Uma planilha do Google Sheets com o ID configurado no código.

### 2. Instalação
Navegue até a pasta `apiwordpressform` e instale as dependências:
```bash
npm install
```

### 3. Configuração das Credenciais
Certifique-se de que o arquivo `wordpress-sheets.json` (sua chave da conta de serviço) está na raiz da pasta `apiwordpressform`. Além disso, compartilhe sua planilha do Google Sheets com o e-mail da conta de serviço (encontrado dentro do arquivo JSON).

### 4. Execução do Servidor
Inicie o servidor Node.js:
```bash
node server.js
```
O servidor estará rodando por padrão na porta `3000`.

### 5. Exposição com ngrok (Opcional)
Para que o WordPress consiga enviar dados para o seu servidor local, você pode usar o ngrok:
```bash
./ngrok http 3000
```
Copie a URL gerada pelo ngrok e configure-a no seu plugin de formulário do WordPress como o endpoint de destino (ex: `https://sua-url-ngrok.io/receber-dados`).

## Mapeamento de Dados
O script está configurado para receber os seguintes campos do formulário:
- `your-name` -> Coluna A
- `your-email` -> Coluna B
- `tel-668` -> Coluna C

Para alterar o mapeamento ou adicionar novos campos, edite a constante `valoresParaAdicionar` no arquivo `server.js`.
