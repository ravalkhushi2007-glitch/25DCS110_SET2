Restaurant Billing Counters - Java Practical

Folder structure:
RestaurantBillingCounters/
    kitchen/
        model/
            Menu.java
            ItemUnavailableException.java
            DaySales.java
            Counter.java
            DineInCounter.java
            OnlineCounter.java
        app/
            Main.java

Run from the RestaurantBillingCounters folder:

    javac -d . kitchen/model/*.java kitchen/app/Main.java
    java kitchen.app.Main

The bill lines may appear in a different order on each run because both
counters execute concurrently. The final summary should always be:

---- Day summary ----
Dine-in: 3 bill(s), 1 rejected, Rs. 760
Online: 3 bill(s), 1 rejected, Rs. 820
Total bills: 6
Rejected: 2
Day total: Rs. 1580
