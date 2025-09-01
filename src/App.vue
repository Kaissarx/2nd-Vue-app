<template>
  <div id="app" class="container">
    <!-- Navbar -->
    <NavBar :cart-count="cartCount" />

    <!-- Products -->
    <h1 class="mb-5 text-center">Shoopiy</h1>
    <h2 class="mb-5 mt-3 text-center">Check Our Products</h2>
    <div class="row g-4 mt-5">
    
        <ProdCard v-for="item in products" :key="item.id" :product="item" :discount="discount" @addToCart="addToCart" />

    </div>
  </div>
</template>


<script>
import NavBar from './components/Navbar.vue';
import ProdCard from './components/ProductCard.vue';


export default {
  components: {
    NavBar, ProdCard
  },
  data() {
    return {
      cartCount: 0,
      products: [
        { id: 1, name: 'Laptop Pro 14', price: 1200, inStock: true, description: 'Powerful 14-inch laptop for creators.', image: 'https://cdn.pixabay.com/photo/2018/02/10/18/16/apple-3144234_1280.jpg' },
        { id: 2, name: 'Wireless Headphones', price: 45, inStock: true, description: 'Lightweight, long battery life.', image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRPghLw0QJcQZ0wBgWps2RsDNE8RPs-_nE2WA&s' },
        { id: 3, name: 'Smartphone X', price: 899, inStock: true, description: 'Flagship camera and performance.', image: 'https://image.made-in-china.com/202f0j00UkNGbKngyAqj/Wholesale-Original-Phones-11-11PRO-X-Xs-Xr-Xs-Max-Original-Mobile-Phone-Unlocked-Smartphone.webp' },
        { id: 4, name: 'Mechanical Keyboard', price: 35, inStock: false, description: 'Tactile keys and compact layout.', image: 'https://i.pcmag.com/imagery/articles/044a4pYZNk91QwMe8l3DSM1-5..v1708624706.jpg' },
        { id: 5, name: 'Electric Scooter', price: 520, inStock: true, description: 'Eco-friendly urban transport.', image: 'https://images.unsplash.com/photo-1614226170075-d338afcd9c53?q=80&w=580&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' }

      ],
      showProducts: true,
      discount: 10,
      cart: []
    };
  }, methods: {
    addToCart(product) {
      this.cartCount++;
      this.cart.push(product);
      alert(`"${product.name}" added to your cart 🛒`);
    }
  }
}
</script>


<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  /* margin-top: 60px; */
}
</style>
