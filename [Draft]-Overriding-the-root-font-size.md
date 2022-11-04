We recommend that we you not override the root font-size.  This is because our design system uses `rem` based values for accessibility. If removing the root font size override isn't an option then we suggest the following mitigation styles.

```css
    :root {
      --rh-font-size-text-xl: 1.125em;
      --rh-line-height-body-text: 150%;
      --rh-font-size-body-text-xs: 0.75em;
      --rh-font-size-body-text-sm: 0.875em;
      --rh-font-size-body-text-md: 1em;
      --rh-font-size-body-text-lg: 1.125em;
      --rh-font-size-code-xs: 0.75em;

      --rh-footer-link-header-mobile-font-size: 0.875em;
    }

    rh-alert,
    rh-blockquote,
    rh-cta,
    rh-dialog,
    rh-footer,
    rh-pagination,
    rh-secondary-nav,
    rh-stat,
    rh-tooltip {
      font-size: initial;
    }

    rh-footer::part(links-accordion-header) {
      --rh-footer-link-header-font-size: 0.875em;
    }
```