<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <main class="about-page">
    <header class="story-header">
      <h1>Our Story</h1>
    </header>

    <section class="story-width chapter beginnings">
      <div>
        <h2>It started in Louisville</h2>
        <p>
          CandyRific got its start in 2000 right here in Louisville, Kentucky, when
          our late founder Rob Auerbach—the local entrepreneur behind Rainbow Blossom
          Natural Foods Market—set out to bring a whole new kind of energy to the candy aisle.
        </p>
        <p>
          Rob had a knack for spotting what makes people smile, and his creative spark
          laid the groundwork for everything we build today. From our headquarters in
          Louisville’s St. Matthews neighborhood, we’ve grown from a bold local idea
          into a global novelty confectionery powerhouse.
        </p>
      </div>
      <img
        class="building"
        src="../assets/candyrific_building.png"
        alt="CandyRific headquarters in Louisville, Kentucky"
      >
    </section>

    <section class="candy-fan">
      <div class="story-width">
        <h2>
          Candy ought to be just as much fun
          <span>to play with</span> as it is to eat.
        </h2>

        <div class="chapter worldwide">
          <img
            class="globe"
            src="../assets/world_of_candy.png"
            alt="Candy and toys circling the globe"
            loading="lazy"
          >
          <div>
            <p class="milestone">
              <strong>130 million+</strong>
              Candy Fans sold worldwide
            </p>
            <p>
              The iconic Candy Fan was our breakout hit. We’ve sold roughly one
              for every single person in the U.S. under the age of 30.
            </p>
            <p>
              That momentum paved the way for light-up Fanimation fans, sound wands,
              mini backpacks, and bold treats like Loud Mouth Bites.
            </p>
          </div>
        </div>

        <p class="partners">
          Now united with Hilco Sweets, we bring toy-and-candy novelties and
          flavor-packed confections together under one roof, teaming up with
          household names like Disney, Marvel, Star Wars, Universal, Nickelodeon,
          Kool-Aid, Warheads, Haribo, and Kona Ice to turn favorite characters
          and flavors into tasteful experiences.
        </p>
      </div>
    </section>

    <section class="story-width shelves">
      <h2>From corner shops to retail giants</h2>
      <p>
        That kind of fun helped land CandyRific on the Inc. 500 and Inc. 5000 lists
        of fastest-growing private companies for seven straight years—and it’s the
        reason you’ll spot our treats just about everywhere.
      </p>
      <p>
        Whether you’re shopping the aisles of retail giants like Walmart and Target
        or browsing the counter at a family-owned pharmacy, gift shop, or neighborhood
        market, our displays are built to brighten your day. And if you run a store
        of your own, those same crowd-pleasers work just as hard whether you’re
        ordering a few cases for a corner shop or stocking up by the pallet.
      </p>
    </section>

    <section class="welcome">
      <div class="story-width">
        <h2>Still right here in Louisville</h2>
        <p>
          Today, led by President B.J. Ruckriegel, our close-knit Louisville crew
          brings classic Kentucky hospitality and fresh momentum to every single
          order we ship. We don’t do boring, and we care deeply about the folks
          who enjoy our treats and the retail partners who carry them.
        </p>
        <p>
          So whether you’re picking out something sweet for yourself or looking
          to bring a little more fun to your store’s shelves, we’re glad you’re
          here—take a look around or give us a shout.
        </p>
        <div class="story-links">
          <RouterLink to="/products">Explore Our Products</RouterLink>
          <RouterLink to="/contact">Contact Us</RouterLink>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.about-page {
  --section-space: clamp(2.75rem, 6vw, 5.5rem);
  background: #fff;
  color: #352268;
  font-family: 'Fredoka', sans-serif;
  font-size: clamp(1.0625rem, 1.4vw, 1.25rem);
  font-weight: 400;
  line-height: 1.6;
}

.story-width {
  width: min(90%, 74rem);
  margin-inline: auto;
}

.story-header {
  padding-block: clamp(2.5rem, 5vw, 5rem) clamp(2rem, 4vw, 4rem);
  background:
    url('../assets/nw_design.webp') left top / min(20vw, 16rem) auto no-repeat,
    linear-gradient(#fff5f9, #fff);
  text-align: center;
}

.about-page h1,
.about-page h2 {
  margin: 0;
  font-weight: 600;
  letter-spacing: -0.025em;
  line-height: 1.08;
  text-wrap: balance;
}

.story-header h1 {
  font-size: clamp(2.65rem, 7vw, 5.5rem);
  color: #f04d86;
}

.about-page h2 {
  color: #703795;
  font-size: clamp(2rem, 3.6vw, 3.25rem);
}

.about-page p {
  margin: 1rem 0 0;
  text-wrap: pretty;
}

.chapter {
  display: grid;
  align-items: center;
  gap: clamp(1.75rem, 5vw, 5rem);
}

.beginnings {
  padding-bottom: var(--section-space);
}

.chapter img {
  display: block;
  width: 100%;
  height: auto;
  margin-inline: auto;
  object-fit: contain;
}

.building {
  max-width: 36rem;
  border-radius: 1.5rem;
}

.candy-fan {
  padding-block: var(--section-space);
  background: linear-gradient(#effaff, #fff 33%, #fff 75%, #faf6ff);
}

.candy-fan h2 {
  max-width: 29ch;
  margin-inline: auto;
  text-align: center;
  font-size: clamp(2rem, 4.3vw, 3.75rem);
}

.candy-fan h2 span {
  background: linear-gradient(#fad141, #fad141) 0 92% / 100% 0.19em no-repeat;
  box-decoration-break: clone;
  -webkit-box-decoration-break: clone;
}

.worldwide {
  margin-block: clamp(2rem, 4vw, 3.75rem);
}

.globe {
  max-width: 27rem;
  max-height: 27rem;
}

.worldwide .milestone {
  margin: 0;
  color: #703795;
  font-size: clamp(1.35rem, 2.2vw, 2rem);
  font-weight: 500;
  line-height: 1.2;
}

.milestone strong {
  display: block;
  color: #d82c70;
  font-size: clamp(2.6rem, 5.6vw, 5rem);
  font-weight: 600;
  letter-spacing: -0.035em;
}

.about-page .partners,
.shelves,
.welcome .story-width {
  max-width: 50rem;
  margin-inline: auto;
}

.shelves {
  padding-block: var(--section-space);
}

.shelves h2::before {
  content: '';
  display: block;
  width: 5rem;
  height: 0.35rem;
  margin-bottom: 1.25rem;
  border-radius: 1rem;
  background: linear-gradient(90deg, #f04d86, #703795, #01aef0);
}

.welcome {
  padding-block: var(--section-space) max(5rem, min(16vw, 13rem));
  background:
    url('../assets/se_design.webp') right bottom / min(21vw, 17rem) auto no-repeat,
    linear-gradient(135deg, #fff5f9, #f5f0ff 55%, #eaf9ff);
}

.welcome h2 {
  text-align: center;
}

.story-links {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 2rem;
}

.story-links a {
  box-sizing: border-box;
  padding: 0.75rem 1.6rem;
  border: 2px solid #703795;
  border-radius: 2rem;
  background: #703795;
  color: #fff;
  font-weight: 500;
  line-height: 1.35;
  text-align: center;
  text-decoration: none;
}

.story-links a + a {
  background: #fff;
  color: #703795;
}

.story-links a:hover {
  background: #352268;
  border-color: #352268;
  color: #fff;
}

.story-links a:focus-visible {
  outline: 3px solid #352268;
  outline-offset: 4px;
}

@media (min-width: 56rem) {
  .beginnings {
    grid-template-columns: 1.1fr 1fr;
  }

  .worldwide {
    grid-template-columns: 1fr 1.2fr;
  }
}

@media (max-width: 55.99rem) {
  .chapter {
    max-width: 40rem;
    margin-inline: auto;
  }

  .globe {
    max-width: min(75%, 21rem);
  }

  .milestone {
    text-align: center;
  }
}

@media (max-width: 32rem) {
  .story-header {
    background-size: 19vw auto, cover;
  }

  .story-links a {
    width: min(100%, 17rem);
  }
}
</style>
