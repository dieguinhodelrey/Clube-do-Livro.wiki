# Guia da API

A API local atende em `http://localhost:8080/api`. Os nomes dos campos e valores enviados seguem o contrato descrito abaixo.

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
