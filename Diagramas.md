# Estrutura e fluxos do Uni4Read

Os modelos abaixo representam a entrega atual, conferida com entidades, controllers e serviços. Os blocos Mermaid são as fontes editáveis das imagens renderizadas. O controle de zoom do diagrama permite ampliar detalhes.

## Livro, leitura e reação

```mermaid
classDiagram
  direction TB
  class User {
    UUID id
    String name
    String email
  }
  class Book {
    UUID id
    String title
    String author
  }
  class FeedActivity {
    UUID id
    ReadingStatus status
    Integer rating
    Instant createdAt
  }
  class Reaction {
    UUID id
    ReactionType type
  }
  User "1" -- "0..*" FeedActivity : possui
  Book "1" -- "0..*" FeedActivity : aparece em
  User "1" -- "0..*" Reaction : realiza
  FeedActivity "1" -- "0..*" Reaction : recebe
```

- `Book` é o livro compartilhado do catálogo. `FeedActivity` é uma leitura pertencente a uma conta, também apresentada como atividade no Feed. Não são registros equivalentes.
- `ReadingStatus` admite `READING` e `READ`; `ReactionType` admite `LIKE` e `DISLIKE`.
- `rating` pode ser nulo. Likes/dislikes e a reação da conta atual são calculados na resposta; não são campos armazenados em `FeedActivity`.
- Cada par atividade/usuário tem no máximo uma `Reaction`, por restrição de unicidade. Uma conta pode ter várias leituras do mesmo livro: não há restrição de unicidade usuário/livro.
- Excluir uma leitura remove suas reações e preserva livro, conta e leituras alheias.
- O diagrama mostra os atributos centrais do domínio, não todos os detalhes de JPA.

## Registrar leitura

```mermaid
sequenceDiagram
  actor Leitor
  participant Tela as Interface
  participant API as Backend
  participant DB as H2
  Leitor->>Tela: Informar título/autor<br/>e status
  Tela->>API: POST /api/books + JWT
  API->>API: Autenticar e validar dados
  API->>DB: Buscar título/autor<br/>(ignorando caixa)
  alt Livro existente
    DB-->>API: Livro original
  else Livro novo
    API->>DB: Salvar livro com<br/>título/autor normalizados
    DB-->>API: Livro criado
  end
  API-->>Tela: 201 + livro com id
  Tela->>API: POST /api/feed + JWT<br/>bookId e status
  API->>API: Validar e usar<br/>proprietário do JWT
  API->>DB: Criar leitura sem avaliação
  DB-->>API: Leitura
  API-->>Tela: 201 + atividade
  Tela->>API: GET Feed ou<br/>lista pessoal atual
  API-->>Tela: Atividades
  Tela-->>Leitor: Fechar formulário<br/>Mostrar seção atual
```

São duas requisições, não uma transação única. Se o livro foi criado e o registro da leitura falha, o livro permanece no catálogo. A interface mantém os campos e informa a falha; tentar novamente reutiliza o livro encontrado. Reutilização não sobrescreve título/autor do livro original.

## Estado da leitura

```mermaid
stateDiagram-v2
  state "Lendo (READING)" as Lendo
  state "Lido (READ)" as Lido
  state "Leitura excluída" as Excluida
  [*] --> Lendo: registrar como Lendo
  [*] --> Lido: registrar como Lido, sem nota
  Lendo --> Lido: concluir, nota opcional
  Lido --> Lido: alterar ou remover nota
  Lendo --> Excluida: confirmar exclusão
  Lido --> Excluida: confirmar exclusão
  Excluida --> [*]
```

Alteração e exclusão usam a identidade do JWT para verificar o proprietário. A avaliação só existe em Lido e aceita inteiros de 1 a 5 ou nulo. Não há retorno de Lido para Lendo depois de salvar. Cancelar a confirmação não envia DELETE.

Reações não mudam o status: a primeira escolha cria uma reação, repetir remove e escolher o tipo oposto troca. Cada conta decide sua própria reação, inclusive em atividades de outras contas.

## Sessão e renovação

```mermaid
classDiagram
  direction LR
  class User {
    UUID id
    String passwordHash
    String role
    boolean enabled
  }
  class RefreshToken {
    UUID id
    String tokenHash
    Instant expiresAt
    Instant revokedAt
    Instant createdAt
  }
  User "1" -- "0..*" RefreshToken : possui
```

Este é um recorte da mesma entidade `User`, não outro tipo de conta. Senha e refresh são armazenados como hashes. O JWT de acesso não é uma entidade persistida.

```mermaid
sequenceDiagram
  participant Tela as Interface
  participant API as Backend
  participant DB as H2
  Tela->>API: POST /api/auth/login
  API->>DB: Conferir conta/senha<br/>Salvar hash do refresh
  API-->>Tela: JWT + usuário<br/>Cookie HttpOnly
  Note over Tela: JWT fica em memória
  Note over Tela,API: Após recarga<br/>ou primeiro 401
  Tela->>API: POST /api/auth/refresh<br/>Cookie de refresh
  API->>DB: Conferir validade<br/>e revogação
  alt Refresh válido
    API->>DB: Revogar antigo<br/>Salvar novo hash
    API-->>Tela: Novo JWT/usuário<br/>Novo cookie
    Tela->>API: Carregar página ou<br/>repetir pedido uma vez
  else Refresh inválido/expirado
    API-->>Tela: 401<br/>Limpeza dos cookies
    Tela->>Tela: Mostrar entrada
  end
  Note over Tela,API: Logout
  Tela->>API: POST /api/auth/logout<br/>Cookie de refresh
  API->>DB: Revogar refresh
  API-->>Tela: Limpar cookies
  Tela->>Tela: Limpar sessão em memória
```

Falha de rede ou erro do servidor é apresentado como falha, não como logout bem-sucedido. Sair impede novas renovações, mas não invalida imediatamente um JWT já emitido: ele continua válido até expirar. A configuração HTTP local é de demonstração, não de produção.

## Referências

A [modelagem conceitual anterior](Sprint-02-‐-Modelagem-Conceitual-e-de-Interações) tinha descrições gerais de classes/sequência, sem imagem ou fonte editável encontrada na página. Seus conceitos úteis foram reaproveitados, distinguindo agora leitura de livro e removendo edição/exclusão global de livros dos fluxos atuais.

- [Casos de uso](Casos-de-uso)
- [Escopo da entrega](Escopo-da-entrega)
- [Requisitos e regras](Requisitos-e-regras)
- [Guia da API](Guia-da-API)
- [Validação](Validação)
