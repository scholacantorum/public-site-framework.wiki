As as example for how all of the site pages are built, this page will walk through the assembly of the Concerts page.  The Concerts page may have changed by the time you read this, so the details may not be exact, but it should give a good overview anyway.

Hugo is designed around the concept of “sections” that have “pages” in them.  While scanning the content subdirectory, it found a directory called `concerts` with a bunch of pages in it, so it knows that `concerts` is a section, which means it needs to generate a list page for that section.  The list page will go at `/concerts/index.html` in the generated site.

The first thing Hugo needs to know is the metadata for the page.  The metadata can control all sorts of things about how the page is rendered, including which template gets used.  For regular pages, the metadata is at the top of the file for the page.  But right now we're building a list page, so Hugo gets the metadata from `_index.md` in the section’s directory.  That metadata defines a title, a description, and “ogdesc”, and puts the page first in the “main” menu with the label “Concerts”.

The next thing Hugo will do is look for a template to use for a list page for a `concerts` section.  Hugo looks in a [bunch of places](https://gohugo.io/templates/lookup-order/) for determining which template to use.  In our case, it finds the template at `layouts/concerts/list.html`.

Looking in that template, it sees that the whole thing is one big `{{ define "main" }}` block.  That tells Hugo that the results of this template are supposed to be injected into a higher-level template.  So it goes looking again to find the higher-level template, and it finds `layouts/_default/baseof.html`.  This is in fact the base template used for every page of the site.

`baseof.html` has the full frame of an HTML page:  a doctype directive, a head section, and a body section.  The first thing in the head section is

```
<title>
    {{ with .Title }}
        {{ if in . "Schola Cantorum" }}
            {{ . }}
        {{ else }}
            {{ . }} - Schola Cantorum
        {{ end }}
    {{ else }}
        Schola Cantorum
    {{ end }}
</title>
```

(Spacing added for clarity.)  In English, this says, “if the page I’m rendering has a title, and the title has “Schola Cantorum” in it, put that in the <title> tag.  If the title doesn't have “Schola Cantorum” in it, add “ - Schola Cantorum” to the end of it and put it in the <title> tag.  And if the page doesn’t have a title at all, put “Schola Cantorum” in the <title> tag.”  Hugo did find a title for this page in the metadata in `concerts/_index.md`, and it doesn’t have “Schola Cantorum” in it, so Hugo chooses the middle path.

Hugo then emits a bunch of other meta tags that are in the `baseof.html` template, following essentially similar logic.  The next interesting bit is where the `baseof.html` template says

```
{{ partial "ogimg" . }}
```

This says, “insert the `layouts/partials/ogimg.html` template here.”  So Hugo does that.  That template starts out with a message sequence:

```
{{ $s := newScratch -}}
{{ $s.Set "ogimg" (resources.Get "ogp-default.png") -}}
{{ with .Resources.GetMatch "image.*" }}{{ $s.Set "ogimg" . }}{{ end -}}
{{ with .Resources.GetMatch "ogimg.*" }}{{ $s.Set "ogimg" . }}{{ end -}}
{{ $ogimg := $s.Get "ogimg" -}}
```

This is basically choosing which image we're going to use as the Open Graph image for the page.  If the page has an "ogimg.\*" resource, we’ll use that; otherwise, if it has an "image.\*" resource, we’ll use that; otherwise it will use the "ogp-default.png" resource from the `assets` directory.  In our case, there is a `concerts/ogimg.png` file, so we’ll use it.  Once it has chosen an image, the `ogimg.html` partial template then emits three meta tags for it:

```
<meta property="og:image" content="{{ $ogimg.Permalink }}">
<meta property="og:image:width" content="{{ $ogimg.Width }}">
<meta property="og:image:height" content="{{ $ogimg.Height }}">
```

The noteworthy thing here is that Hugo is able to read the image file and determine its height and width in order to populate those tags (which are necessary in order for Facebook to treat it properly).

Back to the `baseof.html` template.  It goes on with some more meta tags, and some script and stylesheet tags.  The next interesting part is another partial invocation, this time for `partial/styles.html`.  This one has another block of code at the top, which basically walks the `assets` directory looking for `*.css` and `*.sass` files.  When it finds a `*.css` file, it adds it to a list of style sheets.  When it finds a `*.sass` file, it converts it to CSS and then adds it to the list of style sheets.  Once it’s found them all, it concatenates them together into one big style sheet, minifies it, and fingerprints it, and then it emits a stylesheet tag for the fingerprinted, minified, combined stylesheet.  (“Fingerprinting” it is adding the hash of its contents to its filename so that if it ever changes, the filename will be different, and you can never wind up using a stale one from cache.)

Next in the `baseof.html` template is a similar partial that does the same thing for Javascript code, and we're finally done with the head section.  Next up, the body section — which starts, not surprisingly, with the pink banner that appears at the top of every page on the sandbox site.  This is under

```
{{ if eq .Site.Params.env "sandbox" }}
```

so Hugo consults the params.env setting in the configuration file that it was given when it was told to build the site.  Needless to say, `sandbox.yaml` sets env to `sandbox` and `production.yaml` doesn’t, so this produces the desired result.

Next, there's a bunch of stuff in `baseof.html` for the page header and the menu bar.  The only part worth noting here is

```
{{ range .Site.Menus.main }}
```

which loops through all of the desired entries in the main menu.  Remember that `concerts/_index.md` had metadata saying that it should be in the main menu?  So do three other pages, so this loop gets called four times.  There’s a similar loop a bit later for the dropdown menu.

And now ... the moment we’ve all been waiting for:

```
{{ block "main" . }} {{ end }}
```

Remember that `baseof.html` was the higher-level template we invoked because `layouts/concerts/list.html` only defined a main block.  Well, here's where that main block goes.  We’ll come back and finish `baseof.html` later, but for now, we pop back to `list.html` and actually exercise its main block.

The first thing it its main block is

```
{{ .Scratch.Set "payForm" "subscription" -}}
```

That sets a variable that `baseof.html` will look at later, saying that this page will need a payment form because it’s going to have a “Buy Subscriptions” button.  Next, we see some code that determines how many columns we want on the list page.  It’s set initially to the length of `.Pages`, and then capped at 4.  But what is `.Pages`?  It’s the set of pages in the section that we’re generating the list for — in this case, the number of concerts.  We put that column count in a class on the concertlist element so that the style sheet can style it properly.  (Note that just because we have 4 concerts doesn't mean we always get 4 columns.  We may get less depending on the screen size.)

Inside the concertlist element, we have our friend `{{ range .Pages }}` which, you guessed it, loops over all of the pages in the section.  It looks to see if that page has an associated "image.*" resource, and if so it will display it, reduced to fit 296x296px and fingerprinted.  Then it displays the concert title, and then we have an inner `range` loop over the seatings for the concert, displaying some of the logistics for each.  An interesting part of that is

```
{{ if eq $start.Month 5 }}
    {{ $start.Format "Mon., Jan 2" }}
{{ else }}
    {{ $start.Format "Mon., Jan. 2" }}
{{ end }} • {{ partial (print "vcity/" .Params.venue) . }}
```

The reason for the if is that it looks silly to put a period after “May”.  The last part of this runs the partial named "vcity/XXX", where XXX is the venue code in the seating metadata.  These partial contain, yes, the names of the cities of each venue.

The last thing to note in `list.html` is the bottom, where it says,

```
    {{ if .Content }}
        <div class="onecol">
            {{ .Content}}
        </div>
    {{ end }}
```

After we’ve displayed our concerts, we’re supposed to display “Content” if we have any.  Turns out this content, for a list page, also comes from `concerts/_index.md`.  And we do have some!  In fact we have quite a bit, the whole bit about benefits of being a subscriber.  And the interesting thing there is the last line:

```
{{% subscriptionform "subscription-2018-19" %}}
```

This is an invocation of the “shortcode” named `subscriptionform`, whose definition can be found in `layouts/shortcodes/subscriptionform.html`.  And there’s an interesting bit of code.  It takes the product ID (`subscription-2018-19` in this case), and looks it up in `.Site.Data.products.live`.  This is, under the covers, looking it up in `data/products.json`.  That file is created by the `sku-updated` webhook that Stripe invokes whenever anyone changes the definition of a product or SKU in Stripe.  So basically, this is looking up the SKU data for the product ID listed in the shortcode.  What it pulls out of there is the product ID, the price, and the full name of the product.  Then it renders a “Buy Subscriptions” button, with that information attached as `data-*` attributes.  The ordering code in `assets/orders.js` knows what to do with this.

OK, we’re done with the content in `_index.md`, and with the main block in `list.html`, so the only thing left is to finish `baseof.html`.  We pick up where we left off there, and we see a whole bunch of uninteresting stuff rendering the affiliate links and the page footer.  (Yes, those are inlined SVGs for the Facebook and Twitter icons.  They scale better than images.)

The next interesting thing is the `{{ partial "payform" . }}`.  This invokes `layouts/partials/payform.html`, and the first thing that does is consult the scratch variable to find out what kind of payment form is needed.  We set that variable to "subscription", way back at the top of `list.html`.  Here, it guides us to include a quantity row in the payment form, but leave out a coupon code row.

Finally, the last thing in `baseof.html` is three script tags, pulling in the scripts needed by Bootstrap to render our modal dialog box for us.  With that, we close out the page.

Every page on the site is a little bit different, and this is one of the more complex ones.  But by and large, that’s the general rendering flow that they all go through.  And remember, they only go through it when something changes.  It’s a static site; the pages don’t get regenerated for every visit.
