
# Página de Vendas ZloTrackband

## Descrição do Projeto

Este projeto é uma página institucional de vendas da **ZloTrackband**, uma pulseira de auxílio para pessoas dependentes. A página contém informações sobre o grupo Zlo, sobre as pulseiras e oferece um fluxo de compra da pulseira e download de um aplicativo para gestão de dependentes.

### Funcionalidades:

- **Home:** Informações sobre o grupo Zlo e sobre a pulseira.
- **Compra de Pulseiras:** Seção para realizar a compra das pulseiras.
- **Download do Aplicativo:** Permite aos usuários baixar o aplicativo de gestão de dependentes.
 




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

### Componentes Principais do Front-End (React.js):

* Home: Exibe informações sobre o grupo Zlo e as pulseiras.
* BuyBracelet: Página onde o usuário preenche seus dados pessoais para a compra.
* Cards: Exibe informações da pulseira e permite ao usuário clicar para comprar.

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
|            Cards                |
| - Exibe detalhes da pulseira    |
| - Link para formulário de compra|
+----------------------------------+
            |
            v
+----------------------------------+
|       BuyBracelet                |
| - Formulário para dados pessoais |
| - Envia email para o back-end    |
| - Faz download do aplicativo     |
+----------------------------------+
```
