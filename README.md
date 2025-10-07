# Lumine-skin-site-
Loja de comestico para sua pele 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumine Skin - Sua pele sua luz</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* Reset básico */
        * { margin:0; padding:0; box-sizing:border-box; }
        body { font-family: 'Montserrat', sans-serif; background:#fafafa; color:#333; scroll-behavior:smooth; }

        /* Cabeçalho */
        header {
            background: linear-gradient(90deg, #fbc2eb, #a6c1ee);
            padding: 40px 20px;
            text-align:center;
            color:white;
        }
        header h1 { font-size:3em; animation: fadeIn 2s ease-in-out; }
        header p { font-size:1.3em; margin-top:10px; animation: fadeIn 2s ease-in-out 0.5s; }

        /* Navegação */
        nav {
            display:flex;
            justify-content:center;
            background:#fff;
            box-shadow:0 2px 5px rgba(0,0,0,0.1);
            position:sticky;
            top:0;
            z-index:1000;
        }
        nav a {
            margin:0 20px;
            text-decoration:none;
            color:#333;
            font-weight:600;
            padding:15px 0;
            transition: color 0.3s, border-bottom 0.3s;
        }
        nav a:hover { color:#a6c1ee; border-bottom:3px solid #a6c1ee; }

        /* Hero Section */
        .hero { text-align:center; padding:80px 20px 100px; }
        .hero h2 { font-size:2.5em; margin-bottom:20px; animation: slideIn 1.5s ease-in-out; }
        .hero p { font-size:1.1em; max-width:600px; margin:0 auto 30px; line-height:1.6; }
        .btn { background:#fbc2eb; color:white; padding:15px 30px; border:none; border-radius:30px; font-weight:600; cursor:pointer; text-decoration:none; transition: all 0.3s; display:inline-block; }
        .btn:hover { background:#a6c1ee; transform:translateY(-3px); }

        /* Produtos */
        section { padding:80px 20px; max-width:1200px; margin:0 auto; }
        .products { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:30px; }
        .product-card {
            background:#fff;
            border-radius:15px;
            overflow:hidden;
            box-shadow:0 6px 15px rgba(0,0,0,0.1);
            text-align:center;
            transition: transform 0.3s, box-shadow 0.3s;
            cursor:pointer;
        }
        .product-card:hover { transform: translateY(-10px); box-shadow:0 10px 20px rgba(0,0,0,0.15); }
        .product-card img { width:100%; height:280px; object-fit:cover; transition: transform 0.5s; }
        .product-card:hover img { transform: scale(1.05); }
        .product-card h3 { margin:15px 0 10px; font-size:1.2em; }
        .product-card p { margin:0 15px 15px; font-size:0.95em; color:#666; line-height:1.4; }

        /* Sustentabilidade */
        #sustentabilidade p { text-align:center; max-width:700px; margin:0 auto 30px; line-height:1.6; }

        /* Contato */
        form { max-width:500px; margin:0 auto; display:flex; flex-direction:column; gap:15px; }
        input, textarea { padding:12px; border-radius:10px; border:1px solid #ccc; font-size:1em; }
        textarea { resize:none; }
        form button { align-self:center; }

        /* Footer */
        footer { background:#333; color:white; text-align:center; padding:40px 20px; }
        footer a { color:#fbc2eb; text-decoration:none; transition: color 0.3s; }
        footer a:hover { color:#a6c1ee; }

        /* Animações */
        @keyframes fadeIn { 0% {opacity:0;} 100% {opacity:1;} }
        @keyframes slideIn { 0% {transform:translateY(50px); opacity:0;} 100% {transform:translateY(0); opacity:1;} }
    </style>
</head>
<body>

    <header>
        <h1>Lumine Skin</h1>
        <p>Sua pele, sua luz</p>
    </header>

    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#produtos">Produtos</a>
        <a href="#sustentabilidade">Sustentabilidade</a>
        <a href="#contato">Contato</a>
    </nav>

    <section class="hero" id="sobre">
        <h2>Beleza consciente e acessível</h2>
        <p>Na Lumine Skin, cuidamos da sua pele e do planeta. Nossos produtos veganos, naturais e sustentáveis entregam resultados visíveis e uma experiência de autocuidado única.</p>
        <a href="#produtos" class="btn">Conheça nossos produtos</a>
    </section>

    <section id="produtos">
        <h2 style="text-align:center; margin-bottom:50px;">Nossos Produtos</h2>
        <div class="products">
            <div class="product-card">
                <img src="https://via.placeholder.com/300x280.png?text=Creme+Facial" alt="Creme Facial">
                <h3>Creme Facial Lumine</h3>
                <p>Hidratação profunda e natural, ideal para todos os tipos de pele.</p>
                <a href="#" class="btn">Comprar</a>
            </div>
            <div class="product-card">
                <img src="https://via.placeholder.com/300x280.png?text=Serum+Iluminador" alt="Serum Iluminador">
                <h3>Serum Iluminador</h3>
                <p>Ilumina e revitaliza a pele, com ativos veganos e naturais.</p>
                <a href="#" class="btn">Comprar</a>
            </div>
            <div class="product-card">
                <img src="https://via.placeholder.com/300x280.png?text=Máscara+Detox" alt="Máscara Detox">
                <h3>Máscara Facial Detox</h3>
                <p>Purifica e renova, ideal para um momento de autocuidado completo.</p>
                <a href="#" class="btn">Comprar</a>
            </div>
        </div>
    </section>

    <section id="sustentabilidade">
        <h2 style="text-align:center; margin-bottom:40px;">Compromisso com o planeta</h2>
        <p>Nossos produtos são veganos, livres de parabenos, sulfatos e petrolatos. Embalagens recicláveis e fórmulas naturais fazem da Lumine Skin uma marca que respeita você e o meio ambiente.</p>
    </section>

    <section id="contato">
        <h2 style="text-align:center; margin-bottom:40px;">Fale conosco</h2>
        <p style="text-align:center; max-width:700px; margin:0 auto 20px;">Quer saber mais sobre nossos produtos ou tirar dúvidas? Envie uma mensagem!</p>
        <form>
            <input type="text" placeholder="Seu nome" required>
            <input type="email" placeholder="Seu email" required>
            <textarea placeholder="Sua mensagem" rows="5" required></textarea>
            <button type="submit" class="btn">Enviar</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2025 Lumine Skin. Todos os direitos reservados. | <a href="#">Política de Privacidade</a></p>
    </footer>

</body>
</html>
