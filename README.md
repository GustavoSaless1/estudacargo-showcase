<p align="center">
  <img src="./imagens/marca.png" width="72" alt="">
</p>
<h1 align="center">EstudaCargo</h1>
<p align="center">
  <strong>Simulados e revisão para concursos públicos</strong><br>
  Banco do Brasil &nbsp;·&nbsp; Caixa &nbsp;·&nbsp; IBGE
</p>
<p align="center">
  <a href="https://estudacargo.com/"><strong>Experimentar grátis ↗</strong></a> &nbsp; · &nbsp;
  <a href="./estudacargo.mp4">Ver demonstração (31 s)</a> &nbsp; · &nbsp;
  <a href="#engenharia">Arquitetura e tecnologias</a>
</p>

[![Página inicial do EstudaCargo no computador, com exercício de porcentagem e seleção de concurso](./imagens/inicio-pc.png)](https://estudacargo.com/)

## Da questão à revisão

Desenvolvi o EstudaCargo para que o aluno consiga estudar em uma pausa de dez minutos e também ensaiar uma prova completa. Nos dois casos, o treino termina com uma resposta para a pergunta **“O que preciso revisar agora?”**

### 01 &nbsp; Resolver no próprio ritmo

O aluno escolhe matéria, dificuldade e quantidade de questões. Durante a prova, pode marcar uma questão para revisar e voltar a ela pelo painel de progresso.

![Treino de Língua Portuguesa no computador com uma resposta selecionada e navegação entre questões](./imagens/resposta.png)

### 02 &nbsp; Entender a resposta

Nesta questão, o aluno precisa identificar a ideia central de um texto. A correção explica por que a rapidez do atendimento digital e a orientação presencial podem coexistir. Um atalho leva direto à revisão do assunto.

![Correção da mesma questão de português, com a resposta destacada e a resolução comentada](./imagens/comentada.png)

<details>
<summary><strong>Ver o guia de estudos por matéria</strong></summary>

O guia organiza os assuntos por concurso e conecta cada tópico a um treino.

![Guia de estudos do Banco do Brasil aberto em Língua Portuguesa](./imagens/estudos.png)

</details>

<details>
<summary><strong>Ver os planos e a escolha entre cartão e Pix</strong></summary>

O cartão permite renovação mensal. O Pix oferece 30 dias de acesso com pagamento único.

![Página de planos no computador com os benefícios e as formas de pagamento](./imagens/planos.png)

</details>

## Engenharia

| Camada | Tecnologias | Responsabilidade |
| :--- | :--- | :--- |
| Interface | React · TypeScript · Tailwind CSS | Simulador, revisão e acompanhamento de progresso |
| Servidor | Vinext · Vite · Cloudflare Workers | Rotas no padrão Next.js, pontuação e controle de acesso |
| Dados | Cloudflare D1 · Drizzle ORM | Registro de tentativas, respostas e pedidos |
| Identidade | Firebase Authentication | Login com Google ou e-mail |
| Pagamentos | Mercado Pago | Assinatura, Pix e notificações de pagamento |

### Três decisões de implementação

**Como comparar provas com pesos diferentes?** O resultado mostra a quantidade de acertos e a pontuação ponderada separadamente. Assim, o aluno identifica quais matérias mais afetaram a nota.

**Como permitir revisão depois da prova gratuita?** Separei a cota da prova reduzida do limite de treinos e revisões. Concluir o simulado preserva as questões disponíveis para estudar os erros no mesmo dia.

**O que acontece se uma notificação de pagamento chegar duas vezes?** O servidor confere o pedido com o Mercado Pago antes de conceder acesso. Uma aprovação repetida não soma um segundo período de Premium.

> **75 verificações locais aprovadas** na suíte de lançamento e pagamentos, com dados simulados. Os cenários incluem notificações duplicadas, Pix pendente, estorno seguido de resposta atrasada e isolamento do acesso entre alunos.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/GustavoSaless1"><strong>Gustavo Sales</strong></a> &nbsp;·&nbsp;
  <a href="https://estudacargo.com/">estudacargo.com</a><br>
  <sub>Portfólio público · Código-fonte privado</sub>
</p>
