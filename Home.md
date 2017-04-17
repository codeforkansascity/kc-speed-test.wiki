# Welcome to Code for Kansas City's KC Speed Test wiki!

## About the Project

KC Speed Test is a broadband or mobile internet speed testing site, much like [Speedtest.net](http://speedtest.net/). However, Speedtest.net (or the parent company Ookla), the results aren't released to the public and you can't compare any of the cities, companies, or their speeds. This speed test site will have open data that you can look through and compare a lot of data. This type of thing has been deployed in Seattle, Louisville, and Baltimore is working on theirs.

## About the Code

The code for KC Speed Test is forked from Open Technology Institute's [Piecewise](https://github.com/opentechinstitute/piecewise) project, which is the basis for [Seattle's Broadband Speed Test](http://www.seattle.gov/broadband-speed-test). 

## How Does It Work?

Great question!

When you go to the main URL of the Piecewise software, you fill out some basic information about the company you use, the advertised rates, and some other information. Then you run the test. The test is conducted through M-Labs, and they store the data related to the tests. Using Google's BigQuery API, Piecewise gathers the data from M-Lab about city locations, speeds, companies, etc. This data is passed back to Piecewise, where it's displayed on a Google Map.

## What's the Latest Status?

For the moment, we have it deployed to a trial Amazon EC2 instance, and it is running a Piecewise instance. The test does run, but the data returned on the city map is incorrect. The GIS data is not fully uploaded, and the configuration has changed since Piecewise was updated by OTI, so it needs to be corrected. Ultimately this will end up on CfKC's Amazon instances when they are ready.

For more specific updates, you can always jump on the CfKC Slack and join the [#kc-speed-test](https://codeforkc.slack.com/messages/C1E46BAHF) channel and ask @geekygirlsarah what the latest updates are.

## How can I help?

Currently the most helpful would be people familiar with...
* Amazon EC2 deployments
* Ansible configurations and Linux (Ubuntu) experience
* GIS neighborhood data (possibly through CfKC's [Address API](https://github.com/codeforkansascity/address-api) project.

We don't need this yet, but later we will need...
* Angular and JS frontend devs
* UI/UX and/or designers
* Maybe Python developers to implement new features

## Who Do I Contact?

Feel free to find:
* Sarah Withee (team lead and developer) on Slack @geekygirlsarah or find her at the Monday meetups
* Paul Barham (CfKC Captain), @paulbarham on Slack
* Aaron Deacon (product owner), @aarondeacon on Slack
