# Escopo da entrega

O MVP do Uni4Read é um clube do livro para a comunidade acadêmica acompanhar leituras pessoais e compartilhar suas atividades em um Feed coletivo. A entrega é uma demonstração local, com interface no navegador e API.

## Faz parte da entrega

- Criar conta, entrar, restaurar a sessão ao recarregar e sair.
- Registrar um livro como Lendo ou Lido, criando ou reutilizando o catálogo compartilhado.
- Ver o Feed coletivo e as listas pessoais Lendo e Lidos.
- Concluir a própria leitura, sem retorno de Lido para Lendo.
- Dar, alterar ou remover uma avaliação opcional, inteira de 1 a 5, somente em uma leitura Lida.
- Excluir a própria leitura com confirmação, preservando o livro e os registros de outras contas.
- Curtir, não curtir, trocar e remover a própria reação.
- Mostrar carregamento, lista vazia e erros, com recuperação e bloqueio de envio repetido.
- Usar o aplicativo em desktop e tela pequena.

## Decisões da interface

| Item | Comportamento da entrega |
|---|---|
| Registro de livro | Título e autor, com reutilização automática. Sem seletor de livros existentes. |
| Catálogo | Compartilhado e consultável pela API. Sem tela própria. |
| Data nos cards | Não é exibida. |
| Capas e pessoas | Capas geradas e iniciais dos nomes; não há upload de imagens. |
| Visibilidade | Feed coletivo para contas conectadas; listas pessoais filtradas pelo proprietário. |

## Não faz parte desta entrega

- Amizades, grupos privados de amigos e eventos.
- Editar título ou autor de um livro do catálogo.
- Excluir um livro globalmente ou alterar leituras de outra conta.
- Upload ou armazenamento de capas e avatares reais.
- Persistência duradoura, publicação de produção ou migração para outro banco.

Essas funções não são pré-requisitos para demonstrar este MVP.

## Limite dos dados

O banco é H2 em memória. Reiniciar ou encerrar o backend perde as contas criadas, o catálogo, as leituras e as reações e restaura as contas de demonstração. Isso é aceitável para a demonstração, não para armazenar o histórico de uso de forma permanente.

## Documentação da entrega

- [Requisitos e regras](Requisitos-e-regras)
- [Histórias de usuário](Hist%C3%B3rias-de-usu%C3%A1rio)
- [Guia da API](Guia-da-API)
- [Como executar](Como-executar)
- [Validação](Valida%C3%A7%C3%A3o)


[Página inicial](Home) · [Guia de uso](Guia-de-uso) · [Personas](Personas) · [Casos de uso](Casos-de-uso) · [Diagramas](Diagramas)
