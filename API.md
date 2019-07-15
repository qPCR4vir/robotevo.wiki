## [Pincipal API: Protocol steps](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-%28principal-API%29/)
### High level functions:
 - [`Protocol.distribute(reagent, to_labware_region)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocoldistributereagent-to_labware_region)
 - [`Protocol.transfer(from_labware_region, to_labware_region)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocoltransferfrom_labware_region-to_labware_region)
 - [`Protocol.mix(in_labware_region, using_liquid_class, volume)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolmixin_labware_region-using_liquid_class-volume)
 - [`Protocol.mix_reagent(reagent, cycles, vol_perc)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolmix_reagentreagent-cycles-vol_perc)
 - [`Protocol.waste(from_labware_region)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolwastefrom_labware_region)
 - [`Protocol.makePreMix(preMix)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolmakepremixpremix)
 - [`with Protocol.tips(tip_type)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#with-protocoltipstip_type)
 - [`Protocol.getTips(TIP_MASK, tip_type, selected_samples)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolgettipstip_mask-tip_type-selected_samples)
 - [`Protocol.dropTips(TIP_MASK)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocoldroptipstip_mask)
 - [`Protocol.go_first_pos(first_tip)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolgo_first_posfirst_tip)
 - [`Protocol.check_reagents_levels()`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolcheck_reagents_levels)
 - [`Protocol.check_reagent_level(reagent, LiqClass)`](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#protocolcheck_reagent_levelreagent-liqclass)

### [Low level functions:](https://github.com/qPCR4vir/robotevo/wiki/Protocol-steps-(principal-API)#low-level-functions-1)
- `Protocol._dispensemultiwells(tips, labware)`
- `Protocol._aspirate_multi_tips(reagent, tips, vol)`
- `Protocol._multidispense_in_replicas(reagent, [vol])`
## Worktable and labwares    
 - Worktable
 - Worktable.Location
 - Labware.Type
   + Specialized types:
     + DiTiRackType
     + CuvetteType 
 - Labware.Type.Series
 - Labware
   + Specialized labwares:
     + DitiRack
     + Cuvette
## Reagents
 - Reagent
 - preMix