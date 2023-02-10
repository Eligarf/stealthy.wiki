Adding stealth to tiles/drawings is an obvious extension for trap detection/etc, but tiles and Drawings don't seem to get the same `isVisible`-type function calls that tokens or doors do. Hiding or showing these will require manipulating the `isVisible` property on the tile/drawing at refresh time, so I doubt it's feasible to have range detection even if we get stealth values on them.

No promises but I'm poking at it.
