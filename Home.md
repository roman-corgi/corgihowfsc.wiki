1. Run nulltest_gitl as-is
   - Look into control schedule
2. Run nulltest_gitl with c?gisim for generating images (noiseless)
3. Modularize nulltest_gitl
   - Simple function that moves all the safety checks etc out of sight of the user
   - Main lines are get images, estimate e-field, generate control command
4. Implement alternate probes and run w/ new nulltest_gitl
5. Implement alternate DZ and run w/ new nulltest_gitl
6. Add noise and appropriate pre-estimator image processing to get_images function
7. Add per iteration diagnostics including:
    DH mask, 
    [I, I+, I-,]
    Eest, 
    [csv, contrast,]
    DM(EFC), 
    scale list --> probe strengths,
    peakflux / planet throughput,
    cstrat,
    cam params (incl. exptime),
    config (incl. cfg)
