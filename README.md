# chess.com
chess play against chat chpt
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Play Chess</title>
<style>
  :root { color-scheme: dark; --light:#f0d9b5; --dark:#b58863; --panel:#202632; --accent:#8fc7ff; }
  * { box-sizing:border-box }
  body { margin:0; min-height:100vh; padding:22px; background:#111722; color:#f4f6fb; font:16px system-ui, sans-serif; display:grid; place-items:center; }
  main { width:min(100%,760px); display:grid; gap:16px; }
  h1 { margin:0; font-size:26px }
  .sub { margin:0; color:#b9c3d3 }
  .game { display:grid; grid-template-columns:minmax(0, min( min(72vw, 560px), 1fr)) minmax(190px, 1fr); gap:16px; align-items:start; }
  #board { display:grid; grid-template-columns:repeat(8,1fr); width:100%; aspect-ratio:1; border:5px solid #394454; border-radius:8px; overflow:hidden; }
  .sq { border:0; padding:0; display:grid; place-items:center; position:relative; font-size:clamp(25px,6.2vw,52px); cursor:pointer; color:#151922; }
  .light { background:var(--light) } .dark { background:var(--dark) }
  .sq.selected { outline:4px solid #4b9ce8; outline-offset:-4px; }
  .sq.target:after { content:""; width:22%; height:22%; border-radius:50%; background:#1b2737a8; position:absolute; }
  .sq.capture:after { width:80%; height:80%; background:transparent; border:5px solid #1b2737a8; }
  .piece { line-height:1; filter:drop-shadow(0 1px 1px #0005); }
  aside { background:var(--panel); padding:15px; border-radius:10px; display:grid; gap:12px; }
  #status { font-weight:700; color:var(--accent); min-height:24px; }
  button, input { font:inherit; border-radius:7px; border:1px solid #465267; padding:10px; background:#2b3545; color:#fff; }
  button { cursor:pointer } button:hover { background:#39485e }
  .actions { display:flex; flex-wrap:wrap; gap:8px }
  #moves { max-height:250px; overflow:auto; white-space:pre-wrap; color:#d5dbea; font-size:14px; }
  .hint { color:#b9c3d3; font-size:13px; line-height:1.45 }
  .opponent { display:grid; gap:7px }
  .opponent label { font-size:13px; color:#c7d0df }
  .opponent input { width:100%; text-transform:lowercase; }
  @media(max-width:650px) { body{padding:12px} .game{grid-template-columns:1fr} aside{grid-row:2} }
</style>
</head>
<body>
<main>
  <div>
    <h1>♟ Play Chess</h1>
    <p class="sub">A simple chessboard for our game.</p>
  </div>
  <section class="game">
    <div id="board" aria-label="Chess board"></div>
    <aside>
      <div id="status">Loading chess…</div>
      <div class="actions">
        <button id="reset">New game</button>
        <button id="undo">Undo move</button>
        <button id="flip">Flip board</button>
      </div>
      <div class="opponent">
        <label for="reply">Enter my move from chat (example: e7e5)</label>
        <input id="reply" placeholder="e7e5" maxlength="5">
        <button id="playReply">Play my move</button>
      </div>
      <div>
        <strong>Moves</strong>
        <div id="moves">No moves yet.</div>
      </div>
      <p class="hint">Tap one of your pieces, then tap a highlighted square. To play against me, send me your move in chat. I’ll tell you my reply, then enter it above. This page does not sync with chat automatically.</p>
    </aside>
  </section>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
<script>
(() => {
  const game = new Chess();
  const board = document.getElementById('board');
  const status = document.getElementById('status');
  const movesEl = document.getElementById('moves');
  const replyInput = document.getElementById('reply');
  let selected = null, legal = [], flipped = false;
  const symbols = {
    wp:'♙', wn:'♘', wb:'♗', wr:'♖', wq:'♕', wk:'♔',
    bp:'♟', bn:'♞', bb:'♝', br:'♜', bq:'♛', bk:'♚'
  };
  function squares() {
    const files = flipped ? 'hgfedcba' : 'abcdefgh';
    const ranks = flipped ? '12345678' : '87654321';
    return [...ranks].flatMap(rank => [...files].map(file => file + rank));
  }
  function render() {
    board.innerHTML = '';
    for (const sq of squares()) {
      const file = sq.charCodeAt(0)-97, rank = Number(sq[1]);
      const el = document.createElement('button');
      el.className = 'sq ' + ((file + rank) % 2 ? 'dark' : 'light');
      el.setAttribute('aria-label', sq);
      if (selected === sq) el.classList.add('selected');
      if (legal.some(m => m.to === sq)) el.classList.add('target');
      const piece = game.get(sq);
      if (piece) {
        const span = document.createElement('span');
        span.className = 'piece';
        span.textContent = symbols[piece.color + piece.type];
        el.appendChild(span);
        if (legal.some(m => m.to === sq && m.captured)) el.classList.add('capture');
      }
      el.addEventListener('click', () => tapSquare(sq));
      board.appendChild(el);
    }
    const turn = game.turn() === 'w' ? 'White' : 'Black';
    if (game.in_checkmate()) status.textContent = 'Checkmate! ' + (game.turn()==='w'?'Black':'White') + ' wins.';
    else if (game.in_draw()) status.textContent = 'Draw!';
    else status.textContent = turn + ' to move' + (game.in_check() ? ' · Check!' : '');
    const history = game.history();
    movesEl.textContent = history.length ? history.reduce((s,m,i) => s + (i%2===0 ? (Math.floor(i/2)+1)+'. ' : '') + m + (i%2===1 ? '\n' : ' '), '') : 'No moves yet.';
  }
  function tapSquare(sq) {
    const piece = game.get(sq);
    if (selected && legal.some(m => m.to === sq)) {
      let move = game.move({from:selected, to:sq, promotion:'q'});
      selected = null; legal = []; render(); return;
    }
    if (piece && piece.color === game.turn()) {
      selected = sq;
      legal = game.moves({square:sq, verbose:true});
    } else { selected = null; legal = []; }
    render();
  }
  document.getElementById('reset').onclick = () => { game.reset(); selected=null; legal=[]; render(); };
  document.getElementById('undo').onclick = () => { game.undo(); selected=null; legal=[]; render(); };
  document.getElementById('flip').onclick = () => { flipped=!flipped; render(); };
  document.getElementById('playReply').onclick = () => {
    const uci = replyInput.value.trim().toLowerCase();
    const match = uci.match(/^([a-h][1-8])([a-h][1-8])([qrbn])?$/);
    if (!match) { status.textContent = 'Use move format like e7e5.'; return; }
    const move = game.move({from:match[1], to:match[2], promotion:match[3] || 'q'});
    if (!move) { status.textContent = 'That move is not legal in this position.'; return; }
    replyInput.value=''; selected=null; legal=[]; render();
  };
  if (typeof Chess === 'undefined') status.textContent = 'Could not load the chess rules library. Check your internet connection and reload.';
  else render();index.html.
})();
</script>
</body>
</html>
