# What it is
Lazy Llama Ledger is an easy to use personal ledger webapp which is hosted locally. You can log your purchases and your income - in categories and subcategories. You can later generate reports to see what exactly you're spending your money on.

# What it is (technically)
Lazy Llama Ledger comes in two parts. The server, and the webapp. The server is a simple form application which hosts within it a webserver. The Webapp is a single page website. To use LLL, you simply open the server (the webpage opens automatically), keeping it open till you're done, then closing it. All the data is stored locally on files, so no sensitive data is transmitted over the internet.

# What's done so far
* Categories
* Subcategories
* Category and Subcategory Pie Chart Generation
* Summary and Graphs over a number of months 
* Funds

# Installing it
1. Download the latest version from the [Releases Page](https://github.com/Haedrian/LazyLlamaLedger/releases)
2. Unzip it to a folder of your choice
3. Run the shortcut in the root folder
4. If it is your first time, you will need to choose the location to save files in. Pick one, or cancel for a default to be chosen.
5. Start using it. When you're done, simply close the application. 

# Updating It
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

###Reports
The reports interface is pretty simple. Choose a start date and an end date, and run the report. (Note that reports have a granularity of a month, so only the month and year portion of the dates are considered).

The report has two parts - one part are a pair of tables showing a categorical breakdown of expenses and income per month.

The second part shows the amount spent and the amount earned per month over the date range supplied. The bars represent income and expenditure, with the line showing their sum.

### Editing Categories
To View, Edit and Add Categories, simply open the Category Section

![](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/catTab.PNG)

Categories are listed in order, with their subcategories below them. To edit an existing category, click on it. To create a new one, mouse over to the + button and click it. The credit/edit interface will pop up

![](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/EditCat.PNG)

Income/Expenditure may be set here. Note that once you save a category, this can't be changed.

To rename a category, click on the name and type in a new one.
To rename a subcategory, do the same.

To delete an existing subcategory, click on the trash button. Note that if the subcategory was saved earlier, you can't 'delete' them, but you can make them inactive (shown by the striked-through text).

To create a new subcategory, just click on the last box, type in the name and either press Tab, or click on the + button.

When you're done, hit save.

### Funds

Funds are a concept introduced in version 5. They are for saving up money for a particular cause over a long period of time. For instance, one can decide that they want to mark 10% of their monthly profit and put it towards a holiday fund.

![](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/newFund.PNG)

Funds can have a minimum value, a maximum value, and a percentage defined. These define how much money is poured into the fund when the month is closed off.

When the month is closed off (there is a button at the end of each month in the ledger view) - the system will take into account the profit amount, and distribute money amongst the funds. A setting allows funds to be given the minimum value, even if no profit was made that month.

Ledger entries can now be performed against a fund. This will reduce or increase the fund total depending on the type of entry

![](https://raw.githubusercontent.com/Haedrian/LazyLlamaLedger/master/Screenshots/funds.PNG)

It is also possible to manually adjust the total in funds through the use of the "adjustment" button.

# What's coming up next
* Recurring Payments