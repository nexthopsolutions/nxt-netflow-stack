<!--
TAREFA DE BACKEND — Recorte de backend de uma Especificação. Crie no repositório de código, na milestone da entrega e relacionada à Especificação do engineering.

Título: `[ENG-<número do pedido>] <assunto>`.

A **Especificação é a fonte da verdade**. Se algo aqui divergir dela, vale a Especificação; se ela estiver errada, é corrigida antes do código.
Depois de criar, ponha esta issue na milestone da entrega (`ENG-<número do pedido>`) e ligue-a à Especificação com `/relate nexthop-solutions/camada/engineering#<N>` num comentário. Se ela depende de outra tarefa, aplique `status::bloqueado` e escreva "Bloqueada por <grupo/projeto#N>" em Notas.
Dúvida que afete regra ou contrato: comente na Especificação; a resposta vem como correção no texto dela.
-->

## Especificação

<!-- Obrigatório. -->
<!-- ex.: nexthop-solutions/camada/engineering#12 -->

## Objetivo desta tarefa

<!-- O recorte de backend da Especificação, em 2 ou 3 linhas. Obrigatório. -->

## Critérios de aceite cobertos

<!-- Copie o texto dos CA da Especificação que esta tarefa entrega, para que a issue se leia sozinha. Obrigatório. -->
- [ ] **CA-01** —
- [ ] **CA-02** —

## Regras de negócio implementadas

- **RN-01** —

## Contrato de API

<!-- Link para a seção "Contrato de API" da Especificação. Mudança de contrato atualiza a Especificação primeiro e é avisada na tarefa de frontend. -->

## Checklist técnico

### Dados e migrações
- [ ] Migração reversível, com a volta implementada e testada.
- [ ] Migração roda do zero num banco vazio, junto com todas as anteriores.
- [ ] Índice para toda coluna usada em filtro, ordenação ou junção.
- [ ] Restrições no banco (chave estrangeira, único, não nulo), não só na aplicação.
- [ ] Alteração em tabela grande planejada para não travar a produção.

### Segurança
- [ ] Autenticação e autorização em todo endpoint novo ou alterado, verificadas por ação, não só por rota.
- [ ] Isolamento entre empresas: toda consulta filtrada pelo tenant; recurso de outra empresa responde 404.
- [ ] Toda entrada validada no servidor: tipo, tamanho, formato e lista de valores permitidos.
- [ ] Nenhuma consulta montada por concatenação de texto; nenhum campo aceito em massa sem lista explícita.
- [ ] Upload, se houver: tipo e tamanho validados, nome gerado pelo servidor, arquivo fora da pasta pública.
- [ ] Nenhum segredo, token ou senha no código ou no diff; variável nova no `.env.example` com valor fictício.
- [ ] Logs sem dado pessoal, senha ou token.

### Desempenho e observabilidade
- [ ] Sem consulta N+1; listagens paginadas, com tamanho máximo de página.
- [ ] Trabalho demorado em fila, com novas tentativas e tempo limite.
- [ ] Erro de integração externa registrado com contexto e sem dado sensível; falha de job visível.

### Testes obrigatórios
- [ ] Unitário de cada RN desta tarefa, incluindo os casos-limite.
- [ ] Integração de cada endpoint: sucesso, 401, 403, 404 e 422.
- [ ] Acesso cruzado: usuário da empresa A não lê nem altera dado da empresa B.
- [ ] Resposta confere com o contrato da Especificação (campos, tipos e códigos).
- [ ] Integrações testadas com o serviço externo simulado, sem chamada real na suíte.
- [ ] Suíte completa verde localmente e na CI.

## Fora do escopo desta tarefa


## Notas para o desenvolvedor

<!-- Pontos de atenção, código existente a reaproveitar, armadilhas conhecidas. -->

/label ~"tipo::tarefa" ~"backend"
