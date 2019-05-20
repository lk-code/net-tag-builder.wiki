the net-tag-builder project is a simple library to generate html code from a tag object

# TagBuilder
## usage

`TagBuilder tb = new TagBuilder("h1");`<br />
` `<br />
`tb.AddAttribute("id", "MainPageTitle");`<br />
`tb.AddAttribute("class", "is--link text-center");`<br />
`tb.AddInnerHtml("this is a title");`<br />
`tb.AddInnerHtml(tbSmall.Render());`<br />
` `<br />
`string html = tb.Render();`<br />
<br />
html contains code like this
`<h1 id="MainPageTitle" class="is--link text-center">this is a title</h1>`
