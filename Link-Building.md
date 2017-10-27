# Link Building

Creation of link URIs is handled by implementing instances of *com.coremedia.caas.link.LinkBuilder*.
Each link builder instance must be defined as a Spring Component-Bean. The component's name is used in the link configuration file `link.yml` for referencing the builder.


Currently only the mandatory default link builder defined per [*Processing Definition*](Processing%20Definitions.md) is used.

```yaml
default: SimpleLinkBuilder
```