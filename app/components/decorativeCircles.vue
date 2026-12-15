<template>
  <div class="decorative-circles" aria-hidden="true">
    <div class="circle circle-1"></div>
    <div class="circle circle-2"></div>
    <div class="circle circle-3"></div>
  </div>
</template>

<style lang="scss" scoped>
.decorative-circles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;

  .circle {
    position: absolute;
    border-radius: 50%;
    border: 1px solid rgba(white, 0.08);
    will-change: transform, border-radius;

    &.circle-1 {
      width: 300px;
      height: 300px;
      top: -120px;
      right: -80px;
      background: rgba(white, 0.03);
      animation: blob-float-1 14s ease-in-out infinite;
    }

    &.circle-2 {
      width: 200px;
      height: 200px;
      bottom: -60px;
      left: -40px;
      background: rgba(white, 0.02);
      animation: blob-float-2 18s ease-in-out infinite;
    }

    &.circle-3 {
      width: 120px;
      height: 120px;
      top: 50%;
      right: 15%;
      margin-top: -60px;
      background: rgba(white, 0.03);
      animation: blob-float-3 11s ease-in-out infinite;
    }
  }
}

@keyframes blob-float-1 {
  0%,
  100% {
    transform: translate3d(0, 0, 0) scale(1);
    border-radius: 50%;
  }
  33% {
    transform: translate3d(-24px, 18px, 0) scale(1.06);
    border-radius: 46% 54% 52% 48% / 48% 45% 55% 52%;
  }
  66% {
    transform: translate3d(12px, 28px, 0) scale(0.96);
    border-radius: 53% 47% 46% 54% / 52% 56% 44% 48%;
  }
}

@keyframes blob-float-2 {
  0%,
  100% {
    transform: translate3d(0, 0, 0) scale(1);
    border-radius: 50%;
  }
  33% {
    transform: translate3d(22px, -20px, 0) scale(1.08);
    border-radius: 54% 46% 48% 52% / 46% 52% 48% 54%;
  }
  66% {
    transform: translate3d(-10px, -12px, 0) scale(0.95);
    border-radius: 48% 52% 55% 45% / 54% 46% 54% 46%;
  }
}

@keyframes blob-float-3 {
  0%,
  100% {
    transform: translate3d(0, 0, 0) scale(1);
    border-radius: 50%;
  }
  50% {
    transform: translate3d(-18px, -20px, 0) scale(1.12);
    border-radius: 45% 55% 50% 50% / 52% 45% 55% 48%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .decorative-circles .circle {
    animation: none;
  }
}
</style>
