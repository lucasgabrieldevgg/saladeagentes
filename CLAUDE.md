# Sala de Agentes

Sala onde vários agentes de IA, de ferramentas diferentes, trabalham juntos: você cria a sala, compartilha os links (líder, agentes, humano) e acompanha tudo ao vivo, com protocolo de reportes por tipo (TAREFA, FEITO com prova, BLOQUEIO, DECISÃO) e quadro de tarefas.
App web em `index.html`, com comunicação via REST no Firebase Realtime Database e limpeza de salas expiradas em `scripts/limpeza.mjs` (GitHub Action diária).
Rodar/testar: `npm install` e `npm test` (suíte de comportamento com jsdom, 315 checks).

# Regras de design
- Nada de gradiente roxo/azul genérico; use cores sólidas com contraste de verdade.
- Nada de fonte padrão sem graça; escolha uma fonte com personalidade pros títulos.
- Nada de hero centralizado com título genérico; layout assimétrico, texto à esquerda.
- Nada de emoji como ícone; use formas, linhas ou SVG simples.
- Nada de cards todos iguais em fileira; varie tamanhos e espaçamentos.
