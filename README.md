# Cover Studio V2.2

Local-first cover editor. Upload all files to the existing GitHub Pages root. For local testing run `python3 -m http.server 8080` and open `http://localhost:8080`.

Mobile: fixed preview, scrollable tool panel, five tool categories. Desktop retains two columns. Four original templates remain available. Use Photos to load an image or demo; Text, Style and Layout to edit; Other to save/load named templates, import/export JSON, save/open works and configure output. Templates store parameters only; works store a local photo (downsampled to at most 2160 pixels on its longest side) and parameters in IndexedDB. Browser storage can be cleared or evicted. JSON does not contain photos. Non-3:4 output fits the original composition with background padding, rather than reflowing it. Canvas filter and letter spacing support varies by browser. The original template uses a common metric style and headline line spacing. Update checks use a network-first navigation strategy and version.json; increment both version and cache name for future releases. Existing old PWA installations may require one final manual refresh. No server uploads or dependencies.

Validation: JavaScript syntax checked with Node; browser and iPhone interaction not verified.

## V2.2.1
Explicit per-template typography defaults, legacy blank-value migration, and refreshed settings on template changes. File names are generated automatically unless customized.

## V2.2.2
Larger cover typography and stronger weights for all four templates. Legacy settings matching previous defaults are migrated; other custom values are retained. Reset restores the new defaults.

## V2.2.4
Restore startup defaults, load the bundled demo image, and constrain mobile preview and editor scrolling.

## Parenting cover styles
Select Story, Documentary or Cinema under the Text tab. Existing custom titles and saved works are retained; the former default parenting brand is migrated on load. Story is the default for configurations without a style.

## V2.2.5
Story layout follows the reference: combined header, white first title line, angled accent second line, and bottom-right sticker. Use a newline to separate title lines. Existing storage keys remain unchanged.
