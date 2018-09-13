# Welcome to the **CollectiveRTtodoList** wiki!

### Collective Real time todo-list is an app to manage todos of a group of users live, it means that:

* if a user add an item to the list, it will be shown by all the connected users while writing the item.
* if a user delete an item, it will be shown by all the connected.
* every user can add just 4 items, otherwise, the button and the input will be disabled.
* when a user type a new item, it appears to the other users that someone is typing.
* no one can delete other's one items, every user can delete only their items.
* **NOTE** : if you are not familiar with NodeJS, the first thing to do is to open package.json file and install the modules recquired for this project, modules are written inside the file.
**example**: `npm install express`
* the todos added are saved in a json file, it has the role of a database ( next step is to save items on a mango database ).
* i added the Awesomplete library to auto complete some usual todos to facilitate the task.