> Esta página registra uma etapa anterior do projeto. Ela preserva o trabalho acadêmico, mas suas descrições de funcionalidades não definem a entrega atual. Consulte a [página inicial](Home), o [escopo da entrega](Escopo-da-entrega) e os [requisitos e regras](Requisitos-e-regras).

## Objetivo

A Sprint 02 teve como objetivo representar a estrutura e o comportamento do sistema a partir das funcionalidades e necessidades identificadas na Sprint 01.

Nesta etapa, foram analisados os principais conceitos envolvidos no domínio do **Uni4Read**, seus relacionamentos e as interações necessárias para a execução das funcionalidades do sistema.

A modelagem foi realizada principalmente por meio de:

* Diagrama de Classes;
* Diagrama de Sequência.

O objetivo foi transformar as definições funcionais das etapas anteriores em uma representação mais próxima da estrutura que será utilizada na implementação do software.

---

## Evolução a partir da Sprint 01

Na Sprint 01 foram identificados os principais perfis de usuários, suas jornadas e as necessidades funcionais do Uni4Read.

A Sprint 02 utiliza essas definições como entrada para representar como o sistema será estruturado e como seus componentes deverão interagir.

A evolução pode ser representada da seguinte forma:

**Personas**
→ compreensão dos usuários

**Jornadas**
→ compreensão dos fluxos

**User Stories**
→ definição das necessidades

**Modelagem**
→ representação da estrutura e das interações

**Implementação**
→ desenvolvimento do sistema

Dessa forma, os diagramas produzidos nesta Sprint não representam funcionalidades isoladas, mas são derivados das necessidades identificadas nas etapas anteriores.

---

## Modelagem Conceitual

A modelagem conceitual busca identificar os principais conceitos relacionados ao domínio do Uni4Read e as relações existentes entre eles.

No contexto do produto, os principais conceitos estão relacionados a:

* usuários;
* livros;
* leituras;
* status de leitura;
* atividades;
* Feed;
* interações entre usuários.

A identificação desses conceitos permite estabelecer uma estrutura para representar os dados e comportamentos necessários para o funcionamento da plataforma.

---

## Diagrama de Classes

O Diagrama de Classes foi utilizado para representar a visão estrutural do sistema.

O diagrama permite identificar:

* principais classes;
* atributos;
* responsabilidades;
* relacionamentos;
* associações entre os conceitos do domínio.

A modelagem das classes serve como referência para a implementação das entidades e para a organização das responsabilidades dentro do sistema.

### Conceitos relacionados ao domínio

Entre os conceitos considerados na modelagem do Uni4Read estão:

* usuário;
* livro;
* leitura;
* atividade;
* interação.

Esses conceitos representam elementos centrais da experiência proposta pelo produto.

O usuário está relacionado ao gerenciamento de suas leituras e à participação nas atividades sociais da plataforma.

O livro representa o conteúdo literário acompanhado pelo usuário.

A leitura representa a relação do usuário com um livro e seu respectivo status.

As atividades representam acontecimentos relacionados às leituras que podem ser apresentados no Feed.

As interações representam ações realizadas pelos usuários sobre as atividades disponíveis na plataforma.

---

## Relações entre os conceitos

A modelagem busca representar relações existentes no domínio do produto.

De forma conceitual:

* um usuário pode possuir diversos livros associados às suas leituras;
* um livro pode estar relacionado a diferentes registros de leitura;
* uma leitura possui um status que representa seu andamento;
* atividades podem estar relacionadas a usuários e livros;
* usuários podem interagir com atividades de outros leitores.

Essas relações permitem representar tanto a organização individual das leituras quanto a experiência social proposta pelo Uni4Read.

---

## Diagrama de Sequência

O Diagrama de Sequência foi utilizado para representar a interação entre os elementos do sistema durante a execução de uma funcionalidade.

Enquanto o Diagrama de Classes representa principalmente a estrutura estática, o Diagrama de Sequência representa o comportamento e a ordem das interações.

A utilização desse tipo de diagrama permite compreender:

* quem inicia uma ação;
* quais componentes participam da operação;
* quais mensagens são trocadas;
* em que ordem as operações acontecem;
* qual resultado é esperado ao final do fluxo.

---

## Fluxos representados

Os fluxos de interação devem estar relacionados às funcionalidades identificadas nas etapas anteriores do projeto.

Entre os principais fluxos do Uni4Read estão:

### Cadastro de livro

O usuário solicita o cadastro de um livro e fornece as informações necessárias.

De forma conceitual:

1. Usuário inicia o cadastro;
2. Sistema recebe os dados;
3. Sistema valida as informações;
4. Sistema registra o livro;
5. Sistema retorna o resultado da operação.

### Visualização de livros

1. Usuário solicita a listagem;
2. Sistema consulta os livros associados;
3. Sistema recupera os dados;
4. Sistema apresenta a lista ao usuário.

### Edição de livro

1. Usuário seleciona um livro;
2. Sistema recupera os dados;
3. Usuário altera as informações;
4. Sistema valida as alterações;
5. Sistema atualiza o registro;
6. Sistema apresenta o resultado.

### Remoção de livro

1. Usuário seleciona um livro;
2. Sistema solicita confirmação;
3. Usuário confirma a remoção;
4. Sistema realiza a exclusão;
5. Sistema retorna o resultado da operação.

Esses fluxos estão diretamente relacionados às funcionalidades de gerenciamento de livros definidas no backlog.

---

## Relação com o Feed

A modelagem também considera a existência do Feed como uma das áreas centrais do Uni4Read.

O Feed possui relação com:

* usuários;
* livros;
* leituras;
* atividades;
* interações.

A estrutura visual do Feed foi posteriormente detalhada nas Issues de desenvolvimento relacionadas ao layout e aos cards de atividades.

[Issue #18 — Layout Base, Sidebar e Cabeçalho do Feed](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/18)

[Issue #19 — Cards de Atividades e Interações do Feed](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/19)

---

## Relação com o gerenciamento de livros

A modelagem possui relação direta com as funcionalidades de gerenciamento de livros identificadas na Sprint 01.

Essas funcionalidades estão organizadas no backlog por meio das seguintes Issues:

* [Issue #24 — Cadastro de livros](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/24);
* [Issue #25 — Visualização de livros cadastrados](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/25);
* [Issue #26 — Edição de livros cadastrados](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/26);
* [Issue #27 — Remoção de livros cadastrados](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/27).

Essas funcionalidades representam operações concretas sobre os conceitos identificados na modelagem.

---

## Relação com as User Stories

Os modelos produzidos na Sprint 02 são derivados das necessidades identificadas nas User Stories.

Por exemplo:

**User Story**

> Como usuário, quero cadastrar os livros que estou lendo ou que já li, para acompanhar e organizar meu histórico de leitura dentro do sistema.

↓

**Modelo estrutural**

Representação dos conceitos necessários para armazenar e relacionar usuário, livro e leitura.

↓

**Modelo de interação**

Representação da sequência de operações necessárias para realizar o cadastro.

↓

**Implementação**

Desenvolvimento da funcionalidade correspondente.

Essa relação ajuda a manter a rastreabilidade entre os requisitos do usuário e a estrutura técnica do sistema.

---

## Relação com a implementação

A modelagem conceitual serve como referência para a implementação das funcionalidades do Uni4Read.

Os conceitos identificados podem posteriormente ser representados por entidades, serviços, controladores e demais componentes da aplicação.

A evolução esperada é:

**Domínio**
→ identificação dos conceitos

**Diagrama de Classes**
→ representação estrutural

**Diagrama de Sequência**
→ representação das interações

**Código**
→ implementação

Essa relação permite verificar se a implementação está coerente com a estrutura e os comportamentos definidos durante a modelagem.

---

## Principais artefatos entregáveis

### 1. Diagrama de Classes

Representação da estrutura estática do sistema, incluindo os principais conceitos, atributos e relacionamentos do domínio.

[Diagrama de Classes — Wiki](https://github.com/dieguinhodelrey/Clube-do-Livro/wiki/Sprint-02-%E2%80%90-Modelagem-Conceitual-e-de-Intera%C3%A7%C3%B5es)

### 2. Diagrama de Sequência

Representação das interações entre os elementos do sistema durante a execução de funcionalidades.

[Diagrama de Sequência — Wiki](https://github.com/dieguinhodelrey/Clube-do-Livro/wiki/Sprint-02-%E2%80%90-Modelagem-Conceitual-e-de-Intera%C3%A7%C3%B5es)

---

## Relação com as Sprints anteriores

### Sprint 0 — Visão Inicial do Produto

A Sprint 0 estabeleceu:

* problema;
* público-alvo;
* Product Vision;
* proposta de valor;
* escopo conceitual inicial.

### Sprint 01 — Definição do Problema

A Sprint 01 aprofundou:

* Personas;
* Jornadas dos usuários;
* User Stories;
* requisitos;
* funcionalidades.

### Sprint 02 — Modelagem Conceitual e de Interações

A Sprint 02 transforma essas definições em modelos que representam:

* estrutura do domínio;
* relacionamentos;
* interações;
* comportamento das funcionalidades.

A sequência demonstra a evolução incremental do projeto.

---

## Relação com as próximas etapas

Os modelos produzidos nesta Sprint servem como referência para as etapas de implementação.

A partir deles, podem ser detalhados:

* entidades;
* relacionamentos de persistência;
* serviços;
* controladores;
* operações do sistema;
* fluxos de interação.

Durante a implementação, os modelos podem ser revisados caso sejam identificadas novas necessidades ou decisões técnicas.

A documentação deve acompanhar essas alterações para permanecer alinhada ao software real.

---

## Decisões da Sprint

Durante a Sprint 02 foram estabelecidas ou consolidadas as seguintes decisões:

* representar os principais conceitos do domínio por meio do Diagrama de Classes;
* representar os fluxos de interação por meio do Diagrama de Sequência;
* utilizar as funcionalidades identificadas na Sprint 01 como referência para a modelagem;
* manter a modelagem relacionada ao escopo atual do Uni4Read;
* utilizar os diagramas como referência para a implementação;
* permitir a evolução dos modelos conforme novas decisões técnicas forem tomadas.

---

## Resultado da Sprint

Ao final da Sprint 02, foram produzidos modelos destinados a representar a estrutura e as interações do Uni4Read.

O Diagrama de Classes fornece uma visão estrutural dos principais conceitos e seus relacionamentos.

O Diagrama de Sequência fornece uma visão comportamental das interações necessárias para executar as funcionalidades.

Esses artefatos estabelecem uma ligação entre a definição funcional realizada nas Sprints anteriores e a implementação do software.

---

## Evidências

* [Repositório do projeto](https://github.com/dieguinhodelrey/Clube-do-Livro)
* [Wiki — Sprint 0](https://github.com/dieguinhodelrey/Clube-do-Livro/wiki/Sprint-0)
* [Wiki — Sprint 01 — Definição do Problema](https://github.com/dieguinhodelrey/Clube-do-Livro/wiki/Sprint-01-%E2%80%90-Defini%C3%A7%C3%A3o-do-Problema)
* [Wiki — Sprint 02 — Modelagem Conceitual e de Interações](https://github.com/dieguinhodelrey/Clube-do-Livro/wiki/Sprint-02-%E2%80%90-Modelagem-Conceitual-e-de-Intera%C3%A7%C3%B5es)
* [Issue #24 — Cadastro de livros](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/24)
* [Issue #25 — Visualização de livros cadastrados](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/25)
* [Issue #26 — Edição de livros cadastrados](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/26)
* [Issue #27 — Remoção de livros cadastrados](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/27)
* [Issue #18 — Layout Base, Sidebar e Cabeçalho do Feed](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/18)
* [Issue #19 — Cards de Atividades e Interações do Feed](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/19)

---

## Cerimônias da Sprint

### Planejamento da Sprint

Definição do objetivo da Sprint, seleção dos artefatos necessários e organização das atividades de modelagem.

### Execução

Período destinado à análise das funcionalidades e produção dos modelos estruturais e comportamentais.

### Revisão da Sprint

Apresentação e verificação dos artefatos produzidos, avaliando sua relação com as funcionalidades definidas anteriormente.

### Retrospectiva

Reflexão sobre o processo de trabalho, dificuldades encontradas, aprendizados e melhorias para as próximas Sprints.

---

## Situação

Em desenvolvimento.