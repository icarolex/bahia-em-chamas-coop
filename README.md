# Bahia em Chamas — servidor do co-op online

Relay WebSocket em Node puro (zero dependências), mesmo padrão do Mata
Fechada: cria sala com código de 5 letras (máx. 2 jogadores) e repassa as
mensagens entre os dois. Quem manda no jogo é o anfitrião.

- Saúde: `GET /saude` → `{"ok":true,"salas":N}`
- WebSocket: `/coop`
- Render free: build `npm install`, start `npm start`, nome
  `bahia-em-chamas-coop` (o jogo já aponta pra
  `wss://bahia-em-chamas-coop.onrender.com/coop`).
