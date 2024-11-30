
# Página de Vendas ZloTrackband

## Descrição do Projeto

Este projeto é uma página institucional de vendas da **ZloTrackband**, uma pulseira de auxílio para pessoas dependentes. A página contém informações sobre o grupo Zlo, sobre as pulseiras e oferece um fluxo de compra da pulseira e download de um aplicativo para gestão de dependentes.

### Funcionalidades:

- **Home:** Informações sobre o grupo Zlo e sobre a pulseira.
- **Compra de Pulseiras:** Seção para realizar a compra das pulseiras.
- **Download do Aplicativo:** Permite aos usuários baixar o aplicativo de gestão de dependentes.
  
---

## Tecnologias Utilizadas

- **React.js:** Framework JavaScript para construção da interface.
- **Styled Components:** Para o estilização dos componentes.
- **React Redux:** Para gerenciamento de estado da aplicação.
- **Axios:** Para requisições HTTP.
- **React Router:** Para navegação entre as páginas.
- **React Toastify:** Para exibição de mensagens de notificação.
- **Font Awesome:** Para ícones.

---

## Instalação

Siga as etapas abaixo para baixar e rodar o projeto localmente:

### 1. Clonar o repositório

Primeiro, faça o clone do repositório para o seu ambiente local:

```bash
git clone https://github.com/seu-usuario/pagina-vendas-zlotrackband.git
```

### 2. Navegar até a pasta do projeto

```bash
cd pagina-vendas-zlotrackband
```

### 3. Instalar as dependências

Instale as dependências do projeto utilizando o NPM ou Yarn.

- Usando NPM:

```bash
npm install
```

- Usando Yarn:

```bash
yarn install
```

---

## Fluxo de Compra

O fluxo de compra é simples e intuitivo. Aqui está o passo a passo:

### 1. Navegar até a Página Inicial

A primeira página exibida ao acessar o site contém informações sobre o grupo **Zlo** e sobre a **pulseira**.

### 2. Clicar no Card da Pulseira

Na seção de vendas, você encontrará cards com imagens das pulseiras. Clique em um dos cards para prosseguir com a compra.

### 3. Preencher Dados Pessoais

Após clicar no card da pulseira, será solicitado que você preencha seus dados pessoais. O formulário solicita informações como nome, e-mail, endereço e outros dados necessários para o envio da pulseira.

### 4. Receber um E-mail

Após o preenchimento e envio dos dados, você receberá um e-mail com a confirmação da compra e detalhes adicionais sobre a pulseira adquirida.

### 5. Escanear o QR Code

No e-mail que você recebeu, haverá um **QR Code**. Escaneie esse código com seu celular para ser redirecionado ao link de download do **aplicativo ZloTrackband**.

### 6. Baixar o Aplicativo

Após escanear o QR Code, você será direcionado para a página de download do aplicativo. Baixe o aplicativo no seu dispositivo e comece a usá-lo para gerenciar dependentes.

---

## Estrutura de Pastas

Aqui está a estrutura de pastas do projeto:

```
pagina-vendas-zlotrackband/
├── public/
│   ├── index.html
├── src/
│   ├── components/        # Componentes React
│   ├── pages/             # Páginas da aplicação
│   ├── App.js             # Componente principal
│   ├── index.js           # Ponto de entrada do React
├── package.json
└── README.md
```

---

## Contribuindo

Sinta-se à vontade para contribuir com o projeto! Para isso, siga estas etapas:

1. Faça um fork deste repositório.
2. Crie uma nova branch com a sua feature ou correção:
   ```bash
   git checkout -b minha-feature
   ```
3. Faça as modificações e adicione testes, se necessário.
4. Commit suas alterações:
   ```bash
   git commit -m "Adicionando nova funcionalidade"
   ```
5. Envie suas alterações para o repositório remoto:
   ```bash
   git push origin minha-feature
   ```
6. Abra um pull request no GitHub para que suas alterações sejam revisadas.

---

## Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE](LICENSE) para mais detalhes.
