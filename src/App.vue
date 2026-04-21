<template>
  <HeaderWithSub @menu-click="menu = $event" />
  <main class="content">
  <div class="content-inner">
    <div v-if="menu === 'services'">
      <h2>Our Services</h2>
      <div v-for="service in services" :key="service.title" class="service-item">
        <h3>{{ service.title }}</h3>
        <p>{{ service.description }}</p>
      </div>
    </div>

    <div v-else-if="menu === 'fleet'">
      <h2>Discover Our Bus Fleets</h2>
      <div v-for="(cities, country) in fleets" :key="country" class="fleet-country">
        <h3>{{ country }}</h3>
        <ul>
          <li v-for="city in cities" :key="city">{{ city }}</li>
        </ul>
      </div>
    </div>

    <div v-else-if="menu === 'contact'">
      <h2>Contact Us</h2>
      <p>Phone, email, form...</p>
    </div>

    <div v-else-if="menu === 'privacy'">
      <h2>Privacy & Policy</h2>
      <p>Privacy policy details...</p>
    </div>
  </div>
</main>
<footer />
</template>

<script setup>
import { ref } from 'vue'
import HeaderWithSub from './components/HeaderWithSub.vue'
import footer from './components/footer.vue'

// Currently selected menu
const menu = ref(null)

// Services with detailed descriptions
const services = [
  {
    title: 'Private Coach and Minibus Rental with Driver',
    description:
      'We operate throughout major European destinations, allowing you to plan itineraries without worrying about crossing borders or changing transportation providers. Our network covers all major European cities and popular tourist destinations.'
  },
  {
    title: 'Corporate Event Transportation',
    description:
      'Business groups require reliable, professional service with attention to detail. We provide transportation solutions for corporate conferences, team-building events.'
  },
  {
    title: 'Sport Team Transfers',
    description:
      'We provide vehicles with adequate storage space and flexible scheduling to meet your specific needs.'
  },
  {
    title: 'Student Group Travel',
    description:
      'We work with universities, colleges, and educational tour operators to provide safe, comfortable transportation for student groups exploring European destinations.'
  },
  {
    title: 'Bus Rental for Weddings',
    description:
      'Your wedding day is a unique moment that will remain in your memory forever. Both the bride and groom and guests should enjoy the celebration, focusing on savoring each moment. Therefore, it is essential to plan in advance all the ins and outs of the wedding to ensure that day everything is ready to share an unforgettable experience with our loved ones without moments of stress or setbacks.'
  }
]

// Fleet data
const fleets = {
  France: ['Paris', 'Nantes', 'Lyon', 'Bordeaux', 'Marseille', 'Reims', 'Strasbourg'],
  Spain: ['Madrid', 'Barcelona', 'Valencia', 'Zaragoza', 'Lloret de Mar', 'Girona', 'Andorra', 'Bilbao', 'Salamanca', 'Cordoba', 'Seville', 'Malaga', 'Granada'],
  Portugal: ['Lisbon', 'Porto', 'Braga', 'Coimbra', 'Suntra'],
  Germany: ['Berlin', 'Hamburg', 'Munich', 'Stuttgart', 'Dusseldorf'],
  Prague: ['Prague'],
  Poland: ['Poland'],
  Hungary: ['Hungary'],
  Croatia: ['Croatia'],
  Greece: ['Greece'],
  England: ['London'],
  Ireland: ['Dublin']
}
</script>

<style>
/* Make main full width and center its inner content */
/* Main container: full width */
.content {
  width: 100%;            /* full width */
     /* optional: ensures it fills viewport height */
  padding-top: 90px;      /* offset fixed header */
  box-sizing: border-box;
  display: flex;
  justify-content: center; /* center inner content horizontally */
}

/* Inner container: centers content with max width */
.content-inner {
  width: 100%;      /* limit width on large screens */
  padding-left: 20px;
  padding-right: 20px;
  box-sizing: border-box;
}

/* Services styling */
.service-item {
  margin-bottom: 20px;
  text-align: center; /* center heading and text */
}

.service-item h3 {
  font-size: 1.1rem;
  margin-bottom: 5px;
}

.service-item p {
  margin: 0 auto;
  line-height: 1.5;
}

/* Fleet styling */
.fleet-country {
  margin-bottom: 20px;
  text-align: center;
}

.fleet-country ul {
  list-style: circle;
  padding-left: 0;
  margin: 0 auto;
  display: inline-block; /* center the list */
  text-align: left;      /* keep bullets aligned */
}


/* Services Styling */
.service-item {
  margin-bottom: 20px;
  text-align: center; /* center headings and paragraphs */
}

.service-item h3 {
  font-size: 1.1rem;
  margin-bottom: 5px;
}

.service-item p {
  margin: 0 auto;
  line-height: 1.5;
}

/* Fleet Styling */
.fleet-country {
  margin-bottom: 20px;
  text-align: center;
}

.fleet-country ul {
  list-style: circle;
  padding-left: 0;
  margin: 0 auto;
  display: inline-block;
  text-align: left; /* keep bullets aligned */
}

</style>



