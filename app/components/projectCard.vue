<template>
  <div class="project-item" :class="`project-item--${(index % 3) + 1}`">
    <div class="project-item__content">
      <span class="project-item__number">{{
        String(index + 1).padStart(2, "0")
      }}</span>
      <h3 class="project-item__title">{{ item.title }}</h3>
      <p class="project-item__description">{{ item.info }}</p>
      <div class="project-item__highlights" v-if="item.highlights?.length">
        <div
          class="highlight"
          v-for="(highlight, hIndex) in item.highlights"
          :key="hIndex"
        >
          <i :class="highlight.icon"></i>
          <span>{{ highlight.text }}</span>
        </div>
      </div>
      <ctaButton
        name="Learn More"
        v-if="item.slug"
        :link="item.slug ? `/projects/${item.slug}` : '/projects'"
      />
    </div>
    <div class="project-item__visual">
      <div class="project-item__image-wrapper">
        <img :src="item.img" :alt="item.title" />
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  item: {
    type: Object,
    required: true,
  },
  index: {
    type: Number,
    default: 0,
  },
});
</script>

<style lang="scss" scoped>
.project-item {
  border-radius: 20px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  gap: 30px;
  padding: 25px;
  transition: transform 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94),
    box-shadow 0.4s ease;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.08);
  }

  @include respond-to("md") {
    flex-direction: row;
    align-items: center;
    padding: 40px;
    gap: 40px;

    &:nth-child(even) {
      flex-direction: row-reverse;
    }
  }

  @include respond-to("xl") {
    padding: 60px 50px;
    gap: 60px;
  }

  // Color variants
  &--1 {
    background: $brand-color-1;
    color: $background-color;

    .project-item__number {
      color: rgba(255, 255, 255, 0.2);
    }
    .highlight {
      background: rgba(255, 255, 255, 0.12);
      color: $background-color;
    }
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

  &--2 {
    background: $brand-color-2;
    color: white;

    .project-item__number {
      color: rgba(255, 255, 255, 0.25);
    }
    .highlight {
      background: rgba(255, 255, 255, 0.15);
    }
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

  &--3 {
    background: $brand-color-3;
    color: white;

    .project-item__number {
      color: rgba(255, 255, 255, 0.25);
    }
    .highlight {
      background: rgba(255, 255, 255, 0.2);
    }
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

  /* ── Content Side ── */
  &__content {
    flex: 1.2;
    display: flex;
    flex-direction: column;
    align-items: start;
    gap: 16px;
  }

  &__number {
    font-family: $alternate-font;
    font-size: 64px;
    font-weight: 900;
    line-height: 1;
    letter-spacing: -2px;
    user-select: none;

    @include respond-to("md") {
      font-size: 80px;
    }

    @include respond-to("xl") {
      font-size: 96px;
    }
  }

  &__title {
    font-size: 22px;
    font-weight: 700;
    line-height: 1.3;
    letter-spacing: 1px;

    @include respond-to("md") {
      font-size: 26px;
    }

    @include respond-to("xl") {
      font-size: 30px;
    }
  }

  &__description {
    font-size: 14px;
    line-height: 1.7;
    opacity: 0.9;

    @include respond-to("md") {
      font-size: 15px;
    }
  }

  /* ── Highlights ── */
  &__highlights {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 8px 0;

    .highlight {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 8px 14px;
      border-radius: 100px;
      font-family: $alternate-font;
      font-size: 12px;
      letter-spacing: 0.3px;
      transition: transform 0.2s ease;

      &:hover {
        transform: scale(1.05);
      }

      i {
        font-size: 14px;
      }

      @include respond-to("md") {
        font-size: 13px;
        padding: 10px 16px;
      }
    }
  }

  /* ── Visual Side ── */
  &__visual {
    flex: 0.8;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  &__image-wrapper {
    width: 70%;
    position: relative;

    img {
      width: 100%;
      height: auto;
      border-radius: 12px;
      transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    }

    &:hover img {
      transform: scale(1.05) rotate(1deg);
    }

    @include respond-to("md") {
      width: 85%;
    }

    @include respond-to("xl") {
      width: 80%;
    }
  }
}
</style>
