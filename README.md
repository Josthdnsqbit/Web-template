# Web-template
The template for a simplistic web design, I will be posting more in the future
(CODE IS IN HTML WITH A BIT OF DJANGO)
# Web-template. The template for a simplistic web design, I will be posting more in the future. Code is in HTML with a bit of Django magic: 

<body>
    <div class="page-wrapper">

        <div class="main-content">
            <div class="card">
                <h1>[Whoever's whatever]</h1>
                <p>Welcome to the digital version of my room. I specialize in providing websites in your desired theme.</p>
                <p>Contact: <span class="email">[your email]</span></p>
            </div>
        </div>

        <div class="sidebar">
            <h3>About Me</h3>
            <p>[Here you put wtv u want]</p>
            <hr>
          <a href="{% url 'about' %}" class="sidebar-link">Read full bio →</a>
        </div>

    </div>
</body>

<style>
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background-color: #f0f2f5;
        margin: 0;
        padding: 40px;
        display: flex;
        justify-content: center;
    }

    .page-wrapper {
        display: grid;
        grid-template-columns: 2fr 1fr; /* Main side is twice as big as sidebar */
        gap: 30px;
        max-width: 1000px;
        width: 100%;
    }

    /* The Main Part */
    .card {
        background: white;
        padding: 40px;
        border-radius: 12px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.05);
        border-left: 5px solid #007bff; /* Adds a nice professional accent line */
    }

    /* The Sidebar */
    .sidebar {
        background: #ffffff;
        padding: 25px;
        border-radius: 12px;
        height: fit-content; /* Only as tall as the text inside */
        border: 1px solid #e1e4e8;
    }

    h1 { font-size: 2.5rem; margin-bottom: 10px; color: #1a1a1a; }
    h3 { margin-top: 0; color: #444; border-bottom: 2px solid #f0f2f5; padding-bottom: 10px; }

    .email { color: #007bff; font-weight: bold; }

    .sidebar-link {
        color: #007bff;
        text-decoration: none;
        font-size: 0.9rem;
        font-weight: 600;
    }

    /* Responsive: Stacks them on small screens */
    @media (max-width: 768px) {
        .page-wrapper {
            grid-template-columns: 1fr;
        }
    }
</style>
