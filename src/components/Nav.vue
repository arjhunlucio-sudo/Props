<script>
export default {
    data() {
        return {
            searchBar: '',
        }
    },
    methods: {
        addModal() {
            this.$emit('openAddModal')
        },
        navigate(page) {
            this.$emit('goToPage', page)
        },
        search() {
            this.$emit('search', this.searchBar)
        }
    },
}
</script>

<template>
    <div class="fixed z-50 ">

        <div class="bg-sky-300 w-full h-10">
            <div class="flex items-center  justify-between p-2 px-70">
                <div class="flex gap-2 ">
                    <h1><span class="font-bold">Affiliate</span> <span class="text-sm">Earn Up to 20%</span></h1>
                    <svg class="w-6 h-6 text-black dark:text-black" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24">
                        <path stroke="currentColor" stroke-linecap="round" stroke-width="2"
                            d="m21 21-3.5-3.5M17 10a7 7 0 1 1-14 0 7 7 0 0 1 14 0Z" />
                    </svg>
                </div>
                <div class="flex gap-2">
                    <svg class="w-6 h-6 text-gray-800 dark:text-black" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                        viewBox="0 0 24 24">
                        <path fill-rule="evenodd"
                            d="M5 4a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V4Zm12 12V5H7v11h10Zm-5 1a1 1 0 1 0 0 2h.01a1 1 0 1 0 0-2H12Z"
                            clip-rule="evenodd" />
                    </svg>
                    <h1><span class="font-bold">Download app</span> <span class="text-sm">$200 Off Free Shipping</span>
                    </h1>
                </div>
                <div class="flex gap-2">
                    <h1><span class="font-bold">Exclusive Payment Offers</span> <span class="text-sm">Explore's
                            More</span>
                    </h1>
                </div>
            </div>
        </div>
        <div class="top-0 z-10 sticky  py-1 lg:py-2 h-34 w-full bg-transparent lg:relative z-50 dark:bg-sky-200">
            <nav class="z-10 sticky top-0 left-0 right-0 max-w-4xl xl:max-w-5xl mx-auto  lg:border-none lg:py-4">
                <div class="flex items-center justify-center">
                    <div class="flex">
                        <p class="text-2xl font-black w-80">ARJHUN'S PHONE SHOP</p>
                        <div class="flex px-20">
                            <input v-model="searchBar" @input="search"
                                class="border border-black border-2 w-100 h-10 rounded-md text-white" type="text"
                                placeholder="Search">
                        </div>
                        <div class="flex gap-2">
                            <svg @click="navigate('Home')"
                                class="w-9 h-9 cursor-pointer hover:text-white text-gray-800 dark:text-black"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="m4 12 8-8 8 8M6 10.5V19a1 1 0 0 0 1 1h3v-3a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v3h3a1 1 0 0 0 1-1v-8.5" />
                            </svg>

                            <svg class="w-9 h-9 cursor-pointer  hover:text-white text-gray-800 dark:text-black"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-width="2"
                                    d="M7 17v1a1 1 0 0 0 1 1h8a1 1 0 0 0 1-1v-1a3 3 0 0 0-3-3h-4a3 3 0 0 0-3 3Zm8-9a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" />
                            </svg>

                            <svg @click="navigate('Cart')"
                                class="w-9 h-9  cursor-pointer hover:text-white text-gray-800 dark:text-black"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M5 4h1.5L9 16m0 0h8m-8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm-8.5-3h9.25L19 7H7.312" />
                            </svg>
                            <svg class="w-9 h-9 cursor-pointer  hover:text-white text-gray-800 dark:text-black"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M12.01 6.001C6.5 1 1 8 5.782 13.001L12.011 20l6.23-7C23 8 17.5 1 12.01 6.002Z" />
                            </svg>
                            <svg class="w-9 h-9 cursor-pointer  hover:text-white text-gray-800 dark:text-black"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M14.079 6.839a3 3 0 0 0-4.255.1M13 20h1.083A3.916 3.916 0 0 0 18 16.083V9A6 6 0 1 0 6 9v7m7 4v-1a1 1 0 0 0-1-1h-1a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1Zm-7-4v-6H5a2 2 0 0 0-2 2v2a2 2 0 0 0 2 2h1Zm12-6h1a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2h-1v-6Z" />
                            </svg>
                            <svg @click="navigate('History')"
                                class="w-9 h-9 cursor-pointer  hover:text-white text-gray-800 dark:text-black"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M9 10V6a3 3 0 0 1 3-3v0a3 3 0 0 1 3 3v4m3-2 .917 11.923A1 1 0 0 1 17.92 21H6.08a1 1 0 0 1-.997-1.077L6 8h12Z" />
                            </svg>
                        </div>
                    </div>
                </div>
            </nav>
            <div class="w-full px-1 bg-sky-100 h-10 text-center mt-5">
                <div class="flex gap-10 ">
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Sony</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Sale</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Nokia</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">mac</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Apple</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Vivo</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Realme</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Samsung</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Dell</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Oppo</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Xiaomi</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Readme</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Poco</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Huawei</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">motorola</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Honor</h1>
                    <h1 class="text-black hover:underline hover:text-white text-lg cursor-pointer">Berrys</h1>
                </div>
            </div>
        </div>
    </div>
</template>
