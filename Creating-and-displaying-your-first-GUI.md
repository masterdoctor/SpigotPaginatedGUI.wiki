**Description:** This guide will show you how to setup the Spigot Paginated GUI API in your project.  
**Time:** `less than 1 minute`  
**Difficulty:** 2/5 (Easy)

***

* Go to the place, in your code, that you want to use a Paginated GUI...
```java
// Instantiate the GUI
PaginatedGUI menu = new PaginatedGUI("My Paginated GUI");
```
* Next, create a button:
```java
// Instantiate the GUIButton
// This takes an ItemStack as an argument, however I have created an
// ItemBuilder class to create custom ItemStacks very easily.

GUIButton button = new GUIButton(
    ItemBuilder.start(Material.BOOK).name("&eHello World")
        .lore(Arrays.asList("&eMy first button!")).build()
);
```
* Now, set the button's listener.
```java
button.setListener(new ButtonListener(){
    @Override
    public void onClick(InventoryClickEvent event){
        event.setCancelled(true);
        event.getWhoClicked().sendMessage("Hello there!");
    }
});
```
* Finally, add the button to the GUI
```java
menu.addButton(button);
```

***

To show your brand new GUI to a player, simply use:
```java
// Open the inventory on the player's screen
player.openInventory(menu.getInventory());
```