**Description:** This guide will show you how to setup the Spigot Paginated GUI API in your project.  
**Time:** `less than 1 minute`  
**Difficulty:** 1/5 (Very Easy)

***

* In your #`onEnable` method (in the main class), add the following:
```java
// Register the listeners for the PaginatedGUI API
PaginatedGUI.prepare(this);
```

* Profit!