<template>
  <div class="volunteerCta">
    <div class="cta-inner">
      <decorativeCircles />

      <div class="content">
        <h2>Ready to Make a Difference?</h2>
        <p>
          Join hundreds of passionate young people who are already transforming communities through PVYF.
          Whether you can contribute a few hours a week or commit to a full programme cycle, your effort matters.
        </p>

        <div class="cta-actions">
          <ctaButton
            name="Register as a Volunteer"
            link="https://docs.google.com/forms/d/e/1FAIpQLSeY2ha51boYnvgzujvUZYU8w0NhJhICQ3lt9MPkmTB1ME7VCQ/viewform"
            target="_blank"
            rel="noopener"
          />

          <div class="secondary-links">
            <a href="/PVYF Volunteer Handbook-1.pdf" target="_blank" class="link-item">
              <i class="bi-file-earmark-pdf"></i>
              <span>Download Volunteer Handbook</span>
            </a>
            <NuxtLink to="/contact" class="link-item">
              <i class="bi-chat-dots"></i>
              <span>Contact Volunteer Coordinator</span>
            </NuxtLink>
          </div>
        </div>

        <div class="trust-badges">
          <div class="badge-item">
            <i class="bi-shield-check"></i>
            <span>Verified NGO</span>
          </div>
          <div class="badge-item">
            <i class="bi-clock-history"></i>
            <span>Flexible Hours</span>
          </div>
          <div class="badge-item">
            <i class="bi-patch-check"></i>
            <span>Certificate Awarded</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.volunteerCta {
  padding: 15px;

  @include respond-to("md") {
    padding: 25px 50px;
  }

  @include respond-to("xl") {
    padding: 30px 100px;
  }

  .cta-inner {
    position: relative;
    padding: 40px 24px;
    background: linear-gradient(135deg, $brand-color-1 0%, darken($brand-color-1, 12%) 60%, $brand-color-2 100%);
    border-radius: 20px;
    overflow: hidden;
    color: white;

    @include respond-to("md") {
      padding: 60px 50px;
    }

    @include respond-to("xl") {
      padding: 70px 80px;
    }

    .content {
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

      > p {
        font-size: 15px;
        line-height: 1.7;
        opacity: 0.9;
        margin-bottom: 32px;
        max-width: 600px;

        @include respond-to("md") {
          font-size: 16px;
        }
      }

      .cta-actions {
        display: flex;
        flex-direction: column;
        align-items: flex-start;
        gap: 24px;
        margin-bottom: 36px;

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

        .secondary-links {
          display: flex;
          flex-direction: column;
          gap: 12px;

          @include respond-to("md") {
            flex-direction: row;
            gap: 24px;
          }

          .link-item {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-family: $alternate-font;
            font-size: 13px;
            opacity: 0.85;
            transition: opacity 0.3s ease, transform 0.3s ease;
            color: white;

            i {
              font-size: 16px;
            }

            &:hover {
              opacity: 1;
              transform: translateX(3px);
            }
          }
        }
      }

      .trust-badges {
        display: flex;
        flex-wrap: wrap;
        gap: 16px;
        padding-top: 24px;
        border-top: 1px solid rgba(white, 0.12);

        .badge-item {
          display: flex;
          align-items: center;
          gap: 6px;
          padding: 6px 14px;
          background: rgba(white, 0.08);
          border-radius: 20px;
          backdrop-filter: blur(4px);

          i {
            font-size: 14px;
            color: $brand-color-3;
          }

          span {
            font-family: $alternate-font;
            font-size: 11px;
            letter-spacing: 0.3px;
            opacity: 0.9;
          }
        }
      }
    }
  }
}
</style>
