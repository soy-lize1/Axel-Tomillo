<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tomillo | Herbario Digital</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Playfair+Display:wght@500;600;700&display=swap');

:root {
    --green: #3d4a3a;
    --light-green: #e9ede3;
    --yellow: #b08ac2;
    --cream: #f8f7ef;
    --text: #3c463b;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    line-height: 1.7;
}

header {
    background: var(--green);
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-family: 'Playfair Display', serif;
    font-size: 23px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    font-size: 14px;
}

nav a:hover { color: var(--yellow); }

.hero {
    min-height: 520px;
    display: flex;
    align-items: center;
    padding: 65px 10%;
    gap: 45px;
    background: linear-gradient(110deg, #e9ede3, #f8f7ef);
}

.hero-text { flex: 1; }

.tag {
    color: #7a6a8a;
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 12px;
    font-weight: bold;
}

h1, h2, h3 {
    font-family: 'Playfair Display', serif;
}

h1 {
    color: var(--green);
    font-size: clamp(42px, 6vw, 68px);
    line-height: 1.1;
    margin: 15px 0;
}

.hero p {
    max-width: 500px;
    margin-bottom: 25px;
}

.hero img {
    width: 43%;
    height: 370px;
    object-fit: cover;
    border-radius: 180px 180px 15px 15px;
    box-shadow: 15px 15px 0 #d8dfca;
}

.btn {
    display: inline-block;
    padding: 12px 25px;
    background: var(--green);
    color: white;
    border-radius: 30px;
    text-decoration: none;
    transition: .3s;
}

.btn:hover {
    background: #5a6b57;
    transform: translateY(-3px);
}

section { padding: 75px 10%; }

.section-title {
    text-align: center;
    margin-bottom: 40px;
}

.section-title h2 {
    color: var(--green);
    font-size: 35px;
}

.section-title p { color: #788477; }

.about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 45px;
    align-items: center;
}

.about img {
    width: 100%;
    height: 330px;
    object-fit: cover;
    border-radius: 12px;
}

.about h2 {
    color: var(--green);
    font-size: 32px;
    margin-bottom: 15px;
}

.info { background: var(--light-green); }

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.card {
    background: white;
    padding: 27px;
    border-radius: 15px;
    transition: .3s;
    border-bottom: 4px solid #d5dfc9;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 10px 25px #304b3815;
}

.card .icon {
    font-size: 32px;
    margin-bottom: 12px;
}

.card h3 {
    color: var(--green);
    margin-bottom: 10px;
    font-size: 21px;
}

.uses { background: #f1f0e6; }

.uses-content {
    max-width: 850px;
    margin: auto;
}

.uses-content h3 {
    color: var(--green);
    margin: 20px 0 8px;
}

.warning {
    margin-top: 25px;
    padding: 20px;
    background: #f3eaff;
    border-left: 5px solid var(--yellow);
    border-radius: 8px;
}

.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
}

.gallery img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    border-radius: 12px;
    transition: .3s;
}

.gallery img:hover { transform: scale(1.03); }

footer {
    background: var(--green);
    color: white;
    text-align: center;
    padding: 35px 15px;
}

footer h2 {
    color: #d9c2e8;
    margin-bottom: 10px;
}

@media(max-width: 750px) {
    header {
        flex-direction: column;
        gap: 12px;
    }

    nav a {
        margin: 0 7px;
        font-size: 12px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
    }

    .hero img {
        width: 90%;
        height: 300px;
    }

    .about { grid-template-columns: 1fr; }
    .cards, .gallery { grid-template-columns: 1fr; }
    section { padding: 55px 7%; }
}
</style>
</head>

<body>

<header>
    <div class="logo">🌿 Herbario Digital</div>
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#conocela">Conócela</a>
        <a href="#propiedades">Propiedades</a>
        <a href="#cuidados">Cuidados</a>
    </nav>
</header>

<main>

<section class="hero" id="inicio">
    <div class="hero-text">
        <span class="tag">Flora medicinal · Planta 03</span>
        <h1>Tomillo</h1>
        <p>
            Una pequeña planta aromática que destaca por sus
            hojitas verdes, sus flores moradas y su aroma
            intenso. Su historia está llena de tradición,
            cocina, naturaleza y conocimiento.
        </p>
        <a href="#conocela" class="btn">Descubrir planta →</a>
    </div>

    <img
    src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3c/Thymus_vulgaris_-_K%C3%B6hler%E2%80%93s_Medizinal-Pflanzen-276.jpg/640px-Thymus_vulgaris_-_K%C3%B6hler%E2%80%93s_Medizinal-Pflanzen-276.jpg"
    alt="Planta de tomillo con flores">
</section>

<section id="conocela">
    <div class="about">
        <img
        src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5d/Thymus_vulgaris_1.jpg/640px-Thymus_vulgaris_1.jpg"
        alt="Ilustración botánica del tomillo">

        <div>
            <span class="tag">Conocimiento botánico</span>
            <h2>¿Qué es el tomillo?</h2>
            <p>
                El tomillo, cuyo nombre científico es
                <i>Thymus vulgaris</i>, es una planta
                aromática perteneciente a la familia Lamiaceae.
            </p>
            <p>
                Se encuentra en diferentes regiones del mundo,
                especialmente en el Mediterráneo, en laderas,
                jardines y terrenos secos donde crece de manera silvestre.
            </p>
            <p>
                Es reconocida por sus tallos leñosos, sus hojas
                pequeñas y ovaladas y sus flores moradas o rosadas
                que atraen a las abejas.
            </p>
        </div>
    </div>
</section>

<section class="info" id="propiedades">
    <div class="section-title">
        <span class="tag">Características principales</span>
        <h2>Conoce sus propiedades</h2>
        <p>Una planta aromática con diversas características naturales.</p>
    </div>

    <div class="cards">

        <article class="card">
            <div class="icon">💜</div>
            <h3>Flor</h3>
            <p>
                Presenta flores pequeñas de color morado, rosa o blanco,
                agrupadas en la punta de los tallos durante la primavera
                y el verano.
            </p>
        </article>

        <article class="card">
            <div class="icon">🌱</div>
            <h3>Hojas</h3>
            <p>
                Son verdes, muy pequeñas, ovaladas y aromáticas.
                Crecen en pares a lo largo de los tallos.
            </p>
        </article>

        <article class="card">
            <div class="icon">🌿</div>
            <h3>Tallo</h3>
            <p>
                Posee tallos leñosos en la base y flexibles en la punta,
                que le permiten crecer como un pequeño arbusto
                y resistir la sequía.
            </p>
        </article>

        <article class="card">
            <div class="icon">🧪</div>
            <h3>Componentes</h3>
            <p>
                Contiene timol, carvacrol, flavonoides y aceites
                esenciales, entre otras sustancias que le dan
                su aroma y propiedades.
            </p>
        </article>

        <article class="card">
            <div class="icon">🍃</div>
            <h3>Hábitat</h3>
            <p>
                Crece en jardines, campos secos, laderas y otros
                espacios abiertos con mucho sol y suelos
                bien drenados.
            </p>
        </article>

        <article class="card">
            <div class="icon">🌍</div>
            <h3>Importancia</h3>
            <p>
                Sus flores proporcionan néctar para abejas y otros
                insectos polinizadores, además de ser una planta
                muy usada en la cocina.
            </p>
        </article>

    </div>
</section>

<section class="uses" id="cuidados">
    <div class="section-title">
        <span class="tag">Tradición y naturaleza</span>
        <h2>Usos medicinales tradicionales</h2>
    </div>

    <div class="uses-content">
        <p>
            El tomillo ha sido utilizado tradicionalmente
            en diferentes culturas como parte de la medicina
            herbal y de la cocina. Sus hojas y flores se emplean
            en distintas preparaciones.
        </p>

        <h3>🍵 Preparaciones tradicionales</h3>
        <p>
            Sus hojas se utilizan para preparar
            infusiones. También se usan secas o frescas
            como condimento en sopas, guisos y ensaladas.
        </p>

        <h3>🌿 Usos populares</h3>
        <p>
            Tradicionalmente se ha relacionado con el bienestar
            respiratorio, digestivo y el alivio de la tos.
            Sin embargo, estos usos no significan que su eficacia para tratar
            enfermedades esté comprobada clínicamente.
        </p>

        <h3>🌱 Cuidados y conservación</h3>
        <p>
            Es una planta resistente que puede desarrollarse
            en suelos bien drenados y pobres. Necesita mucha luz solar,
            poco riego y podas ligeras para crecer adecuadamente.
        </p>

        <div class="warning">
            <strong>⚠️ Importante:</strong>
            Aunque se utiliza en la medicina tradicional,
            no debe sustituir tratamientos médicos.
            Puede causar reacciones alérgicas y presentar
            interacciones con algunos medicamentos.
            Consulta a un profesional de salud antes de
            consumirla con fines medicinales.
        </div>
    </div>
</section>

<section>
    <div class="section-title">
        <span class="tag">Galería natural</span>
        <h2>La belleza del tomillo</h2>
        <p>Pequeños detalles que hacen especial a esta planta.</p>
    </div>

    <div class="gallery">
        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3c/Thymus_vulgaris_-_K%C3%B6hler%E2%80%93s_Medizinal-Pflanzen-276.jpg/640px-Thymus_vulgaris_-_K%C3%B6hler%E2%80%93s_Medizinal-Pflanzen-276.jpg"
        alt="Planta de tomillo">

        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5d/Thymus_vulgaris_1.jpg/640px-Thymus_vulgaris_1.jpg"
        alt="Flores de tomillo">

        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a8/Thymus_vulgaris.jpg/640px-Thymus_vulgaris.jpg"
        alt="Tomillo en campo">
    </div>
</section>

</main>

<footer>
    <h2>Herbario Digital 🌿</h2>
    <p>Conocer la naturaleza es aprender a valorar la vida.</p>
    <p>Proyecto Invernadero Digital · 2026</p>
    <p>Planta: Tomillo · Thymus vulgaris</p>
</footer>

</body>
</html>
