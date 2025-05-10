## Sumário

- [Distribuição e Autenticação](#distribuição-do-aplicativo-–-socratize)
- [Como funciona](#como-funciona)
- [Exemplos](#exemplos)
- [Conclusão](#conclusão)

## Distribuição do Aplicativo – Socratize

O aplicativo **Socratize** **não** será distribuído por lojas como Google Play ou Apple Store. O método de aquisição depende do tipo de usuário: **Psicólogo** ou **Paciente**.

### Psicólogos

* O acesso ao aplicativo é solicitado via site oficial do Socratize.
* O psicólogo deve preencher um formulário com dados que comprovem sua formação e habilitação profissional.
* Após a validação dos dados, o aplicativo é fornecido diretamente ao psicólogo.
* Com o app em mãos, o psicólogo pode:

  * Cadastrar pacientes.
  * Gerenciar o acesso dos pacientes.
  * Distribuir o aplicativo aos pacientes.

### Pacientes

* O aplicativo **não está disponível para download público**.
* O psicólogo é responsável por registrar o paciente dentro do Socratize, informando:

  * Nome completo
  * E-mail
  * Senha provisória
* O **primeiro acesso do paciente deve ocorrer durante uma sessão** (presencial ou remota).

  * Neste momento, o psicólogo gera um **QR Code** no aplicativo.
  * O paciente escaneia o QR Code para ativar a conta.
* Após a ativação:

  * O paciente pode acessar normalmente com e-mail e senha.
  * O QR Code não será mais necessário.
* Se a conta for desativada:

  * Será necessário escanear novamente o QR Code (novo ou o anterior, se ainda válido) para reativação.

## Questionamento Socrático – Funcionalidade Principal

No **Socratize**, o processo de questionamento socrático ocorre por meio de uma interface de chat, simulando uma conversa interativa com o paciente.

### Etapas do Processo

1. **Identificação do Pensamento**

   * O paciente insere uma descrição do pensamento automático que deseja questionar.
   * Esse pensamento serve como base para o restante da reflexão.

2. **Perguntas Socráticas**

   * Em seguida, são apresentadas perguntas agrupadas por tipo. Cada categoria busca conduzir o paciente a analisar o pensamento sob um ângulo específico.
   * Para cada categoria, o paciente deve selecionar **uma única `Pergunta`**.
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
     * Disfunção Cognitiva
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

# Representação do `Questionamento` no Banco de Dados **Firebase**
No banco de dados, perguntas são uma collection de nome `Pergunta` com a seguinte estrutura:

```dart
{
  "id": "p1",
  "texto": "Qual a evidência de que isso vai acontecer?",
  "categoria": "esclarecimento",
}
```

A Disfunção Cognitiva é armazenada com nome `DisfuncaoCognitiva` com a estrutura:

```dart
{
  "id": "catastrofizacao",
  "titulo": "Catastrofização",
  "descricao": "Você espera que o pior aconteça, mesmo quando há poucas ou nenhuma evidência de que isso vá ocorrer. Frequentemente assume cenários catastróficos sem considerar outras possibilidades.",
  "exemplo": "Se eu errar uma palavra na apresentação, todos vão achar que sou incompetente.",
}

```


```dart
{
  "idPaciente": "abc123",
  "titulo": "Apresentação no trabalho",
  "pensamento": "Acho que vou falhar na apresentação",
  "pensamentoDisfuncionalId": "catastrofização",
  "data": "2025-05-09T10:00:00Z",
  "respostas": [
    {
      "perguntaId": "p1",
      "resposta": "Nenhuma clara, só estou inseguro"
    },
    {
      "perguntaId": "p3",
      "resposta": "Que ele se preparou bem"
    }
  ]
}


```

---
