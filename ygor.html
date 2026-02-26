<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AÇÃO SOLIDÁRIA 😉</title>
    <style>
        :root { 
            --cor-primaria: #d81b60; 
            --cor-admin: #333; 
            --cor-bg: #fdf2f8; 
        }
        
        body { 
            font-family: 'Segoe UI', Tahoma, sans-serif; 
            text-align: center; 
            background: var(--cor-bg); 
            margin: 0; 
            padding-top: 110px; 
        }
        
        .navbar { 
            position: fixed; top: 0; width: 100%; background: var(--cor-primaria); 
            padding: 15px 0; z-index: 1000; display: flex; justify-content: center; gap: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2); flex-wrap: wrap;
        }
        
        .btn-nav { 
            color: white; text-decoration: none; font-weight: bold; background: rgba(255,255,255,0.2); 
            padding: 8px 15px; border-radius: 20px; border: none; cursor: pointer; transition: 0.3s;
        }
        
        .btn-nav:hover { background: white; color: var(--cor-primaria); }
        .btn-admin { background: var(--cor-admin); color: white; }
        #btn-baixar { display: none; background: #2e7d32; color: white; }

        .container { 
            max-width: 1100px; margin: auto; background: white; 
            padding: 20px; border-radius: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.05); 
        }
        
        .grid { 
            display: grid; 
            grid-template-columns: repeat(auto-fill, minmax(80px, 1fr)); 
            gap: 10px; padding: 20px 0; 
        }
        
        .num { 
            height: 75px; border: 1px solid #ddd; border-radius: 8px; cursor: pointer;
            display: flex; flex-direction: column; align-items: center; justify-content: center; 
            background: #fff; position: relative; transition: 0.2s;
        }
        
        /* Regra para sumir com o número ocupado */
        .num.ocupado { display: none; }

        /* No modo admin, os números ocupados voltam a aparecer para gestão */
        .modo-admin-ativo .num.ocupado { 
            display: flex !important; 
            background: #f8bbd0; 
            border: 2px dashed red; 
        }
        .modo-admin-ativo .num.ocupado::after { 
            content: "❌"; position: absolute; top: 2px; right: 2px; font-size: 12px; 
        }

        .num strong { font-size: 16px; }
        .num span { font-size: 10px; font-weight: bold; color: #555; text-transform: uppercase; }

        .titulo-lote { 
            background: #f06292; color: white; padding: 12px; 
            border-radius: 8px; scroll-margin-top: 130px; 
        }
        
        #status-admin { 
            display: none; background: #333; color: #00ff00; 
            padding: 10px; font-weight: bold; margin-bottom: 10px; border-radius: 5px; 
        }
    </style>
</head>
<body>

    <nav class="navbar">
        <button class="btn-nav btn-admin" onclick="ativarAdmin()">🔑 Modo Admin</button>
        <a href="#lote1" class="btn-nav">Lote 1</a>
        <a href="#lote2" class="btn-nav">Lote 2</a>
        <button id="btn-baixar" class="btn-nav" onclick="baixarRelatorio()">📥 Baixar Lista</button>
    </nav>

    <div class="container">
        <div id="status-admin">MODO ADMINISTRADOR (Números reservados visíveis para exclusão)</div>
        <h1>AÇÃO SOLIDÁRIA 😉</h1>
        <p>Escolha um número abaixo. Assim que reservado, ele sairá da lista!</p>

        <h2 id="lote1" class="titulo-lote">Lote 1 (000 - 499)</h2>
        <div id="grid1" class="grid"></div>

        <h2 id="lote2" class="titulo-lote">Lote 2 (500 - 1000)</h2>
        <div id="grid2" class="grid"></div>
    </div>

    <script>
        const STORAGE_KEY = 'acao_solidaria_sumir_v1';
        const SENHA_MESTRA = "2310"; 
        let adminAtivo = false;
        let dadosReservados = JSON.parse(localStorage.getItem(STORAGE_KEY)) || {};

        function gerarNumeros(containerId, inicio, fim) {
            const container = document.getElementById(containerId);
            for (let i = inicio; i <= fim; i++) {
                const n = i.toString().padStart(3, '0');
                const div = document.createElement('div');
                div.className = 'num';
                div.id = `num-${n}`;
                
                atualizarElemento(div, n);

                div.onclick = function() {
                    if (adminAtivo) {
                        if (dadosReservados[n]) {
                            if (confirm(`Liberar número ${n} de ${dadosReservados[n]}?`)) {
                                delete dadosReservados[n];
                                localStorage.setItem(STORAGE_KEY, JSON.stringify(dadosReservados));
                                atualizarElemento(this, n);
                            }
                        }
                    } else {
                        if (!dadosReservados[n]) {
                            const nome = prompt(`Nome para o número ${n}:`);
                            if (nome && nome.trim() !== "") {
                                dadosReservados[n] = nome.trim().toUpperCase();
                                localStorage.setItem(STORAGE_KEY, JSON.stringify(dadosReservados));
                                atualizarElemento(this, n);
                                alert("Número reservado com sucesso! Ele sumirá da lista agora.");
                            }
                        }
                    }
                };
                container.appendChild(div);
            }
        }

        function atualizarElemento(div, n) {
            if (dadosReservados[n]) {
                div.classList.add('ocupado');
                div.innerHTML = `<strong>${n}</strong><span>${dadosReservados[n]}</span>`;
            } else {
                div.classList.remove('ocupado');
                div.innerHTML = `<strong>${n}</strong><span>Livre</span>`;
            }
        }

        function ativarAdmin() {
            const senha = prompt("Senha de Admin:");
            if (senha === SENHA_MESTRA) {
                adminAtivo = !adminAtivo;
                document.body.classList.toggle('modo-admin-ativo');
                document.getElementById('status-admin').style.display = adminAtivo ? 'block' : 'none';
                document.getElementById('btn-baixar').style.display = adminAtivo ? 'inline-block' : 'none';
            } else {
                alert("Senha Incorreta!");
            }
        }

        function baixarRelatorio() {
            let relatorio = "RESERVAS - AÇÃO SOLIDÁRIA 😉\n\n";
            Object.keys(dadosReservados).sort().forEach(n => {
                relatorio += `Nº ${n}: ${dadosReservados[n]}\n`;
            });
            const blob = new Blob([relatorio], { type: 'text/plain' });
            const link = document.createElement('a');
            link.href = URL.createObjectURL(blob);
            link.download = 'lista_final.txt';
            link.click();
        }

        window.onload = () => {
            gerarNumeros('grid1', 0, 499);
            gerarNumeros('grid2', 500, 1000);
        };
    </script>
</body>
</html>
