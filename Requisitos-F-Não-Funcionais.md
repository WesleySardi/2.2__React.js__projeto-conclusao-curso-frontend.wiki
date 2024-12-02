# Requisitos da Página de Vendas

## Requisitos Funcionais

1. **Exibição de Produtos:**
   - A página inicial deve listar três opções de pulseiras, apresentando informações básicas como imagem e descrição.

2. **Interação Entre Componentes:**
   - O sistema deve permitir que o usuário interaja com os componentes Home, Cards e BuyBracelet de forma fluida.

3. **Interação com os Cards:**
   - Cada card deve conter informações sobre a pulseira correspondente.
   - O clique em um card deve redirecionar o usuário para a página de compra do produto específico.

4. **Formulário de Compra:**
   - Deve conter campos obrigatórios como:
     - Nome.
     - Email.
     - Endereço.
   - Deve validar os campos antes do envio.

5. **Envio de Email com QR Code:**
   - O sistema deve integrar-se com o SendGrid para enviar ao usuário um email contendo:
     - Um QR Code com o link para a página de download do aplicativo.

6. **Download do Aplicativo:**
   - A página de download deve fornecer um meio funcional para baixar o aplicativo, utilizando um link do S3.

---

## Requisitos Não Funcionais

1. **Desempenho:**
   - O tempo de resposta para carregamento das páginas não deve exceder 3 segundos em redes de internet padrão.
   - O tempo de envio do email com o QR Code não deve ultrapassar 10 segundos após a submissão do formulário.

2. **Acessibilidade:**
   - A página deve ser responsiva, adaptando-se a diferentes tamanhos de tela, como desktops, tablets e dispositivos móveis.

3. **Usabilidade:**
   - A navegação deve ser intuitiva, com textos claros e ações bem definidas.
   - Feedback visual (como mensagens de sucesso ou erro) deve ser exibido para ações do usuário, como envio do formulário.

4. **Manutenibilidade:**
   - O código deve ser modular, com separação clara entre componentes, lógica de negócios e estilização, facilitando futuras atualizações.

5. **Confiabilidade:**
   - O sistema deve garantir que o envio de emails e o download do aplicativo sejam processos consistentes, evitando resultados indesejados.

6. **Compatibilidade:**
   - O sistema deve funcionar nos principais navegadores modernos, incluindo Chrome, Firefox, Edge e Safari.
