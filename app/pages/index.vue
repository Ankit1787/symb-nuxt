<template>
  <main class="landing-page">
    <section class="hero-section">
      <div class="hero-copy">
        <h1>
          <span class="highlight"
            >Teach <img src="/assets/vector2.svg" alt="" class="underline" />
          </span>

          students worldwide
        </h1>
        <p>
          Amet nunc diam orci duis ut sit diam arcu, nec. Eleifend proin massa
          tincidunt viverra lectus pulvinar. Nunc ipsum est pellentesque turpis
          ultricies.
        </p>
        <div class="hero-actions">
          <a href="#signup" class="primary-button">Sign Up Now</a>
          <a href="#demo" class="text-button"
            ><span class="play-dot">▶</span> View Demo</a
          >
        </div>
        <div class="trusted-row">
          <span>Trusted by <br class="hidden-mobile" />leading companies</span>
          <div class="trusted-row-companies">
            <b v-for="logo in ['C', '◎', '✦', '◇', '❉']" :key="logo">{{
              logo
            }}</b>
          </div>
        </div>
      </div>

      <div class="hero-art">
        <img
          src="/assets/hero.png"
          alt="Student with books"
          class="hero-image"
        />
      </div>
    </section>

    <section class="tools-section">
      <div class="section-heading centered">
        <h2>
          All the
          <span class="highlight"
            >tools
            <img src="/assets/vector2.svg" alt="" class="underline" />
          </span>
          that you need
        </h2>
        <p>
          Sit elit feugiat turpis sed integer integer accumsan turpis. Sed
          suspendisse nec lorem mauris. Pharetra, eu imperdiet ipsum ultrices
          amet.
        </p>
      </div>
      <BrowserMockup :image="toolsImage" />
      <img src="/assets/Lines.svg" class="tools-section-lines" />
      <div class="app-row">
        <span v-for="app in apps" :key="app" class="app-icon">{{ app }}</span>
      </div>
      <img src="/assets/blob.svg" class="tools-section-right" />
      <img src="/assets/blob2.svg" class="tools-section-left" />
    </section>

    <section id="solutions" class="app-section">
      <div class="solution-heading">
        <h2>
          An
          <span class="highlight"
            >all-in-one
            <img src="/assets/vector2.svg" alt="" class="underline" />
          </span>
          app that makes it easier
        </h2>
        <ul>
          <li>Est et in pharetra magna adipiscing ornare aliquam.</li>
          <li>Tellus arcu sed consequat ac velit ut eu blandit.</li>
          <li>Ullamcorper ornare in et egestas dolor orci.</li>
        </ul>
        <a href="#more" class="text-button"
          >Find more about the app <span>→</span></a
        >
      </div>
      <div class="lesson-preview">
        <div class="lesson-preview-box">
          <BrowserMockup :image="lessonImage" compact />
          <img src="/assets/Icon.png" alt="Lesson Icon" class="play-icon" />
        </div>
        <div class="lesson-cards">
          <article v-for="lesson in lessons" :key="lesson.title">
            <span :class="['badge', lesson.kind]">{{ lesson.label }}</span>
            <h3>{{ lesson.title }}</h3>
            <p>{{ lesson.body }}</p>
            <button>Take Lesson</button>
          </article>
        </div>
      </div>
    </section>
    <section id="solutions" class="international-section">
      <div class="international-heading">
        <h2>Meet international students & teachers</h2>
        <p>
          Morbi sit egestas dignissim pharetra, sed amet. Tempus justo senectus
          risus ac vel, velit, nunc. Eget commodo eget in aliquam facilisi
          facilisi nec magna hendrerit. Placerat ipsum sit tellus urna, faucibus
          aenean lorem faucibus integer.
        </p>

        <a href="#more" class="text-button"
          >Find more about the app <span>→</span></a
        >
      </div>
      <div class="international-preview">
        <img
          src="/assets/Col.png"
          alt="Lesson Icon"
          class="international-preview-image"
        />
      </div>
    </section>
    <section id="solutions" class="feautures-section">
      <div class="feautures-section-box">
        <img
          src="/assets/feature1.png"
          alt="Features"
          class="features-section-image"
        />
        <img
          src="/assets/feature2.png"
          alt="Features"
          class="features-section-image"
        />
        <img
          src="/assets/feature3.png"
          alt="Features"
          class="features-section-image"
        />
      </div>
    </section>
    <section class="review-section">
      <div class="review-section-heading">
        <h2>What everyone says</h2>
        <div class="review-section-buttons">
          <button @click="prevSlide">
            <img
              src="/assets/arrow-left.png"
              alt="Previous"
              height="24"
              width="24"
            />
          </button>

          <button @click="nextSlide">
            <img
              src="/assets/arrow-right.png"
              alt="Next"
              height="24"
              width="24"
            />
          </button>
        </div>
      </div>
      <Slider
        ref="sliderRef"
        :items="reviews"
        buttonClass="testimonial"
        :spaceBetween="30"
        :showButton="false"
        :breakpoints="{
          320: {
            slidesPerView: 1,
          },

          768: {
            slidesPerView: 2,
          },

          1024: {
            slidesPerView: 3,
          },

          1440: {
            slidesPerView: 4,
          },
        }"
      >
        <template #default="{ item }: any">
          <div class="review-card">
            <!-- REVIEW TEXT -->

            <p class="review-text">
              {{ item.message }}
            </p>

            <!-- USER -->

            <div class="review-user">
              <img
                :src="item.image"
                :alt="item.name"
                class="review-user-image"
              />

              <div>
                <h4 class="review-user-name">
                  {{ item.name }}
                </h4>

                <p class="review-user-role">
                  {{ item.designation }}
                </p>
              </div>
            </div>
          </div>
        </template>
      </Slider>
    </section>
    <section id="solutions" class="all-features-section">
      <div class="all-features-heading">
        <h2>All the cool features</h2>
        <p>
          Mauris consequat, cursus pharetra et, habitasse rhoncus quis odio ac.
          In et dolor eu donec maecenas nulla. Cum sed orci, sit pellentesque
          quisque feugiat cras ullamcorper. Ultrices in amet, ullamcorper non
          viverra a, neque orci.
        </p>

        <a href="#more" class="text-button"
          >Find more about the app <span>→</span></a
        >
      </div>
      <div class="all-features-preview">
        <img
          src="/assets/right.png"
          alt="Lesson Icon"
          class="all-features-preview-image"
        />
      </div>
    </section>
    <section id="solutions" class="learning-section">
      <div class="learning-heading">
        <h2>Join a world of learning</h2>
        <p>Malesuada ut aliquam at ac est nisi, interdum etiam dignissim.</p>
        <p>Risus elit et fringilla habitant ut facilisi.</p>

        <button class="primary-button">Sign Up Now</button>
      </div>
      <picture>
        <!-- TABLET -->

        <source media="(min-width: 1023px)" srcset="/assets/peoples1.svg" />
        <!-- MOBILE -->

        <source media="(max-width: 768px)" srcset="/assets/peoples3.svg" />


        <!-- DESKTOP -->

        <img
          src="/assets/peoples1.svg"
          alt="People"
          class="learning-section-left-image"
        />
      </picture>
      <picture>
        <!-- MOBILE -->
        <source media="(min-width: 1023px)" srcset="/assets/peoples2.svg" />

        <source media="(max-width: 768px)" srcset="/assets/peoples4.svg" />

        <!-- TABLET -->


        <!-- DESKTOP -->

        <img
          src="/assets/peoples2.svg"
          alt="People"
          class="learning-section-right-image"
        />
      </picture>
    </section>
  </main>
</template>

<script setup lang="ts">
import BrowserMockup from "../components/BrowserMockup.vue";
const sliderRef = ref();
function nextSlide() {
  sliderRef.value?.next();
}

function prevSlide() {
  sliderRef.value?.prev();
}
const reviews = [
  {
    id: 1,
    name: "Ankit",
    designation: "Financial Concellor",
    message:
      "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec suscipit auctor dui, sed efficitur ipsum.",
  },
  {
    id: 2,
    name: "Rahul",
    designation: "Math Teacher",
    message:
      "Lacus vestibulum ultricies mi risus, duis non, volutpat nullam non. Magna congue nisi maecenas elit aliquet eu sed consectetur. Vitae quis cras vitae praesent morbi adipiscing purus consectetur mi.",
  },
  {
    id: 3,
    name: "Aman",
    designation: "Psychology Student",
    message:
      "Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
  },
  {
    id: 4,
    name: "Vikas",
    designation: "History Teacher",
    message:
      "Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.",
  },
];
const studentImage =
  "https://www.figma.com/api/mcp/asset/c4ac18a6-505a-4104-9ed1-d1bbcf2afa6e";
const teacherImage =
  "https://www.figma.com/api/mcp/asset/ad2a8bdd-85c1-43f9-b143-15c3c62c1ce6";
const toolsImage =
  "https://www.figma.com/api/mcp/asset/cb6c5f08-6304-4f90-aedd-1cf12347d4e1";
const lessonImage =
  "https://www.figma.com/api/mcp/asset/8f8826ac-5c68-403b-8ac8-39980990b9b6";

const apps = ["▣", "△", "G", "◉", "∞", "31", "↗", "≋", "⌘"];
const lessons = [
  {
    label: "Featured",
    kind: "featured",
    title: "The map of mathematics",
    body: "Egestas elit dui scelerisque ut eu purus aliquam vitae habitasse.",
  },
  {
    label: "Popular",
    kind: "popular",
    title: "Design for how people think",
    body: "Aliquam ut euismod condimentum elementum ultricies volutpat sit non.",
  },
  {
    label: "New",
    kind: "new",
    title: "International & commercial law",
    body: "Molestie integer eu arcu, mauris bibendum rhoncus imperdiet dui.",
  },
];
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700;800&display=swap");

* {
  box-sizing: border-box;
}
body {
  margin: 0;
  font-family: Roboto, Arial, sans-serif;
  color: #0f172a;
  background: #fff;
}
a,
button {
  font-family: inherit;
}
.landing-page {
  overflow: hidden;
}

.hero-section {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 80px;
  /* max-width: 1440px; */
  padding: 80px 80px;
  margin: 0 auto;
}

.app-section {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 80px;
  padding: 80px;
}

.international-section,
.all-features-section {
  display: flex;
  align-items: center;
  flex-direction: row-reverse;
  justify-content: space-between;
  gap: 80px;
  padding: 80px;
}
.review-section {
  padding: 80px 0 80px 80px;
}
.review-section-buttons {
  display: flex;
  gap: 24px;
  margin-right: 80px;
}
.review-section .user-card {
  width: 412px;
  height: 305px;
  border-radius: 20px;
  padding: 32px;
  background: #fff;
  box-shadow: 0px 0px 6px 0px rgba(0, 0, 0, 0.07);

  box-shadow: 0px 10px 15px -3px rgba(0, 0, 0, 0.1);
}
.review-section-buttons button:hover {
  transform: translateY(-2px);
}

/* CARD */

.review-card {
  background: white;
  margin: 20px;
  border-radius: 20px;

  padding: 32px;

  min-height: 320px;

  display: flex;
  flex-direction: column;
  justify-content: space-between;

  box-shadow:
    0 4px 10px rgba(0, 0, 0, 0.04),
    0 10px 30px rgba(0, 0, 0, 0.06);
}

/* REVIEW TEXT */

.review-text {
  font-size: 18px;
  line-height: 1.8;

  color: #334155;
}

/* USER */

.review-user {
  display: flex;
  align-items: center;
  gap: 16px;

  margin-top: 32px;
}

/* IMAGE */

.review-user-image {
  width: 56px;
  height: 56px;

  border-radius: 50%;

  object-fit: cover;

  flex-shrink: 0;
}

/* NAME */

.review-user-name {
  font-size: 18px;
  font-weight: 600;

  color: #0f172a;

  margin-bottom: 4px;
}

/* ROLE */

.review-user-role {
  font-size: 14px;

  color: #64748b;
}
.review-section-buttons button {
  width: 48px;
  height: 48px;
  padding: 12px;
  opacity: 100%;
  border-radius: 100px;
  border-width: 2px;
  background: white;
  border: 2px solid #ea580c;
  box-shadow: 0px 1px 3px 0px #0000001a;
}
.review-section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 80px;
}
.learning-section {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #facc15;
  position: relative;
  text-align: center;
  height: 779px;
}
.learning-heading h2,
.review-section h2 {
  font-weight: 800;
  font-size: 56px;
  line-height: 110.00000000000001%;
  letter-spacing: 0%;
  text-align: center;
}
.review-section h2 {
  text-align: start;
}
.learning-heading {
  z-index: 2;
  position: relative;
}
.learning-heading p {
  font-weight: 400;
  font-size: 20px;
  line-height: 180%;
  letter-spacing: 0%;
  text-align: center;
}
.learning-section-left-image {
  position: absolute;
  left: 0;
  top: 50%;
  z-index: 0;
  transform: translateY(-50%);
}
.learning-section-right-image {
  position: absolute;
  right: 0;
  top: 50%;
  z-index:0;
  transform: translateY(-50%);
}
.highlight {
  position: relative;
  display: inline-block;
}
.highlight .underline {
  position: absolute;
  left: 0;
  right: 0;
  bottom: -6px;
  width: 100%;
  height: 23px;
  z-index: -1;
}
.hero-copy {
  flex: 1;
  max-width: 575px;
}
.hero-art {
  flex: 1;
  max-width: 674px;
}
.hero-copy h1,
.section-heading h2,
.solutiton-heading h2,
.international-heading h2 {
  margin: 0;
  color: #0f172a;
  font-size: 72px;
  font-weight: 800;
  line-height: 1.1;
}

.hero-copy > p,
.section-heading p,
.solution-heading p,
.international-heading p,
.all-features-heading p,
.section-heading li,
.international-heading li {
  color: #0f172a;
  font-size: 20px;
  line-height: 1.8;
}

.hero-copy > p {
  max-width: 575px;
  font-size: 24px;
  line-height: 1.6;
}
.hero-image {
  width: 100%;
  height: auto;
}
.hero-actions {
  display: flex;
  align-items: center;
  gap: 32px;
  margin-top: 28px;
}

.primary-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 56px;
  padding: 16px 48px;
  border: 2px solid #ea580c;
  border-radius: 8px;
  background: #ea580c;
  color: #fff;
  font-size: 24px;
  font-weight: 700;
  text-decoration: none;
}

.text-button {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: #2563eb;
  font-size: 20px;
  font-weight: 600;
  line-height: 24px;
  text-decoration: none;
}

.play-dot {
  display: inline-grid;
  place-items: center;
  width: 24px;
  height: 24px;
  border: 2px solid #2563eb;
  border-radius: 50%;
  font-size: 10px;
}

.trusted-row {
  display: flex;
  align-items: center;
  gap: 44px;
  margin-top: 72px;
  color: #475569;
  font-size: 16px;
  line-height: 1.4;
}

.trusted-row b {
  color: #64748b;
  font-size: 30px;
  font-weight: 500;
}

.hero-art {
  position: relative;
  min-height: 545px;
}

.portrait,
.chat {
  position: absolute;
  z-index: 1;
}

.portrait {
  overflow: hidden;
  border-radius: 48% 52% 58% 42%;
}

.portrait img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.portrait-student {
  right: 6%;
  top: 0;
  width: 270px;
  height: 340px;
}

.portrait-teacher {
  left: 8%;
  bottom: 0;
  width: 306px;
  height: 345px;
}

.chat {
  padding: 10px 16px;
  border-radius: 15px 15px 3px 15px;
  background: #fff;
  box-shadow: 0 4px 8px rgba(15, 23, 42, 0.15);
  font-size: 18px;
}

.chat-three,
.chat-four {
  background: #334155;
  color: #fff;
}

.chat-one {
  left: 28%;
  top: 0;
}
.chat-two {
  left: 42%;
  top: 62px;
}
.chat-three {
  left: 27%;
  top: 118px;
}
.chat-four {
  left: 27%;
  top: 176px;
}

.tools-section {
  position: relative;
  padding: 80px;
  background: #f1f5f9;
  text-align: center;
}
.tools-section-right {
  position: absolute;
  right: 0px;
  top: 80px;
}
.tools-section-left {
  position: absolute;
  left: 20px;
  top: 25%;
}
.section-heading {
  position: relative;
  z-index: 1;
  max-width: 650px;
}

.section-heading.centered {
  max-width: 980px;
  margin: 0 auto 64px;
}

.section-heading h2,
.solution-heading h2,
.international-heading h2,
.all-features-heading h2 {
  font-size: 56px;
}
.section-heading p,
.solution-heading p,
.international-heading p {
  margin: 24px auto 0;
  max-width: 920px;
}

.international-heading,
.all-features-heading {
  max-width: 600px;
}

.international-heading h2 {
  font-size: 56px;
}

.international-heading p {
  margin: 24px auto 0;
  max-width: 920px;
}

.browser {
  position: relative;
  z-index: 1;
  overflow: hidden;
  max-width: 1100px;
  margin: 0 auto;
  border-radius: 20px;
  background: #fff;
  box-shadow:
    0 20px 25px -5px rgba(0, 0, 0, 0.1),
    0 0 10px rgba(0, 0, 0, 0.07);
}

.browser-top {
  display: flex;
  align-items: center;
  gap: 5px;
  height: 41px;
  padding: 8px 16px;
}

.browser-top span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}

.browser-top span:nth-child(1) {
  background: #e11d48;
}
.browser-top span:nth-child(2) {
  background: #fbbf24;
}
.browser-top span:nth-child(3) {
  background: #22c55e;
}

.browser img {
  display: block;
  width: 100%;
  aspect-ratio: 1100 / 599;
  object-fit: cover;
}

.app-row {
  position: relative;
  z-index: 1;
  display: flex;
  justify-content: space-between;
  gap: 24px;
  max-width: 1160px;
  margin: 0 auto;
}

.app-icon {
  display: grid;
  place-items: center;
  width: 64px;
  height: 64px;
  border: 1px solid #cbd5e1;
  border-radius: 14px;
  background: #fff;
  color: #2563eb;
  font-size: 28px;
  font-weight: 800;
  flex-shrink: 0;
}

.app-section {
  position: relative;
  display: flex;
}
.section-heading ul,
.solution-heading ul {
  padding: 0;
  margin: 28px 0 32px;
  list-style: none;
}
.international-heading p {
  padding: 0;
  margin: 28px 0 32px;
}
.solution-heading {
  max-width: 554px;
}
.section-heading li,
.solution-heading li {
  margin: 6px 0;
  font-size: 20px;
}
.section-heading li::before,
.solution-heading li::before {
  content: "✓";
  margin-right: 12px;
}

.lesson-preview {
  position: relative;
  max-width: 656px;
}

.international-preview,
.all-features-preview {
  position: relative;
  max-width: 600px;
}

.international-preview-image,
.all-features-preview-image {
  width: 100%;
  height: auto;
}
.lesson-preview-box {
  position: relative;
}
.lesson-preview-box .play-icon {
  position: absolute;
  height: 144px;
  width: 144px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
}
.lesson-preview .browser {
  max-width: 600px;
  border: 5px solid #fff;
  box-shadow:
    0 25px 50px -12px rgba(0, 0, 0, 0.25),
    0 0 15px rgba(0, 0, 0, 0.07);
}

.lesson-preview .browser img {
  aspect-ratio: 600 / 350;
}

.lesson-cards {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-top: -66px;
}

.lesson-cards article {
  padding: 16px;
  border-radius: 10px;
  background: #fff;
  box-shadow:
    0 20px 25px -5px rgba(0, 0, 0, 0.1),
    0 0 10px rgba(0, 0, 0, 0.07);
  text-align: left;
}

.badge {
  display: inline-flex;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 14px;
}

.featured {
  color: #6b21a8;
  background: #f3e8ff;
}
.popular {
  color: #1e40af;
  background: #dbeafe;
}
.new {
  color: #166534;
  background: #dcfce7;
}

.lesson-cards h3 {
  margin: 10px 0 6px;
  font-size: 20px;
  line-height: 1.1;
}

.lesson-cards p {
  margin: 0 0 16px;
  color: #475569;
  font-size: 14px;
  line-height: 1.4;
}

.lesson-cards button {
  width: 100%;
  min-height: 40px;
  border: 2px solid #2563eb;
  border-radius: 8px;
  background: #fff;
  color: #2563eb;
  font-weight: 600;
}
.feautures-section {
  position: relative;
  background: #0f172a;
  height: 373px;

  padding: 80px;
}
.feautures-section-box {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.feautures-section-box img {
  width: 373px;
  height: auto;
  aspect-ratio: 373 / 213;
}
@media (max-width: 1024px) {
  .hero-section .hero-copy {
    max-width: 45%;
  }
  .hero-section .hero-art {
    max-width: 48%;
  }
  .app-section .solution-heading,
  .international-heading {
    max-width: 42%;
  }
  .app-section .lesson-preview,
  .international-preview {
    max-width: 50%;
  }
  .all-features-section .all-features-heading {
    max-width: 42%;
  }
  .all-features-section .all-features-preview {
    max-width: 50%;
  }

  .tools-section-right {
    position: absolute;
    right: -34px;
    top: 10px;
  }
  .tools-section-left {
    position: absolute;
    left: -112px;
    top: 16%;
  }
  .tools-section-lines {
    width: 91%;
  }
  .feautures-section {
    padding: 80px 40px;
    height: auto;
  }
  .feautures-section-box img {
    width: 284px;
    height: auto;
    aspect-ratio: 373 / 213;
  }
}
@media (max-width: 768px) {
  .hero-section,
  .international-section,
  .app-section,
  .all-features-section {
    flex-direction: column;
    text-align: start;
    gap: 40px;
  }
  .learning-section {
    height: 839px;
  }
  .learning-section-left-image {
    position: absolute;
    top: 23px;
    left: 0;
    width: 100%;
    height: 253px;
    transform: none;
  }
  .learning-section-right-image {
    position: absolute;
    top: auto;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 253px;
    transform: none;
  }
  .tools-section {
    text-align: start;
  }
  .hero-section .hero-copy {
    max-width: 100%;
  }
  .hero-section .hero-art {
    max-width: 100%;
  }
  .app-section .solution-heading,
  .international-heading,
  .all-features-section .all-features-heading {
    max-width: 100%;
  }
  .app-section .lesson-preview,
  .international-preview,
  .all-features-section .all-features-preview {
    max-width: 100%;
  }
  .hidden-mobile {
    display: none;
  }
  .trusted-row .trusted-row-companies {
    display: flex;
    gap: 16px;
  }
  .tools-section-right {
    position: absolute;
    right: -93px;
    top: 10px;
    height: 70%;
  }
  .tools-section-left {
    position: absolute;
    left: -138px;
    top: 18%;
    height: 63%;
  }
  .tools-section-lines {
    width: 94%;
    margin: 0 auto;
    left: 14px;
    position: relative;
  }
  .feautures-section-box img {
    width: 206px;
  }
  .review-section-buttons {
    display: flex;
    gap: 24px;
    margin-right: 40px;
  }
}
@media (max-width: 425px) {
  .feautures-section-box {
    flex-direction: column;
    gap: 48px;
  }
  .feautures-section-box img {
    width: 361px;
    height: 155px;
  }
  .tools-section-right {
    position: absolute;
    right: -42px;
    top: 178px;
    height: 53%;
  }
  .tools-section-left {
    position: absolute;
    left: -78px;
    top: 41%;
    height: 38%;
  }
  .review-section-buttons {
    display: none;
  }
  .review-section-heading h2 {
    font-size: 24px;
    line-height: 110.00000000000001%;
    letter-spacing: 0%;
  }
  .review-section-heading {
    margin-bottom: 32px;
  }
  .learning-section-left-image {
    position: absolute;
    top: 23px;
    left: 0;
    width: 100%;
    height: 253px;
    transform: none;
  }
  .learning-section-right-image {
    position: absolute;
    top: auto;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 253px;
    transform: none;
  }
}

@media (max-width: 1100px) {
  .hero-section,
  .app-section,
  .tools-section,
  .feautures-section,
  .international-section,
  .all-features-section,
  .review-section {
    padding: 48px 24px;
  }
  .hero-art {
    min-height: 520px;
  }
  .primary-button {
    font-size: 16px;
    line-height: 24px;
    letter-spacing: 0.5px;
  }
  .text-button {
    font-size: 16px;
    line-height: 24px;
    letter-spacing: 0.5px;
  }
}

@media (max-width: 700px) {
  .hero-section,
  .app-section,
  .tools-section,
  .feautures-section,
  .international-section,
  .all-features-section,
  .review-section {
    padding: 48px 16px;
  }
  .hero-copy h1,
  .section-heading h2,
  .app-section h2,
  .solution-heading h2,
  .international-heading h2,
  .all-features-heading h2 {
    font-size: 40px;
  }
  .hero-copy > p,
  .section-heading p,
  .section-heading li,
  .app-section p,
  .section-heading ul,
  .solution-heading p,
  .solution-heading li,
  .international-heading p,
  .international-heading li,
  .all-features-heading p {
    font-size: 18px;
  }
  .trusted-row {
    align-items: stretch;
    flex-direction: column;
    gap: 16px;
  }
  .trusted-row {
    margin-top: 40px;
  }
  .hero-art {
    min-height: 430px;
  }
  .learning-heading h2 {
    font-size: 24px;
    line-height: 110.00000000000001%;
    letter-spacing: 0%;
    text-align: center;
  }
  .learning-heading p {
    font-size: 16px;
    line-height: 140%;
    letter-spacing: 0%;
    text-align: center;
  }
  .portrait-student {
    right: -8px;
    width: 190px;
    height: 245px;
  }
  .portrait-teacher {
    left: 0;
    bottom: 0;
    width: 215px;
    height: 250px;
  }
  .chat {
    padding: 8px 12px;
    font-size: 13px;
  }
  .chat-one {
    left: 4%;
    top: 8px;
  }
  .chat-two {
    left: 28%;
    top: 54px;
  }
  .chat-three {
    left: 18%;
    top: 100px;
  }
  .chat-four {
    left: 24%;
    top: 144px;
  }
  .app-row {
    overflow-x: auto;
    justify-content: flex-start;
    padding-bottom: 8px;
  }
  .lesson-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
