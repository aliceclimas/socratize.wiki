## Questionamento Socrático – Funcionalidade Principal

No **Socratize**, o processo de questionamento socrático ocorre por meio de uma interface de chat, simulando uma conversa interativa com o paciente.

### Etapas do Processo

1. **Identificação do Pensamento**

   * O paciente insere uma descrição do pensamento automático que deseja questionar.
   * Esse pensamento serve como base para o restante da reflexão.

2. **Perguntas Socráticas**

   * Em seguida, são apresentadas perguntas agrupadas por tipo. Cada categoria busca conduzir o paciente a analisar o pensamento sob um ângulo específico.
   * Para cada categoria, o paciente deve selecionar **uma única pergunta**.
   * Após a seleção, o campo de resposta é desbloqueado para preenchimento.

   **Tipos de pergunta e seus objetivos:**

   | Tipo                             | Objetivo                                                                            |
   | -------------------------------- | ----------------------------------------------------------------------------------- |
   | **Esclarecimento**               | Levar o paciente a detalhar melhor o que pensa e identificar suposições implícitas. |
   | **Desafio de Suposições**        | Questionar premissas ocultas ou verdades absolutas atribuídas ao pensamento.        |
   | **Evidências**                   | Investigar os fatos concretos que apoiam ou contradizem o pensamento.               |
   | **Pontos de Vista Alternativos** | Estimular a consideração de outras interpretações possíveis para a situação.        |

3. **Finalização e Armazenamento**
   * O usuário deve inserir um título curto para identificação desse `Questionamento`.
   * O `Questionamento` só será persistido se o campo do pensamento inicial for preenchido.
   * Uma vez salvo, o histórico inclui:

     * Nome do pensamento
     * Data
     * Perguntas selecionadas e respectivas respostas
     * Pensamento Disfuncional
   * O paciente pode revisitar esse material a qualquer momento.

4. **Classificação por Disfunção Cognitiva**

   * Após o envio, uma IA analisa o pensamento e classifica a(s) disfunção(ões) cognitiva(s) predominante(s), com base no conteúdo digitado.
   * Classificações possíveis:

     | Nº | Disfunção Cognitiva             | Descrição                                       |
     | -- | ------------------------------- | ----------------------------------------------- |
     | 1  | **Personalização**              | Responsabilizar-se por eventos fora de controle |
     | 2  | **Filtro Mental**               | Focar apenas no negativo, ignorando o positivo  |
     | 3  | **Generalização Excessiva**     | Conclusões amplas a partir de eventos isolados  |
     | 4  | **Catastrofização**             | Suposição de cenários extremos ou desastrosos   |
     | 5  | **Pensamento Dicotômico**       | Ver tudo como "8 ou 80", sem nuances            |
     | 6  | **Leitura da Mente**            | Presumir o que outros pensam sem evidências     |
     | 7  | **Raciocínio Emocional**        | Considerar emoções como fatos objetivos         |
     | 8  | **Desqualificação do Positivo** | Minimizar realizações e feedbacks positivos     |
     | 9  | **Uso de "Deveria"**            | Expectativas rígidas sobre si ou o mundo        |

---
