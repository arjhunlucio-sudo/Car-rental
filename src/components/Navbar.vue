<script>
</script>
<template>
  <div class="bg-black lg:bg-black sm:bg-teal-300 md:bg-teal-200  lg:w-full md:w-256 sm:w-255 flex items-center w-245">

    <div class=" flex justify-around gap-15 lg:gap-20  items-center ">
      <div class="flex mt-2 px-20">
        <img class=" rounded-full w-25 h-25 p-2"
          src="https://plus.unsplash.com/premium_photo-1683133734225-8e791bfdc92a?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NTV8fGNhciUyMHJlbnRhbHxlbnwwfHwwfHx8MA%3D%3D"
          alt="" srcset="">
        <h1 class="mt-8 text-rose-600 md:text-lg
                 md:w-46 lg:text-2xl lg:w-55 md:text-xl sm:w-55 text-2xl px-3 font-bold">ACars</h1>
      </div>
      <div class="flex align-center  text-lg lg:w-80 md:text-sml  text-blue-700 cursor-pointer">
        <h1 @click="navigate('Home')"
          class="border- cursor-pointer text-center rounded-md  dark:text-rose-600 dark:hover:bg-rose-800 hover:bg-blue-800 hover:text-white px-5 py-2"
          :class="activePage === 'Home' ? 'bg-sky-400' : 'bg-none'">Home
        </h1>
        <h1 @click="navigate('About')"
          class="border- cursor-pointer dark:hover:bg-rose-800 dark:text-rose-600 rounded-md hover:bg-blue-800 hover:text-white text-center px-5 py-2"
          :class="activePage === 'About' ? 'bg-sky-400' : 'bg-none'">About
        </h1>
        <h1 @click="navigate('Services')"
          class="border- cursor-pointer dark:hover:bg-rose-800 rounded-md dark:text-rose-600 hover:bg-blue-800 hover:text-white text-center px-5 py-2"
          :class="activePage === 'Services' ? 'bg-sky-400' : 'bg-none'">
          Services</h1>


        <h1 @click="navigate('Contact')"
          class="border- cursor-pointer dark:hover:bg-rose-800 dark:text-rose-600 rounded-md hover:bg-blue-800 hover:text-white text-center px-5 py-2"
          :class="activePage === 'Contact' ? 'bg-sky-400' : 'bg-none'">
          Contact</h1>
      </div>
      <button @click="showLoginbtn"
        class="rounded-full h-10 w-30 text-lg text-gray-500 cursor-pointer border border-4xl dark:hover:bg-rose-800 hover:bg-blue-800 hover:text-white dark:border-rose-800 dark:text-rose-600  border-blue-800">Rent
        Now</button>
    </div>
    <Modal v-if="showLogin" @closeModal="closeLogin" />
  </div>

</template>