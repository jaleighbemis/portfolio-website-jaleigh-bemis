<script setup>
import { ref } from 'vue'

const sending = ref(false)
const submitted = ref(false)
const error = ref('')

// Netlify Forms requires a matching static form in public/__forms.html.
async function sendMessage(event) {
  if (sending.value) return

  const formElement = event.currentTarget
  sending.value = true
  submitted.value = false
  error.value = ''

  try {
    // Avoid displaying a false success message if form detection was not enabled.
    // Netlify adds a hidden form-name field when it processes a registered form.
    const formCheck = await fetch('/__forms.html', { cache: 'no-store' })
    const formHtml = formCheck.ok ? await formCheck.text() : ''
    if (!/name\s*=\s*["']?form-name["']?/i.test(formHtml)) {
      throw new Error('not-configured')
    }

    const formData = new FormData(formElement)
    const response = await fetch('/__forms.html', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams(formData).toString()
    })

    if (!response.ok) throw new Error('submission-failed')

    submitted.value = true
    formElement.reset()
  } catch (err) {
    error.value = err.message === 'not-configured'
      ? 'The contact form is not activated yet. Please try again later.'
      : 'Your message could not be sent. Please try again later.'
  } finally {
    sending.value = false
  }
}
</script>

<template>
  <section class="section-wrap contact-layout">
    <div>
      <p class="eyebrow">LET'S CONNECT</p>
      <h1>Good ideas start with <span class="heading-accent">a conversation.</span></h1>
      <p class="page-lead">Have a question about my experience or projects? Send me a message using the form. You don't need a GitHub account to get in touch.</p>
      <div class="contact-profile-link">
        <p class="eyebrow">OR EXPLORE MY WORK</p>
        <a class="text-link" href="https://github.com/jaleighbemis" target="_blank" rel="noopener noreferrer">
          View my GitHub profile <span aria-hidden="true">↗</span>
        </a>
      </div>
    </div>

    <div class="surface-card contact-card">
      <p class="eyebrow">SEND A MESSAGE</p>
      <h2>Get in touch.</h2>
      <p class="contact-form-intro">Fill out the form below and include an email address where I can reply.</p>

      <div v-if="submitted" class="form-success" role="status" aria-live="polite">
        <strong>Message sent!</strong>
        <p>Thanks for reaching out. Your message has been submitted.</p>
        <button type="button" class="text-link text-button" @click="submitted = false">Send another message</button>
      </div>

      <form
        v-else
        name="portfolio-contact"
        method="POST"
        action="/__forms.html"
        class="contact-form"
        @submit.prevent="sendMessage"
      >
        <input type="hidden" name="form-name" value="portfolio-contact" />
        <p class="honeypot-field" aria-hidden="true">
          <label>Leave this field blank <input type="text" name="bot-field" tabindex="-1" autocomplete="off" /></label>
        </p>

        <label for="contact-name">Your name</label>
        <input id="contact-name" name="name" type="text" autocomplete="name" minlength="2" maxlength="100" required placeholder="Your name" />

        <label for="contact-email">Your email</label>
        <input id="contact-email" name="email" type="email" autocomplete="email" maxlength="200" required placeholder="you@example.com" />

        <label for="contact-message">Message</label>
        <textarea id="contact-message" name="message" rows="5" minlength="10" maxlength="4000" required placeholder="Tell me what you'd like to discuss..."></textarea>

        <p v-if="error" class="form-error" role="alert">{{ error }}</p>
        <button type="submit" class="button button-primary contact-submit" :disabled="sending">
          {{ sending ? 'Sending…' : 'Send message' }} <span aria-hidden="true">↗</span>
        </button>
        <p class="contact-note">Your information is used only to respond to your message.</p>
      </form>
    </div>
  </section>
</template>