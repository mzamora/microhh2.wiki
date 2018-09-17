# Roadmap for a non-periodic B.C. case
The test case will be non-periodic in the x-direction and periodic in the y-direction. A new pressure solver is created (pres_5) and could be activated by setting swpres to 5.

## To-do list
1. pres5_init
2. pres5_solve: fft_forward for only the y-direction (follow pres_2), subtract this part in the Poisson equation, solve directly with the existing heptadiagonal solver (in pres_4) but it should be left with a pentadiagonal matrix, then fft_backward to real space

### Testing
A new case called scalar_bubble is used to compare pres_2 and pres_5 results. 