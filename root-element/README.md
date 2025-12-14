# Root element

The basic idea here is that the root element in the DOM has a data attribute on it that decides whether the dark or light mode is enabled.
The css reads that and uses that to decide the styling.

We also have a default value using [prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)

I think this is the best way to handle things, although the duplication is annoying.
Could avoid the duplication with [@container - style queries but isn't supported in firefox](https://developer.mozilla.org/en-US/docs/Web/CSS/@container)
