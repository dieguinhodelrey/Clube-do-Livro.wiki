# Usar o Uni4Read

Este guia acompanha a interface da entrega. Para iniciar backend e frontend, consulte [Como executar](Como-executar).

## Criar conta ou entrar

Na tela de entrada, escolha **Criar conta**. Preencha nome, e-mail, senha com pelo menos oito caracteres e confirmação da senha. Clique em **Criar conta**; se o cadastro for aceito, o Feed abre com a sessão iniciada.

Se já tem conta, informe e-mail e senha e clique em **Entrar**. As contas de demonstração e a senha estão no guia de execução. Uma mensagem abaixo dos campos informa erros de cadastro ou entrada.

Ao recarregar uma página, o aplicativo tenta restaurar a sessão. Quando ela não é mais válida, volta para a entrada. Falhas de comunicação permitem tentar novamente, sem fingir que você saiu.

## Encontrar as leituras

- **Feed:** atividades de todas as contas, inclusive a sua.
- **Lendo:** somente suas leituras em andamento.
- **Lidos:** somente suas leituras concluídas.

No celular, a navegação e o botão de adicionar aparecem em formato compacto. Os cards mostram pessoa, título, autor, status, avaliação quando houver e reações. Não há data nem imagens reais das capas nesta entrega.

## Adicionar uma leitura

1. Escolha **Adicionar livro** — o botão **+** na versão compacta.
2. Preencha **Título do livro** e **Autor**.
3. Escolha o status **Lendo** ou **Lido**.
4. Clique em **Adicionar** e aguarde.

O livro é compartilhado no catálogo, mas a leitura pertence à sua conta. Se título e autor correspondem a um livro já registrado, o sistema o reutiliza automaticamente. Não há seletor de catálogo. Você continua na seção em que estava; uma leitura Lido não aparece em Lendo, por exemplo.

**Cancelar** fecha sem registrar. Durante o envio, os controles ficam bloqueados para evitar repetição. Se houver erro, os campos permanecem preenchidos para corrigir ou tentar novamente.

## Concluir e avaliar

1. Em um card seu, abra **Ações** pelo botão de três pontos.
2. Escolha **Alterar status**.
3. Para concluir, selecione **Lido**. Se quiser, escolha de uma a cinco estrelas.
4. Clique em **Salvar**.

A nota é opcional e só está disponível em Lido. Para mudar uma nota, abra o mesmo formulário e escolha outra quantidade de estrelas. Para removê-la, escolha **Sem avaliação** e **Salvar**. Registrar diretamente como Lido começa sem nota.

Depois de salvar uma leitura como Lido, não é possível voltar para Lendo. **Cancelar** descarta escolhas ainda não salvas. Você não pode alterar leituras de outras contas.

## Reagir

Use **Curtir** ou **Não curtir** em uma atividade. Clicar novamente na mesma escolha remove sua reação; clicar na outra troca a escolha. Os contadores são atualizados depois da resposta. Enquanto o pedido está em andamento, aguarde; se falhar, a reação anterior é preservada e aparece uma mensagem.

## Excluir uma leitura

Em um card seu, abra **Ações → Excluir leitura**. Leia a confirmação: **Cancelar** mantém a leitura; confirmar remove somente a sua leitura e suas reações. O livro do catálogo e as leituras de outras pessoas continuam existindo.

## Sair e demonstrar

O botão de perfil na navegação, identificado como **Sair da conta**, encerra a sessão e leva à entrada. No celular ele aparece como ícone.

Para uma demonstração, use duas contas: registre o mesmo título/autor em ambas, compare Lendo/Lidos com o Feed e exclua a leitura de apenas uma delas.

**Os dados são temporários:** o H2 fica em memória. Reiniciar o backend apaga contas criadas, catálogo, leituras, reações e sessões; as contas de demonstração são recriadas. Não use esta entrega como arquivo permanente de suas leituras.

- [Escopo da entrega](Escopo-da-entrega)
- [Requisitos e regras](Requisitos-e-regras)
- [Validação](Validação)
