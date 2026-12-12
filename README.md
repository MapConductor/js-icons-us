# @mapconductor/js-icons-us

United States map glyphs for MapConductor, framework-independent. Use them with the
containers of `@mapconductor/js-icons`. Vue apps import this package directly;
`react-icons-us` re-exports it.

Moved out of react-icons-us without changes, except that it imports
`@mapconductor/js-icons` instead of `@mapconductor/react-icons`.

```ts
import { PinGlyphIcon } from '@mapconductor/js-icons';
import { UnitedStatesMapIcons } from '@mapconductor/js-icons-us';

const marker = new PinGlyphIcon(UnitedStatesMapIcons.postOffice, { fillColor: '#e53935', glyphColor: '#ffffff' });
```
