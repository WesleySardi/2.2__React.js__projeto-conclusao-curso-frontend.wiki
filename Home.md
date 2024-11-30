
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

# Casos de Uso para a Página de Vendas ZloTrackband

## Caso de Uso 1: Acessar a Página Inicial

**Ator Principal**: Usuário

**Fluxo Principal**:
1. O usuário acessa a página da ZloTrackband.
2. A página inicial exibe informações sobre o grupo Zlo e sobre a pulseira.

**Fluxo Alternativo**:
- Nenhum fluxo alternativo, pois o acesso à página inicial é direto.

**Pós-condições**:
- O usuário visualiza as informações iniciais sobre o grupo e o produto.

---

## Caso de Uso 2: Visualizar Detalhes do Produto (Pulseira)

**Ator Principal**: Usuário

**Fluxo Principal**:
1. O usuário navega para a seção de vendas.
2. O usuário clica em um dos cards das pulseiras para ver mais detalhes.

**Fluxo Alternativo**:
- O usuário decide voltar à página inicial.

**Pós-condições**:
- O usuário visualiza os detalhes do produto selecionado, podendo prosseguir para a compra.

---

## Caso de Uso 3: Preencher Formulário de Compra

**Ator Principal**: Usuário

**Fluxo Principal**:
1. Após clicar no card da pulseira, o usuário é redirecionado para um formulário de compra.
2. O usuário preenche seus dados pessoais (nome, e-mail, endereço, etc.).
3. O usuário envia o formulário.

**Fluxo Alternativo**:
- O usuário pode optar por cancelar a compra antes de enviar o formulário.

**Pós-condições**:
- O usuário tem seus dados registrados no sistema para a compra da pulseira.

---

## Caso de Uso 4: Receber Confirmação de Compra

**Ator Principal**: Usuário

**Fluxo Principal**:
1. Após o envio dos dados pessoais, o sistema envia um e-mail de confirmação com os detalhes da compra.

**Fluxo Alternativo**:
- Caso o e-mail não seja recebido, o usuário pode verificar a caixa de spam ou reprocessar a compra.

**Pós-condições**:
- O usuário recebe um e-mail confirmando a compra da pulseira.

---

## Caso de Uso 5: Escanear o QR Code

**Ator Principal**: Usuário

**Fluxo Principal**:
1. O usuário acessa o e-mail de confirmação da compra.
2. O usuário escaneia o QR Code enviado no e-mail.

**Fluxo Alternativo**:
- O usuário não possui um aplicativo de leitura de QR Code, sendo instruído a baixar um.

**Pós-condições**:
- O usuário é redirecionado para a página de download do aplicativo ZloTrackband.

---

## Caso de Uso 6: Baixar o Aplicativo ZloTrackband

**Ator Principal**: Usuário

**Fluxo Principal**:
1. O usuário escaneia o QR Code enviado por e-mail.
2. O usuário é direcionado para a página de download do aplicativo.
3. O usuário baixa o aplicativo no seu dispositivo.

**Fluxo Alternativo**:
- O usuário decide não baixar o aplicativo neste momento.

**Pós-condições**:
- O usuário possui o aplicativo ZloTrackband instalado em seu dispositivo.

---

## Caso de Uso 7: Navegar entre Páginas

**Ator Principal**: Usuário

**Fluxo Principal**:
1. O usuário utiliza a navegação do React Router para alternar entre a página inicial, a seção de vendas, e outras seções disponíveis no site.

**Fluxo Alternativo**:
- O usuário pode optar por voltar à página anterior a qualquer momento.

**Pós-condições**:
- O usuário consegue navegar pelas diferentes páginas do site de forma eficiente.

---

## Caso de Uso 8: Exibir Notificações de Sucesso ou Erro

**Ator Principal**: Usuário

**Fluxo Principal**:
1. O usuário completa uma ação importante, como a compra ou o preenchimento do formulário.
2. O sistema exibe uma notificação de sucesso ou erro utilizando um componente personalizado.

**Fluxo Alternativo**:
- Nenhum fluxo alternativo.

**Pós-condições**:
- O usuário é informado sobre o sucesso ou falha de suas ações.

# Modelo C4

## Diagrama de Contexto (Context Diagram)

### Atores Externos:

1. Usuário Final: Visitante da página, pode navegar para aprender sobre o produto, comprar pulseiras e baixar o aplicativo.
2. Serviço de E-mail: Envia a confirmação da compra e o QR Code.
3. Serviço de Aplicativo: Fornece o link para download do aplicativo ZloTrackband.

### Sistema:

Página Web ZloTrackband: O sistema principal que contém as informações sobre o grupo Zlo, as pulseiras e um fluxo de compra.

### Diagrama:

```bash
+------------------+       +----------------------------+       +------------------+
| Usuário Final    | <---> |   Página Web ZloTrackband  | <---> |   Serviço de E-mail |
+------------------+       +----------------------------+       +------------------+
                            |    ↓    ↑                 |
                            |   Navegação               |
                            |   Compra, Dados Pessoais  |
                            |   Exibição do QR Code     |
                            +---------------------------+     
                                          |
                                          v
                             +---------------------------+
                             |  Serviço de Aplicativo    |
                             +---------------------------+

```
## Diagrama de Containers (Containers Diagram)

### Containers:

* Front-End Web (React.js): A interface do usuário construída com React.js. Esse container é responsável pela renderização das páginas, navegação, exibição de dados e interação com o usuário.
* Back-End (API RESTful - Opcional): Uma API que pode gerenciar o processo de compra, armazenamento de dados do usuário e confirmação da compra (não necessariamente implementado no modelo atual).
* Serviço de E-mail: Envia os e-mails de confirmação e o QR Code para os usuários após a compra.

### Diagrama:

```bash
+---------------------------+
|      Usuário Final         |
+---------------------------+
         |
         v
+---------------------------+
| Front-End Web (React.js)  |   <--- Interage com
| - Página inicial          |         |
| - Seção de compras        |         v
| - Formulário de compra    |      +-------------------------+
| - Exibição de QR Code     |      |  Serviço de E-mail       |
+---------------------------+      +-------------------------+

```
## Diagrama de Componentes (Components Diagram)

### Componentes do Front-End (React.js):

* HomePage: Exibe informações sobre o grupo Zlo e as pulseiras.
* PurchasePage: Página onde o usuário preenche seus dados pessoais para a compra.
* EmailConfirmation: Componente para exibir um QR Code e instruções para o usuário escanear.
* ProductCard: Exibe informações da pulseira e permite ao usuário clicar para comprar.
* NavigationBar: Navegação entre as páginas principais.

### Diagrama:

```bash
+--------------------------------+
|            Home               |
| - Exibe informações sobre Zlo |
| - Exibe o produto (pulseira)  |
+--------------------------------+
            |
            v
+----------------------------------+
|      ProductCard                 |
| - Exibe detalhes da pulseira    |
| - Link para formulário de compra|
+----------------------------------+
            |
            v
+----------------------------------+
|      PurchasePage                |
| - Formulário para dados pessoais|
| - Envia dados para o back-end   |
+----------------------------------+
            |
            v
+----------------------------------+
|     EmailConfirmation            |
| - Exibe o QR Code               |
| - Link para download do app     |
+----------------------------------+


```
