# html API

By other names...

* declarative definition
* DOM api
* markup API.

---

# me, you, them

We might be...

* me, https://twitter.com/renedudfield
* you, js enthusiast developer wanting to make your code more usable by others.
* them, HTML/CSS developers, backend developers, hobby devs, copy/paste heroes
* https://twitter.com/LeaVerou
* https://www.smashingmagazine.com/2017/02/designing-html-apis/

---

# I don't like Green Eggs and Ham.

    I don't like Green Eggs and Ham.
    I don't like them here or there.
    I don't like them anywhere.

It contains just 50 different words: a, am, and, anywhere, are, be, boat, box, car, could, dark, do, eat, eggs, fox, goat, good, green, ham, here, house, I, if, in, let, like, may, me, mouse, not, on, or, rain, Sam, say, see, so, thank, that, the, them, there, they, train, tree, try, will, with, would, you.

---


# documentation

* HTML API for cut and paste integration.
* some people don't know the JavaScript lingo

* http://leaverou.github.io/awesomplete/
* https://getbootstrap.com/javascript/
* http://isotope.metafizzy.co/

---

# Making a HTML API for another library.

Pie charts from the data in a table.

http://jsfiddle.net/g1shagr6/4/

---

# http://markapp.io/

A list of tools with HTML APIs.

## Free marketing for JS code with nice APIs.

---


# People who write HTML & CSS! How comfortable are you with JavaScript?

	18% Not comfortable.
	34% Somewhat comfortable.
	48% Very comfortable!

---

# html5 example of autocomplete

Improve communication.

	<label>
	 Drinks:
	 <input name=drink list=drinks>
	 <datalist id=drinks>
	  <option value="Apple Juice">
	  <option value="Beer">
	  <option value="Mate">
	  <option value="Orange Juice">
	  <option value="Green sludge">
	 </datalist>
	</label>

---

# when do you need a HTML api?

* when a html programmer might want to use it.
* a designer or developer might want to tweak it using html.

---

# initialisation

* use a selector. <div data-make-pretty></div>
* opt out
    <span data-make-pretty data-no-auto-pretty></span>

* also allow js initialisation.
    * opt out in html lets you configure it in js.

* on script tag.
    * <script ... >

---

# minimize markup

	This: <div data-make-pretty></div>

	VS this:
		<div class="pretty-wrapper">
			<div class="make-pretty">
				...

				<div class="flare"></div>
				<div class="witty-quote"></div>
			</div>
		</div>

---

# instance settings, options

* use data-f0o-* attributes
* using f0o- without data might break html validation in a CMS.
  
* classes to toggle options
* <datalist> are options for other controls

	    <input name=drink list=drinks>
	    <datalist id=drinks>
		  <option value="Ginger Tea">
		</datalist>
---

# isotype, using JSON can be tricky for people who don't know what quotes are.

	http://isotope.metafizzy.co/#initialize-in-html
	<div class="grid" data-isotope='{ "itemSelector": ".grid-item", "layoutMode": "fitRows" }'>
* warn users of common problems
* we could change the api to this.

```
    <div class="grid isotype" data-iso-item-selector='.grid-item' data-iso-layout-mode="fitRows">
```

How do they know to change itemSelector to item-selector?

---

# validators, html cleaners, feed parsers, for rss/atom and post syndication.

I ran examples through feedparser, and a html5 validator.

---

## pass

    <div class="grid" data-isotope='{ "itemSelector": ".grid-item", "layoutMode": "fitRows" }'>hi</div>
    <script data-make-it-pretty="very" src="bla.js"></script>

## fail

    <div makeitpretty="asdf"></div>

---

# global settings

You want to happen in the whole page. Not per widget

    <html><body data-pretty="extra">
    <script ... data-pretty="extra">

