#  👀 Analyseren
Ik ga een skeleton loader de de presieved performance zal verbeteren. Ik ga simpel beginnen in html, daarna ga ik dit in Svelte bouwen.

### 👨‍💻 Techstack
* Vanila HTML, CSS & JavaScript (versie 1)
* Svelte Kit
* 🖥️ VSCode

Voor het kleuren thema van mijn opdracht heb ik de  mozilla web docs website gebruikt voor inspiratie.
[🌐 Link](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)


# 🎨 Ontwerpen
### Sketch
![Skeleton-Loader Schets](https://user-images.githubusercontent.com/70703948/208908376-ae8d2fc0-8fe6-41cb-846e-4377235f5b08.png)


### Skeleton loader + loaded state
![Skeleton-Loader digitaal](https://user-images.githubusercontent.com/70703948/208908389-ee318d02-b88b-4367-bae5-c17ee1e6247d.png)

# 🔨 Bouwen
## Versie 1 (`Vanila HTML, CSS & JavaScript`)
`branch`
```bash
git checkout YouTube/Skeleton-loader
```

### Sceleton loader template
```HTML
    <template id="card-template">
      <div class="card">
        <div class="header">
          <img
            class="header-img skeleton"
            src="https://source.unsplash.com/100x100/?nature"
          />
          <div class="title" data-title>
            <div class="skeleton skeleton-text"></div>
            <div class="skeleton skeleton-text"></div>
          </div>
        </div>
        <div data-body>
          <div class="skeleton skeleton-text"></div>
          <div class="skeleton skeleton-text"></div>
          <div class="skeleton skeleton-text"></div>
          <div class="skeleton skeleton-text"></div>
        </div>
      </div>
    </template>
```

```CSS
:root{
    --skeleton-color-light:  hsl(200, 20%, 70%);
    --skeleton-color-dark:  hsl(200, 20%, 95%);
}
.skeleton {
  opacity: 0.7;
  animation: skeleton-loading 1s linear infinite alternate;
}

.skeleton-text {
  width: 100%;
  height: 0.5rem;
  margin-bottom: 0.25rem;
  border-radius: 0.125rem;
}

.skeleton-text:last-child {
  margin-bottom: 0;
  width: 80%;
}

@keyframes skeleton-loading {
  0% {
    background-color: var(--skeleton-color-light);
  }

  100% {
    background-color: var(--skeleton-color-dark);
  }
}

img {
    width: 50px;
    height: 50px;
}
```

## Versie 2 (`Svelte`)
`branch`
```bash
git checkout Svelte/Skeleton-loader
```



# ⚙️ Integreren

# ✨ Testen