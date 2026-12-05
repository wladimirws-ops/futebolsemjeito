<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MORTAL GOL OAB - Arena de Simulados</title>
<style>
  * { box-sizing: border-box; }
  body {
    background: #0a0a0a;
    color: #fff;
    text-align: center;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    margin: 0;
    padding: 20px 15px;
  }
  
  .container {
    max-width: 500px;
    margin: 0 auto;
  }

  h1 {
    color: #ffcc00;
    font-size: 34px;
    margin: 10px 0 5px;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    text-shadow: 0 0 10px rgba(255, 204, 0, 0.4);
  }

  .subtitulo {
    color: #cbd5e1;
    font-size: 15px;
    margin-bottom: 25px;
  }

  .grid-exames {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .btn-exame {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #1e293b;
    border: 2px solid #ffcc00;
    color: #fff;
    text-decoration: none;
    padding: 16px 20px;
    border-radius: 12px;
    font-weight: 800;
    font-size: 18px;
    transition: all 0.2s ease;
  }

  .btn-exame:hover {
    background: #ffcc00;
    color: #000;
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(255, 204, 0, 0.4);
  }

  .btn-exame.em-breve {
    border-color: #334155;
    background: #111827;
    color: #64748b;
    cursor: not-allowed;
    opacity: 0.7;
  }

  .btn-exame.em-breve:hover {
    background: #111827;
    color: #64748b;
    transform: none;
    box-shadow: none;
  }

  .badge {
    font-size: 11px;
    padding: 4px 8px;
    border-radius: 6px;
    font-weight: 700;
    text-transform: uppercase;
  }

  .badge-ativo {
    background: #22c55e;
    color: #000;
  }

  .badge-breve {
    background: #334155;
    color: #94a3b8;
  }

  footer {
    margin-top: 30px;
    font-size: 12px;
    color: #64748b;
  }
</style>
</head>
<body>

<div class="container">
  <h1>⚖️ MORTAL GOL OAB</h1>
  <p class="subtitulo">Escolha o exame para treinar • Do 36º ao 45º Exame</p>

  <div class="grid-exames">
    <a href="exame36.html" class="btn-exame">
      <span>📚 EXAME 36</span>
      <span class="badge badge-ativo">DISPONÍVEL</span>
    </a>

    <a href="exame37.html" class="btn-exame">
      <span>📚 EXAME 37</span>
      <span class="badge badge-ativo">DISPONÍVEL</span>
    </a>

    <a href="exame38.html" class="btn-exame">
      <span>📚 EXAME 38</span>
      <span class="badge badge-ativo">DISPONÍVEL</span>
    </a>

    <a href="exame39.html" class="btn-exame">
      <span>📚 EXAME 39</span>
      <span class="badge badge-ativo">DISPONÍVEL</span>
    </a>

    <a href="exame40.html" class="btn-exame">
      <span>📚 EXAME 40</span>
      <span class="badge badge-ativo">DISPONÍVEL</span>
    </a>

    <a href="exame41.html" class="btn-exame em-breve">
      <span>📚 EXAME 41</span>
      <span class="badge badge-breve">EM BREVE</span>
    </a>

    <a href="exame42.html" class="btn-exame em-breve">
      <span>📚 EXAME 42</span>
      <span class="badge badge-breve">EM BREVE</span>
    </a>

    <a href="exame43.html" class="btn-exame em-breve">
      <span>📚 EXAME 43</span>
      <span class="badge badge-breve">EM BREVE</span>
    </a>

    <a href="exame44.html" class="btn-exame em-breve">
      <span>📚 EXAME 44</span>
      <span class="badge badge-breve">EM BREVE</span>
    </a>

    <a href="exame45.html" class="btn-exame em-breve">
      <span>📚 EXAME 45</span>
      <span class="badge badge-breve">EM BREVE</span>
    </a>
  </div>

  <footer>
    <p>Jogo de estudos sem vínculo oficial com a OAB ou FGV</p>
  </footer>
</div>

</body>
</html>
