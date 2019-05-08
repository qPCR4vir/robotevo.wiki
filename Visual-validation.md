

            with self.tips(reuse=True, drop=True, preserve=True):
                self.transfer( from_labware_region  = Samples,
                               to_labware_region    = Lysis,
                               volume               = SampleVolume,
                               using_liquid_class   = (SampleLiqClass, "Serum Disp postMix3"),
                               optimizeFrom         = False,
                               optimizeTo           = True,
                               NumSamples           = NumOfSamples)


This will be visualized and validated in the EVOware script editor, producing an easy to understand and validate visualization:
![EVOw_visual_sample_transfer](https://github.com/qPCR4vir/robotevo/blob/master/docs/EVOw_visual_sample_transfer.png)