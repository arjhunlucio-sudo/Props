<script >
import Nav from './components/Nav.vue';
import Home from './components/Home.vue';
import Modal from './components/Modal.vue';
import Cart from './components/Cart.vue';

export default{
  components:{
      Nav,
      Home,
      Modal,
      Cart

  },
  data(){
    return{
      showAddModal:false,
      currentPage: 'Home',
      cart: []
    }
  },
  methods:{
    addModal(){
      this.showAddModal=true;
    },
    changePage(page){
      this.currentPage = page;
    },
    add(product){
        this.cart.push({...product})
    }
  

  }
}

</script>

<template>
  <Nav @openAddModal="showAddModal= true" @goToPage="changePage"/>
  <Home v-if="currentPage === 'Home'" :addingProduct="showAddModal" @close-Modal="showAddModal = false" @addToCart="add"/>
  <Cart v-if="currentPage === 'Cart'" :cartItems="cart" />
</template>
