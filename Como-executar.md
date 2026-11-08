# Como executar o Uni4Read

Use as pastas da versão da entrega: API na branch `backend` e interface na branch `frontend`. O frontend é HTML, CSS e JavaScript estático, sem etapa de build.

## Preparar o ambiente

- Java 17 ou superior para o backend. Confirme com `java -version`; uma opção de instalação é o [Adoptium](https://adoptium.net/temurin/releases/?version=17).
- Um servidor HTTP local para o frontend, como a extensão Live Server do VS Code. Não abra as páginas por `file://`.
- Node.js 20 ou superior para executar os testes do frontend; ele não é necessário para usar o aplicativo no navegador.

## Iniciar o backend

No PowerShell, dentro da pasta do backend:

```powershell
.\mvnw.cmd spring-boot:run
```

No macOS ou Linux, com Java instalado:

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

O Maven Wrapper resolve as dependências. A API atende em `http://localhost:8080/api`.

## Iniciar o frontend

Abra a pasta do frontend no VS Code e sirva `index.html` com Live Server, na porta **5500**. Acesse `http://localhost:5500` ou `http://127.0.0.1:5500`. A interface chama a API na porta **8080**, usando o mesmo hostname da página.

Não misture localhost e 127.0.0.1 na mesma sessão: os cookies pertencem ao hostname usado para entrar. Para acesso direto, as páginas são `feed.html`, `lendo.html` e `lidos.html`; sem sessão, elas levam ao login.

## CORS e cookies

`FRONTEND_ORIGINS` contém as origens permitidas, separadas por vírgula, com protocolo e porta e sem caminho. O padrão é:

```text
http://localhost:5500,http://127.0.0.1:5500
```

Para defini-lo explicitamente, faça isso no mesmo terminal antes de iniciar a API:

```powershell
$env:FRONTEND_ORIGINS = "http://localhost:5500,http://127.0.0.1:5500"
.\mvnw.cmd spring-boot:run
```

A configuração permite GET, POST, PATCH, DELETE e OPTIONS, com Authorization e Content-Type, e aceita credenciais nas duas origens. Não use `*`. Outras origens, métodos e cabeçalhos não recebem permissão CORS. CORS é uma regra do navegador, não substitui a autenticação das operações.

O refresh usa cookie HttpOnly, SameSite=Lax e HTTP local nesta demonstração. Falhas temporárias podem ser repetidas por Tentar novamente; uma sessão inválida leva ao login. Para ambientes fora da demonstração, não use o segredo JWT padrão: configure `JWT_SECRET` com pelo menos 32 bytes e não o versione.

## Contas de demonstração e dados

As contas `alice@example.com` e `bruno@example.com` usam a senha `password`, somente para demonstração. O catálogo começa vazio. O **H2 é em memória**: encerrar ou reiniciar a API perde contas criadas, livros, leituras e reações e restaura os dados iniciais. Não é persistência para uso duradouro.

## Executar os testes

Na pasta do backend:

```powershell
.\mvnw.cmd test
```

Na pasta do frontend:

```powershell
node --test .\tests\auth.test.js
node --check .\auth.js
node --check .\script.js
```

Não é necessário deixar o backend de demonstração aberto para os testes automatizados. Os testes CORS verificam as duas origens padrão na porta 5500. O resultado dos cenários está em [Validação](Valida%C3%A7%C3%A3o).
