## Overview

This project builds on the [React tutorial](https://reactjs.org/tutorial/tutorial.html) to create and extend a GitHub-based Tic Tac Toe application. 

You can work alone or in a group partner; but working in a group is better for practicing the collaborative parts of GitHub (e.g., pull requests, and multiple people contributing features).

## 1. Fork an existing repo
We want to build on a working version of the Tic Tac Toe application from the React tutorial. To do so, follow these steps:
   1. [Fork](https://docs.google.com/document/d/1RoAXhAKB16HMRiENRZOpbVFIFe7HV-l3tH_6fg39rqE/edit#heading=h.elsi4pfn6iwg) this repository, which contains a working application.
   1. Clone the new fork to your machine, and make sure you can run the application. (If you are working on a team, all of you should clone the fork.)

## 2. Set up project management
   * On GitHub, create a new [[Project|Project-Management]].
      * Use the template "Automated kanban with reviews".
   * Look over the pre-populated cards. Archive them when you are done.
   * On the `Issues` tab, create the following milestones and issues:
      * **Milestone:** Publish
         * **Issue:** Deploy to GitHub Pages (label with `Enhancement`)
      * **Milestone:** Refactor the code
         * **Issue:** Rewrite Board to use two loops to make the squares instead of hardcoding them. (Pick a good label for this issue, and all the subsequent ones).
         * **Issue:** Separate each component into its own file, with its own stylesheet (similar to this suggested organization: https://reactjs.org/docs/faq-structure.html)
      * **Milestone:** Enhance the display
         * **Issue:** Bold the currently selected item in the move list.    
         * **Issue:** Display the location for each move in the format (col, row) in the move history list.
         * **Issue:** When someone wins, highlight the three squares that caused the win.
         * **Issue:** When no one wins, display a message about the result being a draw.
      * **Milestone:** Testing 
         * Note: It is much better to test _as you go_. But the tutorial does not have tests, so we will crate a milestone to add them.
         * **Issue:** Add tests for the code, inspired by this video: https://www.youtube.com/watch?v=3e1GHCA3GP0
            * Note: Here is an updated way to install the testing libraries: `npm install @testing-library/react @testing-library/jest-dom react-test-renderer --save-dev`
         * **Issue:** Add "test-on-commit" (also known as continuous integration), inspired by this article: https://medium.com/better-programming/how-to-setup-continuous-integration-ci-with-react-circleci-and-github-e0efd5040b03
 
      
## 3. Deploy the application on GitHub Pages
   * Read about [[deployment|Deploy]] and follow the linked instructions to deploy the Tic Tac Toe application on your repository's GitHub Pages.
   * Be sure to use good [[commit messages|commit-messages]]!
   * Remember to complete the card, when you're done :).

## 4. Work on the project
   * Work your way through the milestones and issues, choosing what looks interesting to you. (Normally, a team would prioritize their issues; but today the priority is based on "That looks interesting!")
   * Use good [[branching practices|git-flow]] and [[commit-message discipline|Commit-Messages]]!
   * If you are working on a team today, have each team member work on a different feature, then combine them in a single repository. To do so, make use of the `publish` command in [[git flow|git-flow]] and create [pull requests](https://guides.github.com/introduction/flow/) for your features. Review and accept each other's pull requests.

