1. Run nulltest_gitl as-is
    a. look into control schedule
2. Run nulltest_gitl with c?gisim for generating images (noiseless)
3. modularize nulltest_gitl
    a. simple function that moves all the safety checks etc out of sight of the user
    b. main lines are get images, estimate e-field, generate control command
4. Implement alternate probes and run w/ new nulltest_gitl
5. Implement alternate DZ and run w/ new nulltest_gitl
6. Add noise and appropriate pre-estimator image processing to get_images function
