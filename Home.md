Welcome to the pfsspy wiki!

# Magnetogram sources

This is a list of magnetogram sources that should be supported, ideally by SunPy, with examples within the pfsspy gallery showing how to search for, download, and load the different maps.

Each different source needs
- to be searchable by `sunpy.net.Fido`
- have a Map class, to potentially fix any bad fits metadata
- have an example showing how to search/download/load the map in the [pfsspy example gallery](https://pfsspy.readthedocs.io/en/latest/auto_examples/index.html)

This is a list of different sources, how they can be search in `Fido`, and the status of their map class:

| Source name   | Fido search   | Map class   | pfsspy example | Notes |
| ------------- | ------------- | ----------- | -------------- | ----- |
| HMI           | JSOC          |  | started [here](https://github.com/dstansby/pfsspy/pull/161) | Metadata fixes shown [here](https://docs.sunpy.org/en/stable/generated/gallery/plotting/hmi_synoptic_maps.html#sphx-glr-generated-gallery-plotting-hmi-synoptic-maps-py) |
| MDI           | JSOC          |  |
| GONG          | ?             | done [here](https://github.com/dstansby/pfsspy/pull/158) |
| ADAPT         | ?             | done [here](https://github.com/dstansby/pfsspy/pull/167) | [In progress](https://github.com/dstansby/pfsspy/issues/166) |

## VSO
Anything on the VSO can currently be easily searched/downloaded by `sunpy.net.Fido`. A list of the synoptic sources on the VSO is [here](https://sdac.virtualsolar.org/cgi/show_details?extent_type=SYNOPTIC). The supported instruments are HMI, PTMC and IVM.
