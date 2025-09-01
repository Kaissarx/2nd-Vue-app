<template>
        <div class="col-md-6 col-lg-4 col-12 text-center">
          <div class="card h-100 ">
            <img :src="product.image" class="card-img-top " :alt="product.name"
              style="height:200px; object-fit:contain; " />
            <div class="card-body">
              <h5 class="card-title fs-3 " :class="{ 'text-secondary': !product.inStock }">
                {{ product.name }}
              </h5>
              <p class="card-text fw-lighter">{{ product.description }}</p>
              <p class="card-text fw-medium">{{ product.price }} $</p>
              <p class="text-warning fw-medium fs-5" v-if="product.inStock && product.price < 50">
                Limited Stock
              </p>
              <p class="text-success fw-medium fs-5" v-else-if="product.inStock">
                In Stock
              </p>
              <p class="text-danger fw-medium fs-5" v-else>Out of Stock</p>
              <p v-if="discount > 0" class="text-info-emphasis fw-bold mb-2"><i
                  class="fa-solid fa-tags me-2"></i>Special discount: {{ discount }}% off today!</p>

              <button type="button" class="btn btn-primary mt-auto w-100" :disabled="!product.inStock"
                @click="$emit('addToCart', product)">
                <i class="fa-solid fa-cart-plus me-2"></i>
                Add to Cart
              </button>
            </div>
          </div>
        </div>
</template>


<script>
export default {
  name: 'ProdCard',
  props: ['product', 'discount'],
  emits: ['addToCart'],
  data() {
    return {
      showProducts: true
    }
  }
}
</script>