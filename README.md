# EstudaCargo

**Plataforma de estudos para concursos públicos** · Projeto full stack de [Gustavo Sales](https://github.com/GustavoSaless1)

[Experimentar o simulador](https://estudacargo.com) · [Assistir à demonstração com áudio (31 s)](./estudacargo.mp4)

Quem tem dez minutos para estudar pode escolher um concurso, resolver cinco questões e descobrir o que precisa revisar. Para quem quer ensaiar o dia da prova, o simulador também considera o tempo e os pesos das matérias.

![Quatro telas de um treino para o Banco do Brasil. Escolha do concurso, configuração do treino, questão de português e correção comentada.](./simulador.jpg)

## Da primeira questão à revisão

O aluno escolhe entre Banco do Brasil, Caixa e IBGE. Pode filtrar por matéria e dificuldade, marcar dúvidas durante o simulado e comparar a própria resposta com o gabarito comentado ao terminar. Os erros viram material para o próximo treino.

## Decisões de engenharia

| Desafio | Solução implementada |
| --- | --- |
| Uma prova pode ter questões com pesos diferentes. | O resultado separa a quantidade de acertos da pontuação ponderada e detalha o desempenho por matéria. |
| Um simulado reduzido poderia consumir toda a cota diária de treino. | O servidor controla as duas cotas separadamente. O aluno pode fazer a prova reduzida e ainda revisar os erros. |
| Cartão e Pix dão acesso ao mesmo produto por regras diferentes. | O cartão tem renovação mensal. O Pix libera 30 dias após a aprovação, sem renovação automática. |
| Uma notificação de pagamento pode atrasar ou chegar duas vezes. | O servidor consulta o provedor para reconciliar o estado do pedido e evita conceder o mesmo período de acesso duas vezes. |

## Arquitetura

- **Interface** — React, TypeScript e Tailwind CSS. O aluno acompanha o progresso e consulta as correções no celular ou no computador.
- **Aplicação** — Rotas no padrão Next.js com Vinext e Vite, executadas em Cloudflare Workers. O servidor calcula as notas e verifica as permissões de acesso.
- **Persistência** — Cloudflare D1 com Drizzle ORM para dados de estudo, tentativas e pedidos.
- **Integrações** — Firebase Authentication para login com Google ou e-mail e Mercado Pago para assinaturas, Pix e notificações de pagamento.

## Como validei

A suíte local de lançamento e pagamentos passou em 75 verificações. Entre elas estão Pix pendente sem acesso Premium, notificação duplicada, estorno seguido de resposta atrasada e isolamento do acesso entre alunos. Os testes usam dados simulados.

Este repositório reúne a apresentação e a demonstração do produto. O código-fonte é privado.
