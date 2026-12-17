# Image Gallery w/ Lightbox

Click a thumbnail to see a larger version of the image over the gallery. Click Close to return to the gallery.

## 1. Build the gallery

Put your thumbnails in a gallery section. Add a container for the enlarged image and the Close button. Start the container with the class `hidden` so the CSS can hide it when the page loads.

```html
<section class="gallery">
  <img src="image1.jpg" alt="Image 1">
  <img src="image2.jpg" alt="Image 2">
  <img src="image3.jpg" alt="Image 3">
</section>

<div id="lightbox" class="hidden">
  <img id="lightbox-image" src="" alt="">
  <button id="lightbox-close">Close</button>
</div>
```

## 2. Style the gallery and overlay

Style your gallery section and images as desired. You can add a border, spacing, and adjust image size.

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0 auto;
}

.gallery img {
  width: 200px;
  height: 150px;
  cursor: pointer;
}

#lightbox {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
}

#lightbox.hidden {
  display: none;
}

#lightbox-image {
  max-width: 90vw;
  max-height: 90vh;
}
```

## 3. Open and close the lightbox with JavaScript

Use `document.querySelector()` to find the overlay, its image, and the Close button. The selector `#lightbox` matches the element with `id="lightbox"`.

```javascript
const lightbox = document.querySelector('#lightbox');
const lightboxImage = document.querySelector('#lightbox-image');
const closeButton = document.querySelector('#lightbox-close');
```

Use `document.querySelectorAll('.gallery img')` to find all the thumbnails. Loop through those images and tell the browser to run `openLightbox` when one is clicked.

```javascript
const galleryImages = document.querySelectorAll('.gallery img');

for (const image of galleryImages) {
  image.addEventListener('click', openLightbox);
}
```

When someone clicks a thumbnail, `event.target` is the image they clicked. Copy its source and alt text to the lightbox image, then remove the `hidden` class to reveal the overlay.

```javascript
function openLightbox(event) {
  const clickedImage = event.target;
  lightboxImage.src = clickedImage.src;
  lightboxImage.alt = clickedImage.alt;
  lightbox.classList.remove('hidden');
}
```

When someone clicks Close, add `hidden` back to the overlay.

```javascript
closeButton.addEventListener('click', closeLightbox);

function closeLightbox() {
  lightbox.classList.add('hidden');
}
```

Replace the sample paths and alt text with your own. Open two different images and close each one to check that the overlay shows the image you clicked.

## Complete Working Example

The example below adds a fade to the overlay. The click handlers still show and hide it by removing and restoring the `hidden` class.

{%capture css %}
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0 auto;
  justify-content: center;
}

.gallery img {
  width: 200px;
  height: 150px;
  object-fit: cover;
  cursor: pointer;
}

#lightbox {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.7);
  display: grid;
  place-content: center; 
  transition: opacity 300ms, visibility 300ms;
  visibility: visible;
  opacity: 1;
  pointer-events: all;
}
#lightbox.hidden {
  visibility: hidden;
  opacity: 0;
  pointer-events: none;
}

#lightbox img {
  max-width: 80vw; /* no wider than 80% of the screen */
  max-height: 80vh; /* no taller than 80% of the screen */
  object-fit: contain; /* Keep aspect ratio */
}

#lightbox-close {
  padding: 5px 10px;
  border: 1px solid #ccc;
  border-radius: 3px;
  cursor: pointer;
  position: fixed;
  right: 16px;
  top: 16px;
}
{%endcapture %}
{%capture html %}
<section class="gallery">   
    <img src="https://picsum.photos/800/1200?random=1">
    <img src="https://picsum.photos/1200/800?random=2">
    <img src="https://picsum.photos/800/800?random=3">
    <img src="https://picsum.photos/800/1200?random=4">
    <img src="https://picsum.photos/1200/800?random=5">
    <img src="https://picsum.photos/800/800?random=6">
    <img src="https://picsum.photos/800/1200?random=7">
    <img src="https://picsum.photos/1200/800?random=8">
    <img src="https://picsum.photos/800/800?random=9">
    <img src="https://picsum.photos/800/1200?random=10">
    <img src="https://picsum.photos/1200/800?random=11">
    <img src="https://picsum.photos/800/800?random=12">
    <img src="https://picsum.photos/800/1200?random=13">
    <img src="https://picsum.photos/1200/800?random=14">
    <img src="https://picsum.photos/800/800?random=15">    
</section>

<div id="lightbox" class="hidden">
  <img id="lightbox-image" src="" alt="">
  <button id="lightbox-close">Close</button>
</div>
{%endcapture%}
{%capture js %}
const galleryImages = document.querySelectorAll('.gallery img');
var lightbox = document.querySelector('#lightbox');
var lightboxImage = document.querySelector('#lightbox-image');
var closeButton = document.querySelector('#lightbox-close');

for (let image of galleryImages) {
  image.addEventListener('click', openLightbox);
}

function openLightbox(event) {
  const clickedImage = event.target;    
  lightboxImage.src = clickedImage.src;
  lightboxImage.alt = clickedImage.alt;
  lightbox.classList.remove('hidden');
}

closeButton.addEventListener('click', closeLightbox);

function closeLightbox() {
  lightbox.classList.add('hidden');
}


{% endcapture %}
{% include editor3.html html=html js=js css=css startTab="js" height="600px" %}

## Credits
The original draft of this tutorial used Google Bard.
