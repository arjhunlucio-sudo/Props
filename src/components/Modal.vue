<script>
export default {
    props: {
        selectedProduct: {
            type: Object
        }
    },  
    methods: {
        closeModal() {
            this.$emit('cancelModal')
        },
        add() {
            this.$emit('addToCart', this.selectedProduct)
        }
    }
}
</script>

<template>
    <div class="flex justify-center bg-black/10 w-full h-auto">
        <div class="w-100 h-115 border fixed rounded-xl bg-white absolute top-50 p-4 ">
            <img class="w-90 h-60" :src="selectedProduct.image" alt="">
            <div>
                <h2 class="font-bold text-3xl">{{ selectedProduct.name }}</h2>
                <h3 class="font-semi-bold text-2xl ">{{ selectedProduct.price }}</h3>
                <div class="flex">
                    <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                        viewBox="0 0 24 24">
                        <path
                            d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
                    </svg>
                    <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                        viewBox="0 0 24 24">
                        <path
                            d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
                    </svg>
                    <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                        viewBox="0 0 24 24">
                        <path
                            d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
                    </svg>
                </div>
                <div>
                    <div class="flex-cols">
                        <button @click="add"
                            class="font-semi-bold cursor-pointer  text-xl border rounded-full p-1 w-90 mt-3 bg-blue-600 hover:text-white">Add
                            to cart</button>
                        <button @click="closeModal"
                            class="font-semi-bold text-xl border rounded-full p-1 w-90 mt-2 bg-red-600 hover:text-white">Cancel</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>