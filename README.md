# NutriPlan Web

Site do **NutriPlan** (ASP.NET Core Razor Pages, .NET 10): telas, banco SQLite e consulta à API Open Food Facts.
As regras de negócio ficam no repositório **nutriplan-backend**, incluído aqui como submódulo na pasta `backend/`.

Trabalho A3 – Garantia da Qualidade de Software (GQS) · Prof. Daniel Henrique Matos de Paiva.
**ODS 3 – Saúde e Bem-Estar** (secundária: ODS 2 – Fome Zero).

## Equipe

| Nome | RA |
|------|----|
| Arthur Felipe Pereira dos Santos | 325131390 |
| Matheus Moreira Lopes | 325128108 |
| Gabriel Ribeiro de Oliveira | 325127609 |
| Claudio Camilo Junior | 325131687 |
| Luiz Felipe Chaves Vaz | 326215812 |
| Claudio Camilo | 325131832 |

Os nomes e RAs exibidos no site ficam em `src/NutriPlan.Web/appsettings.json` (seção `Team`).

## Como baixar

O backend vem como submódulo, então clone com `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/arthurfpsantos/nutriplan-web
```

Se já clonou sem isso: `git submodule update --init --recursive`.
Para trazer uma versão nova do backend: `git submodule update --remote backend` e faça commit da mudança.

## Como rodar

Requisito: [.NET SDK 10](https://dotnet.microsoft.com/download).

```bash
dotnet run --project src/NutriPlan.Web
```

Abra http://localhost:5000 (ou a porta exibida no terminal). O banco SQLite é criado sozinho em
`src/NutriPlan.Web/App_Data/nutriplan.db`.

## Testes

```bash
dotnet test
```

## Estrutura

```
nutriplan-web/
├── backend/                       # submódulo -> nutriplan-backend (regras de negócio)
├── src/NutriPlan.Web/
│   ├── Pages/                     # telas Razor (.cshtml) e seus PageModels (.cshtml.cs)
│   ├── wwwroot/css/site.css       # estilos
│   ├── Data/                      # SQLite: perfis e alimentos
│   ├── Services/                  # cliente Open Food Facts e progresso semanal
│   └── Program.cs                 # configuração do site
├── tests/NutriPlan.Web.Tests/     # xUnit (páginas, UiText, banco e serviços)
├── Dockerfile                     # deploy no Render
└── .github/workflows/ci.yml       # restore, dotnet format, build e testes
```

> Ferramenta educacional. Não substitui a orientação de um nutricionista ou médico.
