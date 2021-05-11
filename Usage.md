Welcome to the modular-cards.css wiki!

Start by downloading the code from the main branch. Use "template.html" as a basis for the page, modify the page as you wish, as long as the basic element hierarchy is kept intact.

New cards are added under the **main** tag. Cards use the **article** tag. 

Example of a card:

```
<article style="width: 30vw">
   <h1>This is a card</h1>
</article>
```

- Try to keep card specific properties inline, or create your own external css file for new card types.

You can also add new elements in the sidenav.
Sidenav elements use the **a** tag.

Sidenav element:

```
<a href="javascript:void(0)">
    <img src="media/svg/bi_file-code.svg" alt="Icon"/>
    Menu item
</a>
```

- **img** is the icon on the left, you can link your own icon there. 

Don't forget to also add your own tittle and links to the navbar, they are all found under the <header> tag.