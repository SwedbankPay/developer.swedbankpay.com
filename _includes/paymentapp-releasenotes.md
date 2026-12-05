
## 20 November 2026

### Pax Release 1.3.0.23

PAX-4692 Card ranges can now be configured with a max transaction amount for offering interest free installments,
similarly to minimum amounts.

PAX-4691 Standalone now supports amounts below 1 on enter amount screen

PAX-4687 Removed special tipping/gratuity rules for Norwegian terminals. Tip is now identical for all countries - where
the limits are set in the TMS. (Up to 100% of the sale-amount)

PAX-4683 Improve offline handling in various bad network conditions.

PAX-4682 Improve response codes used on receipts when offline (Y1 vs Y3, Z1 vs Z3)

PAX-4680 Support for UN M49 code: 280

PAX-4679 Fixed an issue where a transaction could be declined online after offline pin tries has been used up on the card.

PAX-4678 Fixed an issue where a transaction could not be reversed when the terminal is offline

PAX-4677 Implemented new functionality for A920 Pro Premiums second screen. In Idle the second screen now supports:

-   Idle Merchant logo if available. Both static image and full screen lottie animation is supported.
-   Using custom background color. The Swedbank pay footer will now be visible on second screen under the
transaction. On enter pin screen the screen will now show "Enter pin" text on screen.

PAX-4675 Fixed an issue where response code Z1 could be printed on the receipt instead of Z3 in case of no answer from
host.

PAX-4672 Improve validation of TransactionID used in Payment / CardAcquisition Requests in nexo-retailer

PAX-4669 Allow apm purchase for transactions with tip amount

PAX-4667 Fix receipt(s) when the card declines in 2nd GAC

PAX-4663 No-CVM is now always supported under the CVM-limit for paypass processed contactless transactions

PAX-4662 App selection on screen text will now show "Visa/Mastercard" as preferred app instead of "Visa" or
"Mastercard"

PAX-4646 The new parameter "theme" is now included as part of Intent Device info response message to External
applications.

PAX-4638 Add support for BankAxept Backup Solution on Mobile CTLS wallets

PAX-4449 The text on screen when doing a refund has been updated from "Present card" to "Refund with card"

PAX-4436 Fixed an issue where a transaction could be directly cancelled in case of a missing EMV Tag

PAX-4387 Upgraded EMV kernels and Contactless kernels

PAX-4209 Admin/manager menus and submenus will now time out after 30 seconds of inactivity(it is still recommended
to exit manually from these)

PAX-3653 If the terminal tries to send a reversal at the same time as a transaction, the terminal may now wait 5 seconds
during the transaction to avoid a race condition

## 01 October 2026

### Pax Release 1.3.0.22

PAX-4659 - Optimized flow for APM 2.0

PAX-4642 - Optimized flow for APM 2.0

PAX-4627 - The terminal now sends a receipt when the transaction is cancelled at the PIN dialog after a card has been read via CTLS.

PAX-4626 - The terminal now ignores tips when the POS sends tips = 0, allowing APM transactions to be performed.

PAX-4621 - The payment app no longer comes to the foreground if the POS sends a request while an ongoing APM payment is busy.

PAX-4584 - The terminal no longer prompts the user to confirm that the signature is correct for signature-based purchases.

## 27 August 2026

### Pax Release 1.3.0.21

PAX-4485 - Fixed an issue where other apps could appear on top of the payment app during a transaction.

PAX-4524 - The ECR server no longer restarts when a new IP address is assigned.

PAX-4546 - Support for a secondary display on the A920 Pro Premium.

PAX-4563 - The keypad backlight on the A35/A30 now turns on when a card is inserted and remains lit during PIN entry.

PAX-4579 - Improved application selection design.

PAX-4587 - The timeout for ECR responses over HTTPS has been increased from 3 to 6 seconds to avoid reversing transactions that have already been approved.

## 28 April 2026

### Pax Release 1.3.0.18

PAX-4459: It is now possible to send TMS receipt settings to the customer's ECR app. The values can be: "ask", "required_only", and "always".

PAX-4448: The PaymentAccountRef value from EMV tag 9F24 is now exposed to the ECR app via the 'CardAcquisition Response'. This is supported for cards/digital wallets where the card issuer has configured 0x9F24.

PAX-4416: When the terminal receives a new login request with a new Sales ID during a transaction, the ongoing transaction is now always aborted before the Sales ID is changed.

PAX-4414: It is now possible to cancel the most recently approved transaction, even if other declined or aborted transactions have occurred afterward.

PAX-4375: The terminal no longer displays the subtitle when asking the cardholder whether they want to pay in installments.

## 09 April 2026

### Pax Release 1.3.0.17

PAX-4428: ECR on Device: The terminal no longer sends an admin_intent message containing the terminal's configuration at startup.

PAX-4392: A920 Pro: The “exit power saving mode when charging” and “screen off timeout” settings can now be controlled via parameters in TMS.

PAX-4363: Fixed an issue where the terminal initiated multiple downloads of the same file.

PAX-4356: The terminal now logs tag 9F24 (Payment Account Reference), where available.

PAX-2352: Stand-alone mode now supports manual purchases, provided the customer has acceptance enabled for a card that allows this functionality. Does not apply to Visa/Mastercard.

## 05 March 2026

### Pax Release 1.3.0.16

PAX-4381: Support for animated images in idle and screensaver modes.

PAX-4367: Fixed an issue with logout requests in ECR-on-device.

PAX-4366: Improved login process.

PAX-4364: Fixed an issue with MasterCard refunds where the cryptogram was sometimes missing.

PAX-4339: The serial number can now be requested from the ECR-on-device app.

PAX-4338: Support for launching the Basestation app from the admin menu.

PAX-4200: Fixed a rare issue where the “interest-free installment payment” dialog would get stuck.

## 27 January 2026

### Pax Release 1.3.0.15

PAX-4333: The terminal now supports German as a language.

PAX-4325: Improved handling of reversals for purchases made with sale items.

PAX-4321: Improved handling of abort requests during PIN entry.

PAX-4301: The terminal now makes more frequent attempts to upload offline transactions than before.

PAX-4294: Support for Uno-X truck cards.

PAX-4253: ChannelID is now stored in the terminal when switching from Cloud to another ECR profile.

PAX-4302: The terminal now separates X and Z reports by operator ID. This is reflected both on the display and on the receipt.

## 04 December 2025

### Pax Release 1.3.0.14

PAX-4300: The payment app now sends DisplayRequest and InputRequest immediately after the ECR-on-device app logs in with the correct SaleCapabilities.

PAX-4255: The terminal now supports Omni Non-Payment Token and can request it from PosPay during CardAcquisition, before authorization.

PAX-4229: It is no longer possible to log in and process payments if the POI is missing.

PAX-4228: The terminal switches POI but uses outdated parameters. During the first login attempt, the correct parameters are now retrieved, and the terminal responds with "busy" to new requests from the POS until the new/correct parameters have been applied and the terminal is ready again.

PAX-4159: The terminal no longer sends a status report to TMS during login. However, it still sends status reports in the following cases: at startup, when logging in with a new POI ID, upon manual request, and automatically every hour.

PAX-4202: A920Pro: When processing refunds, it has been unclear who is required to sign the receipt. In Stand-alone mode, the receipt now clearly specifies who must sign it (the customer or the merchant).

## 28 October 2025

### Pax Release 1.3.0.13

PAX-4271: Addressed an HTTPS issue related to certificate renewal (reported by Ziklo).

PAX-4258: Optimization: Improved handling of log data when plugin applications (e.g., Fuel) are used.

PAX-4220: Issue resolved: The terminal will no longer enter a loop when the host responds with “Missing PIN” (88) even though the PIN has already been entered. The terminal now prompts the customer to enter the PIN again.

PAX-4203: Enhanced logging: Terminal restarts initiated using the physical power button are now also logged (requested by Coop).

PAX-4224: Issue resolved with application selection (Consumer Choice): The menu can no longer be closed until a selection has been made.

PAX-4292: Issue resolved with application selection (Consumer Choice): The terminal now registers and remembers the customer's selection and does not allow the card to be changed until the transaction is completed (reported by Reitan DK).

PAX-3567: Improved update logic: The terminal now provides clearer indications when parameter or software updates are required and automatically starts updates when permitted.

PAX-4161: Improvement: Additional information is now displayed to clarify when cancellation is and is not possible.

## 01 October 2025

### Pax Release 1.3.0.12

PAX-4213: To improve traceability, SalesTransactionId has now been added to the return message sent to VAS for APM transactions (requested by Ziklo).

PAX-4212: Fixed an issue where, in certain scenarios, such as a fallback from a CTLS purchase in offline mode using Dankort in a digital wallet, the terminal could incorrectly prompt the customer to insert the card's chip (reported by Reitan DK).

PAX-4207: New functionality: Support for forwarding PAR (Payment Account Reference) to the POS, provided that the response from the host contains it.

PAX-4204: General product improvement: Stand-alone terminals now return to the main menu if no activity is registered within 30 seconds after a transaction has been initiated (reported by Support – CNMT-131).

PAX-4191: Updated logic for handling signature-based purchases performed on Stand-alone terminals, following the observation of several incorrect behaviors.

PAX-4167: New functionality: Support for Non-Payment Token (same functionality as for Online), which can serve as a bridge between the terminal and e-commerce.

PAX-4166: ECR on Device configuration: The terminal now displays the transaction result (approved/declined) for a longer period before handing control back to the POS.

PAX-4120: Fuel-specific: The terminal now disables the CTLS reader when MiFare DESFire cards are used, allowing the magnetic stripe to be swiped.

PAX-4093: Fix: The terminal no longer cancels a purchase when a display message times out if the purchase has already been approved and the receipt has been delivered (reported by Ziklo).

## 26 August 2025

### Pax Release 1.3.0.11

PAX-4189 When both the Terminal and Card support Dankort, Dankort will always be selected for 'Purchase with Cashback' transactions.

PAX-4160 The accessibility mode button can now be hidden from the menu via TMS.

PAX-4147 Improve configuration of APN settings for SIM-cards with known ICCID prefix. Now, the payment application will, when one of "our" SIM Cards is detected on startup, try to add and use an APN using 'internet.cxn' if the current APN is not set to 'internet.cxn'.

PAX-4146 Improved Apm event handling

PAX-4143 Removed pairing mode from standalone menu

PAX-4142 Reports button only visible in standalone mode

PAX-4129 ECR error screen will no longer be shown if configuration message to ECR is not received

PAX-4082 Improved downloading software to terminal so we do not get parallel download's

PAX-4076 A reversal after an APM transaction no longer faultily reverse the last card transaction.

PAX-4025 Improved log upload to prevent the terminal from timing out during a long log upload job

PAX-3818 In the event of an ECR connection error is triggered during a transaction process, the error will not be
visible until it after transaction flow is complete

## 26 June 2025

### Pax Release 1.3.0.10

PAX-4119 Can now receive loyalty accounts from host

PAX-4117 Can now requets and receive cloud logs via intents

PAX-4099 Fixed an issue causing footer logo to behave unexpected on start of transaction on screen change

PAX-4098 Added pairing option in cashier menu when using cloud connect.

PAX-4097 Fixed an issue preventing the transaction outcome loader animation from animating outcome

PAX-4075 Fixed a bug where the terminal could end up using a wrong CVM method for EMV cashback transactions

PAX-4062 Terminal now support ecr cloud communication

## 6 June 2025

### Pax Release 1.3.0.9

PAX-4091 Improve selectable profile start up check

PAX-4089 A small fix to set APM error to false so we not showing the error text if we retry a APM payment after getting internet.

PAX-4088 Improved initialising flow in terminal start up.

PAX-4083 Set a 30 second callTimeout in the acquirer-client. To make sure the terminal does not hang more than 30 seconds waiting for a response during poor network conditions (where the existing connect and read timeouts doesn't trigger).

PAX-4066 Terminal will now retry to send apm cancel message every 2 minutes

PAX-4064 Admin menu item 'Switch ECR mode' is now hidden when terminal is configured with an unselectable ECR profile.

PAX-4047 'Purchase with cashback' is now (by default) hidden on Standalone terminals. Merchants that wants to
support 'Purchase with cashback' must use the Admin-menu to make it visible.

PAX-4041 Ignore Client Only ECRs trying to abort transactions when it is not allowed (or using Wrong Service ID or Device ID when trying to abort something). (Instead of trying to send them a notification they cannot receive)

PAX-4038 Added serial number to system info

PAX-4019 For simplification in the setup of new terminals, improvements has been implemented to when and how the setup screens for admin password, manager password and merchant verification are triggered.

PAX-4018 Blind mode is implemented and available from the localization menu. After activation it will be on until one transaction is complete. The screens in the payment process will have speech, and own pin pad for blind on terminals with on screen pin pad.

PAX-4014 Fix localization of 'Internet via USB' admin-menu option

PAX-3221 Implemented new branding system

## 14 April 2025

### Pax Release 1.3.0.8

PAX-4042 Improved application update implementation

PAX-4032 Application now handles Apm problem event correctly

PAX-4015 Added more possible APK installation failure reasons

PAX-4011 Solved an issue where amounts from previous transaction was visible on tip screen.

PAX-4004 When running ECR on Device mode the footer menu will now be available on please wait screen.

PAX-4002 Fixed issues with multiple software downloads

PAX-4001 Remove POI-ID field from ECR Settings on the A920Pro. Never meant to be used.

PAX-3993 Update Installer - Allowing it to retry launching the Payment Application.
Also: Provide some debug info on bottom of display, if something fails prematurely in the Installer, in order to provide information to us on what/where stuff actually fails, so that we can try to fix that later.
Note: The Installer provided in 1.3.0.8 will not be used before upgrading or downgrading from this specific version. Meaning: It does not come into play when performing an upgrade from 1.3.0.x to 1.3.0.8.

PAX-3975 The ready screen now informs if external ECR app is not installed in ECR mode (embedded).

PAX-3973 Terminal now support selectable ecr profile

PAX-3852 Some mastercards that would be declined will now correctly fallback to chip instead.

PAX-3838 A default APN will now be automatically created on terminals with a 'Swedbank Pay' flavored SIM-card
installed.
Requires:

-   Mobile Network Enabled
-   No APN previously configured
-   ICCID of SIM-Card recognized

## 11 March 2025

### Pax Release 1.3.0.7.1

PAX-4007 Make sure the KSN used for the Online-PIN block is incremented when
needed.

## 4 March 2025

### Pax Release 1.3.0.7

PAX-3996 'Graceful abort' from ECR now work as intended again.

PAX-3995 Solved an issue causing a ConcurrentModificationException being
triggered.

PAX-3979 Improved acquire-card and authorise flow for plugin-app.

PAX-3977 Implemented required flag in android 10 for sending "move to
foreground" intent.

PAX-3967 Fixed application randomly restarting when trying to display the
'Present Card' fragment.

PAX-3966 Improved text when asking for second card.

PAX-3957 Change encoding of special characters in the receipts provided to ECRs
on nexo-Retailer.

PAX-3953 Modified how an external app is started from the payment app. An
External app will now not be started right after installation, but first when
the payment app is done initializing and when ready on the initialized screen.

PAX-3946 Improved initial ECR setup by removing redundant Save-buttons,
resetting input on cancellation and overwriting entire port input field.

PAX-3944 Improved APM refund input field.

PAX-3943 Fixed issues triggered by changing the orientation of the app.

PAX-3942 Fixed bug where amount was not displayed on APM refund receipt.

PAX-3937 Implemented a more informative installation prosess of external apps.
More accurate fail reasons will now be sent to TMS on failure.

PAX-3908 Merchant verification is limited to terminals in ECR mode 'standalone'.

PAX-3905 Plugin cancel reason is now added to payment-response.

PAX-3904 Functionality to change idle background color for branding purposes.

PAX-3843 Improved cancellation handling for QR-payment.

PAX-3842 The terminal will now increment the KSN on new authorization attempt(s)
after a SCA response(s).

PAX-3840 Fixed 'Print Response' from the Terminal, so that it always conforms
with the nexo-retailer XSD schema.

PAX-3411 Added Norwegian, Swedish, Finnish and Danish translations for menu
items.

## 13 February 2025

### Pax Release 1.3.0.6.1

PAX-3918 Fixed an issue with using ECR on device with Intent on Android 10.

## 4 February 2025

### Pax Release 1.3.0.6

PAX-3932 Terminal will no longer trigger 'Application Selection' when using the
YELLOW key, when the configured Country Code is not Norway or Denmark.

PAX-3910 The terminal will now respect the TMS configuration set for 'Preferred
application' for AID A0000001214712 (previously this specific AID was always
being set to 'preferred').

PAX-3899 When both the Terminal and Card support BankAxept, BankAxept will
always be selected for 'Purchase with Cashback' transactions.

PAX-3895 We now add terminal type 9F35 to icc data.

PAX-3894 Only start business apps once after boot up.

PAX-3892 Fixed issue with no message sent after cancel when running terminal
with ECR on device.

PAX-3886 Improve behavior when aborting Application Selection

PAX-3871 Fixed a bug where the application would get stuck if card was removed
during application selection on Card Acquisition.

PAX-3850 Display MAC address on 'System info'.

PAX-3849 'Application Selection' for Chip/Contact now works properly on the next
transaction, after being aborted.

PAX-3848 The Terminal will now properly reverse transactions in scenarios where
the terminal first has gotten a SCA response from host and then need to
authorize again after PIN-entry (or Chip+PIN). Relevant for nexo-Acquirer (not
SPDH).

PAX-3845 Added fallback indicator to plugin app message.

PAX-3837 Fixed an issue that caused tip not to included after canceling an APM
transaction.

PAX-3833 Payment app will start business applications when boot has completed,
instead of as part of its initialisation process.

PAX-3830 Network check flow on initializing terminal updated with new flow and
design.

PAX-3827 Implemented new functionality for opening ECR on device. Including app
name in menu and check if the app is already opened or not.

PAX-3811 Decision screens updated to new design.

PAX-3780 Removed option to export logs to local folder on terminal.

PAX-3779 Delete old, exported logs from the terminal. In order to free up space
on the disk.

## 12 December 2024

### Pax Release 1.3.0.5.1

PAX-3833 Payment app will start business applications when boot has completed,
instead of as part of its initialisation process.

## 3 December 2024

### Pax Release 1.3.0.5

PAX-3847 Improved clearing of sent TMS events.

PAX-3828 Implemented the ability to control the max allowed tip percentage of
total amount that can be added on custom tip amount screen.

PAX-3821 Switching language now works again (when only two languages available).

PAX-3807 Fixed a bug where the application would get stuck if starting a payment
failed when running as Embedded.

PAX-3804 Updated design on ECR settings screen.

PAX-3803 Improved payment-response handling.

PAX-3800 Fixed an issue with back button text on APM screen on A30.

PAX-3798 Fixed a bug where the terminal would not understand that connection to
the ECR was restored after a network breakdown at a specific point during a
transaction.

PAX-3792 QR code will now correctly update on new terminal port during the ECR
setup stage.

PAX-3785 Improved footer on error screens.

PAX-3784 Improved abortrequest handling.

PAX-3781 All business apps are now started on boot; not just those stopped by
the OS.

PAX-3778 The zipped logfile is now deleted from the Terminal after upload is
complete.

PAX-3772 Padding adjusted on tip info line on present card screen on A30.

PAX-3771 Added ability to activate internet via USB on A35 in admin menu without
first getting parameters from TMS.

PAX-3769 Fixed a bug where input fields in the ECR settings would not be saved
unless explicit green button was pressed on some terminal models.

PAX-3762 Terminal will now use default receipt print settings if options is
removed in TMS, on A920 without requiring restart.

PAX-3727 Implemented new system for controlling tip/extra options from TMS.

PAX-3716 Added mapping for host response code 1B.

PAX-3714 Design updated on present card screen.

PAX-3654 Improvements in the CHIP Refund flow (As some VISA cards were
previously declined locally due to wrong conditions being checked).

PAX-3646 Design updated on tip screen.

PAX-3271 Terminal is now easier to navigate using hardware buttons.

## 29 October 2024

### Pax Release 1.3.0.4

PAX-3773 Improved client cancellation handling.

PAX-3761 Terminal now gives option to edit terminal port on ECR setup screen.

PAX-3745 The merchant receipt will no longer contain a SignatureBlock when
Magstripe + PIN has been used.

PAX-3741 Fixed an issue with UI scaling on some terminals.

PAX-3740 Improved save button design on ECR initial setup screens.

PAX-3733 Fix swedish translation for no more pin attempts.

PAX-3725 Fixed an issue that certain scenarios triggered multiple messages to
the ECR when aborting a transaction.

PAX-3723 Improved card acquisition cancelling.

PAX-3715 Added check and option for network settings when on load terminal
initialization screen.

PAX-3705 Increase the 'connect timeout' from 3 to 5 seconds (on the Acquirer
connection).

PAX-3704 Fixed a bug where the terminal would be stuck on Input Request after
user requests Application Selection.

PAX-3685 Minor standalone main menu icon update.

PAX-3678 Will no longer prompt for ECR settings when running as Embedded.

PAX-3677 Minor design update to admin menu.

PAX-3671 Design update on menu buttons.

PAX-3670 Design updated on transaction outcome loader.

PAX-3669 Design update on warning screens.

PAX-3657 Fixed an issue causing buttons on screen to behave incorrectly when
prompted to insert card.

PAX-3655 Fixed a visual error in the language menu on some screens.

PAX-3617 Added support for 'Amount Based Application Selection'.

PAX-3456 Added more information and options on terminal activation screen.

PAX-3125 Cashback is not allowed when using magstripe.

PAX-1381 Will notify ECR through display request when terminal cannot update
config due to offline transactions.
