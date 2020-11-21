# Welcome and game on!


## Level#0: Run existing specs in open mode
* Follow file README.md in [the repo](https://github.com/yunlong276huang/hiq_cypress.git) to setup this project
* Bring up cypress in open mode
* Run all specs in one go
Goal: To be able to run all specs as did in demo

***

## Level#1: Use CLI(command line) passing parameters to run existing specs
Note: Terminal(MAC or Linux) or Power Shell(Windows) is where to enter CLI.
Below are a few examples to try out:
* Run all specs on electron headless
* Run all specs on chrome header
* Run all specs on chrome headless
* Run only one spec on chrome headless

Goal: Get familiar with usage of command line passing parameters supported by default by cypress.

**[How to run commands](https://docs.cypress.io/guides/guides/command-line.html#How-to-run-commands)**

***

## Level#2: Find out why initial loading of landing page is slow
The initial loading time of landing page took nearly 30s. It is due to multiple reasons. One of the cause is due to a js detect. Find out what it is.

Goal: Read from Terminal debugging info on what is going on and find out the call taking extra long time to get response.

***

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

***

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
Goal: Find out two inconsistencies on URL links.

**Hints: One is not necessarily giving the full URL. The other might be due to opening a new tab intentionally.**

***

## Level#5: Write your first cypress test spec
Create all the necessary tests you think that fit for testing page https://www.hiq.se/kontakta-oss/
Think about:
* Where would you get started? 
* Any test preparation or teardown?
* What assertions to do in order to cover most crucial end-to-end features of this page?

Goal: Write a test spec that is similar to landing page and cover all the interactive DOM elements in the page.

***

## Level#6: Try real time reload feature in cypress
**Hints: When developing level#5 spec, there is a possibility that some tests are failing to due to, for example, element not found or something similar. Once you make a fixed and want to test out the fix, simply saving the script would trigger test run in open mode once again if the same spec was running before and is still open up.**

Goal: Get familiar with this killer feature so as to save time on test case development.

***

## Level#7: Learn to only run one or a few tests in one spec and trigger test run
Goal: Get to know it so as to save time on fixing only the failing test(s) in one spec.

***

## Level#8: Learn to skip one or a few tests in one spec and trigger test run
Goal: Get to know it so as to help with debugging in case a test running first causes the next one to fail test in the same spec.

***

## Level#9: Learn to debug where a test fails
**Hints: It is no different than inspecting a DOM element in a web browser. In this case, you are inspecting a cypress command on the command log.**

Goal: Get to know how to debug failed test step is the first step to either fix it or to tell a feedback in production code.

***

## Level#10: Create your first custom command
For the below pdf file at HiQ webpage, create a test spec to download it to a folder name cypress/pdf-downloads under project root directory.
[HiQ Årsredovisning 2019](https://www.hiq.se/globalassets/02.-news/se/2020/hiq_ar19_webb.pdf)

**Hints:**
* Do you need an extra js package to accomplish it? if so, how to import it?
* In what way can you use this new package? (Create your own command)
* Create a new test spec and try out this new custom command for to download a pdf from an URL.

Goal: 
* Get familiar with building your own custom command whenever felt necessary.
* Increase code reusability by creating custom commands

***

## Level#11: Configure test retries

**Hint: Test retries is a built-in functionality therefore can be configured.**

Goal: Learn where you can specify test retries for to run test again when it fails.

***

## Level#12: Add test context at the end of a test case
Background: Context info in term of test environment URL, brand, build version, test steps and etc is meant to be provided per test run. Let us do it in scripts inside cypress!

**Hints:**
* **[Test structure](https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests.html#Test-Structure)**
* **[Cypress Events](https://docs.cypress.io/api/events/catalog-of-events.html#Cypress-Events)**

Goal: Context info is added at the end of a test case in the final html test report

***

## Level#13: Take a screenshot where a test step fails
**Hints:** 
* **It can be seen as a specific context to be added only when test is in state failed.**
* **[Screenshots](https://docs.cypress.io/guides/guides/test-retries.html#Screenshots)**

Goal: Screenshot is taken when a test step is failing. It is included in the final html test report

***

## Level#14: Build your own CI env command for the whole project
In package.json file, there is a **scripts** section where you can build commands for complex tasks.

In this level, we want to build one command to accomplish tasks below:
* Remove all reports and screenshots from previous test run
* Start test run of all specs in chrome headless mode
* Generate a html report in a folder under the project root directory

Goal: Get familiar with wrapping commands into a simple one for to prepare the CI environments. 