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
Goal: Find out two inconsistencies on url links.

**Hints: One is not necessarily giving the full url. The other might be due to opening a new tab intentionally.**


## Level#5: Write your first cypress test spec
Create all the necessary tests you think that fit for assessing page https://www.hiq.se/kontakta-oss/
Think about:
* Where would you get started? 
* Any test preparation or teardown?
* What assertions to do in order to cover end-to-end features of this page?

Goal: Write a test spec that is similar to landing page and cover all the interactive DOM elements in the page


## Level#6: Try real time reload feature in cypress
When developing level#5 spec, there is possibility that some tests are failing to due to, for example, element not found or something similar, once you have fixed it. Simply save it would trigger test run in open mode if the same spec was running before and is open up still.

Goal: Get familiar with this killer feature so as to save time on test case development 


## Level#7: Learn to only run one or a few tests in one spec and trigger test run
Goal: Getting to know how to do it so as to save time on fixing the failing test(s) in one spec.


## Level#8: Learn to skip one or a few tests in one spec and trigger test run
Goal: Getting to know how to do it so as to help with debugging if a test happening first causes failure to the following test in the same spec.


## Level#9: Learn to debug where a test fails
Hints: It is no different than inspecting a DOM element in a web browser. In this case, you are inspecting a cypress command on the command log.
Goal: Getting to know how to debug failed test step is the first step to either fix it or to tell a feedback to production code.