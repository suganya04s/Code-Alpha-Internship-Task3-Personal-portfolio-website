# Code-Alpha-Internship-Task3-Personal-portfolio-website

## index.html
``` 
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Suganya R | Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navbar -->

    <nav>
        <h2>Suganya R</h2>

        <ul id="menu">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>

        <button id="menuBtn">☰</button>
    </nav>


    <!-- Home -->


<section id="home" class="home">

    <div class="home-content">

        <p class="intro">HELLO, I'M</p>

        <h1>Suganya R</h1>

        <h2> Frontend Web Developer</h2>

        <p class="description">
            A passionate fresher interested in frontend web development
            and creating responsive, user-friendly websites using
            HTML, CSS, JavaScript and React.js.
        </p>

        <p class="description">
            Looking for an opportunity to start my career, apply my
            technical skills and grow as a developer.
        </p>

        <div class="home-buttons">

            <a href="#projects" class="btn">
                View My Projects
            </a>

            <a href="./Suganya%20R.resume.pdf" download class="btn resume-btn">
                Download Resume
            </a>

        </div>

    </div>

</section>

    <!-- About -->

 <section id="about" class="about">

     <h2 class="title">About Me</h2>

   <div class="about-box">

    <h3>Who Am I?</h3>

    <p>
        I am a Computer Science and Engineering graduate
        and a passionate fresher interested in frontend web
        development. I enjoy creating  responsive
        and user-friendly websites.
    </p>

    <p>
        I have developed projects using HTML, CSS,
        JavaScript, React.js, Java and MySQL, and I am
        looking forward to starting my career in the
        software industry.
    </p>

</div>
        <div class="about-box">

    <h3>Education</h3>

    <p>
        <b>Degree:</b> B.E. Computer Science and Engineering
    </p>

    <p>
        <b>College:</b> Sethu Institute of Technology
    </p>

    <p>
        <b>Status:</b> Graduate
    </p>

    <p>
        <b>Career Interest:</b> Frontend Web Development
    </p>

</div>
    </section>


    <!-- Skills -->

    <section id="skills">

        <h2 class="title">My Skills</h2>

        <div class="skills">

            <div class="skill">HTML5</div>

            <div class="skill">CSS3</div>

            <div class="skill">JavaScript</div>

            <div class="skill">Bootstrap</div>

            <div class="skill">React.js</div>

            <div class="skill">Java</div>

            <div class="skill">MySQL</div>

            <div class="skill">Git & GitHub</div>

        </div>

    </section>


    <!-- Projects -->

    <section id="projects">

        <h2 class="title">My Projects</h2>


            <div class="project">

                <h3>E-Commerce Website</h3>

                <p>
                    A responsive e-commerce website with product
                    sections and a simple user-friendly interface.
                </p>

                <p>
                    <b>Technologies:</b>
                    HTML, CSS, JavaScript, Bootstrap
                </p>

                <a href="#" class="project-btn">
                    View Project
                </a>

            </div>


            <div class="project">

                <h3>SQL E-Commerce Project</h3>

                <p>
                    A MySQL database project for managing products,
                    customers, orders and sales using SQL queries.
                </p>

                <p>
                    <b>Technologies:</b>
                    MySQL, SQL
                </p>

                <a href="#" class="project-btn">
                    View Project
                </a>

            </div>

        </div>

    </section>


    <!-- Resume -->

    <section id="resume">

        <h2 class="title">My Resume</h2>

        <p>
            You can download my resume to know more about my
            education, skills, certifications and projects.
        </p>

        <a href="./Suganya%20R.resume.pdf" download class="btn">
            Download Resume
        </a>

    </section>


    <!-- Contact -->

    <section id="contact">

        <h2 class="title">Contact Me</h2>

        <div class="contact">

            <p>
                <b>Email:</b> rsuganyachand@gmail.com
            </p>

            <p>
                <b>GitHub:</b>
                <a href="https://github.com/suganya04s"
                   target="_blank">
                    github.com/suganya04s
                </a>
            </p>

            <p>
                <b>LinkedIn:</b>
                <a href="https://www.Linkedin.com/in/suganyar2004" target="_blank">
                    My LinkedIn Profile
                </a>
            </p>

        </div>

    </section>


    <!-- Footer -->

    <footer>

        <p>
            © 2026 Suganya R| Portfolio
        </p>

    </footer>


    <script src="script.js"></script>

</body>

</html>
```

## style.css

```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5f7fb;
    color: #222;
}


/* Navbar */

nav {
    height: 70px;
    background-color: #ffffff;

    display: flex;
    align-items: center;
    justify-content: space-between;

    padding: 0 8%;

    position: sticky;
    top: 0;

    z-index: 100;
}

nav h2 {
    color: #2563eb;
}

nav ul {
    font-size:16px;
    display: flex;
    gap: 30px;
    list-style: none;
}

nav a {
    text-decoration: none;
    color: #333;
    font-weight: bold;
}

nav a:hover {
    color: #2563eb;
}

#menuBtn {
    display: none;
    border: none;
    background: none;
    font-size: 25px;
}


/* Common Section */

section {
    padding: 80px 8%;
    text-align: center;
}

.title {
    font-size: 32px;
    color: #2563eb;
    margin-bottom: 40px;
}


/* Home */



/* ================= HOME ================= */

.home {
    min-height: calc(100vh - 70px);

    display: flex;
    align-items: center;
    justify-content: center;

    text-align: center;

    padding: 80px 20px;

    background: linear-gradient(
        135deg,
        #eef4ff,
        #ffffff
    );
}

.home-content {
    max-width: 800px;

    animation: fadeIn 1s ease;
}


/* Small Introduction */

.intro {
    color: #2563eb;

    font-size: 15px;
    font-weight: bold;

    letter-spacing: 3px;

    margin-bottom: 12px;
}


/* Name */

.home h1 {
    font-size: 65px;

    color: #1e293b;

    margin-bottom: 10px;
}


/* Role */

.home h2 {
    font-size: 28px;

    color: #475569;

    margin-bottom: 25px;
}

.home h2 span {
    color: #2563eb;
}


/* Description */

.description {
    max-width: 700px;

    margin: 0 auto 12px;

    color: #64748b;

    font-size: 16px;

    line-height: 1.8;
}


/* Buttons */

.home-buttons {
    margin-top: 30px;

    display: flex;

    justify-content: center;

    gap: 15px;
}


.btn {
    display: inline-block;

    padding: 13px 25px;

    background-color: #2563eb;

    color: white;

    text-decoration: none;

    border-radius: 6px;

    font-weight: bold;

    border: 2px solid #2563eb;

    transition: 0.3s;
}


.btn:hover {
    background-color: #174bb5;

    border-color: #174bb5;

    transform: translateY(-3px);

    box-shadow: 0 8px 18px rgba(37, 99, 235, 0.25);
}


/* Resume Button */

.resume-btn {
    background-color: transparent;

    color: #2563eb;
}


.resume-btn:hover {
    background-color: #2563eb;

    color: white;
}


/* Home Animation */

@keyframes fadeIn {

    from {
        opacity: 0;
        transform: translateY(25px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }

}


/* ================= MOBILE ================= */

@media (max-width: 768px) {

    .home {
        min-height: calc(100vh - 70px);

        padding: 60px 20px;
    }

    .home h1 {
        font-size: 45px;
    }

    .home h2 {
        font-size: 22px;
    }

    .description {
        font-size: 15px;
    }

    .home-buttons {
        flex-direction: column;

        align-items: center;
    }

    .btn {
        width: 210px;
    }

}


@media (max-width: 450px) {

    .home h1 {
        font-size: 38px;
    }

    .home h2 {
        font-size: 19px;
    }

    .intro {
        font-size: 13px;
    }

}

/* About */

.about {
    display: flex;
    justify-content: center;
    gap: 30px;
    flex-wrap: wrap;
    
}

.about-box {
    width: 100%;

    background-color: white;

    padding: 30px;

    border-radius: 10px;

    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);

    text-align: left;

     transition: 0.3s;


}
.about-box:hover{
     transform: translateY(-7px);
}

.about-box h3 {
    color: #2563eb;
    margin-bottom: 15px;
}

.about-box p {
    line-height: 1.7;
    margin-bottom: 10px;
}


/* Skills */

#skills {
    background-color: #eef4ff;
}

.skills {
    max-width: 800px;

    margin: auto;

    display: grid;

    grid-template-columns: repeat(4, 1fr);

    gap: 20px;
}

.skill {
    background-color: white;

    padding: 20px;

    border-radius: 8px;

    font-weight: bold;

    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.08);

    transition: 0.3s;
}

.skill:hover {
    background-color: #2563eb;
    color: white;

    transform: translateY(-5px);
}


/* Projects */

.projects {
    max-width: 1100px;

    margin: auto;

    display: grid;

    grid-template-columns: repeat(2, 1fr);

    gap: 25px;
}

.project {
    background-color: white;

    padding: 25px;

    border-radius: 10px;

    text-align: left;

    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);

    transition: 0.3s;

    margin-top: 10px;
}

.project:hover {
    transform: translateY(-7px);
}

.project h3 {
    color: #2563eb;

    margin-bottom: 15px;
}

.project p {
    line-height: 1.6;

    margin-bottom: 12px;

    color: #555;
}

.project-btn {
    display: inline-block;

    margin-top: 10px;

    color: #2563eb;

    font-weight: bold;

    text-decoration: none;
}

.project-btn:hover {
    text-decoration: underline;
}


/* Resume */

#resume {
    background-color: #eef4ff;
}

#resume p {
    margin-bottom: 20px;
}


/* Contact */

.contact {
    background-color: white;

    max-width: 600px;

    margin: auto;

    padding: 30px;

    border-radius: 10px;

    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
}

.contact p {
    margin: 15px;
}

.contact a {
    color: #2563eb;
}


/* Footer */

footer {
    background-color: #222;

    color: white;

    text-align: center;

    padding: 20px;
}


/* Responsive Design */

@media (max-width: 768px) {

    nav ul {
        display: none;

        position: absolute;

        top: 70px;
        left: 0;

        width: 100%;

        background-color: white;

        flex-direction: column;

        text-align: center;

        padding: 20px;
    }

    nav ul.show {
        display: flex;
    }

    #menuBtn {
        display: block;
    }

    .home {
        flex-direction: column-reverse;

        text-align: center;

        justify-content: center;

        gap: 40px;
    }

    .home h1 {
        font-size: 40px;
    }

    .home-image {
        width: 200px;
        height: 200px;

        font-size: 70px;
    }

    .skills {
        grid-template-columns: repeat(2, 1fr);
    }

    .projects {
        grid-template-columns: 1fr;
    }

    .about-box {
        width: 100%;
    }

}


@media (max-width: 500px) {

    section {
        padding: 60px 5%;
    }

    .skills {
        grid-template-columns: 1fr;
    }

    .home h1 {
        font-size: 35px;
    }

    .btn {
        display: block;
        margin: 10px auto;
        width: 200px;
    }

}

```
## script.js

``` 
// Get menu button

const menuBtn = document.getElementById("menuBtn");

const menu = document.getElementById("menu");


// Open and close menu

menuBtn.addEventListener("click", function () {

    menu.classList.toggle("show");

});


// Close menu when clicking a link

const links = document.querySelectorAll("nav a");

links.forEach(function (link) {

    link.addEventListener("click", function () {

        menu.classList.remove("show");

    });

});
```
