Energy Stats was built by reverse engineering technologies (APIs) that are used by the FoxESS cloud website and app, in the same way other 3rd party integrations were built.

As of mid January 2024 FoxESS have made changes to their data access policies which now limits the availability of certain data essential for Energy Stats to operate effectively. They have directed me towards using their Open APIs which they have just released.

I am working to rewrite Energy Stats to use these new endpoints and the app will update when available. This is no small task.

Please note the new APIs have limitations, some of which are shown below.

### Limitations

- Parameter information is only available for the past 3 days
- Device names are not available
- Devices battery/solar not available so the app will assume all devices have both
- Residual battery amount not available
- Inverter schedule template management
- Inverter work mode setting
- Yield
- Earnings