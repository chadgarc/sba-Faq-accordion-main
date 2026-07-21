# Frontend Mentor - FAQ accordion

![Design preview for the FAQ accordion coding challenge](preview.jpg)

## [Click here to visit this challenge](https://www.frontendmentor.io/challenges/faq-accordion-wyfFdeBwBz)

This project is a custom implementation of the **FAQ Accordion** challenge from Frontend Mentor.  
Even though it looks like a simple component, the development ended up being a great practical exercise to understand:

- How Bootstrap's accordion really works,
- How to override CDN styles correctly,
- How pseudo-elements behave,
- How to avoid background image distortion,
- How to build a stable layout,
- And how to integrate Sass into a lightweight workflow.

---

## 🚀 Technologies Used

- **HTML5**
- **CSS3**
- **Sass (SCSS)**
- **Bootstrap 5 (CDN)**

---

## 🧩 Challenges & Solutions

### 1. Bootstrap Accordion Arrow (`::after`)
Bootstrap uses a pseudo-element for the accordion arrow:

```css
.accordion-button::after {
  margin-left: auto;
}
```

This causes:

The text to push the arrow, gap not working, margin not working, padding not working,
justify-content not working.

Solution:  
Create an internal spacer element inside the button:

```html
<button class="accordion-button collapsed">
  <span class="label">Question</span>
  <span class="arrow-space"></span>
</button>
```

```css
.accordion-button {
  display: flex;
  align-items: center;
}

.label {
  flex-grow: 1;
}

.arrow-space {
  width: 2rem;
  flex-shrink: 0;
}

```

2. Overriding Bootstrap Padding
Bootstrap uses strong selectors like:

```css
.accordion-button:not(.collapsed)
```

My custom styles were not applying.

Solution:

```css
.accordion-button:not(.collapsed) {
  padding-left: 0 !important;
}
```

Also, in order to change the arrow for another image, first we need the class
and then the state pseudoclass after, and change the background image

```css
.accordion-button {
    &:after{
        background-image: url("../assets/images/icon-plus.svg");
        
    }
}

.accordion-button:not(.collapsed){
    &:after{
        background-image: url("../assets/images/icon-minus.svg");
    }
}
```

3. Spacing Between Accordion Items
Bootstrap collapses .accordion-item elements together.

Solution:  
Use gap on the accordion container:

```css
.accordion-item {
    border: none !important;
    margin-top: .5rem;
    margin-bottom: .5rem;
}
```

4. Divider Line Between Items
To add a clean line between each toggle:

```css
.item-1, .item-2, .item-3{
    border-bottom: 0.0625rem solid hsla(0, 0%, 91%, 0.664)!important;
}
```

5. Background Image Distortion on Large Screens
The background image was designed for 1440px, but my laptop screen is wider (1660px+).
Using cover cropped the image, contain left empty space, and auto made it too small.

Final Solution:  
Place the background as an <div> behind the content fixing the height:

```html
<div class="bg-img"> </div>
```

```css
.bg-img{
    width: 100vw;
    height: 34vh;
    position: absolute;
    background-image: url("../assets/images/background-pattern-desktop.svg");
    background-size: cover;
    background-repeat: no-repeat;
    z-index: 0;
}
```

And bring the content fordward
```css
main{
    z-index: 1;
}
```

## 📐 Layout & Main Container Adjustments

During development, the `<main>` container went through several iterations.  
At first, I relied entirely on Bootstrap’s `col` classes to let the layout adapt naturally.  
This worked, but the container would stretch too much on larger screens, causing the accordion and the background image to deform visually.

To fix this, I applied:

- A **maximum width** to keep the layout stable,
- A **minimum height** to prevent the accordion from collapsing too tightly,
- **responsive media queries** to adjust spacing and proportions,
- And Bootstrap’s grid classes together with custom CSS.

This combination gave me much better control over the layout while still keeping it responsive.  
It also prevented unwanted stretching and kept the design visually consistent across different screen sizes.

---

## 🛠️ Mixing Tools: Bootstrap + Sass + Custom CSS

One of the biggest lessons from this project is that you don’t need to rely on a single tool.  
Using Bootstrap alone wasn’t enough for the level of control I wanted, and using only custom CSS would have required rewriting many components.

By mixing:

- **Bootstrap (CDN)** for structure and behavior,
- **Sass (SCSS)** for cleaner and more organized styling,
- **custom CSS overrides** for fine‑tuning,
- And **media queries** for responsive adjustments,

I was able to build a solution that was both flexible and maintainable.

Sass especially helped keep the stylesheet readable and prevented the CSS from becoming messy or repetitive.  
It made it easier to visualize the entire styling logic and organize overrides for Bootstrap’s accordion component.


# Conclusion
This project turned out to be much deeper than expected.
It helped me understand:

- How Bootstrap structures its components,

- How to override CDN styles properly,

- How pseudo-elements behave,

- How to avoid background distortion on large screens,

- How to build a stable layout,

- And how to integrate Sass smoothly.

A great exercise to improve my control over SASS and Bootstrap.