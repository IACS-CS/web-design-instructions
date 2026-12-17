# Instructions for making a Tabbed Page!  

1. [Setting up your HTML](./index.md)
2. [Styling your tabs with CSS](./1-style.md)
3. [Making it work with JavaScript](./2-javascript.md)

This tutorial is going to walk you through creating a simple tabbed interface.

Our goal is to create a tabbed interface for switching between the three sections on this webpage.

Start with a plain HTML page. Each link takes the reader to a section with a matching ID. In the next two lessons, you'll style those links as tabs and use JavaScript to switch between sections.

```html

<a href="#section1">Section 1</a>
<a href="#section2">Section 2</a>
...
<section id="section1">...</section>
<section id="section2">...</section>
```

In practice, clicking on a link will scroll to the item with the matching ID. Here's a page with some more content
so you can see how it looks in practice:

{% include codepen.html id="yLZWjJp" %}

Wrap the links and sections in a container so you can style them together.

```html
<div class="tab-container">
    <ul class="tabs">
        <li><a href="#section1">...</a></li>
        ...
    </ul>
    <main class="tab-content">
        <section id="section1">...</section>
        ...
    </main>
</div>
```

Next up: [adding a little style!](./1-style.md)

