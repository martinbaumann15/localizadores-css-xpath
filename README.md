# localizadores-css-xpath

## Objetivo 1:
Obtener el elemento que contiene el texto: “START BOOTSTRAP”

CSS:
document.querySelector(".navbar-brand")

XPath Absoluto:
/html/body/nav/div/a

XPath Relativo:
(//div/a)[1]


## Objetivo 2:
Obtener el elemento que contiene el texto: “Graphic Artis - Web Designer - Illustrator”

CSS:
document.querySelector(".masthead-subheading.font-weight-light.mb-0")

XPath:
//p[@class='masthead-subheading font-weight-light mb-0']


## Objetivo 3:
Obtener el elemento padre del elemento que contiene el texto: “Freelancer is a free bootstrap theme created by Start Bootstrap. The download includes the complete source files including HTML, CSS, and JavaScript as well as optional SASS stylesheets for easy customization.”

CSS:
document.querySelector(".lead").parentElement

CSS:
document.querySelector(".col-lg-4.ms-auto")

XPath:
(//p[@class='lead'])[1]/..


## Objetivo 4:
Obtener el elemento padre del elemento que contiene el texto: “2215 John Daniel Drive Clark, MO 65243”

CSS:
document.querySelector(".lead.mb-0").parentElement

XPath:
(//p[@class='lead mb-0'])[1]/..


## Objetivo 5:
Obtener el elemento de la red social LinkedIn

CSS:
document.querySelector('[data-icon="linkedin-in"]').parentElement

XPath:
//*[@data-icon='linkedin-in']/..


## Objetivo 6:
Obtener el elemento del botón de descarga con el texto: “Free Download”

CSS:
document.querySelector('a[href^="https://startbootstrap.com"]')

XPath:
//a[@href='https://startbootstrap.com/theme/freelancer/']


## Objetivo 7:
Obtener el elemento que contiene la imagen

CSS:
document.querySelector('div[data-bs-target="#portfolioModal1"]')

XPath:
//div[@data-bs-target='#portfolioModal1']
