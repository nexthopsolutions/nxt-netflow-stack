<!--
BUG — Bug reproduzido a partir de um Relato de bug do engineering (ou achado pelo próprio time). Primeiro o teste que falha, depois a correção.



Abra esta issue **depois de reproduzir** o relato, no repositório onde o erro está.
Título: `[ENG-<número do relato>] <sintoma em uma frase>`; achado pelo próprio time, só o sintoma.
Ligue ao relato com `/relate nexthop-solutions/camada/engineering#<N>` e feche o relato com um comentário apontando para cá.

**Bug de segurança** (dado de uma empresa aparecendo para outra, acesso sem login, segredo exposto): marque a caixa "Esta issue é confidencial" antes de criar. Issue confidencial só é vista pelo autor, pelos responsáveis e por quem tem papel de Reporter ou acima, então o detalhe pode ficar aqui.

Se a correção exigir regra nova ou mudar um comportamento combinado, pare: vira Especificação no `engineering`.
-->

## Pedido de origem

<!-- Relato de bug no engineering, ou "achado do time" com o contexto. Obrigatório. -->
<!-- ex.: nexthop-solutions/camada/engineering#7 -->

## Versão em produção quando o bug foi visto

<!-- ex.: sha-1a2b3c4 ou tag da imagem -->

## Sintoma

<!-- O que o usuário vê, em uma ou duas frases. Obrigatório. -->

## Esperado × obtido

<!-- Obrigatório. -->
- **Esperado:** <!-- cite a Especificação, o critério de aceite ou a regra -->
- **Obtido:**

## Reprodução mínima

<!-- Passos ou requisição exata que reproduzem o erro fora de produção. Sem token, senha ou dado pessoal real. Obrigatório. -->
1.
2.

## Escopo e impacto

- [ ] Afeta todas as empresas (desmarcado = uma empresa só)
- [ ] Gerou dado errado, perdido ou duplicado no banco (descreva em "Dados a corrigir")
- [ ] Expôs dado de uma empresa para outra ou sem login (bug de segurança)

## Causa raiz

<!-- Preenchida por quem corrige. O que estava errado e por que os testes não pegaram. -->

## Correção

<!-- O que muda e por que isso resolve a causa, não só o sintoma. -->

## Dados a corrigir

<!-- Script de correção revisado em MR próprio, com backup do recorte antes de rodar e conferência depois. Nunca UPDATE manual em produção. -->
- [ ] Não há dado a corrigir
- [ ] Script de correção em MR próprio, com backup e conferência

## Definition of Done do bug

- [ ] Teste automatizado que **falha sem a correção** e passa com ela (teste de regressão).
- [ ] Causa raiz registrada acima.
- [ ] Mesmo erro procurado em código parecido (outras rotas, outros serviços) e corrigido ou listado.
- [ ] Suíte completa, lint e checagem de tipos verdes na CI.
- [ ] Conferido em homologação com os passos da reprodução mínima.
- [ ] Publicado com imagem por commit e caminho de volta conhecido (tag anterior).
- [ ] Quem relatou foi avisado da publicação num comentário com menção (@).

/label ~"tipo::bug"
