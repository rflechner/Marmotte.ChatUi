# Marmotte.DesignSystem integration

English | [Français](design-system.fr.md)

## Source and distribution

The Web host and component studio use the CSS kit from [Marmotte.DesignSystem](https://github.com/rflechner/Marmotte.DesignSystem/tree/036fce8db4c788cabcceaa9d972b059fc33629a5), pinned to commit `036fce8db4c788cabcceaa9d972b059fc33629a5`. This is a static HTML/CSS kit, not a .NET package. Its complete `kit/` directory is copied unchanged to [Components/wwwroot/design-system](../src/Marmotte.ChatUi.Components/wwwroot/design-system/), alongside the upstream [BSD 3-Clause license](../src/Marmotte.ChatUi.Components/wwwroot/design-system/LICENSE). No sibling checkout, CDN, runtime download, new package, or service registration is required.

The kit includes its original mascot, SVG icons, contour artwork, tokens and styles. The application and sample continue to display their existing, preserved ChatUi mascot; see [image provenance](images/README.md). The landing page uses the kit's contour artwork, forest hero, cream feature section, turquoise actions and gold product suffix. The workspace and studio share the same visual language.

## Two integration surfaces

**Embedded chat components** still require only `marmotte-chatui.css`, as described in [integration](integration.md). Its selectors stay inside `.mcui-theme`; it does not import the kit, assign `:root` tokens, or style host controls. The bridge reads inherited Marmotte tokens, with matching pinned defaults when the host does not supply them. Public `--mcui-*` overrides take precedence and continue to inherit across nested theme boundaries.

**Complete Marmotte sites** may opt into the original kit. Web and the sample load these files in order, followed by their own layout stylesheet:

```html
<link rel="stylesheet" href="_content/Marmotte.ChatUi.Components/design-system/marmotte.css" />
<link rel="stylesheet" href="_content/Marmotte.ChatUi.Components/marmotte-chatui.css" />
```

The host uses Blazor's `@Assets[...]` for fingerprinted URLs. The kit resolves its token import and artwork relative to its own stylesheet. Apply `mm-site` to the intended branded surface; its `tokens.css` defines global `--mm-*` properties. This opt-in site styling is deliberately separate from the embedded widget contract.

## Theme mapping

| Chat purpose | Light | Dark |
| --- | --- | --- |
| Main surface / text | `--mm-cream` / `--mm-ink` | `--mm-forest` / `--mm-snow` |
| Primary action / text | `--mm-pine` / `--mm-snow` | `--mm-teal` / `--mm-deep` |
| Keyboard focus | `--mm-pine` | `--mm-gold` |
| Assistant surface | Pine mixed with cream | `--mm-surface` |
| User surface | Pine mixed with cream | Teal mixed with forest |
| Secondary text | Ink mixed with cream | `--mm-mist` |
| Control borders | Ink mixed with cream | Mist mixed with `--mm-line` |
| Typography / corners | `--mm-font` / `--mm-radius` (7px) | Same |

`System` follows the operating system without JavaScript. The complete site's framing retains the original forest identity; the chat surface follows its selected theme. The kit has no chat-specific error, success, spacing or control-state scale: ChatUi retains its public semantic tokens for these responsibilities. Success uses pine/teal; the existing error colors remain. Border mixtures provide visible controls on both palettes, while the website's original decorative borders remain unchanged. The bridge uses CSS `color-mix()`; browser verification currently targets Chromium, not a cross-browser certification.

Override `--mm-*` on a host container to share a Marmotte palette, or `--mcui-*` to customize only chat components. Instance overrides win over inherited values. Override related foreground/background colors together and recheck contrast. No preference persistence, component events or application behavior changes are introduced by this integration.

## Updating the pinned kit

Replace the copied kit and license together from a reviewed upstream revision; record that commit here in both languages. Keep upstream files unmodified so provenance and future comparisons remain straightforward. If upstream tokens change, update the scoped bridge's defaults and mappings in `marmotte-chatui.css`. Keep application adjustments in `app.css` and sample adjustments in `sample.css`.

Run the [development checks](development.md), including browser checks for light/dark/system, 360px and desktop layouts, keyboard/focus, contrast, inherited/instance overrides, and embedding without the site kit. Inspect the screenshots. Host tests also verify the served kit styles, token import and contour asset. The kit integration does not publish a NuGet package or validate a production deployment.
