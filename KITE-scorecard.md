## A. Setup the score card

Similar to [setup of the dashboard](https://github.com/webrtc/KITE/wiki/KITE-dashboard#a-setup-the-dashboard).

## Understand the scorecard:
For now, the scorecard supports only the results sent back from the KITE-WPT test. It has 2 type of result mapping and displaying:
* Normal display, showing the wpt test suites and sub tests that have been run:
![](https://api.media.atlassian.com/file/f13b3e6c-2e46-42f0-aa4c-d31496c3ec70/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmYxM2IzZTZjLTJlNDYtNDJmMC1hYTRjLWQzMTQ5NmMzZWM3MCI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjYxNDgsIm5iZiI6MTUyNDU2MzA4OH0.BIfTwLp8_v9jI_BAHZtw7gRlvQnhUTikEfGrnb0YaB4&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_17-44-50.png&max-age=2940&width=700&height=200)

* iswebrtcreadyyet display. This is inspired by the [legacy scorecard display](http://iswebrtcreadyyet.com/legacy.html). The results of the sub tests of the run test suites are put into categories (like in the [legacy scorecard display](http://iswebrtcreadyyet.com/legacy.html)).

![](https://api.media.atlassian.com/file/794db365-ce76-4183-bedd-399f888c431e/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjc5NGRiMzY1LWNlNzYtNDE4My1iZWRkLTM5OWY4ODhjNDMxZSI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjYxNDgsIm5iZiI6MTUyNDU2MzA4OH0.Bj3E1XY4pjvk3U78vZaGLpwhhcCgp7RgfYRXkO1oKmA&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_17-45-31.png&max-age=2940&width=700&height=410)

* In either cases, you can go deeper into the tests, or categories to see the sub tests and their results. 

* The deepest level shows the unit tests with their results, and you can see the fail message by hovering or clicking on the failed icon.

![](https://api.media.atlassian.com/file/cff6a39b-5fa8-43d5-b8dc-1e5c63c461c6/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmNmZjZhMzliLTVmYTgtNDNkNS1iOGRjLTFlNWM2M2M0NjFjNiI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjY4NjIsIm5iZiI6MTUyNDU2MzgwMn0.BiiBE-145568UhgXhGs727H8-rKw2j7Mzbs8ysvN8dw&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_17-57-4.png&max-age=2940&width=700&height=246) 

![](https://api.media.atlassian.com/file/58ce360b-956b-43e7-b764-2d09a139845f/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjU4Y2UzNjBiLTk1NmItNDNlNy1iNzY0LTJkMDlhMTM5ODQ1ZiI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjY4NjIsIm5iZiI6MTUyNDU2MzgwMn0.efRLdCF8tObZUe-EPLbw9qQiUJlRqkWSLdxxA1a6FxI&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_17-57-23.png&max-age=2940&width=700&height=260)