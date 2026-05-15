<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue'

import { Navigation } from 'swiper/modules'

import 'swiper/css'
import 'swiper/css/navigation'

const swiperRef = ref();


const props = defineProps({

  items: {
    type: Array,
    default: () => []
  },

  slidesPerView: {
    type: Number,
    default: 3
  },
  showButton: {
    type: Boolean,
    default: true
  }
})
defineExpose({

  next(){
    swiperRef.value?.slideNext()
  },

  prev(){
    swiperRef.value?.slidePrev()
  }
})
function onSwiper(swiper){

  swiperRef.value = swiper
}
</script>

<template>

  <div class="slider-wrapper">

    <!-- BUTTONS -->

    <div class="slider-buttons" v-if="showButton">

      <button class="prev">
        ←
      </button>

      <button class="next">
        →
      </button>

    </div>

    <!-- SLIDER -->

    <Swiper
      @swiper="onSwiper"
      :modules="[Navigation]"

      :navigation="{
        nextEl: '.next',
        prevEl: '.prev'
      }"

      :space-between="24"

      :breakpoints="{
        320:{
          slidesPerView:1
        },

        768:{
          slidesPerView:2
        },

        1200:{
          slidesPerView:slidesPerView
        }
      }"
    >

      <SwiperSlide
        v-for="item in items"
        :key="item.id"
      >

        <!-- SLOT -->

        <slot :item="item" />

      </SwiperSlide>

    </Swiper>

  </div>

</template>

<style scoped>

.slider-wrapper{
  position:relative;
}

.slider-buttons{
  display:flex;
  justify-content:flex-end;
  gap:12px;

  margin-bottom:30px;
}

.slider-buttons button{
  width:48px;
  height:48px;

  border-radius:50%;

  border:2px solid orange;

  background:white;

  cursor:pointer;
}

</style>