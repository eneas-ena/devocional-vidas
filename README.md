# Devocional Bíblico — Igreja Vidas

Aplicativo (PWA de arquivo único) com o devocional diário da Igreja Vidas para **2027**,
tema do ano **"O Ano do Testemunho"** (1 Pedro 2:9). Uma meditação por dia, com leitura
anual da Bíblia (plano Projeto Timóteo), anotações pessoais, modo escuro e leitura em voz alta.

## Como funciona
- Página única `index.html` publicada no **GitHub Pages**.
- Backend **Supabase** (login por e-mail/senha e Google; dados em tabelas `membros`,
  `config_home`, `devocionais`, `anotacoes`).
- A URL e a **chave publishable** do Supabase já ficam no topo do `<script>` em `index.html`.
  Não há nenhuma chave secreta no código (a publishable key é pública por natureza).

## Privacidade
As anotações de cada pessoa ficam vinculadas à sua conta e **não são compartilhadas com
terceiros**. Responsável pelas decisões sobre dados: Enéas Araújo (substituto: Márcio Tullio).
Contato: eneaspr+vidas@gmail.com

## Versão e atualização
- A versão em uso aparece no rodapé do menu lateral (ex.: `v1.4`) e na constante
  `APP_VERSION` no `<script>`.
- O app compara sozinho a versão publicada com a que está rodando e, havendo diferença,
  mostra a barra **"Atualizar agora"** (limpa cache e service worker e recarrega).
- Também há atualização manual no menu: **Atualizar aplicativo**.

## Publicação
Editar `index.html` pela interface do GitHub e subir. Ao subir, trocar a mensagem
"Add files via upload" por uma com a versão e o motivo da mudança.
