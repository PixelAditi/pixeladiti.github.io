# Insert: "I do 20 other things"

Two small edits to `index.html`. Re-read the file first; anchors are matched by text, not line numbers.

## 1. CSS: paste just before `</style>`

```css
  .others { container-type: inline-size }
  .others-collage { display: grid; grid-template-columns: repeat(7, 1fr); grid-auto-rows: calc((100cqw - 60px) / 7); grid-auto-flow: dense; gap: 10px }
  .others-collage img { display: block; width: 100%; height: 100%; object-fit: cover; border-radius: 12px; background: var(--wash) }
  .others-collage .wide { grid-column: span 2 }
  .others-cursor { position: fixed; left: 0; top: 0; z-index: 10; display: flex; align-items: flex-start; pointer-events: none; opacity: 0; transition: opacity .15s }
  .others-cursor.on { opacity: 1 }
  .others-cursor.flip { flex-direction: row-reverse }
  .others-cursor.flip svg { transform: scaleX(-1) }
  .others-cursor.flip span { margin: 14px -2px 0 0 }
  .others-cursor svg { width: 18px; height: 18px; flex: none }
  .others-cursor span { margin: 14px 0 0 -2px; padding: 4px 9px; border-radius: 6px; background: #111; color: #fff; font-size: 13px; line-height: 1.3; white-space: nowrap }
  @media (hover: hover) { .others-collage img[data-label] { cursor: none } }
  @container (max-width: 640px) {
    .others-collage { grid-template-columns: repeat(3, 1fr); grid-auto-rows: calc((100cqw - 12px) / 3); gap: 6px }
    .others-collage img { border-radius: 10px }
  }
```

## 2. HTML: paste right after `<section class="photo" aria-labelledby="photo-title"></section>` and before `<footer aria-labelledby="contact-title">`

The section uses class `others`, which the existing JS renderer (keys design/read/write/photo) does not target.

```html
  <section class="others" aria-labelledby="others-title">
    <div class="row-head"><div><h2 id="others-title">I do 20 other things</h2></div></div>
    <div class="others-collage" role="group" aria-label="Photos of things I do">
        <img src="other-things-1.jpg" data-label="I dance" alt="Aditi performing a classical dance duet on stage" width="670" height="720" loading="lazy" style="object-position: 50% 40%">
        <img src="other-things-2.jpg" data-label="I travel" alt="Aditi jumping on a mountain trail with snowy peaks behind" width="540" height="720" loading="lazy" style="object-position: 50% 72%">
        <img class="wide" src="other-things-14.jpg" data-label="I sketch" alt="Aditi holding up her ink sketch of a domed tomb in a park" width="720" height="540" loading="lazy" style="object-position: 50% 78%">
        <img src="other-things-4.jpg" data-label="I do acro yoga" alt="Aditi doing acro yoga with a partner in a park" width="509" height="720" loading="lazy" style="object-position: 50% 55%">
        <img src="other-things-5.jpg" data-label="I slackline" alt="Aditi holding slackline straps in a park" width="540" height="720" loading="lazy" style="object-position: 50% 35%">
        <img src="other-things-6.jpg" data-label="I do aerial yoga" alt="Aditi upside down in an aerial yoga hammock" width="324" height="720" loading="lazy" style="object-position: 50% 45%">
        <img src="other-things-7.jpg" data-label="I balance on a slackline" alt="Aditi slacklining under a tree at night" width="540" height="720" loading="lazy" style="object-position: 50% 65%">
        <img src="other-things-8.jpg" data-label="I run" alt="Aditi after finishing the Decathlon 10K run in Delhi" width="404" height="720" loading="lazy" style="object-position: 50% 75%">
        <img class="wide" src="other-things-9.jpg" data-label="I practice yoga" alt="Aditi in a wheel pose on a beach" width="540" height="720" loading="lazy" style="object-position: 50% 66%">
        <img class="wide" src="other-things-10.jpg" data-label="I conduct heritage walks" alt="Aditi talking with a group on a heritage walk" width="720" height="480" loading="lazy" style="object-position: 50% 40%">
        <img src="other-things-11.jpg" data-label="I geek out on architecture" alt="Aditi pointing out buildings on an old city street" width="480" height="720" loading="lazy" style="object-position: 50% 55%">
        <img src="other-things-12.jpg" data-label="I go to art galleries and museums" alt="Aditi looking at a Picasso painting in a museum" width="541" height="720" loading="lazy" style="object-position: 50% 40%">
        <img src="other-things-13.jpg" data-label="I cycle" alt="Aditi holding a bicycle overhead on railway tracks at sunset" width="539" height="720" loading="lazy" style="object-position: 50% 45%">
        <img class="wide" src="other-things-3.jpg" data-label="I do headstands" alt="Aditi in a headstand on the grass by a lake" width="720" height="405" loading="lazy" style="object-position: 50% 100%">
        <img class="wide" src="other-things-15.jpg" data-label="I go for treks and hikes" alt="Aditi in a rain poncho on a mountain trek" width="720" height="540" loading="lazy" style="object-position: 50% 72%">
        <img src="other-things-16.jpg" data-label="I swim" alt="Aditi swimming in a lake surrounded by green hills" width="540" height="720" loading="lazy" style="object-position: 50% 55%">
    </div>
  </section>
```

## 3. Hover label: paste just before `</body>`

```html
<div class="others-cursor" aria-hidden="true"><svg viewBox="0 0 18 18"><path d="M2 1.5 16 8 9.4 9.6 6.6 16z" fill="#111" stroke="#fff" stroke-width="1.2" stroke-linejoin="round"/></svg><span></span></div>
<script>
  (() => {
    const cursor = document.querySelector('.others-cursor');
    const text = cursor.querySelector('span');
    document.querySelectorAll('.others-collage img[data-label]').forEach(img => {
      img.addEventListener('pointermove', event => {
        if (event.pointerType !== 'mouse') return;
        text.textContent = img.dataset.label;
        const flip = event.clientX + cursor.offsetWidth > innerWidth - 8 ? cursor.offsetWidth - 2 : 0;
        cursor.classList.toggle('flip', flip > 0);
        cursor.style.transform = `translate(${event.clientX - flip}px, ${event.clientY}px)`;
        cursor.classList.add('on');
      });
      img.addEventListener('pointerleave', () => cursor.classList.remove('on'));
    });
  })();
</script>
```

## Images

`other-things-1.jpg` to `other-things-16.jpg` are already in the site root next to `index.html`. They total about 1.1 MB (max 720px, roughly 30-130 KB each, metadata stripped). Upload them with `index.html`. Photos show as squares, with five as wide 2:1 tiles (`class="wide"`); each `object-position` sets its crop focus.

## Optional

To add a nav link, append `<a href="#others-title">other things</a>` after the photography link in `.site-head nav`.
