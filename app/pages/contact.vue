<template>
  <div class="contactPage">
    <div class="top">
      <div class="info">
        <div class="address">
          <h3><i class="bi-geo-alt"></i>Address</h3>
          <p>Peace Plaza, Ibrahim Yakowa Expressway, Mahuta, Kaduna.</p>
        </div>

        <div class="contact">
          <h3><i class="bi-telephone"></i>Contact</h3>
          <p>Phone: <a href="tel:+2349129311253">+2349129311253</a></p>
          <p>
            Email:
            <a href="mailto:pvyfoundation.contact@gmail.com"
              >pvyfoundation.contact@gmail.com</a
            >
          </p>
        </div>

        <div class="open-time">
          <h3><i class="bi-clock"></i>Open Time</h3>
          <p>Monday - Friday: 9am - 5pm</p>
          <p>Saturday: 10am - 3pm</p>
        </div>

        <div class="socials">
          <h3><i class="bi-link"></i>Stay Connected</h3>
          <div class="container">
            <a
              href="https://web.facebook.com/profile.php?id=61587310866451"
              target="_blank"
            >
              <i class="bi-facebook"></i>
            </a>
            <a href="https://www.instagram.com/pvyfoundation/" target="_blank">
              <i class="bi-instagram"></i>
            </a>
            <a href="https://x.com/pvyfoundation?s=11" target="_blank">
              <i class="bi-twitter-x"></i>
            </a>
            <a href="" target="_blank">
              <i class="bi-tiktok"></i>
            </a>
            <a
              href="https://www.linkedin.com/m/company/pvyfoundation"
              target="_blank"
            >
              <i class="bi-linkedin"></i>
            </a>
          </div>
        </div>
      </div>

      <div class="form">
        <h3>Send a mail</h3>
        <form @submit.prevent>
          <div class="span">
            <div class="input-group">
              <label for="">Your Name *</label>
              <input type="text" placeholder="Ex. John Doe" />
            </div>
            <div class="input-group">
              <label for="">Email *</label>
              <input type="email" placeholder="example@gmail.com" />
            </div>
          </div>

          <div class="input-group">
            <label for="">Subject</label>
            <input type="text" placeholder="Enter Subject" />
          </div>

          <div class="input-group">
            <label for="">Your Message *</label>
            <textarea placeholder="Enter Your Message" />
          </div>
          <button type="submit">
            <ctaButton name="Send Message" />
          </button>
        </form>
      </div>
    </div>

    <div class="bottom">
      <div class="map">
        <iframe
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3923.6636170399415!2d7.491364399999998!3d10.448245!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x104d4b429e00448b%3A0x78e6eb30d0f0a2ab!2sPeace%20Plaza!5e0!3m2!1sen!2sng!4v1797522083014!5m2!1sen!2sng"
          width="600"
          height="450"
          style="border: 0"
          allowfullscreen=""
          loading="lazy"
          referrerpolicy="strict-origin-when-cross-origin"
        ></iframe>
      </div>
    </div>
  </div>
  <donationCta />
</template>

<script setup>
definePageMeta({
  layout: "page-header",
  title: "Contact Us",
});
</script>

<style lang="scss">
.contactPage {
  padding: 40px 25px 0 25px;

  @include respond-to("md") {
    padding: 50px 50px 0 50px;
  }

  @include respond-to("xl") {
    padding: 100px 100px 0 100px;
  }

  .top {
    display: flex;
    flex-direction: column;
    gap: 25px;

    @include respond-to("md") {
      flex-direction: row-reverse;
      gap: 50px;
    }
    @include respond-to("xl") {
      justify-content: center;
    }

    .info {
      position: relative;
      padding: 25px;
      display: flex;
      flex-direction: column;
      gap: 15px;
      background: $brand-color-1;
      color: $background-color;
      border-radius: 24px;
      clip-path: polygon(
        0 0,
        calc(100% - 54px) 0,
        calc(100% - 48.8px) 0.7px,
        calc(100% - 44px) 2.7px,
        calc(100% - 39.9px) 5.9px,
        calc(100% - 5.9px) 39.9px,
        calc(100% - 2.7px) 44px,
        calc(100% - 0.7px) 48.8px,
        100% 54px,
        100% 100%,
        0 100%
      );
      @include respond-to("md") {
        padding: 25px 30px;
        width: 45%;
        justify-content: space-evenly;
      }
      @include respond-to("xl") {
        width: 25%;
        justify-content: space-evenly;
      }

      .address,
      .contact,
      .open-time,
      .socials {
        h3 {
          margin-bottom: 8px;
          font-size: 18px;
          font-family: $alternate-font;
          font-weight: 500;
          i {
            margin-right: 8px;
            font-size: 16px;
            color: $brand-color-3;
          }
        }
        p {
          font-size: 14px;
          color: rgba($background-color, 0.8);
          a:hover {
            color: $background-color;
          }
        }
        .container {
          display: flex;
          gap: 15px;
          a {
            background: $brand-color-3;
            width: 30px;
            height: 30px;
            display: flex;
            justify-content: center;
            align-items: center;
            border-radius: 50%;
            transition: 0.3s;
            i {
              color: black;
              font-size: 14px;
              height: 14px;
              transition: 0.3s;
            }
            &:hover {
              background: black;
              transform: scale(1.1);
              i {
                color: $brand-color-3;
              }
            }
          }
        }
      }
    }

    .form {
      @include respond-to("md") {
        width: 55%;
      }

      h3 {
        font-family: $alternate-font;
        font-weight: 700;
        margin-bottom: 15px;
        @include respond-to("xl") {
          font-size: 24px;
        }
        &::before {
          content: "-|";
          color: $brand-color-2;
          margin-right: 5px;
        }
      }
      form {
        display: flex;
        flex-direction: column;
        align-items: start;
        gap: 15px;
        .span {
          width: 100%;
          display: flex;
          flex-direction: column;
          gap: 15px;
          @include respond-to("xl") {
            flex-direction: row;
          }
        }
        .input-group {
          width: 100%;
          display: flex;
          flex-direction: column;
          gap: 2px;
          label {
            font-family: $header-font;
            font-size: 10px;
          }
          input,
          textarea {
            padding: 10px 8px;
            width: 100%;
            background: rgba($primary-color, 1);
            outline: none;
            border: 1px solid rgba($secondary-color, 0.2);
            border-radius: 6px;
            font-size: 12px;
          }
          textarea {
            min-height: 150px;
          }

          @include respond-to("xl") {
            label {
              font-size: 12px;
            }
            input, textarea {
                padding: 16px 12px;
                font-size: 14px;
            }
          }
        }
        > button {
          border: none;
          .button {
            background: black;
            color: $background-color;
            &__icon-wrapper {
              background: $background-color;
              color: black;
            }
            &:hover {
              background: $brand-color-2;
              .button__icon-wrapper {
                background: black;
                color: $background-color;
              }
            }
          }
        }
      }
    }
  }

  .bottom {
    margin-top: 50px;
    .map {
      width: 100%;
      height: 450px;
      border: 1px solid rgba($secondary-color, 0.3);
      border-radius: 16px;
      overflow: hidden;
      iframe {
        width: 100%;
        height: 100%;
      }
    }
  }
}
</style>