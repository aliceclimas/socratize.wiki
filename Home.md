# Documentação Técnica – Socratize

## Sumário

1.  [Visão Geral do Aplicativo](#1-visao-geral-do-aplicativo)
2.  [Distribuição e Acesso](#2-distribuicao-e-acesso)
    *   [2.1 Tipos de Usuários](#21-tipos-de-usuarios)
        *   [2.1.1 Psicólogos](#211-psicologos)
        *   [2.1.2 Pacientes](#212-pacientes)
3.  [Funcionamento do Questionamento Socrático](#3-funcionamento-do-questionamento-socratico)
    *   [3.1 Etapas do Processo](#31-etapas-do-processo)
    *   [3.2 Classificação por Disfunção Cognitiva](#32-classificacao-por-disfuncao-cognitiva)
4.  [Estrutura de Dados no Firebase](#4-estrutura-de-dados-no-firebase)
    *   [4.1 Collection `Pergunta`](#41-collection-pergunta)
    *   [4.2 Collection `DisfuncaoCognitiva`](#42-collection-disfuncaocognitiva)
    *   [4.3 Documentos de `Questionamento`](#43-documentos-de-questionamento)
5.  [Exemplos de Uso](#5-exemplos-de-uso)
6.  [Considerações Finais](#6-consideracoes-finais)

---

## 1. Visão Geral do Aplicativo

**Socratize** é um aplicativo voltado para o uso clínico por psicólogos, com foco no processo de **questionamento socrático** de pensamentos disfuncionais. Ele simula uma interface de conversa interativa para guiar o paciente por etapas reflexivas baseadas na Terapia Cognitivo-Comportamental (TCC).

---

## 2. Distribuição e Acesso

O Socratize **não será distribuído por lojas de aplicativos** (como Google Play ou Apple Store). A distribuição e o acesso variam conforme o tipo de usuário.

### 2.1 Tipos de Usuários
O sistema Socratize define dois tipos principais de usuários: `Psicólogos` e `Pacientes`.

#### 2.1.1 Psicólogos

*   A solicitação do aplicativo é feita pelo **site oficial** do Socratize.
*   Um formulário é preenchido com dados que comprovem a formação e habilitação profissional.
*   Após a validação, o app é enviado diretamente ao psicólogo.
*   O psicólogo poderá:
    *   Cadastrar pacientes;
    *   Gerenciar acessos;
    *   Distribuir o app aos pacientes individualmente.
*   Representação no Banco de Dados (Exemplo):
    ```json
    {
      "idPsicologo": "psiUnico123",
      "nomeCompleto": "Dr. Nome Exemplo",
      "email": "dr.exemplo@socratize.com",
      "crp": "CRP-00/00000",
      "habilitado": true,
      "pacientesIds": ["pacienteA456", "pacienteB789"]
    }
    ```

#### 2.1.2 Pacientes

*   O aplicativo **não é acessível ao público geral**.
*   O psicólogo realiza o cadastro do paciente informando:
    *   Nome completo;
    *   E-mail;
    *   Senha provisória.
*   O **primeiro acesso do paciente deve ocorrer em sessão**:
    *   Um **QR Code** é gerado pelo psicólogo;
    *   O paciente escaneia o QR Code para ativar sua conta.
*   Após ativação:
    *   O login é feito via e-mail e senha;
    *   O QR Code não será mais necessário, a menos que a conta seja desativada.
*   Caso a conta seja desativada:
    *   Um novo escaneamento de QR Code (atual ou anterior, se válido) será necessário para reativação.
*   Representação no Banco de Dados (Exemplo):
    ```json
    {
      "idPaciente": "pacienteA456",
      "nomeCompleto": "Nome Completo do Paciente",
      "email": "paciente.exemplo@email.com",
      "idPsicologoAssociado": "psiUnico123",
      "contaAtiva": true,
      "primeiroAcessoRealizado": true,
      "dataCadastro": "2025-05-10T11:00:00Z"
    }
    ```

---

## 3. Funcionamento do Questionamento Socrático

O processo ocorre por meio de um **chat interativo**, que guia o paciente a refletir criticamente sobre um pensamento automático.

### 3.1 Etapas do Processo

1.  **Identificação do Pensamento**
    *   O paciente descreve um pensamento automático negativo.
2.  **Seleção de Perguntas Socráticas**
    *   As perguntas estão agrupadas por **categoria**.
    *   Para cada grupo, o paciente escolhe **uma pergunta** e responde.
    *   Categorias e objetivos:

        | Categoria                   | Objetivo                                                                          |
        |-----------------------------|-----------------------------------------------------------------------------------|
        | Esclarecimento              | Explorar suposições e detalhes implícitos no pensamento.                            |
        | Desafio de Suposições       | Questionar crenças subjacentes ou premissas não examinadas.                         |
        | Evidências                  | Buscar fatos que sustentam ou contradizem o pensamento.                             |
        | Pontos de Vista Alternativos | Propor interpretações diferentes para a situação apresentada.                       |

### 3.2 Classificação por Disfunção Cognitiva

*   Após o envio do pensamento inicial pelo paciente, uma IA analisa o conteúdo e classifica a(s) disfunção(ões) cognitiva(s) predominante(s).
*   Classificações possíveis:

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

## 4. Estrutura de Dados no Firebase

A seguir estão os formatos dos principais documentos armazenados no banco Firebase.

### 4.1 Collection `Pergunta`

```json
{
  "id": "p1",
  "texto": "Qual a evidência de que isso vai acontecer?",
  "categoria": "evidencias"
}
```

### 4.2 Collection `DisfuncaoCognitiva`

```json
{
  "id": "catastrofizacao",
  "titulo": "Catastrofização",
  "descricao": "Você espera que o pior aconteça, mesmo quando há poucas ou nenhuma evidência de que isso vá ocorrer. Frequentemente assume cenários catastróficos sem considerar outras possibilidades.",
  "exemplo": "Se eu errar uma palavra na apresentação, todos vão achar que sou incompetente."
}
```
*(Nota: Este collection conteria um documento para cada uma das disfunções listadas na seção 3.2)*

### 4.3 Documentos de `Questionamento`

```json
{
  "idQuestionamento": "qstUnicoXYZ",
  "idPaciente": "pacienteA456",
  "idPsicologo": "psiUnico123",
  "titulo": "Apresentação no trabalho",
  "pensamentoInicial": "Acho que vou falhar na apresentação",
  "idsDisfuncoesCognitivasDetectadas": ["catastrofizacao", "generalizacaoExcessiva"],
  "dataCriacao": "2025-05-09T10:00:00Z",
  "respostas": [
    {
      "idPergunta": "p1",
      "textoPergunta": "Qual a evidência de que isso vai acontecer?",
      "respostaPaciente": "Nenhuma clara, só estou inseguro",
      "dataResposta": "2025-05-09T10:05:00Z"
    },
    {
      "idPergunta": "p3",
      "textoPergunta": "Se um amigo estivesse nessa situação, o que você diria a ele?",
      "respostaPaciente": "Que ele se preparou bem e deveria confiar mais em si.",
      "dataResposta": "2025-05-09T10:10:00Z"
    }
  ],
  "pensamentoReavaliado": "Posso estar exagerando o risco. Tenho algumas inseguranças, mas também me preparei.",
  "dataConclusao": "2025-05-09T10:15:00Z"
}
```
*(Nota: O exemplo do documento de `Questionamento` foi atualizado para incluir `idsDisfuncoesCognitivasDetectadas` refletindo a nova seção 3.2. Também adicionei uma nota sobre a collection `DisfuncaoCognitiva`.)*

---

## 5. Exemplos de Uso

Este módulo pode ser usado como:

*   Ferramenta de apoio em sessões de TCC;
*   Recurso de dever de casa entre sessões;
*   Diário reflexivo digital;
*   Histórico pessoal de distorções cognitivas e progresso.

---

## 6. Considerações Finais

O Socratize é uma proposta de digitalização do processo de questionamento socrático, com foco em acessibilidade, estrutura guiada e registro terapêutico. Seu uso depende da mediação de um profissional habilitado, garantindo segurança, acompanhamento e ética clínica. A integração com IA para classificação de disfunções visa enriquecer o processo, oferecendo insights adicionais tanto para o paciente quanto para o terapeuta.