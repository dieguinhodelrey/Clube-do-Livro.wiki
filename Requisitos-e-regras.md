# Requisitos e regras do Uni4Read

O Uni4Read ajuda a comunidade acadêmica a acompanhar suas leituras e compartilhar suas atividades no Feed. Estas regras definem o comportamento da entrega.

## Conta e sessão

- Criar conta com nome, e-mail válido e senha. Nome tem até 100 caracteres, e-mail até 255 e senha de 8 a 100 caracteres. Um e-mail já cadastrado não cria outra conta.
- Entrar, recarregar páginas sem precisar entrar novamente enquanto a sessão for válida e sair da conta.
- Feed, Lendo e Lidos exigem sessão. Sem ela, o aplicativo leva ao login. Credenciais incorretas ou sessão inválida não dão acesso.
- Uma falha de comunicação é informada e pode ser repetida; não é apresentada como se a sessão tivesse sido encerrada.

## Livro e leitura são diferentes

O **livro** pertence ao catálogo compartilhado. A **leitura** liga esse livro a uma conta e guarda seu status e sua avaliação. Pessoas diferentes podem ler o mesmo livro sem compartilhar o controle de seus registros.

- O registro usa título e autor obrigatórios, com até 255 caracteres, e status Lendo ou Lido. Espaços nas extremidades são removidos.
- Título e autor iguais, sem distinguir maiúsculas, reutilizam o livro já cadastrado. Sua grafia e seu identificador não são alterados. Outro autor representa outro livro.
- O modal faz essa reutilização automaticamente. Não há seletor nem tela de catálogo. A consulta pública do catálogo existe na API e retorna id, título e autor.
- A leitura é associada à conta conectada; a pessoa não escolhe outro proprietário.

## Feed e listas pessoais

- O Feed é coletivo para as contas conectadas e apresenta leituras da comunidade. Não depende de amizades.
- Lendo apresenta somente as leituras em andamento da própria conta. Lidos apresenta somente suas leituras concluídas.
- As listas organizam os registros da pessoa, mas não tornam suas atividades privadas: elas também aparecem no Feed coletivo.
- Os cards mostram nome, título, autor, status, avaliação quando houver e contadores de reações. Capas geradas e iniciais representam livros e pessoas. Não mostram data.
- Alteração e exclusão aparecem somente nas próprias leituras. A API também impede que outra conta altere ou exclua esses registros.

## Conclusão e avaliação

- Uma leitura pode passar de Lendo para Lido. Depois de salva como Lido, não volta para Lendo. Antes de confirmar, é possível mudar a escolha.
- A avaliação é opcional e só pertence a uma leitura Lida. Pode ficar sem nota, receber um número inteiro de 1 a 5, ter a nota alterada ou voltar a Sem avaliação.
- Notas 0, acima de 5 e fracionárias são rejeitadas. Uma leitura Lendo não aceita avaliação.
- Depois de salvar, o aplicativo mantém a seção aberta e apresenta a lista correspondente ao novo status.

## Exclusão

- A pessoa pode excluir somente sua própria leitura, esteja ela Lendo ou Lida.
- A interface identifica o livro e pede confirmação. Cancelar não envia a exclusão.
- Excluir remove a leitura e suas reações, não o livro do catálogo ou leituras de outras contas.

## Reações

- Uma conta pode curtir ou não curtir uma atividade do Feed. Sua reação não substitui a de outra conta.
- Há no máximo uma reação por conta em cada atividade. Repetir a mesma escolha remove a reação; escolher a outra troca o tipo.
- Seleção e contadores correspondem à resposta da API. Durante o envio, novos cliques ficam bloqueados.

## Envio, erros e recuperação

- O registro e a alteração bloqueiam envios repetidos enquanto salvam.
- Falhas nos modais preservam os campos e os cards e permitem tentar novamente. O modal fecha somente depois do sucesso.
- Falhas de reação ou exclusão preservam os cards e informam o erro.
- Listas têm estados de carregamento, vazio e erro. Tentar novamente recupera a lista ou a sessão sem perder a seção selecionada.
- As ações funcionam em desktop e tela pequena, sem transbordamento horizontal nos tamanhos verificados.

## Como conferir as regras

| Regra | Cenário de conferência |
|---|---|
| Conta e sessão | Cadastro, entrada, recarga, renovação, saída e acesso sem sessão. |
| Catálogo compartilhado | Duas contas registram o mesmo título/autor; livro e dados são preservados. |
| Feed e propriedade | Feed mostra ambas as contas; listas não misturam registros; alteração/exclusão alheia são recusadas. |
| Conclusão e nota | Concluir sem nota, usar 1 e 5, remover nota e rejeitar retorno, 0, 6 e 1.5. |
| Exclusão | Cancelar e confirmar; outra leitura e o catálogo permanecem. |
| Reações | Incluir, trocar e remover; seleção é independente por conta. |
| Recuperação | Erros e cliques repetidos não perdem campos/cards; lista pode ser recarregada. |

## Limites da demonstração

Não inclui amizades, eventos, edição de título/autor, exclusão global de livros, imagens reais ou persistência duradoura. O H2 em memória é recriado quando o backend é reiniciado.

## Documentação relacionada

- [Histórias de usuário](Hist%C3%B3rias-de-usu%C3%A1rio)
- [Guia da API](Guia-da-API)
- [Como executar](Como-executar)
- [Validação](Valida%C3%A7%C3%A3o)


[Página inicial](Home) · [Guia de uso](Guia-de-uso) · [Personas](Personas) · [Casos de uso](Casos-de-uso) · [Diagramas](Diagramas)
