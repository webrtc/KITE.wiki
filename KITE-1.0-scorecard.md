This scorecard is for KITE 1.0 only.

## A. Setup the score card

Similar to [setup of the dashboard](https://github.com/webrtc/KITE/wiki/KITE-dashboard#a-setup-the-dashboard).

## Understand the scorecard:
For now, the scorecard supports only the results sent back from the KITE-WPT test. It has 2 type of result mapping and displaying:
* Normal display, showing the wpt test suites and sub tests that have been run:
[[/images/scorecard/scorecard.png]]

* iswebrtcreadyyet display. This is inspired by the [legacy scorecard display](http://iswebrtcreadyyet.com/legacy.html). The results of the sub tests of the run test suites are put into categories (like in the [legacy scorecard display](http://iswebrtcreadyyet.com/legacy.html)).

[[/images/scorecard/readyyet_page.png]]
* In either cases, you can go deeper into the tests, or categories to see the sub tests and their results. 

* The deepest level shows the unit tests with their results, and you can see the fail message by hovering or clicking on the failed icon.

[[/images/scorecard/last_level.png]] 

[[/images/scorecard/message.png]]
