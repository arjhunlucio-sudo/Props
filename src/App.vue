<script>
import Nav from './components/Nav.vue';
import Home from './components/Home.vue';
import Modal from './components/Modal.vue';
import Cart from './components/Cart.vue';
import History from './components/History.vue';
export default {
  components: {
    Nav,
    Home,
    Modal,
    Cart,
    History
  },
  data() {
    return {
      showAddModal: false,
      currentPage: 'Home',
      cart: [],
      searchBar: '',
      history: [],
    }
  },
  methods: {
    addModal() {
      this.showAddModal = true;
    },
    changePage(page) {
      this.currentPage = page;
    },
    add(product) {
      this.cart.push({ ...product })
    },
    handleSearch(search) {
      this.searchBar = search
    },
    handleCheckout(product) {
      this.history.push({ ...product })
    }
  }
  
}

</script>

<template>
  <Nav @openAddModal="showAddModal = true" @goToPage="changePage" @search="handleSearch" />
  <Home v-if="currentPage === 'Home'" :addingProduct="showAddModal" @close-Modal="showAddModal = false" @addToCart="add"
    :searchBar="searchBar" />
  <Cart v-if="currentPage === 'Cart'" :cartItems="cart" @history="handleCheckout" />
  <History v-if="currentPage === 'History'" :historyItems="history" />
</template>
