# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### Screenshot

Desktop view:
![desktop view](./screenshots/desktop_view.png)

Mobile view:
![mobile view](./screenshots/mobile_view.png)

### Links

- Solution URL: [Click to Solution](https://github.com/ChauShunWai/qr-code-component-main)
- Live Site URL: [Click to Live Site](https://fascinating-cuchufli-326cc1.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Logical CSS properties

### What I learned

I have never used CSS custom properties before. It was actually simpler than I thought. You can define it in :root or at local scope for just that specific selectors and **BOOM**, your value is reusable now. And when you decide to change the value eventually, you only need to change it once instead of all over the place.

Also, this is my first time using logical properties. I have been using width and height for a long time but the others' suggestions were right: There are other writing system in this world. Some might use top to bottom writing system. Some might use Right to Left writing system. If we hard-coded margin-left or height or width, changing to another writing system might completely break our layout. Logical properties are definitely more bulletproof since the direction of margin or width or height are more flexible and fluid depending on how you define the flowing direction.

### Continued development

Considering this challenge is newbie level, I don't see much space to polish for this project. I could maybe make the card responsive later instead of following the instructions and hard code the width of the card. Maybe, I can change it to another QR code and link it to my own URLs, like my GitHub profile, my Linkedin, or my Frontend Mentor profile. Sounds pretty doable to me.

## Author

- Website - [My Github profile](https://github.com/ChauShunWai)
- Frontend Mentor - [@ChauShunWai](https://www.frontendmentor.io/profile/ChauShunWai)
