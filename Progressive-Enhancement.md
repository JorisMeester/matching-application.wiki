# Progressive Enhancement

Making sure that foundation of a website works (HMTL) and after that is complete it's time to expand with CSS and JavaScript. This way even if the CSS and JavaScript breaks on the client- or server-side because of outdated hardware, software or some browser extension, the website is still usable because it's is progressively enhanced.

## Why make something Progressive Enhanced
Nobody knows what kind of user the clients are or what kind of device they use, maybe an old computer, an outdated browser or maybe they're blind. Having good Progressive Enhancement for your website makes sure that the base works on as many devices and/or users as possible. It makes sure that even when the project gets more advanced and/or complicated code along the way the foundation is still rock-solid. An extra bonus is that good Progressive Enhancement and semantic code boosts the Search Engine Optimization of your website, so your website gets more prioritization on a search engine like Google.

![Example for Progressive Enhancement with a house](https://github.com/JorisMeester/matching-application/blob/main/images/progressive-enhancement.png)

## Prioritization and layers:
### 1. HTML, the base
HTML is the base, if it doesn't exist the website doesn't exist. It's important that the HTML is written semantically correct and doesn't require any CSS or JavaScript to function. There are many ways HTML on it's own can create a functional experience for many users (like blind people, bots or something outdated) with special tags and attributes. Some examples are: `alt` for describing pictures, `aria-label` for describing visual content to blind people, `required` in `<input>` tags for some client-side validation.

### 2. CSS, the styling
CSS is meant for styling purposes. When you look at HTML on it's own, it works... but looks kind of old and not very attractive and clean. That's why CSS can help users that rely on their sight for interaction feel more comfortable if done right. When something of the HTML looks a bit jarring for visual users you can set it aside in a place where the user can't see it with CSS like `position: absolute` and `margin-left: -999em`. This way other non-visual users or bots can use the base, because the HTML code is still there alive and kicking.

### 3. JS, manipulation when needed
JS is for some extra enhancement in usability for features of a page. For example using AJAX to GET or POST data so the page doesn't have to reload, making the experience more seamless and complete. But when the JS isn't there the user can still use a HTML link to GET or a form to POST the data.

### Resources
* video2brain. (2012, December 3). Progressive Enhancement [Video]. YouTube. https://www.youtube.com/watch?v=U38dyJhpUnA

* Sylvia Maguina. (2016, February 26). Progressive Enhancement v.s. Graceful Degradation [Video]. YouTube. https://www.youtube.com/watch?v=zhAn2fl0_A8

* Dwyer, S. (2009, April 22). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

* Wikipedia contributors. (2021, February 8). Progressive enhancement. Wikipedia. https://en.wikipedia.org/wiki/Progressive_enhancement