# Frontend Mentor - Recipe page solution

This is a solution to the [https://www.frontendmentor.io/solutions/recipe-page-lb3E3WzsYh]. Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

  - [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
  - [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Author](#author)



## Overview

### Screenshot

![./preview.jpg] (recipe-page-main/recipe-page-main/preview.jpg)

### Links

- Solution URL: [https://github.com/moussaoui1228/recipe-page-main]
- Live Site URL: [https://recipe-page-main-cyan-delta.vercel.app/]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

#### 1- the pseudo element ::marker 
in order to style the numbers and bullets points in the list 
```css
li::marker {
  /* Try setting the color and weight here! */
}
```
#### 2- margin :auto to center the spread the margin equally 

#### 3- tr:last-child : to style only the last element 

#### 4- i said to css that the border of the cells (td) of the last child of the rows (tr) is none  
```css
 tr:last-child td {
    border : none ;
}
```
#### 5-in the li 
to put the bullet point inside just do  
```css
li {
    list-style-position : inside; 
}
```
and if you let it outside (by default) you can 
control the bullet and the writing with marging
and the writing only with padding


### Continued development

the flex box the grid and the html symantic in order to write a clean code 




## Author

- Website - [https://github.com/moussaoui1228]
- Frontend Mentor - [https://www.frontendmentor.io/profile/moussaoui1228]



[def]: ./preview.jpg