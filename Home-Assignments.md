# Welcome to Home Assignments and game on!


## Level#0: Run existing specs in open mode
- Follow file README.md in [the repo](https://github.com/yunlong276huang/hiq_cypress.git) to setup this project
- Bring up cypress open mode
- Run all specs in one go
Goal: To be able to run all specs as done in demo


## Level#1: Use CLI(command line) with parameter to run existing specs
Note: Terminal(MAC or Linux) or Power Shell(Windows) is where to enter CLI.
Below are a few examples to try out
- Run all specs on electron headless
- Run all specs on chrome header
- Run all specs on chrome headless
- Run only one spec on chrome headless

Goal: Get familiar with command line and parameters supported by default by cypress.

**[Hints](https://docs.cypress.io/guides/guides/command-line.html#How-to-run-commands)**


## Level#2: Find out why initial loading of landing page is slow
The initial loading of landing page took nearly 30s. It is due to multiple reasons. One of the cause is due to a js detect. Find out what it is.

Goal: Read from Terminal debugging info on what is going on and find out the call taking extra long time to get response.

## Level#3: Find out why there is a special code handling footer top list
Code being referred is down below.
`		for (i = 0; i < items; i++) {`
			`if (i == 0) {`
				`cy.get('.footer-list > li')`
				    `.eq(i)`
				    `.find('ul > li:eq(0) > h5')`
				    `.should("be.visible")`
					`.should('contain.text', Cypress.env('footer-list-item-' + i))`
			`} else {`
				`cy.get('.footer-list > li')`
				    `.eq(i)`
				    `.find('h5')`
				    `.should("be.visible")`
				    `.should('contain.text', Cypress.env('footer-list-item-' + i))`
			`}	`
		`}`	