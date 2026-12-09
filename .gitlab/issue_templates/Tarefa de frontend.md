<!--
TAREFA DE FRONTEND — Recorte de frontend de uma Especificação. Crie no repositório de código, na milestone da entrega e relacionada à Especificação do engineering.

Título: `[ENG-<número do pedido>] <assunto>`.

A **Especificação é a fonte da verdade**. O front pode começar antes do back terminar, usando um mock que respeita o contrato de API da Especificação.
Depois de criar, ponha esta issue na milestone da entrega (`ENG-<número do pedido>`) e ligue-a à Especificação com `/relate nexthop-solutions/camada/engineering#<N>` num comentário. Se ela depende de outra tarefa, aplique `status::bloqueado` e escreva "Bloqueada por <grupo/projeto#N>" em Notas.
Dúvida que afete regra, texto ou contrato: comente na Especificação; a resposta vem como correção no texto dela.
-->

## Especificação

<!-- Obrigatório. -->
<!-- ex.: nexthop-solutions/camada/engineering#12 -->

## Objetivo desta tarefa

<!-- O recorte de frontend da Especificação, em 2 ou 3 linhas. Obrigatório. -->

## Critérios de aceite cobertos

<!-- Copie o texto dos CA da Especificação que esta tarefa entrega. Obrigatório. -->
- [ ] **CA-01** —
- [ ] **CA-02** —

## Telas e fluxo

- **Protótipo ou capturas:**
- **Rotas novas ou alteradas:**
- **Como o usuário chega à tela (menu, botão, link):**

## Contrato de API consumido

<!-- Link para a seção "Contrato de API" da Especificação. -->
- [ ] Enquanto o back não fica pronto, mock com os mesmos campos, tipos e códigos de erro do contrato.
- [ ] Tipos do cliente escritos ou gerados a partir do contrato.

## Checklist técnico

### Estados obrigatórios em cada tela
- [ ] Carregando, sem salto de layout.
- [ ] Vazio, com texto que orienta o próximo passo.
- [ ] Erro de rede ou de servidor, com opção de tentar de novo.
- [ ] Erro de validação (422) exibido no campo correspondente, com a mensagem do servidor.
- [ ] Sem permissão (403): ação oculta ou desabilitada, e a resposta 403 tratada se ocorrer.
- [ ] Sucesso, com confirmação visível.

### Formulários e textos
- [ ] Validação no cliente espelha as regras do servidor (o servidor continua sendo a garantia).
- [ ] Botão de envio bloqueado durante a requisição, sem envio duplicado.
- [ ] Dados digitados preservados quando a requisição falha; ação destrutiva pede confirmação.
- [ ] Rótulos, mensagens e confirmações exatamente como na Especificação; datas, números e moeda em pt-BR.

### Responsividade e acessibilidade
- [ ] Funciona em 360 px, 768 px e 1280 px, sem rolagem horizontal.
- [ ] Tudo operável por teclado, com foco visível e ordem lógica.
- [ ] Todo campo com rótulo associado; ícone sem texto tem nome acessível.
- [ ] Contraste mínimo de 4,5:1 para texto (WCAG 2.1 AA); modo escuro conferido, se houver.

### Desempenho e segurança
- [ ] Sem requisição duplicada ou em cascata desnecessária; listas grandes paginadas ou virtualizadas.
- [ ] Nenhum segredo no código do cliente; nenhum token ou dado pessoal em `localStorage`.
- [ ] Conteúdo vindo do usuário nunca inserido como HTML sem sanitização.

### Testes obrigatórios
- [ ] Teste de componente para cada estado listado acima.
- [ ] Integração da tela com a API simulada: sucesso, 422, 403 e erro de servidor.
- [ ] E2E do caminho principal de cada CA desta tarefa.
- [ ] Nenhum erro ou aviso no console do navegador.
- [ ] Suíte completa verde localmente e na CI.

### Evidência no PR
- [ ] Capturas ou vídeo curto de cada estado, em desktop e em mobile.

## Fora do escopo desta tarefa


/label ~"tipo::tarefa" ~"frontend"
