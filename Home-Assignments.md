# Welcome to Home Assignments and game on!


## Level#0: Run existing specs in open mode
* Follow file README.md in [the repo](https://github.com/yunlong276huang/hiq_cypress.git) to setup this project
* Bring up cypress open mode
* Run all specs in one go
Goal: To be able to run all specs as done in demo


## Level#1: Use CLI(command line) with parameter to run existing specs
Note: Terminal(MAC or Linux) or Power Shell(Windows) is where to enter CLI.
Below are a few examples to try out:
* Run all specs on electron headless
* Run all specs on chrome header
* Run all specs on chrome headless
* Run only one spec on chrome headless

Goal: Get familiar with command line and parameters supported by default by cypress.

**[Hints](https://docs.cypress.io/guides/guides/command-line.html#How-to-run-commands)**


## Level#2: Find out why initial loading of landing page is slow
The initial loading time of landing page took nearly 30s. It is due to multiple reasons. One of the cause is due to a js detect. Find out what it is.

Goal: Read from Terminal debugging info on what is going on and find out the call taking extra long time to get response.


## Level#3: Why is there a special code handling on footer top level list?
Code being referred is as below.
```javascript
		for (i = 0; i < items; i++) {
			if (i == 0) {
				cy.get('.footer-list > li')
				    .eq(i)
				    .find('ul > li:eq(0) > h5')
				    .should("be.visible")
					.should('contain.text', Cypress.env('footer-list-item-' + i))
			} else {
				cy.get('.footer-list > li')
				    .eq(i)
				    .find('h5')
				    .should("be.visible")
				    .should('contain.text', Cypress.env('footer-list-item-' + i))
			}	
		}
```
Goal: Find out a potential styling issue which might be a feedback.


## Level#4: Why is there a special code handling on footer social media links?
Code bing referred is as below
```javascript
		for (i = 0; i < items; i++) {
			if (i != 2 && i != 4) {
				cy.get('.footer-list > li:eq(1) > small > ul > li')
					.eq(i)
					.find('a')
					.should("be.visible")
					.should('have.text', Cypress.env('footer-link-item-' + i))
					.should('have.attr', 'href', Cypress.env('footer-link-item-' + i + '-url'))
					.click()
				cy.url().should('include', Cypress.env('footer-link-item-' + i + '-url'))
				cy.go('back')
			}
		}
```
Goal: Find out inconsistency on url link behavior.

**Hints: One is not necessarily giving the full url. The other might be due to opening a new tab intentionally.**


## Level#5: Write your first cypress test spec
Create a new test spec named 03_contact_us.spec.js and create all the necessary tests you think that fit for assessing page https://www.hiq.se/kontakta-oss/
Think about:
* Where would you get started? 
* Any test preparation or teardown?
* What assertion to cover most of end-to-end features of this page?

Goal: Wirte a test spec that is similar to landing page to cover all the interactive DOM elements