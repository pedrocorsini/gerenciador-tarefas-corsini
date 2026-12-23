# Gerenciador de tarefas — Angular pt. 1

Aplicação de gerenciamento de tarefas desenvolvida na semana 05 da capacitação Angular. O projeto demonstra a criação de uma interface com componentes standalone, comunicação entre componentes e persistência de dados no navegador.

## Funcionalidades

- Cadastrar, editar, concluir e remover tarefas.
- Organizar tarefas nas colunas **Pendentes**, **Em andamento** e **Concluídas**.
- Filtrar tarefas por status e prioridade.
- Abrir uma página de detalhes para cada tarefa.
- Salvar as tarefas no `localStorage`, mantendo os dados após recarregar a página.
- Usar layout responsivo com Tailwind CSS v4.

Cada tarefa tem título obrigatório, descrição opcional, status, prioridade e prazo opcional. O card também apresenta a data de criação.

## Como executar

É necessário ter Node.js e npm instalados. A partir da raiz do repositório:

```bash
cd semana-05-angular/gerenciador-tarefas-v1
npm ci
npm start
```

Abra [`http://localhost:4200/`](http://localhost:4200/). O servidor de desenvolvimento atualiza a aplicação quando os arquivos são alterados.

## Rotas

| Rota | Conteúdo |
| --- | --- |
| `/tarefas` | Quadro de tarefas, filtros e formulário de cadastro/edição. |
| `/tarefas/:id` | Detalhes da tarefa selecionada. |

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Angular | Componentes standalone, signals, rotas e comunicação com `@Input`/`@Output`. |
| TypeScript | Tipagem dos modelos, serviços e componentes. |
| Tailwind CSS v4 | Estilos, layout responsivo e tokens visuais. |
| Angular Router | Navegação entre quadro e detalhes. |
| `localStorage` | Persistência das tarefas no navegador. |
| Vitest | Testes unitários. |

## Build e testes

Na pasta `semana-05-angular/gerenciador-tarefas-v1/`, execute:

```bash
npm run build
npm test
```

O build de produção é gerado em `dist/`.
