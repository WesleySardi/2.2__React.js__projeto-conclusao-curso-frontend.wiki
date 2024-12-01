## 1. Diagrama de Fluxo de Navegação do Usuário

Mostra as interações do usuário com as diferentes páginas e componentes da aplicação:

```bash
+------------------+
|   Página Home    |
+------------------+
          |
          v
+------------------+       +---------------------+        +-----------------------+        +------------------+
| Página de Compra | <---> | Formulário de Dados | <--->  | Confirmação de Compra |  <---> |   Envio do QR    |
+------------------+       +---------------------+        +-----------------------+        +------------------+
                                                                                                    |
                                                                                                    |
                                                                                                    v
                                                                                           +------------------+
                                                                                           |  Exibição do QR  |
                                                                                           +------------------+
                                                                                                    |
                                                                                                    v
                                                                                      +-----------------------------+
                                                                                      | Direcionamento para a página|
                                                                                      +-----------------------------+
                                                                                                    |
                                                                                                    v
                                                                                      +-----------------------------+
                                                                                      |    Download do aplicativo   |
                                                                                      +-----------------------------+
```

# 2. Diagrama de Fluxo de Dados

Mostra o caminho que os dados percorrem entre os componentes do sistema:

```bash
+------------------+
|  Usuário Final   |
+------------------+
          |
          v
+------------------+       +----------------------+
|   Front-End      | <---> |   Back-End API       |
+------------------+       +----------------------+
          |                        |
          v                        v
+------------------+       +----------------------+
| Banco de Dados   |       | Serviço de E-mail    |
+------------------+       +----------------------+
          |
          v 
+------------------+
|   Bucket da AWS  |
| com o aplicativo |
+------------------+
```

# 3. Diagrama de Fluxo de Requisição

Mostra como uma requisição HTTP é processada:

```bash
+------------------+
|  Navegador Web   |
+------------------+
          |
          v
+------------------+       +----------------------+
|   Front-End      | --->  |  Back-End Controller |
+------------------+       +----------------------+
                                 |
                                 v
                       +----------------------+
                       |   Serviço de Dados   |
                       +----------------------+
                                 |
                                 v
                       +----------------------+
                       | Banco de Dados       |
                       +----------------------+

```

# 4. Diagrama de Comunicação

Mostra como os sistemas se comunicam:

```base
+------------------+
|  Usuário Final   |
+------------------+
          |
          v
+------------------+       +------------------------+
| Página Web       | <---> | Serviço de Autenticação|
+------------------+       +------------------------+
          |
          v
+-----------------------+
| Serviço de Aplicativo |
+-----------------------+
          |
          v
+----------------------+
| Banco de Dados       |
+----------------------+
```

# 5. Diagrama de Decisões do Usuário
Mostra as etapas de decisão de um usuário no fluxo:

```bash
+------------------+
| Acessar Página   |
+------------------+
          |
          v
+---------------------------+
| Escolher a Pulseira       |
+---------------------------+
          |
          v
+---------------------------+
| Preencher Formulário      |
+---------------------------+
          |
          v
+---------------------------+
| Receber Confirmação       |
+---------------------------+
          |
          v
+---------------------------+
| Baixar o Aplicativo       |
+---------------------------+

```