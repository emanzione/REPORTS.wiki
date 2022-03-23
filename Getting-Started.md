Import the package from the Package Manager.
Open the `Sample` scene in `Assets/MHLab/Reports/Samples`: within this scene you can explore the features of the whole plugin.

## Basic configuration

The main entry point is the `WidgetManager` component on the `ReportsWidget` game object. The same game object also contains the `WidgetConfiguration` script: you can regulate some settings from here.

* `Report Types`: the list of report types the user can select
* `Collect System Info`: if ticked, the report will include system information. `True` by default.
* `Remove Policy Acceptance`: by default, once you accepted the policy it won't pop up again to not bother the player every time. By ticking this option, the policy will pop up every time you open the reports window. `False` by default.

Reach the `TogglerWidget` component in the `OpenWidgetButton` game object. From here you can regulate:

* `Trigger Key`: trivially, the key to open the reports window. `F1` by default.
* `Is Target Window Opened on Start`: regulates if the reports window is already opened when the game starts. `False` by default.
* `Is Toggler Widget Opened on Start`: regulates if the top-right widget to open the reports window is visible or not. `True` by default.

Reach the `ScreenshotTaker` component in the `ScreenshotTakerWidget` game object. From here you can regulate:

* `Screenshot Key`: the key to press to take a screenshot to include in the report. `F5` by default.

## Policies

To edit the policy, you can simply open the `Assets/MHLab/Reports/Samples/Policies/SamplePolicy.txt` asset. REPORTS will load that file automatically through the `FilePolicyLoader` component in the `PolicyWidget` game object.

## Senders

In order to send the reports somewhere, you need to configure one or more senders. The `ReportSenderWidget` game object is the place to go for this. Reach the `ReportSenderWidget` component: `Senders` contains the list of the active senders. By default, `HttpSender` is active but you can switch to `EmailSender` just by dragging the `EmailSender` component on the `Element 0`.

`HttpSender` configuration (if active):

* `Url`: the remote URL you want to send the report to. It requires a listening web server that can process the POST request.

`EmailSender` configuration (if active):

* `Smtp Host`: your SMTP host.
* `Port`: the SMTP port, `587` by default.
* `Smtp Username`: username for accessing your SMTP account.
* `Smtp Password`: password for accessing your SMTP account.
* `Target email`: your email address where you want to receive reports.

The basic configuration is done: you can now press the `Play` button and test REPORTS!

When you are done, remember that you can use the `ReportWidget` prefab to easily include REPORTS in your own scenes.