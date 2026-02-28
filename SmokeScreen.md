# SmokeScreen

Smart after-hours cigar cabinet platform

## Overview

SmokeScreen is a purpose-built kiosk system for cigar lounges. The Kiosk system will be a tablet-based web app and a smart lock on the cabinet. The product is built to allow the lounges to service customers and members even when the lounge is closed to be able to capture revenue in the off hours. With a standard cabinet and the smart lock system lounges can offer a selection of cigars at all hours.

Customers can browse the inventory, build their cart for their selection and use a generated payment link to pay. The customer scans it with their device and pays through a secure payment portal. The Kiosk itself never handles payments.

SmokeScreen syncs with the inventory of the shop to make adding and tracking simple. Over time, SmokeScreen naturally expands to a full membership management platform for lounges to make membership management seamless with the shopping experience.

## Problem Statement

A lounge with a 24/7 experience can only service their members during regular business hours. A customer may be in the space late after hours but no way to make a purchase. They may have a desire for one more stick before they head on their way that would be a lost sale for the business.

Current solutions exist but are primarily based on the honor system as they don't have a good solution for payment and control. Current solutions are just to leave cash in a box or use one of the banking apps like Zelle or CashApp. No validation of payment, inventory tracking, or record of a sale. Reconciliation requires a physical count of the inventory in cabinet.

These options leave the lounge without a reliable method to make those after-hours sales.

## Target Users

**Lounge Owners** are doing their best to capture revenue in their business. Being able to capture an after-hours sales would be a boon to the business. Providing a clean validated solution that ties in with their already existing infrastructure is a natural evolution of every business owner.

**Members** while they have access to the lounge at all hours they only bring or buy a limited amount of cigars with them. A convienent option to purchase on their late nights would allow them to stay for just a little bit longer expanding their usage of their paid membership.

**Non-Members** are able to use SmokeScreen as a discovery tool to find lounges with a late night selection for those times when they're away from their normal routines.

## Product Layers

1. Kiosk
Built to run on any tablet with a web based configuration management panel. Customers would be able to select their purchases and use a secure payment portal on their device to pay without any confidential information handled on device. The admin interface would allow the following:

* Connect with your inventory system on your POS
* Connect your own payment gateway provider
* Manage stock in the cabinet
* See transaction logs and receipts.

2. Lock Kit
Magnetic lock that can be installed in any standard cabinet that will provide security to the cabinet. Creating a record for who opened the cabinet if there are any possible discrepancies.
3. Member Management
Membership for a lounge is a fragmented process that can be cumbersome to lounge owner despite it being the heartbeat of the business. SmokeScreen enables owners to collect, manage, and communicate with their members through a centralized platform. Sending members and users email and SMS communications of billing reminders, receipts, and promotions.
4. Lounge Discovery
Owners that install the system would have the option to participate in the SmokeScreen network a directory listing service that would display their location and avalible selection.

## User Flows

**Member After-Hours Purchase** A member purchases cigars from the kiosk after business hours

1. Member approaches the kiosk and taps the screen to start a session
1. Kiosk presents identification options — PIN or phone number
1. Member enters their PIN
1. System validates the PIN and loads the member's profile
1. Kiosk displays the available cabinet inventory with categories and pricing
1. Member browses and adds items to their cart
1. Member reviews their cart and confirms the selection
1. System generates a unique payment link and displays a QR code on the kiosk screen
1. Member scans the QR code with their phone
1. Member completes payment on the secure hosted checkout page
1. System receives payment confirmation from Authorize.net
1. System sends an unlock signal to the lock kit
1. Cabinet unlocks and the member retrieves their cigars
1. Member closes the cabinet
1. System reengages lock after a configurable timeout
1. System logs the transaction and sends a receipt to the member

**Guest Purchase** A non-member purchases cigars from the kiosk business after hours

1. Customer approaches the kiosk and taps the screen to start a session
1. Kiosk presents identification options — PIN or phone number
1. Customer enters their Phone Number
1. System checks if the number exists
1. If Number does exists follow [[Members After-Hours Purchase]]
1. System creates a new guest profile for user
1. Kiosk displays the available cabinet inventory with categories and pricing
1. Customer browses and adds items to their cart
1. Customer reviews their cart and confirms the selection
1. System generates a unique payment link and displays a QR code on the kiosk screen
1. Customer scans the QR code with their phone
1. Customer completes payment on the secure hosted checkout page
1. System receives payment confirmation from Authorize.net
1. System sends an unlock signal to the lock kit
1. Cabinet unlocks and the customer retrieves their cigars
1. Customer closes the cabinet
1. System reengages lock after a configurable timeout
1. System logs the transaction and sends a receipt to the customer
1. System sends a create profile link after the transaction is complete with a funnel to join the Lounge Membership

Shop Owner Initial Setup
A lounge owner sets up SmokeScreen for the first time.
Owner creates a SmokeScreen account via the admin web app
System creates the lounge profile and admin dashboard
Owner connects their POS system (Square, Clover, etc.) via OAuth
System syncs product catalog and inventory from the POS
Owner reviews synced inventory and selects which items to make available on the kiosk
Owner configures categories and display preferences for the kiosk
Owner connects their Authorize.net payment gateway credentials
System validates the payment gateway connection
Owner configures cabinet settings — lock timeout duration, operating hours, guest access on/off
Owner loads the kiosk PWA URL on the tablet and enables kiosk mode
System pairs the tablet session with the lounge profile
Owner pairs the lock kit hardware with the system
System confirms lock kit connectivity and runs a test unlock
Setup complete — kiosk is live

Inventory Management
A lounge owner adds, updates, or removes products available on the kiosk.

Owner logs into the admin panel
Owner navigates to inventory management
System displays current cabinet inventory with stock levels and kiosk visibility status
Owner triggers a manual sync from the POS
System pulls updated catalog and stock counts from the POS
System flags any new items not yet assigned to the kiosk
Owner reviews new items and toggles kiosk visibility on or off
Owner adjusts categories, descriptions, or display order for kiosk items
Owner updates stock count for items not tracked in the POS (manually managed)
System saves changes and updates the kiosk in real time
System logs all inventory changes with timestamps

Member Enrollment
A lounge owner enrolls a new member through the admin panel.

Owner logs into the admin panel
Owner navigates to member management
Owner selects "Add Member"
Owner enters member information — name, phone number, email
Owner selects a membership tier
System creates the member profile and generates a PIN
System sends a welcome message to the member via email or SMS with their PIN and membership details
Member receives the message and can now identify themselves at the kiosk

Guest-to-Member Conversion
A guest completes the profile creation link received after a purchase.

Guest receives the profile creation link via SMS after their transaction
Guest taps the link and lands on the lounge's membership sign-up page
Page displays the lounge's membership tiers and benefits
Guest selects a tier and enters their information
Guest adds a payment method for their member account via Authorize.net hosted form
System creates the member profile linked to their existing guest transaction history
System generates a PIN and sends confirmation via email or SMS
Guest is now a member and can use PIN or phone number at the kiosk

Payment Failure
A customer's payment does not complete successfully.

Customer scans the QR code and lands on the hosted payment page
Customer enters payment information and submits
Payment gateway returns a decline or error
System displays a failure message on the customer's phone with the reason if available
Kiosk updates to show the payment was not completed
Customer can retry — system generates a new payment link and QR code
If retry fails, kiosk offers the customer the option to cancel the session
On cancellation, system clears the cart and returns the kiosk to the start screen
Cabinet remains locked throughout — no unlock signal is sent
System logs the failed transaction attempt

Lock Kit Offline / Failure
The lock kit loses connectivity or fails to respond.

Customer completes payment successfully
System sends unlock signal to the lock kit
Lock kit does not respond within the expected window
System retries the unlock signal a configurable number of times
If still no response, kiosk displays a message to the customer — "Cabinet temporarily unavailable, staff has been notified"
System sends an alert to the lounge owner via SMS or email with transaction details
System flags the transaction as "paid — pending fulfillment"
Owner can manually fulfill the order and mark it complete in the admin panel
If the lock kit reconnects, system does not auto-unlock — requires owner confirmation for security

## System Architecture
