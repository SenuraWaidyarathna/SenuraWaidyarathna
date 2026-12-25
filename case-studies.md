# How I approach a web project

I co-founded ORAYEN in Sri Lanka. These notes describe my development work and decisions. Team repositories stay private.

## A bakery menu that the owner can change

**The problem.** A bakery changes prices and availability more often than it changes the design of its website. Making every update a code change would leave the owner dependent on a developer.

**My part.** For a bakery concept, I used Sanity to manage catalogue content and React to render it. The owner can edit product information while the storefront decides how to display it. This was a portfolio concept.

**The trade-off.** A CMS gives the owner control and adds a network dependency. A loading catalogue, an empty catalogue and a failed request need different messages. I would test the failure state by disconnecting the browser during a catalogue request and checking that a customer can retry.

**One test I'd keep.** Add a small and a large chocolate cake, then remove the small one. The large cake should retain its own price and quantity. The cart needs to identify the selected variant, even when the two display names match.

## A release that looked successful but showed a blank page

**The symptom.** During an ORAYEN website release, the preview served the page, but the interface did not start.

**My part.** I traced the problem to the content type returned for JavaScript assets. I corrected the response headers and kept the browser's strict content-type check enabled. I checked the assets and the public catalogue before verifying the release.

**What changed in my review process.** An HTTP success code alone cannot tell me that a visitor can use a page. I check the rendered page, an important user journey and the response types of the files it loads. I also identify the previous working deployment before switching traffic.

[Back to my profile](https://github.com/SenuraWaidyarathna)
