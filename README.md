# LeadFlow — Gestão local de oportunidades

Aplicação web estática para organizar leads de imobiliárias e escritórios contábeis. A versão atual permite cadastrar oportunidades, acompanhar etapas, atribuir responsáveis, registrar a data do próximo contato e manter os registros salvos no navegador.

## Recursos atuais

- Cadastro de leads por operação: **Imobiliária** ou **Contabilidade**.
- Dados persistidos no armazenamento local do navegador (`localStorage`).
- Etapas: novo pedido, classificado, responsável e follow-up.
- Atribuição manual de responsável.
- Registro de data para o próximo contato.
- Visões de fluxo, solicitações e acompanhamentos.
- Alternância entre tema branco e tema preto, com preferência salva no navegador.
- Escape de conteúdo exibido nos cartões para reduzir risco de injeção de HTML.

## Como usar

1. Abra o site publicado pelo GitHub Pages.
2. Escolha **Imobiliária** ou **Contabilidade**.
3. Cadastre um lead com nome e, opcionalmente, contato e resumo do pedido.
4. Avance o cartão pelas etapas, informando o responsável e a data do próximo contato.
5. Use **Solicitações** e **Acompanhamentos** para consultar os registros.
6. Use o botão **Tema preto/Tema branco** no topo para alternar a aparência.

## Armazenamento e limites importantes

- Os dados ficam **somente no navegador e dispositivo em que foram cadastrados**.
- Limpar os dados do site/navegador pode apagar os registros. Faça backup antes de limpar os dados.
- Ainda não existe banco de dados central, login, sincronização entre dispositivos ou multiusuário.
- Ainda não há integração ativa com Gmail, Google Sheets, Google Forms ou NEXUS.
- O registro de próximo contato organiza a agenda visual, mas **não envia notificações ou e-mails automaticamente**.
- Não use esta versão como repositório compartilhado de dados sensíveis de clientes. A sincronização e os controles de acesso serão desenvolvidos antes de uma operação multiusuário.

## Publicação pelo GitHub Pages

O arquivo principal é `index.html`, localizado na raiz do repositório.

Para publicar:
1. Abra **Settings** neste repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/(root)`.
5. Clique em **Save**.

Endereço esperado:
`https://opportunityai-br.github.io/LeadFlow-Demo/`

A publicação pode levar alguns minutos. Verifique o status em **Settings → Pages** ou na aba **Actions**.

## Próximas etapas técnicas

1. Criar uma camada de persistência centralizada e segura.
2. Integrar o armazenamento do LeadFlow com os fluxos do NEXUS.
3. Conectar Google Sheets e Gmail por OAuth, sem expor tokens no navegador.
4. Implementar sincronização, permissões e histórico auditável antes de usar dados reais em equipe.
