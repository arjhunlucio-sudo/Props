<script>
export default {   
    data() {
        return {
            brandName:''
        }
    },
    methods: {
        closeModal(){
            this.$emit('closeAddModal')
        },
        add(){
            this.$emit('submitProduct',{name: this.brandName, image: this.brandImage, price: this.brandPrice})
        }
    }
}
</script>

<template>
    <div class="flex justify-end px-40 bg-black/10 w-full h-auto">
        <div class="w-80 h-90 border-3 bg-gray-900 rounded-xl bg-white absolute top-30  p-4 ">
            <div class="mt-3 ">
                <div class-="flex-cols mt-3">
                    <input v-model="brandImage" class="border h-13 rounded-full p-2 w-70" type="text" placeholder="product image link">
                    <input v-model="brandPrice" class="border h-13 mt-3 rounded-full p-2 w-70" type="text" placeholder="Price">
                    <input v-model="brandName" class=" border h-13 mt-3 rounded-full p-2 w-70" type="text" placeholder="name">
           
                    <button class="border h-14 hover:text-white  font-bold rounded-full bg-blue-600 mt-2 p-2 w-70" @click="add">Add item</button>
                    <button class="border h-14 hover:text-white  font-bold rounded-full bg-red-600 mt-2 p-2 w-70" @click="closeModal">close</button>
                </div>
            </div>
        </div>
    </div>
</template>