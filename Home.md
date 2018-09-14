This wiki site describes the internals of the Schola Cantorum web page, and how to maintain it.

❗️ The `public_site` repo has a [separate wiki](/scholacantorum/public-site/wiki) with instructions on how to maintain the **content** of the site.  You should probably be familiar with that before delving too deeply into this one.

The Schola Cantorum web site is known internally as `schola6p`, because it’s our sixth-generation public web site.  (Its predecessor was `schola5`, and the current members-only web site is `schola6m`.)  It is a static site: pages are rendered into HTML at the time an author makes a change, not at the time a visitor requests a page.

## Block Diagram

Here is a block diagram of the site, with numbers identifying each connection for description below:

```
                      ┌─────────────────────────┐
                      │                         ↓
Source repositories:  │  public-site    public-site-framework    public-site-backend
                      │        1└──────────────2┴────┬•••••••••••••••••••┘3
                      │                              ↓
Site builder:         ├────────┬──────────────────→ hugo
                      │        │               ┌─────4┴────┐
                      │        │               ↓           ↓
Static sites:         │        │            sandbox    production
                      │        │  ┌─────────5┘  6├──────────6┼──────────────┐
                      │       7│  ↓              ↓           ↓              ↓
Back end programs:    │  publish-site    email-signup    mail-signup    to-stripe
                      │                    8│   9└──────┬─┘10    ↓11    ↓12   │13
                      │                     │           │       send-email    │
                      │                     ↓           │        ↓14    ↓14   │
External entities:    │                 MailChimp       │    Office   Patron  │
                      │                                 ├─────────────────────┘
                      │                          15     ↓
                      │     cron/monthly-orders ───→ Stripe    Google Docs
                      │                          ┌──────┴───┐      ↑
                      │                        16↓        17↓      │18
Webhooks:             │  github-webhook    sku-updated    order-updated
                      └───────19┴──────────────20┘
```

1. The `github.com/scholacantorum/public-site` repository contains the content of all of the web site pages.  It is input into Hugo, the site builder tool.
2. The `github.com/scholacantorum/public-site-framework` repository contains all of the templates, assets, and other framework for building the web site pages.  It is input into Hugo, the site builder tool.
3. The `github.com/scholacantorum/public-site-backend` repository contains the source code for all of the back end programs and webhooks (except for `github-webhook`, which is a tiny shell script).  Most of the back end programs and web hooks are compiled, through a process not shown here, and the executables are input into Hugo, the site builder tool.
4. Hugo produces two web sites: the sandbox web site hosted at new.scholacantorum.org, and the production web site hosted at scholacantorum.org.
5. The sandbox site invokes the `publish-site` back-end program from a form.
6. Both sites invoke the `email-signup`, `mail-signup`, and `to-stripe` back-end programs from forms.
7. The `publish-site` back-end program tells Hugo to produce the production site.
8. The `email-signup` back-end program finds out from MailChimp whether a given address is already subscribed, and if not, requests a subscription.
9. The `email-signup` back-end program talks to Stripe to get the name and email address associated with an order.
10. The `mail-signup` back-end program talks to Stripe to get the name and postal address associated with an order.
11. The `mail-signup` back-end program calls the `send-email` back-end program to send email to the office.
12. The `to-stripe` back-end program calls the `send-email` back-end program to send email to the patron, with a bcc: to the office.
13. The `to-stripe` back-end program interacts with Stripe to process an order and payment.
14. The `send-email` back-end program sends email as instructed.
15. The `monthly-orders` back-end program, which is invoked daily at 1am by cron, checks to see if we should charge anyone for recurring monthly donations, and if so, does so.
16. Stripe invokes the `sku-updated` webhook when someone uses its dashboard (test mode or live mode) to add or change products or SKUs.
17. Stripe invokes the `order-updated` webhook when someone updates an order.
18. The `order-updated` webhook updates the appropriate spreadsheet in Google Docs.
19. The `github-webhook` tells Hugo to produce the sandbox site.
20. The `sku-updated` webhook writes product and SKU data into a file in the public-site-framework space, which is used when Hugo rebuilds the site.

## References

Here are links to the documentation of the various technologies involved in the site.

Front end:

* [Hugo](https://gohugo.io/documentation/): the static site builder engine
* [Go template language](https://golang.org/pkg/text/template/): the templating language used by Hugo
* [SASS](https://sass-lang.com/documentation/file.SASS_REFERENCE.html): the style sheet language used by the site
* [Black Friday](https://github.com/russross/blackfriday): the specific dialect of Markdown understood by Hugo
* [Bootstrap](https://getbootstrap.com/docs/4.0/getting-started/introduction/): the HTML widget library used by the site (mostly for form styling and modal dialogs)
* [Stripe JS API](https://stripe.com/docs/stripe-js/reference): the JavaScript API used by the client to talk to Stripe
* [Google Analytics](https://developers.google.com/analytics/devguides/collection/analyticsjs/): the JavaScript API used to track visitors to the site

Back end:

* [Go language](https://golang.org/doc/): the language used to write the back-end programs  
* [MailChimp API](https://developer.mailchimp.com/documentation/mailchimp/): the API used to subscribe people to our email list
* [Stripe API](https://stripe.com/docs/api): the API used by the back-end programs and webhooks to talk to Stripe
* [Google Sheets API](https://developers.google.com/sheets/api/): the API used by the `order-updated` back-end program to update the Google Docs spreadsheets
* [Facebook Debugger](https://developers.facebook.com/tools/debug/sharing): tool to report how Facebook sees the site, and to force it to refresh that
* [Apache Web Server](http://httpd.apache.org/docs/current/): .htaccess files for cache control, CGI access, and the like
