<script>
export default {
  props: {
    cartItems: {
      type: Array
    }
  },
  methods: {  
    checkOut(item) {
      this.$emit('history', item)
    }
  }
}

</script>
<template>
  <div class="flex justify-center absolute top-41  w-full h-15 items-center gap-3">
    <button class="text-xl hover:underline hover:text-white cursor-pointer">Cart ></button>
    <button class="text-xl hover:underline hover:text-white cursor-pointer text-gray-500">Place Order ></button>
    <button class="text-xl hover:underline hover:text-white cursor-pointer text-gray-500">Pay ></button>
    <button class="text-xl hover:underline hover:text-white cursor-pointer text-gray-500">Order Complete  
      ></button>
  </div>
  <div class=" absolute top-28 gap-5 w-full p-25 h-auto">
    <h1 class="font-black text-5xl">YOUR CART</h1>
    <div class="grid grid-cols-3 grid-rows-2">
      <div class="flex   border-3 border-pink-300 bg-white w-100 gap-3 mt-5" v-for="item in cartItems">
        <img :src="item.image" alt="" class="w-30 h-30">
        <div class="flex-cols">
          <h1 class="text-2xl">{{ item.name }}</h1>
          <h1 class="text-xl">{{ item.price }}</h1>
          <div class="flex">
            <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
              xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
            </svg>
            <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
              xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
            </svg>
            <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
              xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
            </svg>
          </div>
          <div class="flex gap-3 justify-center mt-1 ">
            <button @click="checkOut(item)"
              class="bg-blue-200 rounded-full w-30 hover:scale-106 hover:shadow-xl/10 rounded-xl cursor-pointer hover:text-white">Place Order</button>
            <button
              class="bg-red-200 rounded-full w-30 hover:scale-106 hover:shadow-xl/10 rounded-xl cursor-pointer hover:text-white">Cancel
              Order</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>