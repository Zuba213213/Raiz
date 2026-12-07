# Raíz · Velas de molde

Prototype catalog for **Raíz – La esencia del ser** (laesenciadelser.mx).
Prepared by JRZ Consulting Solutions.

- Product pages for 56 velas de molde
- Cart sends the full order to WhatsApp (722 201 4128); no online payment
- Photo brief for the shoot at `#fotos`

## Publish on GitHub Pages

1. Create a new repository, for example `raiz`.
2. Choose **Add file → Upload files** and drag in `index.html` and `README.md`. Commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. After about a minute the site is live at `https://<your-user>.github.io/raiz/`.

To update the site later, upload a new `index.html` with the same name. GitHub replaces the old one.

## Useful links (for QR codes)

| Page | Add to the site URL |
|---|---|
| Full catalog | *(nothing)* |
| One collection | `#c-navidad`, `#c-colgantes-navidad`, `#c-flores`, `#c-cactus`, `#c-infantiles`, `#c-religiosas`, `#c-colgantes`, `#c-san-valentin`, `#c-halloween` |
| One product | `#` + product name in lowercase with hyphens, e.g. `#pino-c`, `#gnomos-navidenos` |
| Photo brief | `#fotos` |

## Editing products

Everything lives in `index.html`. Products are in the `RAW` list inside the `<script>` near the bottom. There is one line per product:

```
['collection', 'Name', price, 'Kit de 3', 'scent', 'measurements · weight', 'note', 'photo file', 'type']
```

Type codes: `v` vela, `m` melter, `c` colgante, `d` decorativa.
