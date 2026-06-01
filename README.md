<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Léo | Editor de Vídeo</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:Arial, Helvetica, sans-serif;
    background:#111111;
    color:#ffffff;
}

/* HEADER */

header{
    min-height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:40px 20px;
    background:linear-gradient(
        135deg,
        #111111,
        #1a1a1a,
        #ff9800
    );
}

.foto-perfil{
    width:220px;
    height:220px;
    object-fit:cover;
    border-radius:50%;
    border:5px solid #ffb300;
    box-shadow:0 0 25px rgba(255,179,0,.4);
    margin-bottom:25px;
}

header h1{
    font-size:3rem;
    margin-bottom:15px;
}

header p{
    max-width:700px;
    font-size:1.2rem;
    color:#f0f0f0;
}

.botoes{
    margin-top:30px;
    display:flex;
    gap:15px;
    flex-wrap:wrap;
    justify-content:center;
}

.btn{
    background:#ff9800;
    color:white;
    text-decoration:none;
    padding:15px 28px;
    border-radius:10px;
    font-weight:bold;
    transition:.3s;
}

.btn:hover{
    background:#ffb300;
    transform:translateY(-3px);
}

.btn2{
    background:#1b1b1b;
    border:2px solid #ffb300;
}

/* SEÇÕES */

section{
    max-width:1100px;
    margin:auto;
    padding:80px 20px;
}

.titulo{
    text-align:center;
    color:#ffb300;
    margin-bottom:30px;
    font-size:2.2rem;
}

.texto{
    text-align:center;
    max-width:850px;
    margin:auto;
    line-height:1.8;
    font-size:1.1rem;
}

/* CARDS */

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:#1b1b1b;
    padding:25px;
    border-radius:15px;
    border:1px solid #333;
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
    border-color:#ffb300;
}

.card h3{
    color:#ffb300;
    margin-bottom:10px;
}

/* PORTFÓLIO */

.portfolio{
    text-align:center;
}

/* CONTATO */

.contato{
    text-align:center;
}

.contato-item{
    margin:25px 0;
    font-size:1.15rem;
}

.contato-item i{
    color:#ffb300;
    font-size:1.6rem;
    margin-right:10px;
}

.contato-item a{
    color:white;
    text-decoration:none;
}

.contato-item a:hover{
    color:#ffb300;
}

/* FOOTER */

footer{
    text-align:center;
    padding:30px;
    background:#0a0a0a;
    color:#888;
    border-top:1px solid #222;
}

/* RESPONSIVO */

@media(max-width:768px){

    header h1{
        font-size:2.2rem;
    }

    .foto-perfil{
        width:180px;
        height:180px;
    }

    .titulo{
        font-size:1.8rem;
    }

}

</style>
</head>
<body>

<header>

    <!-- Sua foto -->
    <img src="minhafoto.jpg" alt="Foto de Leonardo" class="foto-perfil">

    <h1>Transformo vídeos comuns em conteúdos que prendem a atenção.</h1>

    <p>
        Editor de vídeo para YouTube, Shorts, Reels, TikTok e outras plataformas.
    </p>

    <div class="botoes">

        <a class="btn"
        href="https://drive.google.com/drive/folders/1bXwtWmRgsNYBoO0pagcvM2hd6yd5B2Tx"
        target="_blank">
        Ver Portfólio
        </a>

        <a class="btn btn2"
        href="https://wa.me/5511953450259"
        target="_blank">
        Falar no WhatsApp
        </a>

    </div>

</header>

<section>

    <h2 class="titulo">Quem Sou Eu?</h2>

    <div class="texto">

        <p>
            Eu sou Leonardo C., mas pode me chamar casualmente de Léo.
        </p>

        <br>

        <p>
            Trabalho com edições de vídeo para YouTube, Shorts, Reels, TikTok e afins.
        </p>

        <br>

        <p>
            Trabalho em nível intermediário deixando seus vídeos mais dinâmicos,
            interativos, engraçados, emocionantes e muito mais.
        </p>

    </div>

</section>

<section>

    <h2 class="titulo">Serviços</h2>

    <div class="cards">

        <div class="card">
            <h3>🎬 Edição para YouTube</h3>
            <p>Vídeos longos com cortes profissionais e boa retenção.</p>
        </div>

        <div class="card">
            <h3> Shorts e Reels</h3>
            <p>Vídeos curtos com legendas, zooms e edição dinâmica.</p>
        </div>

        <div class="card">
            <h3>Vlogs e vídeos longos:</h3>
            <p>Transformo vídeos simples do dia a dia ou outros assuntos em histórias incriveis.</p>
        </div>

        <div class="card">
            <h3> Gameplays</h3>
            <p>Edição de gameplays com memes, cortes e efeitos sonoros.</p>
        </div>

    </div>

</section>

<section class="portfolio">

    <h2 class="titulo">Portfólio</h2>

    <div class="texto">

        <p>
            Confira alguns dos meus trabalhos clicando no botão abaixo.
        </p>

        <br>

        <a class="btn"
        href="https://drive.google.com/drive/folders/1bXwtWmRgsNYBoO0pagcvM2hd6yd5B2Tx"
        target="_blank">
        Abrir Portfólio
        </a>

    </div>

</section>

<section class="contato">

    <h2 class="titulo">Contato</h2>

    <div class="contato-item">

        <i class="fa-brands fa-whatsapp"></i>

        <a href="https://wa.me/5511953450259" target="_blank">
            +55 (11) 95345-0259
        </a>

    </div>

    <div class="contato-item">

        <i class="fa-solid fa-envelope"></i>

        <a href="mailto:leomelocantauhede1234@gmail.com">
            leomelocantauhede1234@gmail.com
        </a>

    </div>

</section>

<footer>
    © 2026 Leonardo C. • Editor de Vídeo
</footer>

</body>
</html>
