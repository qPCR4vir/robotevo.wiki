

### `Protocol.waste()`

    Protocol.waste(from_labware_region : Lab.Labware              = None,
                   using_liquid_class  : str                      = None,
                   volume              : float                    = None,   
                   to_waste_labware    : Lab.Labware.CuvetteType  = None,
                   optimize            : bool                     = True):

Use this function as a final step of a `in-well` pellet wash procedure (magnetic or centrifuge created).

Waste a `volume` from each of the selected wells `from_labware_region` (source labware wells)
`to_waste_labware` using the current LiHa arm with maximum number of tips (of type: `self.worktable.def_DiTi`,
which can be set `with self.tips(tip_type = myTipsRackType)`).  
If no source wells are selected this function will auto select a `self.NumOfSamples` number
of wells in the source labware.

If no destination is indicated, `self.worktable.def_WashWaste` will be used.

The same volume will be wasted from each well. If no `volume` is indicated then the volume expected to be in the first selected well will be used. 

It uses an special liquid class that aspirate from a side to avoid a pellet
expected to be in the opposite side. 
The user must specify an equivalent class (or we need to introduce a
kind of `Protocol.def_Waste_liqClass`?). Aspirate and waste repeatedly with allowed volume until only an small rest are in wells and then change the LC to one without liquid detection - liquid level trace (this rest depends on the well geometry).  This avoid collision with the button of the well.

Warning: modify the selection of wells in both source and target labware