# Your Story Garmin artwork page

A single-page GitHub Pages implementation for generating low-resolution previews and paid high-resolution PNG artwork from Garmin ZIP exports.

## Run locally

Serve the folder with any static server, for example:

```powershell
python -m http.server 5500
```

Open `http://localhost:5500`.

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Select the repository's default branch and `/ (root)`.
5. Save and wait for the Pages deployment.

## Add the real artwork function

Replace `PYTHON_ARTWORK_SOURCE` in `index.html` with the Python function from this repository.

The function contract is:

```python
def generate_artwork(zip_bytes, width, height):
    # Read data from zip_bytes and create a Pillow image.
    # Return PNG bytes.
    return png_bytes
```

The page calls:

- `1200 × 900` for the preview
- `3000 × 2400` for the high-resolution PNG

Keep generated preview and high-resolution variants in the function. `Pillow` is loaded automatically in Pyodide.

## Configure Stripe popup checkout

1. Create a Stripe Payment Link for the artwork product.
2. Set the success URL to:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/?payment=success&popup=1
```

3. Replace `STRIPE_PAYMENT_LINK` in `index.html` with that Payment Link URL.
4. In Stripe Dashboard, set a fixed price of £12 or update the displayed price in the HTML.
5. Publish over HTTPS. Stripe Checkout and IndexedDB require a secure browser context.

The page opens the Payment Link in a popup. After a successful return, the popup notifies the main page and the high-resolution download button becomes available.

## Important payment limitation

A successful GitHub Pages URL parameter is not proof of payment. The static browser code currently reveals the high-resolution generation button after `?payment=success`, but anyone with source access could alter that behavior.

For real commercial protection, use Stripe Checkout, a small serverless payment verification endpoint, Stripe webhooks, and a signed short-lived download/unlock token. GitHub Pages alone cannot securely verify Stripe payments or hold an API secret. The static implementation is suitable for a polished prototype and for replacing the success URL with a verification-aware integration later.
