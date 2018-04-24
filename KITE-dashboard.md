You can check out the [current public facing KITE dashboad](https://kiteboard.herokuapp.com/dashboard).

## A. Setup the Dashboard

### Deploy and run the dashboard locally

1.  Download compressed tomcat distribution, (version 8.5.20 at time of this writing) \[[*http://tomcat.apache.org/download-80.cgi\#8.5.20*](http://tomcat.apache.org/download-80.cgi#8.5.20)\]

1.  Unzip/extract anywhere.

1.  Copy ```KITE-Dashboard/target/kiteweb.war``` file to ```apache-tomcat-8.5.20/webapps```
  * If the file ```KITE-Dashboard/target/kiteweb.war``` doesn't exist, rerun the build (previous step)

4.  Start tomcat:

| Windows  | Linux / Mac |
| ------------- | ------------- |
| cd apache-tomcat-8.5.20\bin  | cd apache-tomcat-8.5.20/bin  |
| startup  | ./catalina.sh run  |

5.  Now open a browser and access the following URL [*http://localhost:8080/kiteweb*](http://localhost:8080/kiteweb)

6.  When test session finishes, stop tomcat:

| Windows  | Linux / Mac |
| ------------- | ------------- |
| cd apache-tomcat-8.5.20\bin  | cd apache-tomcat-8.5.20/bin  |
| shutdown  | ./shutdown.sh  |

## B. Understand the dashboard
### Main dashboard page:

![](https://api.media.atlassian.com/file/95282e55-802d-47e1-8642-129b7a044fd6/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjk1MjgyZTU1LTgwMmQtNDdlMS04NjQyLTEyOWI3YTA0NGZkNiI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.blxjlpGX5YyG9jQamWfh1GN-ck71sB3cL43JS6r2-hc&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-33-7.png&max-age=2940&width=700&height=397)

This page displays the overall basic information on all of the test runs that had been executed. There are:
* A list of executed configurations showing their name, the number of time they were executed,..
* Click on more details shows a overall chart on the results (SUCCESSFUL, FAILED, ERROR, PENDING):
![](https://api.media.atlassian.com/file/b9965d18-6fad-4ecb-a23b-127f30b0d10b/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmI5OTY1ZDE4LTZmYWQtNGVjYi1hMjNiLTEyN2YzMGIwZDEwYiI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.Vkiwq9iGnsh1taKmCbDmPdDCwVZCBSgEeuNoAEwZrig&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-48-15.png&max-age=2940&width=679&height=460)
* On the right of the list we have a chart showing the overall on results of all executed configurations in time.
* On the most right side is the list of all browser configuration against which the tests were run.
* Below is a tool to see the stats on video/audio transmission across all executed configuration, between 2 browsers:
   * Not all tests implemented getStats().
   * Not all browser pair has been run against each other, so not all of the has stats.
   * This display only stats on the 30 most recent runs.
   * Might take a while to gather and display the stats.

![](https://api.media.atlassian.com/file/39443104-ac74-4c2b-91c4-cf2a348bb5ed/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjM5NDQzMTA0LWFjNzQtNGMyYi05MWM0LWNmMmEzNDhiYjVlZCI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.xTYgBN9CJJlVcSRmhfaPM_MDKKm6AdhVj1CRcT4DYWo&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-54-5.png&max-age=2940&width=700&height=336)

* You can click on the name of the configuration to go to next page, or on the _last run_ link below it to go directly to the result page of the latest run.

### Tests page:

This page shows the runs of a specific executed configuration. You can see:

![](https://api.media.atlassian.com/file/d30f87e1-57c1-4bff-b090-a59322f3fd21/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmQzMGY4N2UxLTU3YzEtNGJmZi1iMDkwLWE1OTMyMmYzZmQyMSI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.JpGBGs1NYIPY3XuLhLfidg-vFjy9ZQ0FWkQooso2Y_E&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-54-47.png&max-age=2940&width=700&height=355)

* The starting and ending time of each execution.
* The included tests in each of these execution and their number of test cases.
* Clicking on the execution's name (with starting time), you will see the overall on the execution's results:
![](https://api.media.atlassian.com/file/d570e88e-21f9-4379-b649-cb144ef31962/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmQ1NzBlODhlLTIxZjktNDM3OS1iNjQ5LWNiMTQ0ZWYzMTk2MiI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.GRInM87DEcfxy3VnhA2mdEcOc8gdL8syYXitmt33cEI&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-55-50.png&max-age=2940&width=700&height=355)
* Clicking on the test name and you will be directed to the result page.

### Result page:

This page displays the detailed results of a test:

![](https://api.media.atlassian.com/file/3b0a21a5-9adc-4ed8-b19c-d740c63ebe19/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjNiMGEyMWE1LTlhZGMtNGVkOC1iMTljLWQ3NDBjNjNlYmUxOSI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.1NPdilivgpQUk3ggC6V2AfjSMZhbl_GCu3N1ol3YWZQ&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-43-10.png&max-age=2940&width=700&height=359)


* The concentric chart on the right displays the overall of the test. This type of display can go with any number of tuple size we are using for the test (2D matrix can only work with 1vs1 tests). The inner circles display the participating browsers in order with different colors. The outer circle display the results.
* On the left there's a list of result for each test case.
* The results can be filter by result (filter out result with filtering buttons) or by browser (showing all test related to one specific browser).
* Clicking on a result will show a more detailed log below the list (only relevant for error test cases for now).
* On the list there is a _stats_ column, if the icon is green, it means that stats are available for that test case. clicking on it will take you to the stat page.

### Stat page:
This page display some of the available stats obtained by calling getStatsI() during the test. 

![](https://api.media.atlassian.com/file/a12fd800-c4a1-4139-b519-2824bf21a770/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmExMmZkODAwLWM0YTEtNDEzOS1iNTE5LTI4MjRiZjIxYTc3MCI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.ZTeooE8crpkFH_D4MeP-F5AZ-h702twBZPy6wsguQho&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_16-43-59.png&max-age=2940&width=700&height=425)

There are:
* Stats on video/audio transmissions (bytes and packets) with avg packet loss and g=jitter.
* Information on the local and remote candidates if available (displayed in tab manner for browsers).
* sdp offer and answer.

### Overview pages:
There are 2 kinds of overall display. One is the concentric circles, the other is the 2D matrix (Only for 1vs1 tests). This page can be accessed by hovering over the overview tab on the side-navigation menu and choose a test. This page shows only the result of the stable version of the browsers.
![](https://api.media.atlassian.com/file/5055cdb0-4b48-42ac-9da9-19c0cc1698d7/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjUwNTVjZGIwLTRiNDgtNDJhYy05ZGE5LTE5YzBjYzE2OThkNyI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.4G7pVXwCBVvmABrpFtx_xaxpaO8OPold8PPKrMEOe84&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_17-17-3.png&max-age=2940&width=700&height=356)

![](https://api.media.atlassian.com/file/22eaceb7-d338-41eb-a7dc-fa57662910de/image?token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI2Zjg3NTkwYS1mNGI2LTQxNDQtYTc3Mi04MGQ4MWZjZWM0ZTciLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjIyZWFjZWI3LWQzMzgtNDFlYi1hN2RjLWZhNTc2NjI5MTBkZSI6WyJyZWFkIl19LCJleHAiOjE1MjQ1NjQ1MjksIm5iZiI6MTUyNDU2MTQ2OX0.x-GY6Hmofyp6tdpKUYMXpQIe9WZk7eYXu5KkPgljfok&client=6f87590a-f4b6-4144-a772-80d81fcec4e7&name=image2018-4-24_17-17-44.png&max-age=2940&width=700&height=401)


