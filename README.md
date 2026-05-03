<!-- Connect -->
  <div class="section">
    <div class="section-title">📫 Connect With Me</div>
    <div class="connect-grid">
      <a class="connect-btn connect-linkedin" href="https://linkedin.com/in/campbelljack">
        💼 LinkedIn — Campbell Jack
      </a>
      <a class="connect-btn connect-email" href="mailto:campbelljack@gmail.com">
        ✉️ campbelljack@gmail.com
      </a>
    </div>
  </div>

  <!-- Quote -->
  <div class="quote">
    <p class="quote-text">
      "The best machine learning models are not just technically sound — they are built with 
      <em>precision</em>, <em>purpose</em>, and a deep understanding of the problems they are designed to solve."
    </p>
  </div>

</div>

<script>
  // Typing animation
  const phrases = [
    'Building intelligent systems at scale...',
    'Python | C++ | JavaScript | AWS',
    'ML Engineer @ Amazon AWS',
    'PhD Candidate — King\'s College London',
    'Turning data into decisions...'
  ];

  let phraseIndex = 0;
  let charIndex = 0;
  let isDeleting = false;
  const typingEl = document.getElementById('typing');

  function type() {
    const current = phrases[phraseIndex];
    if (isDeleting) {
      typingEl.textContent = current.substring(0, charIndex - 1);
      charIndex--;
    } else {
      typingEl.textContent = current.substring(0, charIndex + 1);
      charIndex++;
    }

    if (!isDeleting && charIndex === current.length) {
      setTimeout(() => { isDeleting = true; }, 2000);
    } else if (isDeleting && charIndex === 0) {
      isDeleting = false;
      phraseIndex = (phraseIndex + 1) % phrases.length;
    }

    const speed = isDeleting ? 40 : 70;
    setTimeout(type, speed);
  }

  type();

  // Stagger badge animations
  document.querySelectorAll('.badge').forEach((badge, i) => {
    badge.style.animationDelay = ${i * 0.08}s;
  });

  // Intersection Observer for section animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.style.animationPlayState = 'running';
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.section').forEach(section => {
    section.style.animationPlayState = 'paused';
    observer.observe(section);
  });
</script>
</body>
</html>

*"The best machine learning models are not just technically sound — 
they are built with precision, purpose, and a deep understanding 
of the problems they are designed to solve."*
