# Welcome and game on!


## Level#0: Run existing specs in open mode
* Follow file README.md in [the repo](https://github.com/yunlong276huang/hiq_cypress.git) to setup this project
* Bring up cypress in open mode
* Run all specs in one go

Goal: Can run all specs as did in demo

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

***Answers:***
* Run tests on CLI: 
    * Run all tests on Electron browser Headless
    ```console
    $ npx cypress run
    ```
    * Run all tests on Chrome browser Header
    ```console
    $ npx cypress run -b chrome
    ```
    * Run all tests on Chrome browser Headless
    ```console
    $ npx cypress run -b chrome --headless
    ```
    * Run tests per env or brand
    ```console
    $ npx cypress run --env configFile=hiqSE
    ```
    * Run tests per spec
    ```console
    $ npx cypress run --env configFile=hiqSE --spec 'cypress/integration/general/02_landing.spec.js'
    ```

*Do you know that it is also possible to run cypress tests without passing any env config file in current template?* 

**The reason behind is the additional script done in /Users/yunlong/Polystar/hiq_cypress/cypress/plugins/index.js**
```console
$ npx cypress run
```

***

## Level#2: Find out why initial loading of landing page is slow
The initial loading time of landing page took nearly 24s. Find out what causes this. With finding out the reason, do you have any suggestion to Frontend developer to improve this?

Goal: Can read debugging info and find out which step takes extra long time to finish from Terminal.

***Answers:***
* The background image (GET https://www.hiq.se/globalassets/00.-start/index-header.png)
* Ways to figure this out
  * Alternative #1: Open up Chrome Devtools in a incognito mode tab then visit page, check network tab for to inspect what is taking time
  * Alternative #2: Run a test spec in cypress test runner and read debugging info from teminal
* Feedback to Frontend Team: Is it necessary to load such a big size image on landing page? 
* Besides, it seems there is some improvements done such that it takes now 6s to download this image. Now the size is 2.1MB. Can recall it was something around 20 ish MB before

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

***Answers:***
* Footer list item texts in UI seem on the same level but in HTML document they are not. See below:
![Highlight](https://www.linkpicture.com/q/Screenshot-2022-01-08-at-11.21.31.png)
* Therefore it is inconsistent. Do we have a good reason why it should not be consistent?

***

## Level#4: Why is there a special code handling on footer social media links?
Code bing referred is as below
```javascript
		for (i = 0; i < items; i++) {
			if (i != 0 && i != 3) {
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

**Hints: One is with incorrect URL. The other is rather opening a new tab than a redirect. Is it intentional?**

Goal: Find out two inconsistencies on URL links.

***Answers:***
* #1- 
```html
<a href="~/link/4250b1e24503426085957e1a4a80ebad.aspx">Info- och IR- kontakt</a>
```
--> The url is incorrect.
* #2- 
```html
<a href="https://career.hiq.se/" target="_blank" title="Jobba på HiQ">Jobba på HiQ</a> 
```
--> This opens up a new tab.

***

## Level#5: Write your first cypress test spec
Create all the necessary tests you think that fit for testing page https://www.hiq.se/kontakta-oss/

Think about:
* Where would you get started? 
* Any test preparation or teardown?
* What tests to do in order to cover most crucial end-to-end features of this page?

Goal: Write a test spec that is similar to landing page.

***Answers:***
* Check 'cypress/integration/general/03_contact_us.spec.js'.
* Note corresponding content config updates are in 'config/hiqSE.json'. 

***

## Level#6: Try real time reload feature in cypress
**Hints: When developing level#5 spec, there is a possibility that some tests are failing to due to, for example, element not found or something similar. Once you make a fixed and want to test out the fix, simply saving the script would trigger test run in open mode once again if the same spec was running before and is still open up.**

Goal: Get familiar with this killer feature. It will save your time on test case development!

***Answers:***
* Assuming that we opened up Cypress Runner for hiqSE already, first run spec 'cypress/integration/general/01_cookie.spec.js' only.
* Then do some changes to the file and press save file keyboard inputs(cmd + S for MAC or Linux user). It immediately triggers a re-run of test spec based on the new changes.
* This means you can immediately verify test spec script changes.
* Note: if any changes done on relevant config file, this feature won't take effect at all since the config file is loaded once at the beginning.

***

## Level#7: Learn to only run one or a few tests in one spec
Goal: Can focus on fixing failing test(s) in one spec.

***Answers:***
* Add ".only" after it which is the entry of an independent test in a test spec as below.
```javascript
	it.only('Verify lanuage page close button', function () {
		cy.get('button#trigger-langoverlay').scrollIntoView({ force: true }).click()
		cy.get('button#trigger-langoverlay > .fa').click()
		cy.get('.overlaylang').should('not.visible')
	})
```
* Then hit save key to trigger real time reloading feature. The spec to run will only run this single test case if it is the only one with "only" mark.
* What happens if there are two tests with ".only" mark in one test spec? Well, they both will be run. 
* In real world scenario, for debugging purpose, we probably will add one ".only" at a time.

***

## Level#8: Learn to skip one or a few tests in one spec
Goal: Can temporarily skip failing tests while wait for production code fixes for example.

***Answers:***
* Add ".skip" after it which is the entry of an independent test in a test spec as below.
```javascript
	it.skip('Verify lanuage page close button', function () {
		cy.get('button#trigger-langoverlay').scrollIntoView({ force: true }).click()
		cy.get('button#trigger-langoverlay > .fa').click()
		cy.get('.overlaylang').should('not.visible')
	})
```
* Then hit save key to trigger real time reloading feature. The spec to run will skip running this single test case.
* It is OK to add multiple ".skip" marks in one test spec.
* One use case for adding ".skip" mark is to disable one or a few test run when they are not ready yet.

***

## Level#9: Learn to debug where test run fails
**Hints: It is no different than inspecting a DOM element in a web browser. In this case, you are inspecting a cypress command on the command log.**

Goal: Know how to debug failed test step is the starting point to figure out whether to fix it or to give a feedback in production code.

***Answers:***
* Assume in Cypress Test Runner, after starting a test run, we encounter a failed test step. 
* First off read the RED text both on the step and the bottom debugging info
* If ever, we need to dig deeper, inspect the failed step and check details in console tab.

***

## Level#10: Create your first custom command in cypress
For the below pdf file at HiQ webpage, create a test spec to download it to a folder name **cypress/pdf-downloads** under the project root directory.
[HiQ Årsredovisning 2019](https://www.hiq.se/globalassets/02.-news/se/2020/hiq_ar19_webb.pdf)

**Think about:**
* **Do you need an extra js package to accomplish it? if so, how to import it?**
* **In what way can you use this new package? ([Create custom command](https://docs.cypress.io/api/cypress-api/custom-commands.html))**
* **Create a new test spec and try out this new custom command for to download a pdf from an URL.**

Goal: 
* Get familiar with building a custom command whenever felt necessary.
* Increase code reusability by creating custom commands

***Answers:***
* Add the new dependency("cypress-downloadfile": "^1.2.1") in 'package.json'
* Register relevant scripts of enabling using the custom command in 'cypress/plugins/index.js' and 'cypress/support/commands.js'
* Use the custom command in a test spec, for example: 'cypress/integration/general/04_download_report.spec.js'
* Followed by PPT slides to tell why and how we could build a new custom command


***

## Level#11: Configure test retries

**Hint: Test retries is a built-in functionality therefore can be configured.**

Goal: Learn where you can specify test retries for to run test again when it fails.

***Answers:***
* We can config test retries in cypress global config file 'cypress.json'. See below
```json
{
  "projectId": "dummy",
  "chromeWebSecurity": false,
  "defaultCommandTimeout":15000,
  "pageLoadTimeout": 30000,
  "viewportWidth":1600,
  "viewportHeight":900,
  "requestTimeout":10000,
  "responseTimeout": 30000,
  "trashAssetsBeforeRuns": true,
  "waitForAnimations": true,
  "retries": 1,
  "reporter": "cypress-multi-reporters",
  "screenshotsFolder": "cypress/reports/screenshots",
  "videosFolder": "cypress/reports/videos",
  "reporterOptions": {
    "reporterEnabled": "mochawesome",
    "mochawesomeReporterOptions": {
      "reportDir": "cypress/reports",
      "quite": true,
      "inline":true,
      "overwrite": false,
      "html": false,
      "json": true
    }
  }
}
```

***

## Level#12: Add test context at the end of a test case
Background: Context info in term of test environment URL, brand, build version, test steps and etc are meant to be provided per test run. Let us do it in scripts inside cypress!

**Hints:**
* **[Test structure](https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests.html#Test-Structure)**
* **[Cypress Events](https://docs.cypress.io/api/events/catalog-of-events.html#Cypress-Events)**

Goal: Context info will be added in the final html test report after a headless test run

***Answers:***
* In file 'cypress/support/index.js', add below block.
```javascript
const addContext = require('mochawesome/addContext');

Cypress.on('test:after:run', test => {
	addContext(
		{ test },
		{
			title: 'Environment Details',
			value:
				'URL: ' +
				Cypress.config('baseUrl')
		}
	)
})
```
* In file 'cypress/support/commands.js', add a new custom command as below.
```javascript
const addContext = require('mochawesome/addContext');

Cypress.Commands.add('addTestContext', (title, value) => {
	cy.once('test:after:run', test => addContext({ test }, { title, value }))
})
```
* Use the new customer command in a dedicate test spec to detail test steps. See below example in file 'cypress/integration/general/01_cookie.spec.js'.
```javascript
        it('Verify cookie banner', function () {
            cy.addTestContext(
                'Test Description',
                'Test Steps: ' +
                '\n1. Visit landing page for the first time' +
                '\n2. Check cookie banner is visible' +
                '\n3. Click OK button to approve cookie consent' +
                '\n4. Verify the cookie value is set to 1 and the cookie banner disappears' +
                '\n\nTest Script last modified by: Yunlog Huang'
            )

            // Verify cookie banner visible and accept it
            cy.get('div#cookie-info').scrollIntoView({ force: true }).should('be.visible')
            cy.get('div#cookie-info > div > a').click()

            // Verify cookie value udpated and banner disappears
            cy.getCookie('hiqCookie').should('have.property', 'value', '1')
            cy.get('div#cookie-info').should('not.visible')

        })
```
***

## Level#13: Take a screenshot where a test step fails
**Hints:** 
* **It can be seen as a specific context to be added only when test is in state failed.**
* **[Screenshots](https://docs.cypress.io/guides/guides/test-retries.html#Screenshots)**

Goal: When a test step fails, a screenshot will be added in the final html test report after a headless test run

***Answers:***
* In file 'cypress/support/index.js', add below block.
```javascript
Cypress.on('test:after:run', (test, runnable) => {
	if (test.state === 'failed') {
		addContext(
			{ test },
			{
				title: 'Screenshot after failure',
				value: `./screenshots/${Cypress.spec.name}/${runnable.parent.title} -- ${test.title} (failed).png`
			}
		)
	}
})
```
* Bonus if we also want to add video attached to each test after test run. In file 'cypress/support/index.js', add below block.
```javascript
Cypress.on('test:after:run', (test, runnable) => {

	addContext(
		{ test },
		{
			title: 'Video',
			value: `./videos/${Cypress.spec.name}.mp4`
		}
	)

})
```

***

## Level#14: Build your own CI env command for the whole project
In package.json file, there is a **scripts** section where you can build commands for complex tasks which aims for CI env.

In this level, we want to build one command to accomplish tasks below:
* Remove all reports and screenshots from previous test run prior to a new test run
* Start test run of all specs in chrome headless mode
* Generate a html report in a folder under the project root directory

Goal: Get familiar with wrapping commands into a simple one for to prepare the CI env tasks. 

***Answers:***
* Populate scripts block in file 'package.json'
```json
  "main": "index.js",
  "scripts": {
    "pretest": "rm -rf cypress/reports/*",
    "test:hiqSE": "npx cypress run --env configFile=hiqSE -b chrome",
    "test:hiqcareerSE": "npx cypress run --env configFile=hiqcareerSE -b chrome",
    "combine-reports": "npx mochawesome-merge cypress/reports/*.json -o cypress/reports/report.json",
    "generate-report": "marge cypress/reports/report.json -f report -o cypress/reports/",
    "posttest": "npm run combine-reports && npm run generate-report",
    "cypress:hiqSE": "npm run pretest; npm run test:hiqSE; npm run posttest",
    "cypress:hiqcareerSE": "npm run pretest; npm run test:hiqcareerSE; npm run posttest"
  },
```
* Run tests with a custom command
    * For env hiqSE
    ```console
    $ npm run cypress:hiqSE
    ```
    * For env hiqcareerSE
    ```console
    $ npm run cypress:hiqcareerSE
    ```