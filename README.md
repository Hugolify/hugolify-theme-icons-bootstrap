# Hugolify theme icons: Bootstrap Icons

The [Bootstrap Icons](https://icons.getbootstrap.com/) (2000+) for
[hugolify-theme-icons](https://github.com/hugolify/hugolify-theme-icons): solid
icons drawn on a 16x16 grid, most of them with a filled variant (`star`,
`star-fill`).

## Install

```yaml
# config/_default/module.yaml
imports:
  - path: github.com/hugolify/hugolify-theme-icons
  - path: github.com/hugolify/hugolify-theme-icons-bootstrap
```

Requires hugolify-theme-icons v1.8.0 or later.

For sites styled by hugolify-theme-design-system or hugolify-theme-bootstrap. On
hugolify-theme-bootstrap 1.37.0 and later, made the default set, it takes over
from the Bootstrap Icons webfont the module served up to 1.36, with the same
drawings and names (see [As the default set](#as-the-default-set)). Don't add it
to hugolify-theme-bootstrap 1.36 or earlier: the webfont's `.icon` class would
collide with this one.

## Usage

### As a complement (default)

Importing the module changes nothing on the site: Lucide stays the default set,
and Bootstrap icons are reached with their prefix.

```go-html-template
{{ partial "icon" "bootstrap:geo-alt" }}
{{ partial "icon" "bootstrap:star-fill" }}
```

In content: `{{< icon icon="bootstrap:gear" >}}`, or `icon: bootstrap:tools` in a block.

### As the default set

To draw the names written without a prefix with Bootstrap Icons, the site sets
it as the default. The icons the Hugolify themes call themselves (video play and
pause, vCard, map pin, rating stars) then switch to Bootstrap Icons too.

```yaml
# config/_default/params.yaml
icons:
  set: bootstrap
```

Content then uses Bootstrap names (`geo-alt`, `gear`, `envelope`), which suits a
site whose content was written for Bootstrap Icons (a Hugolify v1 site): its
names keep working without a content migration.

The module ships aliases in `assets/icons/bootstrap/`, for names the themes call
and Bootstrap Icons draws under other names:

| Name the themes call | Bootstrap icon |
| --- | --- |
| `map-pin`, `map-pin-fill` | `geo-alt`, `geo-alt-fill` |
| `contact-round`, `contact-round-fill` | `person-vcard`, `person-vcard-fill` |

## Filled icons and stroke weight

`solid:star` serves Bootstrap's own `star-fill` drawing, as `bootstrap:star-fill`
does: hugolify-theme-icons uses a set's `<name>-fill` icon for `solid:` when it
has one. Both calls give the same glyph under two classes.

Bootstrap Icons are filled shapes, with no stroke: the `icons.strokeWidth`
param of hugolify-theme-icons has no effect on them.

## Bootstrap Icons version

This module requires `github.com/twbs/icons` v1.13.2. Bootstrap Icons tags its
releases, so a site moves to a newer one on its own:

```sh
hugo mod get -u github.com/twbs/icons
```

## Documentations

- [Bootstrap Icons](https://icons.getbootstrap.com/)
- [hugolify-theme-icons](https://github.com/hugolify/hugolify-theme-icons)
- [Hugolify](https://www.hugolify.io/docs/)

## Licensing

Hugolify is free for personal or commercial projects (MIT license). Bootstrap
Icons are licensed under the [MIT license](https://github.com/twbs/icons/blob/main/LICENSE);
the aliases are copies of Bootstrap icons under that license.
