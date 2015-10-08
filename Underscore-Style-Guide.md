This page documents the style used in Underscore's books [Essential Scala](http://underscore.io/training/courses/essential-scala/), [Essential Slick](http://underscore.io/training/courses/essential-slick/), and so on. It might be generally useful if you're writing a book using this template.

## Callouts

For a callout, surround the text surrounded by a `div` with `class="callout callout-info"` and start the callout with an unnumbered level 4 heading. Use the class "callout-info", "callout-warning", or "callout-danger" as appropriate. Example:

<pre>
&lt;div class="callout callout-info"&gt;
#### Heading {-}

Body text here.
&lt;/div&gt;
</pre>


## Exercises

All exercises should be under a heading (usually a level three heading) that is simply "Exercises". Each exercise should have a level four heading giving it a unique name. All these headings should be numbered (which is the default). Example:

<pre>
### Exercises

#### Drop!

And give me fifty!
</pre>

If an exercise consists of logical subexercises, give them the sub exercises titles using *emphasised* text like so:

<pre>
#### Main Exercise Title

*Subtitle*

Exercise here
</pre>