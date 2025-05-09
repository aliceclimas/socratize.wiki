<html><head></head><body>
<h2>Questionamento Socrático – Funcionalidade Principal</h2>
<p>No <strong>Socratize</strong>, o processo de questionamento socrático ocorre por meio de uma interface de chat, simulando uma conversa interativa com o paciente.</p>
<h3>Etapas do Processo</h3>
<ol>
<li>
<p><strong>Identificação do Pensamento</strong></p>
<ul>
<li>
<p>O paciente é solicitado a descrever o pensamento automático que deseja questionar.</p>
</li>
<li>
<p>O texto inserido deve ser uma formulação breve e clara desse pensamento.</p>
</li>
<li>
<p>Esse pensamento serve como base para o restante da reflexão.</p>
</li>
<li>
<p><strong>Perguntas Socráticas</strong></p>
<ul>
<li>
<p>Após a identificação do pensamento, são exibidas perguntas organizadas por categoria.</p>
</li>
<li>
<p>Para cada categoria, o paciente deve <strong>escolher uma única pergunta</strong> entre as opções apresentadas.</p>
</li>
<li>
<p>Ao selecionar, o campo de texto é desbloqueado para que o paciente escreva sua resposta.</p>
</li>
</ul>
<p>As categorias de perguntas são:</p>
<ul>
<li>
<p><strong>Esclarecimento</strong></p>
</li>
<li>
<p><strong>Desafio de Suposições</strong></p>
</li>
<li>
<p><strong>Evidências</strong></p>
</li>
<li>
<p><strong>Pontos de Vista Alternativos</strong></p>
</li>
</ul>
</li>
<li>
<p><strong>Finalização e Armazenamento</strong></p>
<ul>
<li>
<p>O questionamento só é salvo se o campo do pensamento inicial <strong>não estiver em branco</strong>.</p>
</li>
<li>
<p>Se salvo, o processo completo (perguntas e respostas) é registrado no banco de dados.</p>
</li>
<li>
<p>O histórico inclui:</p>
<ul>
<li>
<p>Nome (título do pensamento)</p>
</li>
<li>
<p>Data da reflexão</p>
</li>
<li>
<p>Perguntas e respostas fornecidas</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Classificação por Disfunção Cognitiva</strong></p>
<ul>
<li>
<p>Após o envio, uma IA classifica o pensamento segundo as disfunções cognitivas predominantes.</p>
</li>
<li>
<p>A classificação não é visível ao paciente neste momento (exceto se for explicitamente implementado).</p>
</li>
<li>
<p>As categorias são:</p>

Nº | Disfunção Cognitiva | Descrição
-- | -- | --
1 | Personalização | Responsabilizar-se por eventos fora do próprio controle
2 | Filtro Mental | Foco exclusivo nos aspectos negativos
3 | Generalização Excessiva | Conclusões amplas baseadas em eventos isolados
4 | Catastrofização | Exagero das consequências negativas
5 | Pensamento Dicotômico | Visão polarizada (tudo ou nada)
6 | Leitura da Mente | Suposições sobre o pensamento dos outros sem evidências
7 | Raciocínio Emocional | Validação da realidade com base na emoção
8 | Desqualificação do Positivo | Minimização de conquistas ou elogios
9 | Uso de "Deveria" | Rígidas regras internas que geram frustração


</li>
</ul>
</li>
</ol>
