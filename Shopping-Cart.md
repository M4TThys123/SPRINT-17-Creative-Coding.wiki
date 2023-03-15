#  👀 Analyseren
Ik ga een Shopping Cart maken om te experimenteren met de Vue.js functies. Omdat ik dit project al gestart ben in vanilla HTML, CSS & JavaScript ga ik experimenteren hoe ik `Vue.js` kan gebruiken als CDN.

### 👨‍💻 Techstack
* Vue.js CDN
* Vanilla HTML, CSS & JavaScript

# 🎨 Ontwerpen
### Sketch
![IMG_5298](https://user-images.githubusercontent.com/70703948/225293504-128c1f29-36cc-4a11-80fa-5e5a1e191169.JPG)

# 🔨 Bouwen
## Navigatie
Gebruik gemaakt van Vue while loop om de nav `dynamische` te tonen.
### `HTML`
```HTML
 <nav id="nav" class="nav-bar pl-4 pr-4">
        <img v-bind:src="logo" alt="" class="nav-img">

        <ul>
            <li v-for="nav in navigaion">
                <a :href="nav.url" class="nav-ancor">{{ nav.name }}</a>
            </li>
        </ul>
    </nav>
```

### `JavaScript`
```JavaScript
const nav = new Vue({
    el: '#nav',
    data: {
        // Logo
        logo: './assets/logo/Orderli.png',

        // Nav list
        navigaion: [
            {
                url: '/',
                name: 'Home'
            },
            {
                url: '/about',
                name: 'Diensten'
            },
            {
                url: '/about',
                name: 'Partners'
            },
            {
                url: '/about',
                name: 'About'
            },
        ]
    }
})
```

## Product `Component`
### `HTML`
```HTML
    <Product premium="premium"></Product>
```

### `JavaScript`
```JavaScript
Vue.component('product', {
    props: {
        premium: {
            type: Boolean,
            required: true,
        }
    },
    template: `
      <div class="product">
      <!--        Product image-->
      <div class="product-image">
        <img v-bind:src="image"
             alt="product image"
             class="product-img">
      </div>

      <div class="product-info">
        <!--            Title-->
        <h1>{{ title }}</h1>

        <!--            In stock-->
        <div>
          <p v-if="inventory > 10">In Stock</p>
          <p v-else-if="inventory <= 10 && inventory > 0">Almost Sold Out!</p>
          <p v-else>Out of stock</p>
          <p>Shipping is: {{ shipping }}</p>
        </div>

        <div>
          <p v-show="inventory > 1">{{ description }}</p>

          <ul>
            <li v-for="detail in details">{{ detail }}</li>
          </ul>

          <!--            Kleuren selecteren    -->
          <div class="d-flex mb-1">
            <div v-for="(variant, index) in variants"
                 :key="variant.id"
                 class="color-box mr-1"
                 :style="{ backgroundColor: variant.color}"
                 @mouseover="updateProduct(index)">
            </div>
          </div>

          <!--            Deze manier wekt niet geen idee waarom-->
          <button v-on:click="addToCart"
                  :disabled="!inStock"
                  :class="{ disabledButton: !inStock}">Add to cart
          </button>


          <!--            <button v-on:click="cart += 1">Add to cart</button>-->
          <div class="d-flex">
            <button v-on:click="decrementCart">-</button>

            <div class="cart">
              <p>Cart ({{ cart }})</p>
            </div>
          </div>
        </div>
      </div>
      </div>
    `,
    // Data
    data() {
        return {
            // Infomratie
            product: 'Socks',
            brand: 'JBI',
            description: 'A pair of warm fuzzy socks',
            inventory: 11,

            // Foto
            // image: './assets/sock.jpeg',
            selectedVariant: 0,

            // Eigenschappen
            details: ['80% cutton', '20 poleyester', 'Top-G'],
            variants: [
                {
                    id: 0,
                    color: 'green',
                    variantsImage: './assets/sock.jpeg',
                    variantQuantity: 10

                },
                {
                    id: 1,
                    color: 'blue',
                    variantsImage: './assets/sock-blue.jpeg',
                    variantQuantity: 0
                }
            ],

            // Winkelwagen
            cart: 0,
        }
    },
    // Functies
    methods: {
        addToCart: function () {
            this.cart += 1
        },
        decrementCart: function () {
            if (this.cart > 0) {
                this.cart--;
            }
        },
        updateProduct: function (index) {
            this.selectedVariant = index
            console.log(index)
        }
    },

    // Samenvoeging
    // het is een variabele die meer bij elkaar optelt
    // Voordeel is dat hij het automatisch ziet als er aanpassingen komen.
    computed: {
        title() {
            return this.brand + ' ' + this.product
        },
        image() {
            return this.variants[this.selectedVariant].variantsImage
        },
        inStock() {
            return this.variants[this.selectedVariant].variantQuantity
        },

    }
})

```

# ⚙️ Integreren

# ✨ Testen