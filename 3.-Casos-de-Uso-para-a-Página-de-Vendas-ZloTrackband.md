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