#  👀 Analyseren
Ik ga een page transition animatie maken die wordt getriggerd bij het navigeren naar een andere pagina.

### 👨‍💻 Techstack
* GSAP CDN - Animations
* @barba CDN - Page transitions

# 🎨 Ontwerpen
## Sketch
### Animation Trigger - Click on `<a> link </a>`
![IMG_5297](https://user-images.githubusercontent.com/70703948/225295955-a027253d-47d4-4177-8203-8d630b403a4d.JPG)
Bij het klikken op een van de links wordt de animatie getriggerd.

### Slide Animation
![IMG_5299](https://user-images.githubusercontent.com/70703948/225296003-b9eb209e-a70e-4c75-9067-223ae57af3f2.JPG)
Tijdens het switchen van route word de slide van links naar rechts geanimeerd.

### Content Animation
![IMG_5300](https://user-images.githubusercontent.com/70703948/225296023-fb28360a-5e79-4a8e-b361-a337f10e1d1e.JPG)
Na de slide wordt de content ook geanimeerd. De content begint op de blauwe streep en beweegt zich vloeien naar boven.


# 🔨 Bouwen
## Inladen van `CDN`
```HTML
    <script src="https://code.jquery.com/jquery-3.4.1.min.js"></script>
    <script src="https://unpkg.com/@barba/core"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.2.4/gsap.min.js"></script>
```

## `HTML`
```HTML
       <div class="load-container">
            <div class="loading-screen"></div>
       </div>

        <main data-barba="container" data-barba-namespace="home-section">
            <div class="header">
                <h1 class="title animate-this">
                    home page
                </h1>
                <div class="animate-this button">
                    <a href="about.html">go to about</a>
                </div>
            </div>
        </main>

```

## `JavaScript`
```JavaScript
function delay(n) {
    n = n || 2000;
    return new Promise((done) => {
        setTimeout(() => {
            done();
        }, n);
    });
}

function pageTransition() {
    const tl = gsap.timeline();
    tl.to(".loading-screen", {
        duration: 1.2,
        width: "100%",
        left: "0%",
        ease: "Expo.easeInOut",
    });

    tl.to(".loading-screen", {
        duration: 1,
        width: "100%",
        left: "100%",
        ease: "Expo.easeInOut",
        delay: 0.3,
    });
    tl.set(".loading-screen", { left: "-100%" });
}

function contentAnimation() {
    const tl = gsap.timeline();
    tl.from(".animate-this", { duration: 1, y: 30, opacity: 0, stagger: 0.4, delay: 0.2 });
}

$(function () {
    barba.init({
        sync: true,

        transitions: [
            {
                async leave(data) {
                    const done = this.async();

                    pageTransition();
                    await delay(1000);
                    done();
                },

                async enter(data) {
                    contentAnimation();
                },

                async once(data) {
                    contentAnimation();
                },
            },
        ],
    });
});
```


# ⚙️ Integreren

# ✨ Testen