It is important to have a consistent and visually appealing UX design throughout the application and across different platforms. As a result, it is necessary to have design mockups created before implementing any new UI views or components.

Currently, we have a [mockup](https://xd.adobe.com/view/4a29f37e-90fa-411c-8ca9-9d842ac65d98-1f7a/) for a mobile app, for which the views shown below were taken from. A click through demo video is also available [here](https://user-images.githubusercontent.com/603793/136141269-c02256f6-a6e4-4b71-8307-16644af954e0.mp4). Older mockups for a desktop app can be found [here](https://raw.githubusercontent.com/bisq-network/bisq-design/master/bisq-refresh.pdf), though we will likely want newer mockups that are consistent with the mobile mockups. A web app mockup will need to be created at a later time.

# Startup Actions
Startup actions consist of everything necessary to get setup and allow the user to start trading on Bisq.

## Flow
<img src="https://user-images.githubusercontent.com/603793/136437914-c5402844-5602-49bf-802d-b49fc08dd9d2.png" height="500">

## Initialization
The initialization view presents information to the user regarding the status of connecting to the Tor network. This is a necessary first step to be able to communicate with the remote Bisq node.

<img src="https://user-images.githubusercontent.com/603793/136141676-23e92e83-2505-4c55-9be5-e36804320075.png" height="500">

## Legacy Pairing Process

For the proof-of-concept (v0.1), we need a pairing process that is similar to that of the existing mobile app. However, for our initial release (v1.0), we will need a new [pairing process](#pairing-process).

**[No Designs Available Yet]**

Requirements:
- A wizard-like pairing process that walks the user through the steps of pairing the Bisq desktop client to the mobile app by showing a QR code on the mobile app that gets scanned from the desktop app. If the user is unable to scan the QR code, we need to allow the user to transfer the pairing code (e.g. by emailing it to themself) and manually enter it into the Bisq desktop client.

## Pairing Process
The pairing process walks the user through the steps necessary to connect the mobile app to their remote Bisq node.

**[No Designs Available Yet]**

Requirements:
- A wizard-like pairing process that walks the user through the steps of pairing the mobile app to their Bisq node. A QR code should be shown on the Bisq desktop client that gets scanned from the mobile app. The QR code contains information about connecting to the node via Tor (i.e. Tor onion address), and the user must then enter the password. Also, we need to allow for manually inputting the Tor onion address in case the user does not want to (or not able to) use their camera to scan the QR code or if they are unable to generate a QR code such as when running a headless Bisq daemon.
- Need the ability to skip this process and be taken to the starting view, with the ability to return to it later. This is to allow users to try out the app first without having to pair it.

## New/Load Selection Process
If the Bisq node is not already configured (i.e. wallet not setup), we need to present the user with options to either setup a new Bisq instance or load an application backup from another Bisq instance. Being able to load a backup would allow users to easily transfer all necessary data (i.e. Tor onion address, BTC/BSQ wallets, trades, disputes, and payment accounts) to a new Bisq node for a variety of reasons - such as hardware failure or replacement. However, we must make it clear that the user should not run multiple nodes with the same backup data, even if they don't run at the same time, as data may get corrupted in strange ways.

Note, this assumes we add the capability to save/export the application backup from within the mobile app. We will need to ensure we encrypt its contents.

**[No Designs Available Yet]**

## Load Backup Process
If the user chooses to load a backup, we need to prompt for the location of the backup (i.e. local storage or cloud storage) and decryption password, and then transfer it to the Bisq node.

**[No Designs Available Yet]**

## Initial Setup Process
The initial setup walks the user through the process of setting up their Bisq node.

### Welcome / Overview
The welcome/overview view consists of a gallery-style view showing the user what steps are necessary for the initial setup. These are to be shown after pairing with the Bisq node if it has not already been setup.

<img src="https://user-images.githubusercontent.com/603793/136142665-607739a7-db3c-425a-8d50-f7a66c4bbd97.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136142788-c4002a2e-aa71-4ef0-bce4-1b6e20a921c5.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136142859-f4c5db95-9994-46ce-bbe9-15d78a9c298a.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136142912-f4850935-61c8-4c31-8794-4ca05a026f4d.png" height="500">

#### Comments
- The wording at the top needs to be changed slightly:<br />
~~Now that you are connected to the network, you need to go through a few of steps before initiating your first trade.~~<br />
Now that you are connected to your Bisq node, you need to go through a few steps before initiating your first trade.
- Should change the wording of "Fund Security Deposit" to "Fund Bitcoin Wallet". New users may not understand the concept or need of a security deposit, at least not at this stage in the process. Keep it in simple terms for now.
- The order of these steps should have the user backup their seed words before sending any funds to their wallet. The order should be as follows:
  1. Backup Seed Words
  1. Protect Your Wallet
  1. Fund Bitcoin Wallet
  1. Create Trading Account
- Perhaps it would make sense to show dots or separate the line below the gallery images to better indicate how many steps there are in total.
- The current design only shows the process of creating a new Bitcoin wallet. It would be beneficial to allow the user to import an existing wallet (i.e. from seed words).

### Backup Seed Words
Upon creating a new wallet, the first step the user needs to take is to backup their seed words so that it can be recovered later. A common approach with Bitcoin wallets is to show the user the seed words and let them write them down, then quiz them on each word in a random sequence to ensure they backed it up correctly. Although not necessary, this is highly recommended. However, they should be able to do this at a later time if they choose to not do it at this time.

<img src="https://user-images.githubusercontent.com/603793/136144194-a3eb9667-4a65-4d73-bcdc-a40bda6e539b.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144291-cd137f90-3e77-4d28-b38e-1059b536f04b.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144338-c0b4e06d-8ea4-4ae1-b617-6e6befa06f31.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144401-458eb9b5-13ef-4d29-82a3-5f4ac9039e32.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144451-4349bff0-cfc0-44a8-86f4-ad83a2949853.png" height="500">

#### Comments
- The step number at the top should be "1".
- The next step in the final view should be to "Protect Your Wallet".

### Protect Your Wallet
After creating a new wallet and backing up the seed words, the next step is to protect the wallet by securing it with a password. Although not necessary, this is highly recommended. However, they should be able to do this at a later time if they choose to not do it at this time.

<img src="https://user-images.githubusercontent.com/603793/136143940-dda7ea7b-4a44-43d7-a75c-d45375e4e736.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144002-979057b4-f693-4640-b813-c3faf9c3003a.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144057-34ecc0cf-a967-4d51-957f-3cf8796fdeb4.png" height="500">

#### Comments
- The next step in the final view should be to "Fund Bitcoin Wallet".

### Fund Bitcoin Wallet
The Bitcoin wallet needs to have a small amount to cover the security deposit for the first trade. We need to show a QR code to allow the user to scan the address from another device or to copy and transfer the address by other means.

<img src="https://user-images.githubusercontent.com/603793/136143535-b122343e-68f2-45f7-ab34-8d52b026475d.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136143682-2a339e76-56d6-4ad0-81a3-26ba13332ce7.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136143743-017056f6-bce2-4226-9446-103644b3a4dc.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136143840-0fb22068-b831-4941-a177-29d402765ea8.png" height="500">

#### Comments
- The step number at the top should be "3".
- The next step in the final view should be to "Create Trading Account".

### Create Trading Account
Finally, in order to make or take an offer, the user will need to create an initial trading account. Although the user can have multiple trading accounts for both national and crypto currencies, we only need to setup their first account here to get them started. More accounts can be created later.

<img src="https://user-images.githubusercontent.com/603793/136144768-e4bab6c5-5a66-4b08-bdda-8caad609c040.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144834-5ed90ad8-e785-4159-b3ef-2b1cee1b5389.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136144887-f0fb2b21-55bb-4e2f-b064-2034730329bf.png" height="500">

#### Comments
- Still need to mock up the design of the account creation view.
- The button in the final view should be "Go to Dashboard", rather than "Go to Home".

# Dashboard
The dashboard view presents an overview of important information; such as wallet balances, trade summary, and watched currencies (i.e. BTC/USD, BTC/XMR, etc).

<img src="https://user-images.githubusercontent.com/603793/136144962-3805f8fe-1203-4cac-9830-174e1a74921a.png" height="500">

## Comments
- The title of the bottom navigation button should be "Dashboard", rather than "Home".

# Buy / Sell
When selecting the Buy/Sell bottom navigation button, the user is presented with options to select whether they are buying or selling bitcoin.

<img src="https://user-images.githubusercontent.com/603793/136145821-e8601a58-6dc2-49bd-8cd1-15550cea53df.png" height="500">

## Buy
Shows all offers available to buy bitcoin, with the ability to filter by currency and payment method. Also, the ability to view the offers in a list view or card view.

<img src="https://user-images.githubusercontent.com/603793/136145883-ac239c5c-b684-40d5-8ae1-9ab339fc5993.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145947-acaff47e-19bb-4e9f-9712-27c7efba6031.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146073-d5fbdae8-dfeb-4c53-964e-3e268bf7c1d3.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146010-6d55d7ee-3d3f-4bc2-91ae-b337c28aaff3.png" height="500">

## Sell
Shows all offers available to sell bitcoin. Should be similar to the buy views shown above.

## Take Offer
When the user selects to take an open offer, details about the offer are shown and the user is prompted to confirm that they agree to take the offer.

<img src="https://user-images.githubusercontent.com/603793/136146125-f9b4060b-56f8-41db-ad01-98a03d00ed06.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146189-3c459f54-7899-41c3-ab48-24c63bdf2f39.png" height="500">

## Create Offer
When the user chooses to create their own offer to buy or sell bitcoin, it walks them through the process step-by-step.

<img src="https://user-images.githubusercontent.com/603793/136145022-6212cef6-fc46-479b-a449-85de987fcf7b.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145121-6db78d11-9f8c-4f5f-b4a3-ddcc3a3ce25e.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145166-595f6ace-cd7d-42fa-8dbf-e68e6321ee18.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145314-f498d02b-f723-4d41-8650-fba3167a05f6.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145365-74923c4a-6c97-47e7-99cf-a2b274f7492e.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146782-de042c75-3aa1-4e60-ae53-3d4d21b4dab5.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145558-a8fa4b45-969e-4271-8a85-162a61de1cd8.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145603-19329202-8055-4964-afdd-36e52283fb47.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136145656-7df24178-ca02-411b-b666-08d0a1236c48.png" height="500">

### Comments
- Should be able to manually enter the amount of bitcoin to buy and how much to pay for it in the 3rd and 4th views.
- The text on the first view needs to be updated. Not sure that it makes sense to mention "Bisq allows you to buy or sell Bitcoin peer-2-peer, without any intermediaries or man-in-the-middle." here. Maybe just "Select the type of offer you want to create."
- The text on view 7 needs to be updated. It is funding the wallet not creating a trading account so should just remove the text "To start trading, please create a trading account. This account is where the funds will be sent from when performing a Bitcoin trade." or change it to something more applicable.

# Market
When selecting the Market bottom navigation button, the user is prompted to select a currency and is presented with market data on that currency.

<img src="https://user-images.githubusercontent.com/603793/136146232-d692a6c7-bbd2-4699-bf71-fcb2a4dc92cc.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146317-e2b2852d-e75f-4e8d-b303-9d736fcc52f0.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146374-2226b41d-5f03-4b39-9451-a8808340f056.png" height="500">
<img src="https://user-images.githubusercontent.com/603793/136146423-44026ce3-5fe2-4e73-b712-22a08d0dfb0f.png" height="500">

# Portfolio
When selecting the Portfolio bottom navigation button, the user is presented with active trades, open offers, and completed trades.

**[No Designs Available Yet]**

# Wallet
When selecting the Wallet bottom navigation button, the user is presented with the ability to send and receive funds.

**[No Designs Available Yet]**

# Personal
When selecting the "person" icon in the top right corner, a "Main" navigational view containing several categories is shown, each with several sub-categories.

## Main
The main view shows the high level categories.

<img src="https://user-images.githubusercontent.com/603793/136146489-00302ae9-ffa2-461a-aed0-d16be7231413.png" height="500">

### Comments
- Should have a menu item "Network".
- Should have a menu item "Notifications".
- Should we put a menu item for peer messages here, or put it under Support?

## Support
<img src="https://user-images.githubusercontent.com/603793/136146555-7b044c14-f1e2-4e0e-8ff5-50f3c4c5e89f.png" height="500">

## Settings
<img src="https://user-images.githubusercontent.com/603793/136146615-d7b46f34-5da9-47f0-a856-dc31c218baa1.png" height="500">

### Comments
- Need to add a settings category view that allows the user to update/configure the paired remote Bisq node.

## Accounts
<img src="https://user-images.githubusercontent.com/603793/136146674-5607c153-cda2-4139-8f25-3e7461035a65.png" height="500">

### Comments
- Connect to Mobile should not be here. Should be replaced with a new settings category view to update/configure the paired remote Bisq node.

## Governance
<img src="https://user-images.githubusercontent.com/603793/136146730-b644bb31-6621-49f2-bd13-923f7fa587a3.png" height="500">

### Comments
- Network should not be here. Should be moved to Main menu.

## Network
The network category view should contain information about the Bitcoin and Bisq networks, such as connected peers, etc.

**[No Designs Available Yet]**

## Notifications
This view lists received notifications (i.e. push notifications) such as price alert, new offer, offer taken, trade status changed, dispute message, etc. These received notifications must expand to show further details including notification type, notification message, notification occurred timestamp, notification received timestamp. Also need to be able to delete all notifications or mark all as read.

**[No Designs Available Yet]**