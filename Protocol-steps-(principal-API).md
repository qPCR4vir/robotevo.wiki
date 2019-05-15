 - [`Protocol.transfer()`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-%28principal-API%29/_edit#protocoltransfer)
 - [`Protocol.waste()`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-%28principal-API%29/_edit#protocolwaste)
 - [`with Protocol.tips()`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-%28principal-API%29/_edit#with-protocoltips)
### `Protocol.transfer()`

   
    def transfer(self,
                 from_labware_region: Lab.Labware,
                 to_labware_region  : Lab.Labware,
                 volume             : (int, float),
                 using_liquid_class : (str,tuple)   = None,
                 optimizeFrom       : bool          = True,
                 optimizeTo         : bool          = True,
                 NumSamples         : int           = None) -> object:


To transfer reagents (typically samples or intermediary reactions) from some wells in the source labware to
the same number of wells in the target labware using the current LiHa arm with maximum number of tips
(of type: `self.worktable.def_DiTi`, which can be set `with self.tips(tip_type = myTipsRackType)`).

The number of "samples" may be explicitly indicated in which case will be assumed to begin from the
first well of the labware. Alternatively the wells in the source or target or in both may be
previously directly "selected" (setting `well.selFlag=True`, for example by calling
`from_labware_region.selectOnly(self, sel_idx_list)`), in which case transfer the minimum length selected.
If no source wells are selected this function will auto select the protocol's `self.NumOfSamples` number
        of wells in the source and target labwares.
        Please, carefully indicate whether to use "parallel optimization" in the pipetting order for both source and
        target by setting `optimizeFrom` and `optimizeTo`. (very important unless you are using a full column
        pipetting arm). Check that the created script don't have conflicts in
        the order of the samples and the "geometry" of the labware areas (selection of wells)
        during each pipetting step. This is ease to "see" in the EVOware visual script editor. The generated
        .protocol.txt can also be used to check this. RobotEvo will detect
        some errors, but currently not all, assuming the areas are relatively "regular".

The same volume will be transfer from each well. It will be aspirated/dispensed in only one pass: muss fit
        into the current tips
        todo ?! If no `volume` is indicated then the volume expected to be in the first selected well will be used.

If the liquid classes (LC) to be used are not explicitly passed the default LC in the first well of the current
        pipetting step will be used. The generated .esc and .gwl can also be used to check this.

Warning: modify the selection of wells in both source and target labware to reflect the wells actually used


        :param from_labware_region  : Labware in which the source wells are located and possibly selected
        :param to_labware_region    : Labware in which the target wells are located and possibly selected
        :param volume               : if not, volume is set from the default of the source reactive
        :param using_liquid_class   : LC or tuple (LC to aspirate, LC to dispense)
        :param optimizeFrom         : bool - use from_labware_region.parallelOrder(...) to aspirate
        :param optimizeTo           : bool - use to_labware_region.parallelOrder(...) to aspirate
        :param NumSamples           : Prioritized. If used reset the well selection
        :return:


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

### `with Protocol.tips()`

    @contextmanager
    def tips(self,  tipsMask    = None, tip_type     = None,
                    reuse       = None, drop         = None,
                    preserve    = None, usePreserved = None,  selected_samples   = None,
                    allow_air   = None, drop_first   = False, drop_last          = False   ):
        '''

        :param tipsMask     :
        :param reuse        : Reuse the tips or drop it and take new BEFORE each individual action
        :param drop         : Drops the tips AFTER each individual action,
                              like after one aspiration and spread of the reactive into various target
        :param preserve     : puts the tip back into a free place in some rackt of the same type
        :param usePreserved : pick the tips from the preserved
        :param selected_samples:
        :param allow_air    :
        :param drop_first   : Reuse the tips or drop it and take new once BEFORE the whole action
        :param drop_last    : Drops the tips at THE END of the whole action
        :return:
        '''