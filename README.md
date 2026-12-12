
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CAMARA PRESTATIONS ET SERVICES</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f4f7fb;
    color: #17212b;
}

/* BARRE DE NAVIGATION */
header {
    background: #ffffff;
    padding: 15px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 3px 15px rgba(0,0,0,0.08);
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 20px;
    font-weight: bold;
    color: #087eae;
}

.logo span {
    display: block;
    color: #17212b;
    font-size: 12px;
    letter-spacing: 3px;
}

nav a {
    text-decoration: none;
    margin: 8px;
    color: #263746;
    font-weight: bold;
}

nav a:hover {
    color: #168fc2;
}

.btn {
    background: #168fc2;
    color: white;
    padding: 12px 20px;
    border: none;
    border-radius: 8px;
    text-decoration: none;
    font-weight: bold;
    display: inline-block;
    cursor: pointer;
}

/* ACCUEIL */
.hero {
    background: linear-gradient(120deg, #071923, #126b91, #168fc2);
    color: white;
    padding: 90px 8%;
    text-align: center;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 17px;
    max-width: 650px;
    margin: auto;
    line-height: 1.7;
}

.hero .btn {
    margin-top: 25px;
    background: white;
    color: #087eae;
}

/* SECTIONS */
section {
    padding: 55px 7%;
}

.section-title {
    text-align: center;
    margin-bottom: 35px;
}

.section-title h2 {
    font-size: 29px;
    color: #087eae;
    margin-bottom: 10px;
}

/* CARTES */
.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 22px;
}

.card {
    background: white;
    padding: 28px 20px;
    border-radius: 14px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.07);
    transition: 0.3s;
    text-align: center;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 12px 28px rgba(0,0,0,0.12);
}

.card .icon {
    font-size: 40px;
}

.card h3 {
    margin: 15px 0 10px;
    color: #087eae;
}

.card p {
    color: #667482;
    line-height: 1.6;
    font-size: 14px;
}

/* PRESENTATION */
.about {
    background: white;
    text-align: center;
}

.about p {
    max-width: 750px;
    margin: auto;
    line-height: 1.8;
    color: #667482;
}

/* CONTACT */
.contact {
    background: #eaf5fa;
    text-align: center;
}

.social {
    margin-top: 25px;
}

.social a {
    display: inline-block;
    margin: 7px;
    padding: 12px 18px;
    background: white;
    border-radius: 9px;
    color: #087eae;
    text-decoration: none;
    font-weight: bold;
}

/* PIED DE PAGE */
footer {
    background: #101820;
    color: white;
    text-align: center;
    padding: 25px;
    font-size: 13px;
}

@media(max-width: 650px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero {
        padding: 65px 7%;
    }

    .hero h1 {
        font-size: 30px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">
        CAMARA PRESTATIONS
        <span>ET SERVICES</span>
    </div>

    <nav>
        <a href="#accueil">Accueil</a>
        <a href="#services">Services</a>
        <a href="#apropos">À propos</a>
        <a href="#contact">Contact</a>
    </nav>

    <a href="#contact" class="btn">Nous contacter</a>
</header>

<!-- ACCUEIL -->
<div class="hero" id="accueil">
    <h1>Bienvenue chez CAMARA PRESTATIONS ET SERVICES</h1>

    <p>
        Votre partenaire pour les services informatiques,
        la formation, l'infographie, la décoration
        et la vente de matériel informatique.
    </p>

    <a href="#services" class="btn">Découvrir nos services</a>
</div>

<!-- SERVICES -->
<section id="services">
    <div class="section-title">
        <h2>Nos prestations et services</h2>
        <p>Découvrez toutes nos solutions professionnelles.</p>
    </div>

    <div class="services">

        <div class="card">
            <div class="icon">🖨️</div>
            <h3>Impression et photocopie</h3>
            <p>Impression de documents, photocopie et travaux bureautiques.</p>
        </div>

        <div class="card">
            <div class="icon">🎨</div>
            <h3>Infographie</h3>
            <p>Création de flyers, affiches, cartes de mariage et cartes de visite.</p>
        </div>

        <div class="card">
            <div class="icon">🎓</div>
            <h3>Formation informatique</h3>
            <p>Formation en Word, Excel, PowerPoint, Canva et Internet.</p>
        </div>

        <div class="card">
            <div class="icon">💻</div>
            <h3>Vente informatique</h3>
            <p>Vente d'ordinateurs, imprimantes et accessoires informatiques.</p>
        </div>

        <div class="card">
            <div class="icon">🛠️</div>
            <h3>Maintenance informatique</h3>
            <p>Installation de logiciels et assistance informatique.</p>
        </div>

        <div class="card">
            <div class="icon">🎊</div>
            <h3>Décoration</h3>
            <p>Création et accompagnement pour vos événements.</p>
        </div>

    </div>
</section>

<!-- PRESENTATION -->
<section class="about" id="apropos">
    <div class="section-title">
        <h2>À propos de nous</h2>
    </div>

    <p>
        CAMARA PRESTATIONS ET SERVICES est une entreprise
        spécialisée dans les services informatiques,
        la formation, l'infographie, la décoration et la
        commercialisation de matériel informatique.
        Notre objectif est de proposer des solutions
        adaptées aux besoins de nos clients.
    </p>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
    <div class="section-title">
        <h2>Contactez-nous</h2>
        <p>Retrouvez-nous sur nos plateformes.</p>
    </div>

    <div class="social">
        <a href="https://wa.me/" target="_blank">WhatsApp</a>
        <a href="https://t.me/" target="_blank">Telegram</a>
        <a href="https://facebook.com/" target="_blank">Facebook</a>
        <a href="https://tiktok.com/" target="_blank">TikTok</a>
    </div>
</section>

<footer>
    © 2026 CAMARA PRESTATIONS ET SERVICES.
    Tous droits réservés.
</footer>

</body>
</html>
