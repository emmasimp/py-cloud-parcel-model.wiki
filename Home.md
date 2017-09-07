Welcome to the py-cloud-parcel-model wiki!

This model is in the very early stages of development. This wiki will describe the capabilities of each version that is uploaded. 

# v0 - no ice, fully moving bin structure

**initialisation**   - temperature, pressure, RH, lognormal aerosol parameters (median diameter, number, sigma - 
                   for each mode), kappa, density and molecular weight for each aerosol mode, number of size  
                   bins, number of aerosol modes   

**output variables** - temperature, pressure, RH, condensed water mass (binned)  

**NOTES**: RH seems very sensitive to number of bins  
           low kappa values don't work for all Dlow values 

# v1 - _under development_
This version will include a moving centre bin structure which will allow future versions to include collision coalescence and ice nucleation. 