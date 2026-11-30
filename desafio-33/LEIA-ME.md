# Protocolo 33 — app do desafio de 33 dias

App web instalável (PWA): abre no navegador, instala na tela do celular e funciona offline. Sem build.

## Arquivos
- `index.html` — o app inteiro. O **conteúdo** (marca, fases, hábitos e os 33 dias) fica no topo do `<script>`, no bloco `CONTEÚDO DO DESAFIO`.
- `manifest.webmanifest`, `icon.svg`, `sw.js` — instalação e modo offline.

## Testar
- Normal: abra `index.html` por um servidor (ex.: `python3 -m http.server`).
- Modo teste: `index.html?dev=1` libera os níveis sem esperar a meia-noite.

## Regras do jogo
- 1 nível por dia; o próximo libera à meia-noite após concluir.
- Concluir exige a missão + pelo menos 3 hábitos. 3 estrelas = todos os hábitos + reflexão.
- Cada dia perdido custa 1 vida (3 no total). Zerou = recomeça do Dia 1. Chefes (dias 11, 22, 33) devolvem 1 vida.
- XP, patentes (Recruta → Lenda), sequência e 12 conquistas.

## Publicar e vender
Hospede a pasta (Netlify, Vercel, GitHub Pages) e entregue o link como produto na Hotmart/Kiwify.
O progresso fica salvo no aparelho do aluno (localStorage).
