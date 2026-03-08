## Can you add more export rates / times of day so the earnings are more accurate?
The data you see in Energy Stats is only provided by Fox for a whole hour/day/month/year and not stored within the app.

If more time periods were added in Energy Stats it would only let you see more accurate earnings when looking at the data by the hour. e.g. on the stats page for a single day the earning would be more accurate as the data is broken down by hour. However when looking at any period longer than a day the data wouldn't be accurate as the data just reports how much was consumed across the whole day/month/year. This would mean you'd see one earnings amount when looking at a single day, and a different amount when looking at other date periods.

The best solution is to use your energy suppliers' app which will be accurate, or take a monthly bill and look for the average amount you pay for a unit and enter that into Energy Stats.

## How do I show battery capacity on the power flow screen?
Tap the battery % amount to toggle between capacity and percentage.

## Why does the battery temperature not match the Fox apps?
FoxESS show the lowest cell temperature in their app and they do not make it available on OpenAPI to 3rd party applications.

## Can you make the data update more frequently than every 5 minutes?
No. This is controlled by FoxESS who only make data snapshots available every 5 minutes. If you want more accurate data then check out [Home Assistant](https://www.home-assistant.io) and the [FoxESS_EM plugin](https://github.com/nathanmarlor/foxess_em). Essentially this means running your own computer at home which will read the data from your inverter every second or so and store it locally. You are then bypassing FoxESS entirely.

## Why don't the numbers on the power flow add up?
There are losses in the system which are not available on the FoxESS data feed. E.g. your inverter will use some energy to run which it may take from the Solar/battery feed. If you have greater concerns about the numbers please speak to your installer or ask on one the community or Facebook group.

## Why don't my data yield totals add up?
FoxESS don't total their data correctly so it shows in the app. For example if you look at the stats on foxesscloud.com for a given day and sum the yield, then switch to monthly view and look at the same day, you will get different values. The data seen in the Energy Stats app comes directly from FoxESS hence we just report their anomaly.

## Why don't my per-string totals add up to my daily PV generation total?
The PV generation total is stored in your inverter and contains an accurate total. Fox only take string readings every 5 minutes and Energy Stats performs an integration to calculate a daily total. This means that if you have a spike in generation between the 5 minute readings that would only be captured in the inverter total.

## Could you trigger alerts? e.g. when battery level gets below a specific amount
No. This requires the data to be fetched very frequently for it to be accurate enough. See Home Assistant above as that has the capability built-in and can send alerts and trigger home automation.

## Could you make my mode schedule change automatically, e.g at a given time?
No. This requires the app to be constantly running for it to automatically reset the mode at a given time. If the app were to be offline, your phone out of battery etc then it wouldn't be changed. Home Assistant is your best solution for this.

## Why doesn't the widget update more often?
Android restricts how often a widget can be scheduled for refresh to preserve battery life and network usage. The widget asks Android to update it every 20 minutes but ultimately this is up to your phone to decide if there are sufficient resources available to do so.

## I've spotted a bug! What should I do?
Please email me via the settings page link and let me know as much as you can. e.g. OS version, device and full details to recreate the issue such as a video.

## I'm a developer and would like to write a new feature
Great, i'm open for support! Please open a PR with your changes on the [GitHub repository](https://github.com/alpriest/EnergyStats)

## I'm a designer and would to like to improve your designs
Great - i'm not a designer so would love any help! Please get in touch via the settings page link.