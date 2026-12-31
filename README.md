# Email Signatures

Minimal HTML email signatures for BeerBelgio and sonoDGTL. This small project keeps the official signature layouts and logos in one place, so they can be maintained consistently across email clients.

<details>
<summary>Technical information</summary>

The signatures use table-based HTML, inline CSS, system fonts, selectable text and clickable links. They have no JavaScript, web-font dependency, analytics, tracking pixels or fixed background colour. assets/beerbelgio-logo.png and assets/sonodgtl-monogram.png are hosted at fixed public GitHub Pages URLs. Keep their paths consistent; the text remains usable if images are blocked. .nojekyll serves the files directly. No build step.

### Maintenance

Edit the HTML files directly to change text, spacing, or links. Keep the image paths in `assets/` consistent with the public URLs referenced in the signatures. After changing HTML, refresh or reinstall the signature in the email client and verify it in a sent message.

Rendering may vary between Apple Mail, Gmail, Outlook, and their mobile versions. Repository changes are merged through pull requests; internal commits use the authorized BeerBelgio identity and are checked by the DES attribution identity gate.

</details>

## Rights

BeerBelgio and sonoDGTL names, marks and original artwork remain the property of their respective owner. Publication does not grant permission for third-party reuse. See [LICENSE](LICENSE.md) for the applicable terms.
