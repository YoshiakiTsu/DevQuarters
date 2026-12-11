# DevQuarters
O DevQuarters é um painel local para coordenar Codex, Claude Code e Antigravity em um escritório animado em pixel art. Envie tarefas, atribua funções e acompanhe os agentes planejando, programando e revisando mudanças no seu projeto. Disponível para macOS e Windows.

# DevQuarters

O **DevQuarters** é um painel local para coordenar Codex, Claude Code e Antigravity, as ferramentas de linha de comando da OpenAI, Anthropic e Google. A interface é um escritório animado em pixel art, onde você acompanha cada agente desde a reunião de planejamento até a implementação e a revisão.

A ideia é reunir em uma única tela o que normalmente fica espalhado entre vários terminais. Você escolhe a pasta do projeto, define a função de cada agente, envia uma tarefa e acompanha o que a equipe decidiu, o que está executando e quais pontos ficaram pendentes.

## O que você pode fazer

- **Conectar as CLIs pelo Quick Connect.** O painel detecta as ferramentas instaladas e ajuda a iniciar a configuração ou o login.
- **Montar sua equipe.** Atribua funções como orquestrador, dev júnior, dev sênior, front-end ou back-end. Escolha o modelo de cada CLI e desative os agentes que não precisar usar.
- **Executar tarefas de formas diferentes.** Use um agente individualmente, rode análises independentes em paralelo ou organize a equipe em rodadas de planejamento e implementação.
- **Acompanhar o trabalho no escritório.** Os personagens caminham até a sala de reunião para planejar e voltam às mesas para trabalhar. As atas, os balões e a área de atividade mostram as contribuições e os repasses entre os agentes.
- **Conversar com o orquestrador.** Quando estiver livre, ele pode responder perguntas sobre o que já foi feito e o que está pendente, mesmo enquanto outro agente executa uma etapa.

## Como funciona

1. **Selecione o projeto.** Use **Carregar pasta** para escolher o diretório em que os agentes vão trabalhar.
2. **Configure a equipe.** Escolha os agentes, os modelos e as funções. Se deixar o campo de modelo vazio, a Central usa o padrão da CLI.
3. **Envie a tarefa.** No fluxo em equipe, os agentes passam pela reunião, registram suas contribuições e seguem para a implementação. Cada etapa pode receber a ata e as respostas anteriores.
4. **Acompanhe e revise.** Consulte as respostas, as atas e os logs no painel. Em uma execução com várias rodadas, os resultados da anterior podem orientar a próxima.

Por exemplo, você pode pedir **“Crie uma tela de configurações e valide o layout em largura de celular”**. O orquestrador define o plano e os critérios de aceitação, o agente de front-end implementa e o dev sênior revisa o resultado.

## Como abrir

Você precisa do **Python 3.10 ou superior** e de pelo menos uma das CLIs compatíveis, instalada e autenticada.

| Sistema | Como iniciar |
| --- | --- |
| **macOS** | Extraia o pacote e abra o aplicativo da Central de Agentes. |
| **Windows** | Extraia o ZIP inteiro e dê dois cliques em `Abrir.cmd`. |

O painel abre no navegador. Mantenha o terminal aberto enquanto estiver usando o programa e clique em **Quick Connect** para conferir a conexão com as CLIs.

## Arquivos e permissões

Você escolhe a pasta de trabalho e autoriza a escrita quando quiser que os agentes criem ou alterem arquivos. Para uma primeira rodada de planejamento ou revisão, deixe a edição desativada. Depois, habilite-a para aplicar o plano.

O **Acesso total** é opcional e vem desativado. Quando ligado para Codex ou Antigravity, as etapas de edição desses agentes podem rodar com os privilégios da sua conta, fora das restrições do sandbox.

## Tecnologias

O servidor local foi escrito em **Python**, e a interface usa **HTML, CSS, JavaScript e Canvas**. O DevQuarters coordena as CLIs e exibe o andamento das tarefas. A autenticação, a disponibilidade dos modelos e o processamento das solicitações seguem a configuração de cada provedor.
