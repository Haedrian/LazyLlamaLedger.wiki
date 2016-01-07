# What it is
Lazy Llama Ledger is an easy to use personal ledger webapp which is hosted locally. You can log your purchases and your income - in categories and subcategories. You can later generate reports to see what exactly you're spending your money on.

# What it is (technically)
Lazy Llama Ledger comes in two parts. The server, and the webapp. The server is a simple form application which hosts within it a webserver. The Webapp is a single page website. To use LLL, you simply open the server (the webpage opens automatically), keeping it open till you're done, then closing it. All the data is stored locally on files, so no sensitive data is transmitted over the internet.

# What's done so far
* Categories
* Subcategories
* Category and Subcategory Pie Chart Generation
* Summary and Graphs over a number of months 

# Installing it
1. Download the latest version from the [Releases Page](https://github.com/Haedrian/LazyLlamaLedger/releases)
2. Unzip it to a folder of your choice
3. Run the shortcut in the root folder
4. If it is your first time, you will need to choose the location to save files in. Pick one, or cancel for a default to be chosen.
5. Start using it. When you're done, simply close the application. 
## Updating It
1. Download the latest version from the [Releases Page](https://github.com/Haedrian/LazyLlamaLedger/releases)
2. Delete the previous version
3. Unzip it to a folder of your choice
4. It will remember the location of the files

# How to Use it
Install it as above. To start the application, simply open the shortcut. The webpage will open. When you're done, simply close the server. Note that if minimised, it will hide in your system tray.

The first time, you will be asked whether you wish to load the Category Starter Pack - this gives you a number of ready-made categories. If you decline and change your mind later, you can load them from settings. Otherwise you will start with two miscellaneous categories.

## Ledger Tab
![Screenshot of Ledger Tab](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/LedgerTab.png)

The Ledger Tab is where you'll be doing most of your work. The tab itself has two subtabs, "Ledger" and "Charts".

By default, it shows you the ledger for the current month, but you can change months by using the left and right arrows. 

Expenditures are shown in red text, with a running total showing whether you've spent more than you've earned in that month.

If you click on the "Charts" tab, you're given a quick summary of how exactly your money is being spent, and earned for that month.

![Charts Screenshot](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/charts.PNG)

Each slice represents a category. Clicking on a category will open up a second chart which breaks down that part into its subcategories.

### Adding a New Entry
To add a new entry, mouse to the + sign at the bottom, and either click on the Green symbol (for Income) or Red symbol (for expenditure). A modal popup will appear. Note that you can change Income/Expenditure from the popup.

![](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/AddNewLedgerEntry.PNG)

Item is for a brief description of the entry, the date determines what date the entry occured on. The category and subcategories are there for reporting purposes. You can add and edit categories and subcategories as we'll see later. Finally press "Insert" or "Insert and Close" to insert your entry.

### Editing Categories

# What's coming up next
* Recurring Payments
* Payments spread over multiple months
* Encryption and Authentication
* Multiple Wallets