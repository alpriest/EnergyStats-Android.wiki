# Unsupported

Energy Stats was built by reverse engineering technologies (APIs) that are used by the FoxESS cloud website and app, in much the same way other 3rd party integrations were built.

FoxESS has recently made changes to their data access policies, which now limits the availability of certain data essential for Energy Stats to operate effectively. They have directed me towards using their OpenAPIs, but these do not currently include key pieces of information listed below. As a result, the functionality of Energy Stats is significantly impacted to the point where it is no longer viable.

If a sufficient number of these information types become available I will be able to update the app.

### Unavailable information

| Information | Usage |
|---|---|
| Device list | used in describing what inverters you have, and if you have solar attached to the current device for the flow tab|
| Battery residual amount | used in calculating the time to full/empty |
| Firmware versions | displayed in settings > inverter tab |
| Today's yield | displayed at the top of the power flow tab |
| Statistics | used in the stats tab, summary tab, and calculating today's yield |
| Parameter data older than 3 days | used on the parameter tab for analysing historic behaviour |
| Battery Charge Period setting | used for adjusting start/stop force charge periods |
| Battery Min SOC setting | used for adjusting min SOC settings |
| Inverter work mode setting | used for adjusting the current work mode (without schedule) |
| Scheduler template management | used for defining work mode scheduler templates |
| Datalogger data | used for displaying data logger and signal strength |