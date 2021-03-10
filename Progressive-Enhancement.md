# Progressive Enhancement

Making sure that foundation of a website works (HMTL & CSS) and after that is complete it's time to expand with JavaScript or other special features. This way even if the JavaScript or a special feature breaks on the client- or server-side the website is still usable because of the foundation.

## Why make something Progressive Enhanced
Nobody knows what kind of user the clients are or what kind of device they use, maybe an old computer, an outdated browser or maybe they're blind. Having good Progressive Enhancement for your website makes sure that the base works on as many devices and/or users as possible.

## For HTML
HTML is the base, if it doesn't exist the website doesn't exist. It's important that the HTML is written semantically correct and doesn't require any or almost no CSS or JavaScript to be used. Screenreaders for blind users don't read most CSS, so always have a `aria-label` within the HTML element that tells what's going on instead of putting in a `div` that changes color but doesn't have any `aria-label` inside to tell the blind user. And always fill an `alt` attribute inside an `<img>` element to explain what the image is all about.
To do this simply put a word in the `aria-label` tag for the blind who use screenreaders:
```html
<div class="traffic-light" aria-label="green"></div>
```
And give it a green color with CSS for most users:
```css
.traffic-light {
background-color: green;
}
```

### Resources
video2brain. (2012, December 3). Progressive Enhancement [Video]. YouTube. https://www.youtube.com/watch?v=U38dyJhpUnA

Sylvia Maguina. (2016, February 26). Progressive Enhancement v.s. Graceful Degradation [Video]. YouTube. https://www.youtube.com/watch?v=zhAn2fl0_A8

In HTML, how can I have text that is only accessible for screen readers (i.e. for blind people)? (2014, September 25). Stack Overflow. https://stackoverflow.com/questions/26032089/in-html-how-can-i-have-text-that-is-only-accessible-for-screen-readers-i-e-fo/26032207#26032207