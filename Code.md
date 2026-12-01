# Blog HTML

```
<!-- Carousel Container -->
<div class="blog-carousel-container">
  <div class="blog-carousel-track-wrapper">
    <div class="blog-carousel-track">
      <!-- Slide 1 -->
      <div class="blog-carousel-slide">
        <img src="https://cdn.shopify.com/s/files/1/0117/8252/0932/files/IMG_6077.jpg?v=1793947666" alt="Image 1">
        <div class="blog-carousel-caption">
          <h3>First Slide Title</h3>
          <p>Add your description text here for the first image.</p>
        </div>
      </div>
      <!-- Slide 2 -->
      <div class="blog-carousel-slide">
        <img src="https://cdn.shopify.com/s/files/1/0117/8252/0932/files/IMG_2493.jpg?v=1793947666" alt="Image 2">
        <div class="blog-carousel-caption">
          <h3>Second Slide Title</h3>
          <p>Add your description text here for the second image.</p>
        </div>
      </div>
      <!-- Slide 3 -->
      <div class="blog-carousel-slide">
        <img src="https://cdn.shopify.com/s/files/1/0117/8252/0932/files/IMG_2193.jpg?v=1793947666" alt="Image 3">
        <div class="blog-carousel-caption">
          <h3>Third Slide Title</h3>
          <p>Add your description text here for the third image.</p>
        </div>
      </div>
    </div>

    <!-- Navigation Arrows -->
    <button class="blog-carousel-btn prev-btn" aria-label="Previous image">&#10094;</button>
    <button class="blog-carousel-btn next-btn" aria-label="Next image">&#10095;</button>
  </div>

  <!-- Navigation Dots -->
  <div class="blog-carousel-dots">
    <span class="blog-dot active" data-index="0"></span>
    <span class="blog-dot" data-index="1"></span>
    <span class="blog-dot" data-index="2"></span>
  </div>
</div>

<!-- JavaScript for Auto-Slide and Controls -->
<script>
  document.addEventListener("DOMContentLoaded", function() {
    const track = document.querySelector('.blog-carousel-track');
    const slides = Array.from(document.querySelectorAll('.blog-carousel-slide'));
    const nextButton = document.querySelector('.next-btn');
    const prevButton = document.querySelector('.prev-btn');
    const dots = Array.from(document.querySelectorAll('.blog-dot'));
    
    let currentIndex = 0;
    let slideInterval;
    const intervalTime = 4000; // 4 seconds

    function updateCarousel(index) {
      track.style.transform = `translateX(-${index * 100}%)`;
      dots.forEach(dot => dot.classList.remove('active'));
      dots[index].classList.add('active');
      currentIndex = index;
    }

    function nextSlide() {
      let nextIndex = (currentIndex + 1) % slides.length;
      updateCarousel(nextIndex);
    }

    function prevSlide() {
      let prevIndex = (currentIndex - 1 + slides.length) % slides.length;
      updateCarousel(prevIndex);
    }

    nextButton.addEventListener('click', () => {
      nextSlide();
      resetTimer();
    });

    prevButton.addEventListener('click', () => {
      prevSlide();
      resetTimer();
    });

    dots.forEach((dot, index) => {
      dot.addEventListener('click', () => {
        updateCarousel(index);
        resetTimer();
      });
    });

    function startTimer() {
      slideInterval = setInterval(nextSlide, intervalTime);
    }

    function resetTimer() {
      clearInterval(slideInterval);
      startTimer();
    }

    if (slides.length > 0) {
      startTimer();
    }
  });
</script>

```