<img width="600px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/washer.jpg" />

## Pre-work (by IT and Hiring Manager)

- Hiring manager initiates 'New Hire' process through BambooHR and IT Service Desk
- Laptop shipped to team member
- Box setup
- Outlook email setup
- Slack access setup
- Jira/Confluence access setup
- BambooHR setup
- Expensify setup
- Github access requested/given (by IT or Ben/Seth?)
- Lauren/Pat should have new team member added to team ceremonies

## Week 1-2

### Getting access to systems

- [ ] Ensure new team member has gone through the first 4 "onboarding meetings" on their first day. [Onboarding Sessions](https://enbala.app.box.com/file/794262781598?s=rs2h8zc3snk98dl3iwp5brolmtysorm5)
  - Onboarding calendar: onboarding@enbala.com
  - Additional [corporate-wide onboarding info](https://enbala.app.box.com/file/785560792760?s=nwvnauyvis8brs8co85nu1udwxqbynqv)
- [ ] Have an initial meeting with onboarding mentor (mentor to initiate first contact to team member)
  - Onboarding mentor should be able to direct new team member to the right ENG for specific subject matter expert questions.
- [ ] Create Service Request for GitHub access. [Service Request Link](https://enbala.atlassian.net/servicedesk/customer/portal/3/group/7/create/106)
- [ ] New team member gains access to repo/wiki where checklist lives and begins maintaining and keeping up with their completed steps
- [ ] Create Service Request for DataDog access [Service Request Link](https://enbala.atlassian.net/servicedesk/customer/portal/3/group/7/create/106)
- [ ] Setup ssh keys set up to access QA instances. [Documentated Process](https://github.com/Enbala/infrastructure/wiki/SSH)
- [ ] View [DataDog training session](https://enbala.box.com/s/725delq5w6wv4uc4b3gli01dk2n7la3x) then discuss any questions with onboarding mentor
- [ ] Successfully SSH into a QA instance
- [ ] Pair with onboarding mentor to walk through starting and stopping instances on QA (NOTE: Document this process!)

### Get local environment ready

- [ ] Set up VPP Umbrella repo locally. [Documented Process](https://github.com/Enbala/vpp#local-development)
- [ ] Run tests locally successfully. [Documented Process](https://github.com/Enbala/vpp#running-the-tests)
- [ ] Set up integration tests. [Documented Process](https://github.com/Enbala/vpp/tree/main/integration_tests#vpps-integration-test-suite)
- [ ] Run integration tests locally successfully. [Documented Process](https://github.com/Enbala/vpp/tree/main/integration_tests#usage---running-locally)

### Start building business context

- [ ] Begin reading Engineering-Guide: https://github.com/Enbala/engineer-guide/wiki (Primary resource, and the place that ENG has more control to update and fill any gaps)
- [ ] Watch Concerto demo to start building an understanding of the application: https://enbala.app.box.com/file/683754526458?s=w2efo6xs5io8gu6ib9rc9nvuz1eotdiu (**TODO**: is outdated, not super structured, but is a good add-on resource, but not a required resource)

## Week 3-4

### Continue building business context

- [ ] Continue reading engineering-guide
- [ ] Review integration tests (NOTE: Suggest particular tests for happy paths)
- [ ] Work with onboarding mentor to use Concerto to set up a VPP with some assets and running an event using the sims adapter
- [ ] Pair with on a low complexity defect, feature or test automation item
- [ ] Submit a pull request with your pairing partner
- [ ] Resolve any pull request comments with your pairing partner
- [ ] Merge your first pull request

## Week 5-6

### Building understanding of the stack

- [ ] Pair with onboarding mentor to review GitHub Actions to understand the deployment pipeline
- [ ] CI for regression tests is set in this file: https://github.com/Enbala/vpp/blob/master/.github/workflows/regression.yml#L167
- [ ] Pair with onboarding mentor on packaging a local version of Vpp and uploading it to S3
- [ ] Pair with onboarding mentor to deploy a specific version of Vpp to a QA instance
- [ ] Pair with onboarding mentor to learn how to check the statuses of packages that are installed on a QA instance
- [ ] Pair with onboarding mentor to learn how to do tagging of releases for adapters, for VPP, etc [Documented Process](https://github.com/Enbala/engineer-guide/blob/master/process/build.md#tagging)
- [ ] Pair with onboarding mentor to learn how to do merge-ups (we do this so
  much for our various versions, this would be super helpful) [Documented
  Process](https://github.com/Enbala/vpp/blob/main/vpp/hotfix_merge_process.md)

### Participate in a pull request

- [ ] Add one or more comments or questions to an open pull request (can simply be pointing out a type or asking a question on how something works)
- [ ] Once the comment or question is resolved, approve your first pull request

## Week 7-8

### Understanding our ecosystem + continue building business context

- [ ] Pair with another engineer to select and set up another adapter locally (specific adapter will be informed by the team you're assigned to and which adapter(s) they are actively working on or have historical context of)
- [ ] Pair with a Product Owner or Customer Success to run through a common use case using this adapter

### Building and understanding some basic ops

- [ ] Pair with an infrastructure engineer OR QA engineer to restart Vpp or an adapter
- [ ] Pair with an infrastructure engineer OR QA engineer to learn how to tail Vpp logs
- [ ] Pair with another engineer or a QA engineer to learn how to change configuration for Concerto or an adapter
- [ ] Continue pairing with other engineers on stories
- [ ] Work on another low-med complexity story or defect
- [ ] Present finished story(ies) in Iteration Demos   

## Week 9-10

### Understanding testing process and testing tools

- [ ] Pair with a QA engineer to walk through the QA process
- [ ] Pair with a QA engineer and write one regression test
- [ ] Take lead on a low complexity defect or story from start to finish, including demoing in iteration demo meeting
- [ ] Do a code walk through during Technical Town Hall
- [ ] Add any missing information to engineering-guide / wiki (can be missing information, diagrams, graphs, etc)

### Continue building business context and processes

- [ ] Participate in a sales call to understand how the software is being sold or marketed (**TODO**: talk to Tony/Ben about this)
- [ ] Participate / Pair with a Product Owner and Team Lead in writing a story
