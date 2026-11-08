# Guia da API

A API local atende em `http://localhost:8080/api`. As rotas abaixo já incluem o prefixo /api. Os exemplos usam identificadores ilustrativos: substitua-os pelos ids e pelo token recebidos nas respostas. Envie JSON com Content-Type: application/json.

## Autenticação

| Método e rota | Pedido | Resposta |
|---|---|---|
| POST /api/auth/register | name, email e password | 200, accessToken, user e cookie de renovação. |
| POST /api/auth/login | email e password | 200, o mesmo formato de sessão. |
| POST /api/auth/refresh | Cookie uni4read_refresh_v2, sem corpo | 200 e uma nova sessão; o cookie anterior é revogado. |
| GET /api/auth/me | Authorization: Bearer <accessToken> | 200, accessToken: null e user. |
| POST /api/auth/logout | Cookie de renovação, quando houver | 204 sem corpo; revoga o refresh e limpa os cookies. |

Cadastro e login não exigem token. O cadastro usa nome com até 100 caracteres, e-mail válido com até 255 e senha de 8 a 100; e-mail duplicado retorna 409.

Exemplo de cadastro:

```json
{"name":"Leitora de exemplo","email":"leitora@example.com","password":"senha-de-exemplo"}
```

Exemplo de login:

```json
{"email":"leitora@example.com","password":"senha-de-exemplo"}
```

Formato da resposta de cadastro, login e renovação:

```json
{
  "accessToken":"<accessToken>",
  "user": {
    "id":"00000000-0000-0000-0000-000000000002",
    "name":"Leitora de exemplo",
    "email":"leitora@example.com",
    "role":"USER"
  }
}
```

O JWT é enviado em Authorization nas operações protegidas. O refresh não aparece no JSON: vai no cookie HttpOnly, com Path=/, SameSite=Lax e prazo padrão de sete dias. No navegador, use credentials: include e o mesmo hostname da API e do frontend. A cada renovação, guarde o novo accessToken; reutilizar o refresh antigo retorna 401.

Logout invalida a renovação, não cria uma lista de bloqueio dos JWTs já emitidos. A interface apaga seu token em memória ao sair; um JWT já emitido conserva seu prazo normal, de 15 minutos no padrão. Sem cookie válido, a sessão não é restaurada. Os cookies desta demonstração usam HTTP local; a configuração de origens está em [Como executar](Como-executar).

## Catálogo compartilhado

### Consultar livros

`GET /api/books` é público e não exige token. Retorna os mesmos livros para todas as contas, com os campos `id`, `title` e `author`. O catálogo vazio retorna `200` com `[]`. A ordem dos livros não é garantida.

```json
[
  {
    "id": "00000000-0000-0000-0000-000000000001",
    "title": "Livro de exemplo",
    "author": "Autora de exemplo"
  }
]
```

### Criar ou reutilizar um livro

`POST /api/books` exige `Authorization: Bearer <accessToken>` e `Content-Type: application/json`.

```json
{"title":"Livro de exemplo","author":"Autora de exemplo"}
```

Título e autor são obrigatórios, com até 255 caracteres. Espaços nas extremidades são removidos. O mesmo título e autor, sem distinguir maiúsculas/minúsculas, reutilizam o livro e preservam sua grafia e identificador. Outro autor representa outro livro. A resposta é `201` com `id`, `title` e `author`, tanto na criação quanto na reutilização. Entradas inválidas retornam `400`; sem autenticação, a escrita retorna `401`.

O modal usa título e autor e chama esta operação automaticamente. Não há seletor ou tela de catálogo nesta entrega. O identificador retornado é enviado como `bookId` ao registrar a leitura em `POST /api/feed`; não é necessário consultar o catálogo para realizar esse fluxo.

Livro e leitura são diferentes: o livro é compartilhado e a leitura pertence à conta conectada. Excluir a própria leitura não exclui o livro.

## Feed e listas pessoais

Todas estas consultas exigem Authorization: Bearer <accessToken> e retornam 200 com uma lista de atividades, ou [] quando não há registros.

| Rota | Conteúdo |
|---|---|
| GET /api/feed | Feed coletivo, com leituras de todas as contas. |
| GET /api/feed?status=READING | Atividades coletivas em andamento. |
| GET /api/feed?status=READ | Atividades coletivas concluídas. |
| GET /api/feed/mine | Somente leituras da conta do token, em ambos os status. |
| GET /api/feed/mine?status=READING | Lista pessoal Lendo. |
| GET /api/feed/mine?status=READ | Lista pessoal Lidos. |

As listas vêm por criação mais recente primeiro. Não envie userId para escolher a conta: o proprietário é determinado pelo token.

## Registrar, concluir, avaliar e excluir

### Registrar

POST /api/feed exige token e cria uma leitura para sua conta. Use o bookId retornado por POST /api/books e um status READING ou READ:

```json
{"bookId":"00000000-0000-0000-0000-000000000001","status":"READING"}
```

A resposta é 201 com um objeto de atividade. A avaliação começa sem nota, inclusive quando criada como READ. Um livro inexistente retorna 404.

### Concluir ou avaliar

PATCH /api/feed/{id} exige token e permite alterar somente a própria leitura. Para concluir sem nota:

```json
{"status":"READ","rating":null}
```

Para concluir ou alterar a nota de uma leitura Lida:

```json
{"status":"READ","rating":5}
```

A resposta é 200 com a atividade atualizada. rating é opcional, inteiro de 1 a 5, somente em READ. null ou a ausência do campo deixam a leitura sem avaliação. READING com nota, 0, 6 e 1.5 retornam 400. Depois de salva como READ, a leitura não volta a READING: essa tentativa retorna 409. Outra conta recebe 403.

### Excluir

DELETE /api/feed/{id} exige token e retorna 204, sem corpo, ao excluir a própria leitura e suas reações. O livro e leituras de outras contas permanecem. A confirmação é feita pela interface antes da chamada; cancelar não envia DELETE. Outra conta recebe 403 e id inexistente retorna 404.

### Formato de uma atividade

GET do Feed e das listas retornam uma lista destes objetos; POST e PATCH retornam um objeto, sem os colchetes da lista.

```json
{
  "id":"00000000-0000-0000-0000-000000000003",
  "user": {
    "id":"00000000-0000-0000-0000-000000000002",
    "name":"Leitora de exemplo",
    "email":"leitora@example.com",
    "role":"USER"
  },
  "book": {
    "id":"00000000-0000-0000-0000-000000000001",
    "title":"Livro de exemplo",
    "author":"Autora de exemplo"
  },
  "status":"READ",
  "rating":5,
  "createdAt":"2026-01-01T12:00:00Z",
  "likes":0,
  "dislikes":0,
  "currentUserReaction":null
}
```

createdAt é uma data ISO-8601 usada na ordenação; não é exibida nos cards desta entrega. currentUserReaction é LIKE, DISLIKE ou null, sempre relativo à conta que consultou.

## Reações

POST /api/feed/{id}/reacao exige token e recebe:

```json
{"type":"LIKE"}
```

Use LIKE ou DISLIKE. A resposta 200 tem este formato:

```json
{
  "activityId":"00000000-0000-0000-0000-000000000003",
  "likes":1,
  "dislikes":0,
  "userReaction":"LIKE"
}
```

Repetir o mesmo tipo remove a reação; escolher o outro troca o tipo. Os contadores incluem as demais contas, mas userReaction representa somente a sua escolha. Depois da remoção, userReaction é null. Observe a diferença de nomes: a consulta do Feed usa currentUserReaction; a resposta da reação usa userReaction.

## Erros comuns

Os erros tratados pela API usam status, message e fields. fields relaciona campos inválidos a mensagens e pode estar vazio. Por exemplo, acessar uma rota protegida sem token:

```json
{"status":401,"message":"Autenticação necessária","fields":{}}
```

| Status | Situação |
|---|---|
| 400 | Campo inválido, enum inválido, JSON malformado, parâmetro/id em formato inválido ou nota inválida. |
| 401 | Credenciais incorretas, ausência de autenticação ou refresh inválido, expirado ou revogado. |
| 403 | Alterar/excluir a leitura de outra conta. |
| 404 | Livro ou leitura referenciados não existem. |
| 409 | E-mail já cadastrado ou retorno de READ para READING. |

Falhas inesperadas de servidor ou rede devem ser informadas sem assumir sucesso. Rejeições CORS ocorrem antes do controller e não seguem necessariamente este JSON; o navegador não recebe permissão para ler a resposta.

## Documentação relacionada

- [Escopo da entrega](Escopo-da-entrega)
- [Requisitos e regras](Requisitos-e-regras)
- [Histórias de usuário](Hist%C3%B3rias-de-usu%C3%A1rio)
- [Como executar](Como-executar)
- [Validação](Valida%C3%A7%C3%A3o)
