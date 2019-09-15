moved to: https://robotevo.readthedocs.io/en/latest/Protocol-steps-(principal-API).html#

### Advanced functions.

#### - Atomic functions:

#### Protocol.pick_up_tip(tips, tip_type, arm)

    def pick_up_tip(self, TIP_MASK    : int        = None,
                          tip_type    :(str, lab.DITIrackType, lab.DITIrack, lab.DITIrackTypeSeries)= None,
                          arm         : robot.Arm    = None,
                          AirgapVolume: float      = 0,
                          AirgapSpeed : int        = None):

Atomic operation. Get new tips. It take a labware type or name instead of the labware itself (DiTi rack)
        because the real robot take track of the next position to pick, including the rack and the site (the labware).
        It only need a labware type (tip type) and it know where to pick the next tip. Example:

            self.pick_up_tip('DiTi 200 ul')  # will pick a 200 ul tip with every tip arm.

        :param TIP_MASK: Binary flag bit-coded (tip1=1, tip8=128) selects tips to use in a multichannel pipette arm.
                         If None all tips are used. (see Robot.tipMask[index] and Robot.tipsMask[index])
        :param tip_type: if None the worktable default DiTi will be used.
        :param arm:      Uses the default Arm (pipette) if None
        :param AirgapSpeed:  int 1-1000. Speed for the airgap in μl/s
        :param AirgapVolume: 0 - 100.  Airgap in μl which is aspirated after dropping the DITIs
        :return:

#### Protocol.drop_tip(tips, arm)

    def drop_tip(self,  TIP_MASK    : int         = None,
                        DITI_waste  : lab.Labware = None,
                        arm         : robot.Arm   = None,
                        AirgapVolume: float       = 0,
                        AirgapSpeed : int         = None):

        :param TIP_MASK:     Binary flag bit-coded (tip1=1, tip8=128) selects tips to use in a multichannel pipette arm.
                             If None all tips are used. (see Robot.tipMask[index] and Robot.tipsMask[index])
        :param DITI_waste:   Specify the worktable position for the DITI waste you want to use.
                             You must first put a DITI waste in the Worktable at the required position.
        :param arm:          Uses the default Arm (pipette) if None
        :param AirgapSpeed:  int 1-1000. Speed for the airgap in μl/s
        :param AirgapVolume: 0 - 100.  Airgap in μl which is aspirated after dropping the DITIs

#### Protocol.aspirate(arm, tips, volume, from_wells)
    def aspirate(self,   arm        : robot.Arm         = None,
                         TIP_MASK   : int               = None,
                         volume     : (float, list)     = None,
                         from_wells : [lab.Well]        = None,
                         liq_class  : str               = None):
Atomic operation. Use arm (pipette) with masked (selected) tips to aspirate volume from wells.

        :param arm:      Uses the default Arm (pipette) if None
        :param TIP_MASK: Binary flag bit-coded (tip1=1, tip8=128) selects tips to use in a multichannel pipette arm.
                         If None all tips are used. (see Robot.tipMask[index] and Robot.tipsMask[index])
        :param volume:   One (the same) for each tip or a list specifying the volume for each tip.
        :param from_wells: list of wells to aspirate from.
        :param liq_class: the name of the Liquid class, as it appears in your own EVOware database.
                          instr.def_liquidClass if None

#### Protocol.dispense(arm, tips, volume, to_wells)

    def dispense(self, 
                 arm        : robot.Arm         = None,
                 TIP_MASK   : int               = None,
                 volume     : (float, list)     = None,
                 to_wells   : [lab.Well]        = None,
                 liq_class  : str               = None):

Atomic operation. Use arm (pipette) with masked (selected) tips to dispense volume to wells.

        :param arm:      Uses the default Arm (pipette) if None
        :param TIP_MASK: Binary flag bit-coded (tip1=1, tip8=128) selects tips to use in a multichannel pipette arm.
                         If None all tips are used. (see Robot.tipMask[index] and Robot.tipsMask[index])
        :param volume:   One (the same) for each tip or a list specifying the volume for each tip.
        :param to_wells: list of wells to aspirate from.
        :param liq_class: the name of the Liquid class, as it appears in your own EVOware database.
                          instr.def_liquidClass if None

#### todo:
    def atomic_mix(self):       # todo
        pass

    def delay(self):            # todo
        pass


#### - Other low level functions:
#### Protocol._aspirate_multi_tips(reagent, tips, vol)
 
    def _aspirate_multi_tips(self, reagent  : Rtv.Reagent,
                                   tips     : int           = None,
                                   vol      : (float, list) = None,
                                   LiqClass : str           = None):

Intermediate-level function. Aspirate with multiple tips from multiple wells with different volume.
        Example: you want to aspirate 8 different volume of a reagent into 8 tips, but the reagent
        have only 3 replicas (only 3 wells contain the reagent). This call will generate the instructions to
        fill the tips 3 by 3 with the correct volume. Assumes the tips are mounted in the current arm.

        :param tips     : number of tips beginning from #1 to use
        :param reagent  : reagent to aspirate, with some number of wells in use
        :param vol:
        :param LiqClass:

#### Protocol._dispensemultiwells(tips, labware)

     def _dispensemultiwells(self, tips : int, liq_class, labware : Lab.Labware, vol : (float, list)):

Intermediate-level function. One dispense from multiple tips in multiple wells with different volume

        :param tips: number of tips to use                   
        :param liq_class:
        :param labware:
        :param vol:

#### Protocol._multidispense_in_replicas(reagent, [vol])
    def _multidispense_in_replicas(self, tip     : int, 
                                        reagent : Rtv.Reagent, 
                                        vol     : list         ) :
Multi-dispense of the content of ONE tip into the reagent replicas