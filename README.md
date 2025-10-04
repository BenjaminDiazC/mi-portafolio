<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Portfolio</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f4f4f4; }
        header { background: #333; color: #fff; padding: 20px 0; text-align: center; }
        nav { margin: 20px 0; text-align: center; }
        nav a { color: #333; text-decoration: none; margin: 0 15px; font-weight: bold; }
        section { max-width: 800px; margin: 40px auto; background: #fff; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);}
        h1, h2 { margin-top: 0; }
        .projects { list-style: none; padding: 0; }
        .projects li { margin-bottom: 20px; }
        footer { text-align: center; padding: 20px 0; background: #333; color: #fff; margin-top: 40px; }
    </style>
</head>
<body>
    <header>
        <h1>Benjamin's Portfolio</h1>
        <p>Web Developer & Designer</p>
    </header>
    <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
    <section id="about">
        <h2>About Me</h2>
        <p>Hello! I'm Benjamin, a passionate web developer specializing in creating beautiful and functional websites. Welcome to my portfolio!</p>
    </section>
    <section id="projects">
        <h2>Projects</h2>
        <ul class="projects">
            <li>
                <strong>Project One</strong><br>
                <span>A responsive website for a local business.</span>
            </li>
            <li>
                <strong>Project Two</strong><br>
                <span>Personal blog built with HTML, CSS, and JavaScript.</span>
            </li>
        </ul>
    </section>
    <section id="contact">
        <h2>Contact</h2>
        <p>Email: <a href="mailto:benjamin@example.com">benjamin@example.com</a></p>
    </section>
    <footer>
        &copy; 2024 Benjamin. All rights reserved.
    </footer>
</body>
</html>
