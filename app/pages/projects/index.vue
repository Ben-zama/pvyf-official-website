<template>
  <div class="projectsPage">
    <!-- Intro Section -->
    <section class="projects-intro">
      <div class="intro-badge">
        <i class="bi-asterisk"></i>
        <p>Our Projects</p>
      </div>
      <h2>Programs & Strategic Initiatives</h2>
      <p class="intro-description">
        The Princess Vanessa Yemilo Foundation (PVYF) delivers its mission
        through an integrated ecosystem of youth-centered flagship programs
        designed to move young people from awareness and mindset transformation
        to skills acquisition, leadership development, innovation, advocacy, and
        long-term community impact.
      </p>
    </section>

    <!-- Flagship Projects -->
    <section class="projects-grid">
      <projectCard
        v-for="(project, index) in flagship"
        :key="index"
        :item="project"
        :index="index"
      />
    </section>

    <!-- Call to Action -->
    <section class="projects-cta">
      <div class="projects-cta__inner">
        <decorativeCircles />

        <div class="projects-cta__content">
          <h2>Want to Get Involved?</h2>
          <p>
            Whether you're looking to volunteer, partner, or donate — there's a
            place for you in the PVYF mission. Together, we can empower the next
            generation of changemakers.
          </p>
          <div class="projects-cta__buttons">
            <ctaButton name="Volunteer With Us" link="/volunteer" />
            <ctaButton name="Contact Us" link="/contact" />
          </div>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup>
definePageMeta({
  layout: "page-header",
  title: "Our Projects",
});

const flagship = [
  {
    title: "WakeUp School Outreach",
    slug: "wakeup-school-outreach",
    info: "The WakeUp School Outreach Program is the Princess Vanessa Yemilo Foundation's flagship school-based initiative designed to inspire purpose discovery, leadership development, and social responsibility among secondary school students.",
    img: "/illustrations/wuso.svg",
    highlights: [
      { icon: "bi-mortarboard", text: "Secondary School Students" },
      { icon: "bi-lightning", text: "Purpose Discovery" },
      { icon: "bi-people", text: "Leadership Development" },
    ],
  },
  {
    title: "Work It Out Training Program and Exhibition Day",
    slug: "work-it-out-training",
    info: "The Work It Out Training Program and Exhibition Day is PVYF's annual youth empowerment initiative that provides secondary school students and community youths with practical skills, leadership training, entrepreneurship education, and sustainability knowledge during the long vacation period.",
    img: "/illustrations/wio.svg",
    highlights: [
      { icon: "bi-tools", text: "Practical Skills Training" },
      { icon: "bi-briefcase", text: "Entrepreneurship Education" },
      { icon: "bi-recycle", text: "Sustainability Knowledge" },
    ],
  },
  {
    title: "Work It Out Club Series (WIOCS)",
    slug: "work-it-out-club-series",
    info: "The Work It Out Club Series (SDCS) is a three-month weekend vocational and entrepreneurship program designed to equip young people with practical, income-generating skills that promote self-reliance and sustainable livelihoods.",
    img: "/illustrations/wiocs.svg",
    highlights: [
      { icon: "bi-calendar3", text: "3-Month Weekend Program" },
      { icon: "bi-cash-stack", text: "Income-Generating Skills" },
      { icon: "bi-hand-thumbs-up", text: "Self-Reliance" },
    ],
  },
  {
    title: "Shine Princess Summit",
    slug: "shine-princess-summit",
    info: "An annual girls' leadership and empowerment initiative designed to celebrate progress, strengthen leadership capacity, and inspire young women to become confident changemakers in their communities.",
    img: "/illustrations/sps.svg",
    highlights: [
      { icon: "bi-star", text: "Girls' Leadership" },
      { icon: "bi-graph-up-arrow", text: "Women Empowerment" },
      { icon: "bi-mic", text: "Mentorship & Career Growth" },
    ],
  },
  {
    title: "Trailblazer Youths & Thriving Communities Podcast",
    info: "A digital media, storytelling, and advocacy initiative dedicated to amplifying youth voices, promoting community-driven solutions, and inspiring positive social change.",
    img: "/illustrations/tytcp.svg",
    highlights: [
      { icon: "bi-camera-video", text: "Digital Storytelling" },
      { icon: "bi-globe", text: "SDGs Advocacy" },
      { icon: "bi-tree", text: "Climate Action" },
    ],
  },
  {
    title: "PVY Foundation Annual Trailblazers Summit",
    info: "The Foundation's annual flagship gathering that brings together young leaders, educators, and stakeholders to celebrate impact, foster collaboration, and advance sustainable development.",
    img: "/illustrations/ats.svg",
    highlights: [
      { icon: "bi-award", text: "Celebrate Impact" },
      { icon: "bi-diagram-3", text: "Multi-Sector Collaboration" },
      { icon: "bi-link-45deg", text: "Strategic Partnerships" },
    ],
  }
];
</script>

<style lang="scss" scoped>
.projectsPage {
  overflow: hidden;
}

/* ─── Intro Section ─── */
.projects-intro {
  padding: 40px 15px 20px;
  max-width: 800px;

  @include respond-to("md") {
    padding: 60px 25px 30px;
  }

  @include respond-to("xl") {
    padding: 80px 100px 40px;
  }

  .intro-badge {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 12px;
    i {
      color: $brand-color-1;
      font-size: 14px;
    }
    p {
      font-family: $alternate-font;
      font-size: 14px;
      letter-spacing: 0.5px;
    }
  }

  h2 {
    font-size: 28px;
    margin-bottom: 16px;
    line-height: 1.2;

    @include respond-to("md") {
      font-size: 36px;
    }
  }

  .intro-description {
    font-size: 15px;
    line-height: 1.7;
    color: $secondary-color;

    @include respond-to("md") {
      font-size: 16px;
    }
  }
}

/* ─── Projects Grid ─── */
.projects-grid {
  padding: 20px 15px;
  display: flex;
  flex-direction: column;
  gap: 30px;

  @include respond-to("md") {
    padding: 30px 25px;
    gap: 40px;
  }

  @include respond-to("xl") {
    padding: 40px 100px;
    gap: 50px;
  }
}

/* ─── CTA Section ─── */
.projects-cta {
  padding: 25px 15px 40px;

  @include respond-to("md") {
    padding: 30px 25px 50px;
  }

  @include respond-to("xl") {
    padding: 30px 100px 60px;
  }

  &__inner {
    position: relative;
    padding: 40px 24px;
    background: linear-gradient(
      135deg,
      $brand-color-1 0%,
      darken($brand-color-1, 12%) 60%,
      $brand-color-2 100%
    );
    border-radius: 20px;
    overflow: hidden;
    color: white;

    @include respond-to("md") {
      padding: 60px 50px;
    }

    @include respond-to("xl") {
      padding: 70px 80px;
    }
  }

  &__content {
    position: relative;
    z-index: 1;
    max-width: 700px;

    h2 {
      font-size: 28px;
      line-height: 1.15;
      margin-bottom: 16px;

      @include respond-to("md") {
        font-size: 38px;
      }

      @include respond-to("xl") {
        font-size: 44px;
      }
    }

    p {
      font-size: 15px;
      line-height: 1.7;
      opacity: 0.9;
      margin-bottom: 32px;
      max-width: 600px;

      @include respond-to("md") {
        font-size: 16px;
      }
    }
  }

  &__buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;

    :deep(.button) {
      &:hover {
        background: $text-color;
        color: $background-color;

        .button__icon-wrapper {
          background: $background-color;
          color: $text-color;
        }
      }
    }
  }
}
</style>