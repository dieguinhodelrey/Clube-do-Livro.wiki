# Validação da entrega

Ambiente: Windows, Java 17, backend em http://127.0.0.1:8080 e frontend em http://127.0.0.1:5500. Os resultados abaixo foram obtidos na versão local do workspace; a publicação do código no GitHub ainda está pendente.

## Sessão e acesso às páginas — #31

| Cenário | Resultado |
|---|---|
| Abrir Feed, Lendo e Lidos diretamente com sessão válida | A conta é restaurada e a seção correta é exibida |
| Recarregar uma página protegida | A sessão e a seção são mantidas |
| Sair e tentar abrir Lendo novamente | Redirecionamento para login |
| Falha de rede na renovação | Erro informado, sem tratar a falha como sessão expirada |
| Falha ao sair | Erro informado, sem afirmar que a sessão foi revogada |

Testes automatizados: 8 testes de sessão e estrutura das páginas passaram com `node --test tests\auth.test.js`, executado na pasta frontend. A sintaxe de `auth.js` e `script.js` foi conferida com `node --check`.

Antes das alterações, os 6 testes existentes do backend passaram com `.\mvnw.cmd test`. Isso não substitui os testes das regras das demais issues.

## Listas pessoais — #25

- Quatro testes de integração passaram em `FeedListsIntegrationTest`: isolamento por conta/status, identidade obtida da sessão, Feed coletivo preservado e autenticação obrigatória.
- No navegador, Alice e Bruno viram somente suas leituras em Lendo e Lidos; o Feed mostrou as atividades das duas contas.
- Acesso direto e recarregamento mantiveram a seção correta. Adicionar, concluir e excluir uma leitura mantiveram a lista selecionada.
- Os oito testes de sessão continuaram passando.

A validação das demais tarefas será adicionada após sua execução.


## Exclusão confirmada — #27

Três testes de integração passaram para autenticação, propriedade e preservação do catálogo e de outras leituras. No navegador, cancelar manteve o registro; uma falha simulada exibiu erro e preservou o card; confirmar removeu apenas a própria leitura. Dois cliques rápidos enviaram somente um DELETE. Os oito testes de sessão continuaram passando.


## Reações — #33

No navegador, dois cliques enviaram um POST. Inclusão, remoção e troca mantiveram os contadores corretos. Uma falha 500 simulada preservou seleção e cards e liberou os botões. Os oito testes de sessão passaram.

## Entradas e erros da API — #30

Os seis testes de validação e os sete testes anteriores de listas e exclusão passaram (13 no total). Entradas vazias, status/identificadores inválidos, JSON malformado e notas fora da faixa ou fracionárias são rejeitados. /auth/me sem token retorna 401 em JSON, não erro interno. No navegador com a API real foram conferidos 400 para livro inválido e nota 1.5, 404 para livro inexistente e consulta de identidade autenticada.


## Catálogo e registro de leitura — #36

Quatro testes de integração passaram: remoção de espaços nas extremidades, reutilização sem mudar título/autor, mesmo título com outro autor e leitura associada ao livro reutilizado. Também passaram os seis testes de entradas da API. No navegador com a API real, dois cadastros de O Hobbit com espaços e variação de maiúsculas retornaram o mesmo identificador e mantiveram a grafia original. O catálogo permaneceu com um livro e a leitura foi ligada a ele.


## Modal de registro — #34

Conferidos no navegador: título/autor só com espaços; falha 500 no catálogo; falha 500 ao salvar a leitura; preservação dos campos e dos cards; nova tentativa; dois envios no mesmo instante gerando um POST de livro e um de leitura. Registro em Lendo e Lidos manteve a seção e fechou/limpou o modal somente após sucesso. Sintaxe válida e os oito testes de sessão passaram.


## Conclusão e avaliação — #26

Quatro testes de integração passaram: conclusão sem nota e rejeição do retorno; notas 1 e 5 e remoção; rejeição de 0, 6, 1.5 e nota em Lendo sem alterar dados; alteração por outra conta (403) e sem sessão (401). No navegador, a escolha não salva pôde voltar a Lendo. Falha 500 preservou escolha, nota e cards; dois cliques enviaram um PATCH. Concluir removeu o card de Lendo; a leitura apareceu em Lidos com a nota correta, pôde ficar sem avaliação e não permitiu retorno. Sintaxe válida e oito testes de sessão passaram.


## Registro integrado — #24

Alice registrou Lendo e Lido e pôde avaliar/remover a nota em Lidos. Bruno entrou com uma lista Lendo vazia e registrou O HOBBIT, reutilizando O Hobbit sem modificar seus dados. A consulta /feed/mine retornou somente sua leitura; o Feed exibiu leituras de Alice e Bruno. Os cenários de falha e envio repetido estão na validação da #34.


## Cards, telas pequenas e recuperação — #32

Nove testes Node passaram. Cinco cards foram comparados aos dados reais da API: nome, livro/autor, status, nota, contadores, capa/iniciais e ações só do dono. Em larguras 1440, 390 e 320 não houve transbordamento horizontal; botões de reação mediram ao menos 44×44 px, inclusive com título/autor longos. Modais couberam em 320×640 e imagens de Lidos carregaram. Foram conferidos o carregamento, Lidos vazio e recuperação por Tentar novamente após erros 500 de sessão e lista, sem perder o filtro. A navegação mantém somente as três seções do MVP.


## Consulta pública do catálogo — #35

Dois testes cobrem catálogo vazio (200 com []) e preenchido com id/title/author, igual para Alice, Bruno e sem token. Os quatro testes de registro/reutilização também passaram. No navegador, GET /api/books sem credenciais retornou 200 com os três campos corretos. O contrato e o uso sem seletor foram publicados no [Guia da API](Guia-da-API).


## Contratos da API — #37

A suíte completa passou: **40 testes, zero falhas, zero erros e nenhum teste ignorado**. Inclui os seis testes originais e as coberturas de catálogo, Feed/listas, propriedade, conclusão, notas, exclusão e validação de entradas.

Oito novos cenários verificam autenticação e cookies em transações reais, com contas independentes e removidas ao final: cadastro, duplicidade e entradas inválidas, login/me, credenciais incorretas, rotação/rejeição de refresh antigo, cookies ausentes/inválidos/expirados, logout e conta desabilitada. Três cenários cobrem inclusão/troca/remoção de reações, seleção por conta e exclusão com reações preservando outro registro e o catálogo. Os onze testes novos também passaram numa execução selecionada anterior.


## Origens, cookies e integração — #39

Quatro testes CORS passaram: métodos/cabeçalhos e credenciais nas duas origens padrão, autenticação/refresh/logout com respostas CORS, rejeição de origens não aprovadas e de método/cabeçalho não permitido. A configuração existente foi preservada, sem liberar *.

No navegador real, tanto localhost:5500 quanto 127.0.0.1:5500 permitiram login, restauração após recarga, registro, PATCH com nota, DELETE e logout. Catálogo e leituras anteriores foram preservados; acesso protegido após logout voltou ao login. O guia [Como executar](Como-executar) explica portas, branches, servidor estático, cookies e FRONTEND_ORIGINS.
