# Histórias de usuário

Estas histórias descrevem o uso do Uni4Read na entrega.

## 1. Criar conta, entrar e sair
Quero usar uma conta própria para registrar minhas leituras.
- O cadastro pede nome, e-mail, senha e confirmação da senha.
- Dados inválidos, senhas diferentes e e-mail já cadastrado recebem uma mensagem útil.
- O login usa e-mail e senha. Uma sessão válida continua funcionando ao recarregar ou abrir uma página protegida; sair encerra a sessão.

## 2. Registrar uma leitura
Quero registrar um livro que estou lendo ou já li.
- Informo título, autor e o status Lendo ou Lido.
- O aplicativo cria ou reutiliza o livro no catálogo compartilhado e registra a leitura na minha conta.
- O modal usa título e autor e faz a reutilização automaticamente, sem seletor de livros.

## 3. Reutilizar o catálogo compartilhado
Quero aproveitar um livro já cadastrado, sem criar outra cópia no catálogo.
- O mesmo título e autor reutilizam o livro, ignorando espaços nas extremidades e diferenças de maiúsculas.
- Os dados do livro existente são preservados e minha leitura continua separada das outras contas.
- Não há tela de catálogo ou seleção manual nesta entrega; a consulta pública está disponível pela API.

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
- Posso alterar a nota ou escolher Sem avaliação para removê-la.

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
Não inclui amizades, edição de título ou autor, exclusão global de livros, imagens reais ou persistência entre reinicializações. O banco H2 é temporário. Os cards não mostram data.

## Documentação relacionada
- [Guia da API](Guia-da-API)
- [Como executar](Como-executar)
- [Validação](Valida%C3%A7%C3%A3o)


[Página inicial](Home) · [Guia de uso](Guia-de-uso) · [Personas](Personas) · [Casos de uso](Casos-de-uso) · [Diagramas](Diagramas)
