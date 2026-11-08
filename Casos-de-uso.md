# Casos de uso do Uni4Read

O diagrama mostra as ações disponíveis na entrega. Visitante é quem ainda não entrou; leitor autenticado é quem iniciou uma sessão. As linhas são associações com as ações, não uma ordem de execução.

```mermaid
flowchart LR
  V["«actor»<br/>Visitante"]
  L["«actor»<br/>Leitor autenticado"]
  subgraph Sistema["Uni4Read — MVP"]
    C([Criar conta])
    E([Entrar])
    B([Consultar catálogo pela API])
    F([Consultar Feed coletivo])
    P([Consultar próprias listas Lendo e Lidos])
    R([Registrar uma leitura])
    T([Concluir a própria leitura])
    A([Avaliar ou remover avaliação da própria leitura])
    X([Excluir a própria leitura])
    G([Reagir a uma atividade])
    S([Sair])
  end
  V --- C
  V --- E
  V --- B
  L --- B
  L --- F
  L --- P
  L --- R
  L --- T
  L --- A
  L --- X
  L --- G
  L --- S
```

## Como ler

- Criar conta já inicia a sessão. Entrar autentica uma conta existente.
- O Feed é coletivo; Lendo e Lidos mostram somente leituras da conta atual.
- Registrar pede título, autor e status. O sistema reutiliza o livro compartilhado quando título e autor correspondem e cria uma leitura própria. Não há seletor nem tela de catálogo; a consulta pública é pela API.
- Uma leitura Lendo pode ser concluída como Lido. Depois de salvar, não volta para Lendo.
- A avaliação é opcional, de 1 a 5 estrelas, somente em Lido. Pode ser alterada ou removida.
- Excluir pede confirmação e remove a própria leitura, não o livro nem leituras de outras pessoas.
- Cada conta pode gostar ou não gostar de uma atividade. Repetir a escolha remove a reação; escolher a outra troca a reação.

A restauração da sessão é um mecanismo técnico, não uma nova ação do usuário. O diagrama não inclui amizades, eventos, edição de perfil nem edição ou exclusão global de livros.

## Fonte editável e referências

A fonte Mermaid está no bloco do diagrama e pode ser consultada pelo modo de código ou pelo editor desta página. Os atores são identificados por «actor» e os casos por formas ovais; não são usados include/extend sem uma relação necessária.

A [referência original](https://github.com/user-attachments/assets/56abbc4d-72b7-463e-85fc-fed79a063fb4) modelava Uni4Life, com perfil, postagens e eventos. Ela não representa o escopo atual.

- [Escopo da entrega](Escopo-da-entrega)
- [Requisitos e regras](Requisitos-e-regras)
- [Histórias de usuário](Histórias-de-usuário)
- [Guia da API](Guia-da-API)
