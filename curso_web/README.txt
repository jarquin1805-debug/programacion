<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Portafolio - Boanerges Osorio</title>
    <link rel="stylesheet" href="styles.css" />
</head>
<body>
    <header>
        <h1>Boanerges Francisco Osorio Perez</h1>
        <p>Soy aquel que se alza en la cima de todas las razas.</p>
    </header>
    <nav>
        <ul>
            <li><a href="#acerca">Sobre</a></li>
            <li><a href="#galeria">Galería</a></li>
            <li><a href="#contacto">Contacto</a></li>
        </ul>
    </nav>
    <main>
        <section id="acerca">
            <h2>Sobre mí</h2>
            <p>Soy un estudiante de ingenieria con muchas ganas de aprender muchas cosas nuevas</p>
            <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/GRNWbmCYVUc?si=-hGjSCiqFf77KxUH" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
        </section>
        <section id="galeria">
            <h2>Galería</h2>
            <div class="grid">
                <img src="images/obra1.jpg" alt="Obra 1" />
                <img src="images/obra2.jpg" alt="Obra 2" />
                <img src="images/obra3.jpg" alt="Obra 3" />
               
            </div>
        </section>
        <section id="contacto">
            <h2>Contacto</h2>
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1925.5113140847873!2d-86.26518229351599!3d12.127655665572986!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x8f7155fae8a613b5%3A0x913dae025d9a41c1!2sMetrocentro%20Fachada%20principal!5e0!3m2!1ses!2sni!4v1771273877417!5m2!1ses!2sni" width="300" height="300" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
            <form>
                <label>Nombre<br/>
                    <input type="text" name="nombre" placeholder="Tu nombre" />
                </label><br/>
                <label>Correo<br/>
                    <input type="email" name="email" placeholder="tu@correo.com" />
                </label><br/>
                <label>Mensaje<br/>
                    <textarea name="mensaje" placeholder="Tu mensaje"></textarea>
                </label><br/>
                <button type="submit">Enviar</button>
            </form>
        </section>
    </main>
    <footer>
        <p>© 2026 Boanerges Osorio</p>
    </footer>
</body>
</html>