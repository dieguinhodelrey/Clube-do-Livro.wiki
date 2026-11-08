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

A validação de listas pessoais, leituras, reações e demais fluxos será registrada após executar cada tarefa.
