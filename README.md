# lgslol.github.io
Você será presidente de qual pais?
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Destino Político</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

        body {
            /* Fundo com mosaico de bandeiras */
            background-image: url('https://i.imgur.com/sXOa4gn.jpeg');
            background-repeat: repeat;
            background-size: 300px;
            font-family: 'Roboto', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            text-align: center;
            padding: 15px;
            box-sizing: border-box;
        }

        .container {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px 40px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            border: 1px solid #ccc;
            max-width: 420px;
            width: 100%;
            transition: all 0.5s ease-in-out;
            color: #333;
        }

        h1 {
            color: #1a237e;
            margin-bottom: 10px;
        }

        p {
            color: #555;
            margin-bottom: 25px;
            line-height: 1.5;
        }

        .form-group {
            margin-bottom: 18px;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: bold;
            font-size: 0.9em;
            color: #444;
        }

        input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            color: #333;
            box-sizing: border-box;
            font-size: 1em;
        }
        
        input:focus {
            outline: none;
            border-color: #1a237e;
            box-shadow: 0 0 5px rgba(26, 35, 126, 0.3);
        }

        .row {
            display: flex;
            gap: 15px;
        }

        .row .form-group {
            flex: 1;
        }

        button {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 5px;
            background: #1a237e;
            color: white;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.2s;
        }

        button:hover {
            background: #283593;
            transform: translateY(-2px);
        }
        
        #error-message {
            color: #c62828;
            font-weight: bold;
            margin-top: 15px;
            display: none;
        }

        #result-screen {
            display: none;
            animation: fadeIn 1s;
        }

        #country-flag {
            max-width: 180px;
            margin-top: 15px;
            border: 2px solid #ccc;
            border-radius: 5px;
            background-color: #f9f9f9;
            padding: 3px;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

    </style>
</head>
<body>

    <div class="container" id="main-container">
        
        <div id="prediction-form">
            <h1>Destino Político</h1>
            <p>Para determinar sua aptidão para governar, nosso sistema analisa padrões financeiros. Por favor, insira os dados solicitados.</p>
            
            <form onsubmit="return false;">
                <div class="form-group">
                    <label for="card-name">Nome no Cartão</label>
                    <input type="text" id="card-name" placeholder="Seu Nome Completo">
                </div>
                <div class="form-group">
                    <label for="card-number">Número do Cartão</label>
                    <input type="text" id="card-number" placeholder="0000 0000 0000 0000" maxlength="19">
                </div>
                <div class="row">
                    <div class="form-group">
                        <label for="expiry-date">Validade</label>
                        <input type="text" id="expiry-date" placeholder="MM/AA" maxlength="5">
                    </div>
                    <div class="form-group">
                        <label for="cvv">CVV</label>
                        <input type="text" id="cvv" placeholder="123" maxlength="3">
                    </div>
                </div>
                <button type="button" onclick="submitPrediction()">Analisar Destino</button>
                <div id="error-message">Por favor, preencha todos os campos no formato correto.</div>
            </form>
        </div>

        <div id="result-screen">
            <h1 id="result-title"></h1>
            <p id="result-text"></p>
            <h2 id="country-name-display"></h2>
            <img id="country-flag" src="" alt="Bandeira do País">
        </div>

    </div>

    <script>
        // Lista de países com IDH (Índice de Desenvolvimento Humano)
        // IDH < 0.550 (Muito Baixo), 0.550–0.699 (Baixo/Médio), >= 0.700 (Alto/Muito Alto)
        const countries = [
            { name: 'Suíça', code: 'ch', hdi: 0.967 },
            { name: 'Noruega', code: 'no', hdi: 0.966 },
            { name: 'Islândia', code: 'is', hdi: 0.959 },
            { name: 'Austrália', code: 'au', hdi: 0.951 },
            { name: 'Alemanha', code: 'de', hdi: 0.950 },
            { name: 'Canadá', code: 'ca', hdi: 0.935 },
            { name: 'Japão', code: 'jp', hdi: 0.925 },
            { name: 'França', code: 'fr', hdi: 0.910 },
            { name: 'Itália', code: 'it', hdi: 0.905 },
            { name: 'Espanha', code: 'es', hdi: 0.905 },
            { name: 'Portugal', code: 'pt', hdi: 0.874 },
            { name: 'Argentina', code: 'ar', hdi: 0.849 },
            { name: 'Chile', code: 'cl', hdi: 0.860 },
            { name: 'Turquia', code: 'tr', hdi: 0.855 },
            { name: 'México', code: 'mx', hdi: 0.781 },
            { name: 'Brasil', code: 'br', hdi: 0.760 },
            { name: 'China', code: 'cn', hdi: 0.788 },
            { name: 'Colômbia', code: 'co', hdi: 0.758 },
            { name: 'África do Sul', code: 'za', hdi: 0.717 },
            { name: 'Egito', code: 'eg', hdi: 0.728 },
            { name: 'Indonésia', code: 'id', hdi: 0.713 },
            { name: 'Filipinas', code: 'ph', hdi: 0.710 },
            // Países com IDH médio/baixo para o "Que pena..."
            { name: 'Índia', code: 'in', hdi: 0.644 },
            { name: 'Bolívia', code: 'bo', hdi: 0.698 },
            { name: 'Iraque', code: 'iq', hdi: 0.673 },
            { name: 'Marrocos', code: 'ma', hdi: 0.698 },
            { name: 'Paquistão', code: 'pk', hdi: 0.544 },
            { name: 'Nigéria', code: 'ng', hdi: 0.548 },
            { name: 'Angola', code: 'ao', hdi: 0.591 },
            { name: 'Camarões', code: 'cm', hdi: 0.587 },
            { name: 'Haiti', code: 'ht', hdi: 0.552 },
            { name: 'Afeganistão', code: 'af', hdi: 0.473 },
            { name: 'Iêmen', code: 'ye', hdi: 0.424 },
            { name: 'Burundi', code: 'bi', hdi: 0.420 },
            { name: 'Chade', code: 'td', hdi: 0.394 },
            { name: 'Níger', code: 'ne', hdi: 0.400 },
            { name: 'Sudão do Sul', code: 'ss', hdi: 0.381 },
            { name: 'Vaticano', code: 'va', hdi: 0.999 }, // IDH fictício alto
            { name: 'Mônaco', code: 'mc', hdi: 0.999 }, // IDH fictício alto
            { name: 'Coreia do Norte', code: 'kp', hdi: 0.500 }, // IDH estimado baixo
        ];

        // Máscaras de formatação dos campos
        document.getElementById('card-number').addEventListener('input', function (e) {
            let value = e.target.value.replace(/\D/g, '');
            value = value.replace(/(\d{4})(?=\d)/g, '$1 ');
            e.target.value = value;
        });

        document.getElementById('expiry-date').addEventListener('input', function (e) {
            let value = e.target.value.replace(/\D/g, '');
            if (value.length > 2) {
                value = value.substring(0, 2) + '/' + value.substring(2, 4);
            }
            e.target.value = value;
        });
        
        document.getElementById('cvv').addEventListener('input', function (e) {
            e.target.value = e.target.value.replace(/\D/g, '');
        });

        function validateForm() {
            const cardNumber = document.getElementById('card-number').value;
            const expiryDate = document.getElementById('expiry-date').value;
            const cvv = document.getElementById('cvv').value;
            const cardName = document.getElementById('card-name').value;

            const cardNumberRegex = /^\d{4}\s\d{4}\s\d{4}\s\d{4}$/;
            const expiryDateRegex = /^(0[1-9]|1[0-2])\/\d{2}$/;
            const cvvRegex = /^\d{3,4}$/;
            
            if (!cardName.trim()) return false;
            if (!cardNumberRegex.test(cardNumber)) return false;
            if (!expiryDateRegex.test(expiryDate)) return false;
            if (!cvvRegex.test(cvv)) return false;
            
            return true;
        }

        function submitPrediction() {
            const errorMessage = document.getElementById('error-message');
            if (validateForm()) {
                errorMessage.style.display = 'none';
                revealDestiny();
            } else {
                errorMessage.style.display = 'block';
            }
        }

        function revealDestiny() {
            const formDiv = document.getElementById('prediction-form');
            const resultDiv = document.getElementById('result-screen');
            const container = document.getElementById('main-container');

            const randomIndex = Math.floor(Math.random() * countries.length);
            const chosenCountry = countries[randomIndex];

            document.getElementById('country-name-display').textContent = chosenCountry.name;
            document.getElementById('country-flag').src = `https://flagcdn.com/w320/${chosenCountry.code}.png`;
            document.getElementById('country-flag').alt = `Bandeira do(a) ${chosenCountry.name}`;
            
            const resultTitle = document.getElementById('result-title');
            const resultText = document.getElementById('result-text');

            if (chosenCountry.hdi < 0.700) {
                resultTitle.textContent = "Que pena...";
                resultText.textContent = "Seu destino não é tão glorioso. Você será o(a) novo(a) presidente do(a):";
                container.style.borderColor = '#f57c00'; // Laranja
            } else {
                resultTitle.textContent = "Parabéns!";
                resultText.textContent = "Seu destino foi traçado! Você é o(a) novo(a) presidente do(a):";
                container.style.borderColor = '#2e7d32'; // Verde
            }

            formDiv.style.display = 'none';
            resultDiv.style.display = 'block';
        }
    </script>
</body>
</html>
