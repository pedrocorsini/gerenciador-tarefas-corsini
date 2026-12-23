# Gerenciador de tarefas — Angular pt. 1 e pt. 2

Repositório com duas versões de um gerenciador de tarefas desenvolvido durante a capacitação de Angular. A primeira versão usa `localStorage`; a segunda evolui a aplicação para consumir uma API REST local com JSON Server.

## Versões

| Etapa | Projeto | Persistência | Destaques |
| --- | --- | --- | --- |
| Angular pt. 1 (semana 05) | [`semana-05-angular/gerenciador-tarefas-v1`](semana-05-angular/gerenciador-tarefas-v1/) | `localStorage` | CRUD de tarefas, quadro por status, filtros de status e prioridade e página de detalhes. |
| Angular pt. 2 (semana 06) | [`semana-06-angular/gerenciador-tarefas-v2`](semana-06-angular/gerenciador-tarefas-v2/) | API local com JSON Server | CRUD via HTTP, visão de prazos, formulário reativo, tema claro/escuro, rotas lazy, guard e interceptor. |

## Funcionalidades

Nas duas versões, as tarefas podem ser cadastradas, editadas, avançadas entre os status Pendente, Em andamento e Concluída e removidas. Cada tarefa tem título, descrição opcional, prioridade e prazo opcional. O quadro oferece filtros por status e prioridade, e cada tarefa tem uma página de detalhes.

A pt. 2 acrescenta estatísticas de tarefas, agrupamento de tarefas abertas por prazo (atrasadas, hoje, próximos sete dias, mais adiante e sem prazo) e uma tela de acesso local para demonstração. Essa tela não implementa autenticação por senha.

## Como executar

É necessário ter Node.js e npm instalados. Os projetos são independentes; execute os comandos na pasta da versão que deseja iniciar.

### Angular pt. 1

```bash
cd semana-05-angular/gerenciador-tarefas-v1
npm ci
npm start
```

Abra [`http://localhost:4200/`](http://localhost:4200/). As tarefas ficam salvas no armazenamento local do navegador.

### Angular pt. 2

Instale as dependências do projeto e inicie a API local:

```bash
cd semana-06-angular/gerenciador-tarefas-v2
npm ci
npx json-server --watch db.json --port 3333
```

Em outro terminal, na mesma pasta, inicie o Angular:

```bash
npm start
```

A aplicação fica em [`http://localhost:4200/`](http://localhost:4200/) e a API de tarefas em [`http://localhost:3333/tasks`](http://localhost:3333/tasks). O JSON Server grava as alterações em `db.json`.

## Tecnologias

- Angular e TypeScript, com componentes standalone e Angular Router.
- Signals para estado da interface; na pt. 2, HttpClient e RxJS para acessar a API.
- Tailwind CSS v4 para estilos e layout responsivo.
- `localStorage` na pt. 1; JSON Server na pt. 2.

Ambos os projetos incluem scripts de desenvolvimento e build pelo Angular CLI. Para gerar o build de uma versão, entre na pasta correspondente e execute `npm run build`.
