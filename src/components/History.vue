<script>
export default {
    props: {
        historyItems: {
            type: Array
        },
    }
}
</script>

<template>
    <div class="w-full h-auto absolute space-between top-42">
        <h1 class="px-10 text-black text-shadow-lg font-black text-5xl">Purchase History</h1>
        <div class="p-2 mt-2">
            <div class="flex gap-69 px-20  bg-black h-10">
                <h1
                    class="flex items-center hover:scale-106 hover:shadow-xl/10 rounded-xl text-lg text-white cursor-pointer">
                    Product Name</h1>
                <h1
                    class="flex items-center hover:scale-106 hover:shadow-xl/10 px-5 rounded-xl text-lg text-white cursor-pointer">
                    Image</h1>

                <h1
                    class="flex items-center px-4 hover:scale-106 hover:shadow-xl/10 rounded-xl text-lg text-white cursor-pointer">
                    Price</h1>
                <h1
                    class="flex items-center hover:scale-106 hover:shadow-xl/10 rounded-xl text-lg text-white cursor-pointer">
                    Quantity</h1>

            </div>
        </div>
        <div class="p-2">
            <div class="w-full h-30 ">
                <div v-for="history in historyItems"
                    class="flex mt-4 border-3 border-pink-800 bg-pink-100 w-full gap-55 px-15">
                    <h1 class="text-xl font-bold">{{ history.name }}</h1>
                    <img class="w-50 h-50" :src="history.image" alt="">
                    <h1 class="text-xl font-bold">{{ history.price }}</h1>
                    <h1 class="px-24 text-xl font-bold">1</h1>
                </div>
            </div>
        </div>
    </div>
</template>
