# Histórias de usuário

Estas histórias descrevem o que as pessoas devem conseguir fazer no Uni4Read. São requisitos da entrega, não uma declaração de que todos os fluxos já foram testados.

## 1. Criar conta, entrar e sair
Quero usar uma conta própria para registrar minhas leituras.
- O cadastro pede nome, e-mail, senha e confirmação da senha.
- Dados inválidos, senhas diferentes e e-mail já cadastrado recebem uma mensagem útil.
- O login usa e-mail e senha. Uma sessão válida continua funcionando ao recarregar ou abrir uma página protegida; sair encerra a sessão.

## 2. Registrar uma leitura
Quero registrar um livro que estou lendo ou já li.
- Informo título, autor e o status Lendo ou Lido.
- O aplicativo cria ou reutiliza o livro no catálogo compartilhado e registra a leitura na minha conta.
- A forma de selecionar um livro existente ainda será decidida antes de alterar o modal.

## 3. Consultar o catálogo
Quero consultar os livros disponíveis para registrar uma leitura.
- Cada livro apresenta título e autor.
- Consultar o catálogo não altera nem revela listas pessoais de outras contas.
- Capas geradas são suficientes para esta entrega. O catálogo não exige uma tela própria.

## 4. Acompanhar o Feed
Quero ver o que a comunidade está lendo e concluiu.
- O Feed mostra atividades de todas as contas, não apenas as minhas.
- Os cards mostram a pessoa, o livro, o status e as reações; a nota aparece quando houver.
- Capas geradas e iniciais representam livros e pessoas.

## 5. Acompanhar minhas listas
Quero separar minhas leituras em andamento das concluídas.
- Lendo mostra somente minhas leituras em andamento; Lidos mostra somente minhas leituras concluídas.
- Nenhuma das duas listas inclui leituras de outras contas. O Feed continua coletivo.
- A seção, o título e o filtro permanecem corretos ao navegar, recarregar e realizar operações.

## 6. Concluir uma leitura
Quero marcar como Lido um livro que terminei.
- Somente o dono pode alterar a leitura.
- Uma leitura passa de Lendo para Lido, sem retornar a Lendo.
- As listas e o Feed mostram o status atualizado após salvar.

## 7. Avaliar uma leitura
Quero dar uma nota a um livro que já li.
- A nota é opcional e não é necessária para concluir a leitura.
- Somente o dono pode avaliar seu registro Lido, com um número inteiro de 1 a 5.
- Uma leitura em andamento não tem nota.

## 8. Excluir uma leitura
Quero remover uma leitura que não desejo manter na minha lista.
- Somente o dono pode excluir a leitura.
- O aplicativo pede confirmação; cancelar ou fechar não exclui nada.
- A exclusão remove apenas minha leitura. O livro e as leituras de outras contas continuam disponíveis.

## 9. Reagir às atividades
Quero curtir ou não curtir atividades do Feed.
- Cada conta tem no máximo uma reação por atividade.
- Repetir a mesma escolha remove a reação; escolher a oposta troca a reação.
- Os botões evitam pedidos simultâneos. Contadores e seleção refletem a resposta da API.

## 10. Entender o que está acontecendo
Quero saber quando o aplicativo está carregando, quando não há conteúdo e quando algo falhou.
- Carregamento, conteúdo, lista vazia e erro têm apresentações distintas.
- Erros não aparecem como sucesso. Falhas recuperáveis permitem tentar novamente.
- Falhas ao salvar preservam os dados preenchidos sempre que for possível corrigir ou repetir a operação.

## Limites da entrega
Não inclui amizades, edição de título ou autor, exclusão global de livros, imagens reais ou persistência entre reinicializações. O banco H2 é temporário. A exibição de data nos cards ainda será decidida.

## Acompanhamento
- [Publicação destas histórias](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/4)
- [Escopo da entrega](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/40)
- [Requisitos e regras](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/2)
- [Testes da API](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/37)
- [Validação no navegador](https://github.com/dieguinhodelrey/Clube-do-Livro/issues/38)
