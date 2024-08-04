In Google Chrome or Mozilla Firefox create a new bookmark and insert the following code as address:
```
javascript:(function(){var e=appState.equip,d=e.weapon.concat(e.head).concat(e.armor).concat(e.pants).concat(e.boots).concat(e.accessory).filter(c=>c<1e4);window.prompt("",JSON.stringify(d));})();
```

Now you can use this bookmark with GO as an active page. It will show a prompt window that allows you to copy the gear IDs.